# NovaPay — Revisão de Arquitetura e Modelo de Custos na AWS conduzidos com Agentes de IA

**Papel:** Cloud Architect

Projeto prático baseado em um cenário real de fintech: uma revisão de arquitetura de uma plataforma de pagamentos
implantada na minha própria conta AWS, conduzida dirigindo um time de agentes de IA
(Claude Code).

![A arquitetura da plataforma, com o ponto único de falha em vermelho](novapay.png)

## O problema
A plataforma não tinha documentação de arquitetura: nenhum diagrama, nenhuma decisão registrada, nenhuma ideia do
custo por mês. A CTO (a stakeholder deste cenário) precisava entender como ela funciona, quanto custa e o que pode
quebrar, numa tarde, explicado em uma página.

## O que eu fiz
- Dirigi um time de agentes de função no Claude Code, cada um um arquivo em `.claude/agents/`, com uma memória escrita
  (`CLAUDE.md`).
- Mantive a revisão somente leitura: um hook no repositório (`.claude/settings.json`) bloqueia qualquer comando da AWS
  que mudaria alguma coisa, e eu testei isso.
- Fiz o agente `cloud-architect` descobrir a plataforma a partir da própria conta (a stack do CloudFormation, os
  recursos dela e as tags `project=novapay`) e desenhar tudo como código (Python `diagrams`, ícones reais da AWS, mais
  uma cópia no draw.io), com a fonte de cada caixa.
- Fiz o agente `cost-analyst` montar um modelo de custos com a AWS Price List: preço unitário, uso, total por mês,
  fonte.
- Revisei cada plano antes de aprovar, questionei as conclusões e conferi as evidências.
- Escrevi os achados para a CTO em termos de negócio: uma página, cada número com a sua fonte.

## Resultados
- **Encontrei um ponto único de falha sem documentação:** um servidor EC2 antigo é a única coisa que paga os lojistas
  toda noite às 18:00. Provado com três evidências:
   
  - **User data**: "NovaPay payouts server bootstrap (written by the old admin, 2021). Do not lose this box: it pays the merchants." O
    job é o payouts.py, chamado por dois crons (novapay-payouts e payouts-old) com 0 18 * * *, às 18:00 de Chicago.
  - **Agendamento**: novapay-wake-legacy (cron(55 17 * * ? *), America/Chicago) liga o servidor às 17:55, 5 minutos antes do job.
  - **Registros**: os 24 repasses de /api/payouts têm run_by=legacy-cron e host=novapay-payouts-legacy, 12 de cada cron.

- **Marquei 3 riscos em vermelho no diagrama:**

| Risco | Quanto custaria para o negócio |
|---|---|
| **Ponto único de falha** | É a única instância da NovaPay, numa só zona (us-east-2a), sem Auto Scaling, e só ela roda os repasses. Se este servidor fica indisponível, a Bean & Bloom deixa de receber às 18:00, e nenhum alarme dispara: os 5 alarmes do servidor tratam a falta de dados como OK, e só um tem ação, que é desligá-lo (novapay-legacy-idle-stop).|
| **Backups parados há 44 dias** | O novapay-backups-<conta> está vazio (0 objetos) e o último backup tem 44 dias (/api/status), mas o script copia para s3://novapay-backups-old/, que existe, só que não é desta conta (HeadBucket 403). |
| **Página de admin e SSH abertos para a internet** | As portas 22 (SSH) e 8081 (página de admin antiga) estão liberadas para 0.0.0.0/0 no novapay-legacy-sg. |

- **Modelo de custos:** cerca de $2,24 por mês no total; o que mais pesa é o servidor antigo que representa 54,5% do custo total. 

| Peça | Preço unitário | Quanto usamos (mês) | Conta | $/mês | Fonte do preço |
|---|---|---|---|---|---|
| Disco do servidor antigo (EBS gp3, `vol-0145b6095357f755a`) | $0.08 por GB-mês | 8 GB, o mês todo, **ligado ou não** | 8 × $0.08 = 64¢ | **$0,64** (64¢) | `AmazonEC2`, regionCode=us-east-2, usagetype `USE2-EBS:VolumeUsage.gp3`, SKU M6UGCCQ3CDJQAA37 ("$0.08 per GB-month of General Purpose (gp3) provisioned storage - US East (Ohio)") |
| Segredo `novapay-agent-key` (Secrets Manager) | $0.40 por segredo-mês + $0.05 por 10.000 chamadas | 1 segredo; ~15 chamadas | 40¢ + 15 × 0,0005¢ = 40,01¢ | **$0,40** (40¢) | `AWSSecretsManager`, regionCode=us-east-2, SKU HHK3AZN6HN5CFDJM `USE2-AWSSecretsManager-Secrets` ("$0.40 per Secret") e SKU DYZUZWKV5HMGF5A9 `USE2-AWSSecretsManagerAPIRequest` |
| Alarmes do servidor antigo (4) | $0.10 por alarme-métrica-mês (resolução padrão) | 4 alarmes, o mês todo | 4 × $0.10 = 40¢ | **$0,40** (40¢) | `AmazonCloudWatch`, regionCode=us-east-2, usagetype `USE2-CW:AlarmMonitorUsage`, SKU 28VSMYRVQXUWCTMA |
| Alarmes das tabelas (4: `*-throttles`) | $0.10 por alarme-métrica-mês | 4 alarmes, o mês todo | 4 × $0.10 = 40¢ | **$0,40** (40¢) | mesma fonte (SKU 28VSMYRVQXUWCTMA) |
| Servidor antigo `novapay-payouts-legacy` (EC2 t4g.micro, Linux) | $0.0084 por hora | 13,375 h (26 min 45 s por dia × 30) | 13,375 × 0,84¢ = 11,24¢ | **$0,11** (11¢) | `AmazonEC2`, location="US East (Ohio)", instanceType=t4g.micro, operatingSystem=Linux, tenancy=Shared, preInstalledSw=NA, capacitystatus=Used; SKU G3K35SU8Y96XCQPJ `USE2-BoxUsage:t4g.micro` |
| Banco de dados: 4 tabelas DynamoDB (sob demanda) + índices `by_merchant` | $0.625 por milhão de WRU; $0.125 por milhão de RRU; armazenamento $0 até 25 GB | 8.910 WRU; 685.698 RRU (crescendo); 0,57 MB | 8.910 × 0,0000625¢ + 685.698 × 0,0000125¢ = 0,56¢ + 8,57¢ = 9,13¢ | **$0,09** (9¢) | `AmazonDynamoDB`, regionCode=us-east-2: SKU GGQSXTNTRBHRVS56 `USE2-WriteRequestUnits`, SKU SGMZJPDKSWXTY4VE `USE2-ReadRequestUnits`, SKU GAHPNMT39TQ47AGG `USE2-TimedStorage-ByteHrs` ("$0.00 per GB-Month of storage for first 25 free GB-Months") |
| Função `novapay-status` (Lambda arm64, 256 MB) | $0.20 por milhão de chamadas; $0.0000133334 por GB-s | 8.640 chamadas; 5.321,5 GB-s | 8.640 × 0,00002¢ + 5.321,5 × 0,00133334¢ = 0,17¢ + 7,10¢ = 7,27¢ | **$0,07** (7¢) | `AWSLambda`, regionCode=us-east-2: SKU DMJPKNDPVRPMG2E7 `USE2-Request-ARM`; SKU CHGDQQ3YSPF93CBA `USE2-Lambda-GB-Second-ARM` (faixa 1, até 7,5 bilhões GB-s) |
| IPv4 público do servidor antigo | $0.005 por hora | 13,375 h (só quando ligado; não há Elastic IP) | 13,375 × 0,5¢ = 6,69¢ | **$0,07** (7¢) | `AmazonVPC`, regionCode=us-east-2, SKU 8HFJK44D9234XNWA `USE2-PublicIPv4:InUseAddress` |
| Função `novapay-api` (Lambda arm64, 256 MB) | $0.20 por milhão de chamadas; $0.0000133334 por GB-s | 2.407,5 chamadas; 1.874,8 GB-s | 2.407,5 × 0,00002¢ + 1.874,8 × 0,00133334¢ = 0,05¢ + 2,50¢ = 2,55¢ | **$0,03** (3¢) | mesmas SKUs da linha acima |
| Métrica personalizada do disco (`NovaPay/Legacy DiskUsedPercent`) | $0.30 por métrica-mês (cobrada por hora); $0.01 por 1.000 envios | 30 horas com dado (1 por dia); 150 envios | 30/730 × 30¢ + 150 × 0,001¢ = 1,23¢ + 0,15¢ = 1,38¢ | **$0,01** (1¢) | `AmazonCloudWatch`, regionCode=us-east-2: SKU XK7C3D2X45XTHURD `USE2-CW:MetricMonitorUsage`; SKU EPEDMD8JEQSJS958 `USE2-CW:Requests` |
| Bucket de recibos `novapay-receipts-<conta>` (S3) | $0.005 por 1.000 gravações (PUT); $0.023 por GB-mês | 2.160 gravações; até 3,5 MB | 2.160 × 0,0005¢ + 0,0033 GB × 2,3¢ = 1,08¢ + 0,01¢ = 1,09¢ | **$0,01** (1¢) | `AmazonS3`, regionCode=us-east-2: SKU GJKK9PMSTKPNGZS9 `USE2-Requests-Tier1`; SKU YPGKVRB2EKTVDJDT `USE2-TimedStorage-ByteHrs` (primeiros 50 TB) |
| CloudFront `E2CJL7X6X57ZIV` (porta de entrada do site e da API) | $0.0100 por 10.000 pedidos HTTPS; $0.085 por GB enviado | **estimativa**: 3.712,5 pedidos; 0,025 GB | 3.712,5 × 0,0001¢ + 0,025 × 8,5¢ = 0,37¢ + 0,21¢ = 0,58¢ | **$0,01** (1¢) | `AmazonCloudFront`: SKU NPFD6SEH9MXS8M4J `US-Requests-Tier2-HTTPS`; SKU GV2WFGX37Q9PDSHF `US-DataTransfer-Out-Bytes` (primeiros 10 TB) |
| Logs do CloudWatch (5 grupos `/aws/lambda/…`) | $0.50 por GB recebido; $0.03 por GB-mês guardado | 0,0059 GB recebidos; até ~4 MB guardados | 0,0059 × 50¢ + 0,0037 × 3¢ = 0,29¢ + 0,01¢ = 0,30¢ | $0,00 (0¢) | `AmazonCloudWatch`, regionCode=us-east-2: SKU 5T6Z6V26DSR7SZ49 `USE2-DataProcessing-Bytes`; SKU X7X4WD4A95NDR9U5 `USE2-TimedStorage-ByteHrs` |
| Barramento de eventos `novapay` (EventBridge) | $1.00 por milhão de eventos | 2.227,5 eventos | 2.227,5 × 0,0001¢ = 0,22¢ | $0,00 (0¢) | `AWSEvents`, regionCode=us-east-2, SKU PYVWTDMRVZCDCY4Z `USE2-Event-64K-Chunks` ("custom events") |
| Site `novapay-web-<conta>` (S3) | $0.023 por GB-mês; $0.004 por 10.000 leituras (GET) | 0,0001 GB; até 3.465 leituras | 0,0001 × 2,3¢ + 3.465 × 0,00004¢ = 0,14¢ | $0,00 (0¢) | `AmazonS3`, regionCode=us-east-2: SKU YPGKVRB2EKTVDJDT; SKU DJEKB32FV4HNZJZY `USE2-Requests-Tier2` |
| API HTTP `lqjrojckeg` (API Gateway) | $1.00 por milhão de pedidos | 247,5 pedidos | 247,5 × 0,0001¢ = 0,02¢ | $0,00 (0¢) | `AmazonApiGateway`, regionCode=us-east-2, SKU 9R977R3Z4DEQKWJB `USE2-ApiGatewayHttpRequest` (primeiros 300 milhões) |
| Funções da plataforma (`novapay-platform` 512 MB; `NovaPayStack-artifacts`, `NovaPayStack-budget`) | mesmos preços de Lambda arm64 | 15 chamadas; 16,4 GB-s | 15 × 0,00002¢ + 16,4 × 0,00133334¢ = 0,02¢ | $0,00 (0¢) | mesmas SKUs de Lambda |
| 3 agendamentos (EventBridge Scheduler) | $0 até 14 milhões de execuções | 10.830 execuções | 10.830 × $0 | $0,00 (0¢) | `AWSEvents`, regionCode=us-east-2, SKU 534HQFPF6VT4G9Y5 `USE2-ScheduledInvocation` ("$0 for the first 14 million") |
| Bucket de backups `novapay-backups-<conta>` (S3) | $0.023 por GB-mês | 0 GB (vazio) | 0 × 2,3¢ | $0,00 (0¢) | `AmazonS3`, SKU YPGKVRB2EKTVDJDT |
| 3 parâmetros `/novapay/*` (SSM Parameter Store, Standard) | $0 (a Price List só tem preço para o tipo Advanced: SKU SNEH5T8ERHSNAD77, $0.05 por parâmetro-mês) | 3 parâmetros Standard | 3 × $0 | $0,00 (0¢) | `AWSSystemsManager`, regionCode=us-east-2, `get_attribute_values(usagetype)`: não há linha para Standard |
| **Total** | | | soma das linhas já arredondadas (soma exata: 224,64¢) | **$2,24 (224¢)** | |

- **Entregues:** o diagrama como código, o `PRICES.md` e o `ARCHITECTURE.md` ("Como a NovaPay funciona", uma página
  para a CTO), versionados no GitHub.

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e o meu "go" | ![plano](01-plano-e-go.png) |
| Os agentes, o CLAUDE.md e o hook de somente leitura | ![hook](02-github-guard.png) |
| O hook bloqueando uma mudança | ![bloqueio](03-hook-bloqueia-mudanca.png) |
| A tabela de preços | ![precos](05-tabela-precos.png) |
| A página única para a CTO | ![arquitetura](06-github-arquivo-final-arquitecture.png) |

## Como funciona
1. A plataforma roda na minha própria conta AWS (uma stack do CloudFormation).
2. Os agentes têm uma identidade própria e limitada na AWS, somente leitura, mais um hook que bloqueia qualquer mudança.
3. O agente `cloud-architect` descobre e desenha a plataforma; eu reviso o plano dele e aprovo.
4. O agente `cost-analyst` coloca preço; os riscos vão em vermelho; a página única vai para a CTO.

## O que eu aprendi
- Criar agentes de IA com papéis e conhecimentos específicos em cada segmento, e designar as tarefas a cada um deles como a revisão de arquitetura de uma solução existente em que não temos a documentação e é repleta de falhas e vulnerabilidades.
- Estabelecer critérios de segurança para que os Agentes de IA não façam mudanças no ambiente, como a instrução de serem somente leitura e a utilização do hook que é executado sempre antes de qualquer ação pelo Agente para restringir algumas ações.
- O poder e a facilidade em conseguir pelo Agente de IA um levantamento resumido e detalhado de riscos no ambiente, e estimativa de custos que a plataforma atual estará gerando.

## Tecnologias
AWS (CloudFormation, CloudFront, S3, API Gateway, Lambda, DynamoDB, EventBridge, CloudWatch, EC2, Price List) ·
Python `diagrams` · draw.io · Claude Code · agentes de IA · Git/GitHub

---
Rodrigo Borges de Abreu Martins · https://www.linkedin.com/in/rodrigo-martins-b8b4a117

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
