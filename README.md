# O meu primeiro projeto na AWS: Instância EC2 e Bucket S3 com o AWS CLI

## Visão geral

Este é o meu primeiro projeto prático na AWS. Fiz tudo pelo **AWS CLI** (terminal), sem usar a consola gráfica, num **laboratório da LINUXtips**. O laboratório é um ambiente emulado e não uma conta AWS real.

Criei:
- Uma instância EC2 `t3.micro` com Amazon Linux 2023;
- Um Security Group com a porta 80 aberta;
- Um bucket S3 com um ficheiro de teste;
- Utilizei também uma VPC, Subnet e uma ImageId (conforme a disponibilidade do lab).

> **Importante:** não instalei servidor web, por isso a instância **não responde a pedidos HTTP**. A EC2 e o S3 também **não estão ligados entre si**. É um projeto de aprendizagem.

## Objetivos

- Praticar o AWS CLI.
- Aprender a escolher uma subnet, uma AMI e um tipo de instância.
- Criar um Security Group e abrir só a porta necessária.
- Lançar uma instância EC2 e confirmar que ficou como planeado.
- Criar um bucket S3 e enviar um ficheiro.
- Documentar o que fiz, incluindo os erros.

## Serviços AWS utilizados

| Serviço | Para que serviu |
|---|---|
| **AWS CLI / STS** | Confirmar a identidade e a configuração antes de começar |
| **VPC e Subnets** | Listar as subnets e escolher onde colocar a instância |
| **EC2 (AMI, tipo, instância)** | Escolher a imagem e o tamanho, e lançar o servidor |
| **Security Groups** | Controlar o tráfego de entrada (porta 80) |
| **S3** | Guardar um ficheiro fora do disco da instância |

Não usei: IAM (utilizadores/roles), key pair, SSM nem servidor web.

## Arquitetura

```
Região us-east-1
│
├── vpc-default
│   └── subnet-default-c (us-east-1c)
│       └── EC2 "webserver" (t3.micro, Amazon Linux 2023)
│           └── Security Group "webserver-sg" → porta 80 TCP aberta
│
└── S3: bucket "cloud-project-assets" → cloud.txt
    (separado da EC2, sem ligação entre os dois)
```

| Recurso | Valor |
|---|---|
| Instância | `i-49d52118d10270bd0` |
| AMI | `ami-0abcdef1234567891` (Amazon Linux 2023) |
| Tipo | `t3.micro` |
| Subnet / zona | `subnet-default-c` / `us-east-1c` |
| Security Group | `webserver-sg` (`sg-e08202682fe6e670a`) |
| Tags | `Name=webserver`, `Project=cloud-project`, `Environment=lab` |
| Bucket | `cloud-project-assets` |

## Detalhe sobre o laboratório

O laboratório tem uma duração de **30 minutos** , o que por sua vez reiniciou o processo inúmeras vezes. Por isso:
- o Security Group teve de ser **recriado** a meio do projeto (ver "Problemas encontrados");
- os IDs gerados (`sg-...`) e o nome do terminal mudam entre screenshots;
- os valores fixos do lab (como `subnet-default-c`) mantêm-se.

## Passos da implementação

### 1. Verificar identidade e região

```bash
aws sts get-caller-identity
aws configure list
```

A conta é `000000000000` e o utilizador é `root`, ou seja, é um ambiente de laboratório. As credenciais e a região (`us-east-1`) vêm de variáveis de ambiente, por isso não precisei de utilizar `aws configure`.

### 2. Escolher a subnet

```bash
aws ec2 describe-subnets \
  --query "Subnets[].[SubnetId,VpcId,AvailabilityZone,MapPublicIpOnLaunch]" \
  --output table
```

Há 3 subnets na `vpc-default` (zonas a, b e c), todas com IP público. Escolhi a `subnet-default-c`, porque pareciam iguais. Não verifiquei as rotas de rede.

### 3. Escolher a AMI

```bash
aws ec2 describe-images --owners amazon \
  --query "Images[].[ImageId,Name,Architecture]" --output table
```

Escolhi o **Amazon Linux 2023** (`ami-0abcdef1234567891`). O Amazon Linux 2 já terminou o suporte (30/06/2026), o Windows não faz sentido para este teste e o Ubuntu funcionaria, mas o lab usa Amazon Linux. Usei `--owners amazon` para ver só imagens oficiais.

### 4. Escolher o tipo de instância

```bash
aws ec2 describe-instance-types
```

Comparei vários tipos e escolhi o **t3.micro** (2 vCPU, 1 GiB de memória): é o mais pequeno com 2 vCPU. Não vi preços, não verifiquei o free tier e não medi carga real.

### 5. Criar o Security Group e abrir a porta 80

```bash
export VPC_ID=vpc-default

aws ec2 create-security-group \
  --group-name webserver-sg \
  --description "web access" \
  --vpc-id $VPC_ID

aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0
```

Antes da regra, o grupo não tinha nenhuma regra de entrada. Abri só a porta 80 (HTTP). Não abri a 22 (SSH) nem a 443. O IPv6 também ficou fechado.

### 6. Key pair: não criei

A porta 22 não está aberta, por isso uma chave não me daria acesso à instância. Decidi não criar e não gerei nenhum ficheiro `.pem`.

### 7. Lançar a instância

```bash
export AWS_PAGER=""

aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type $INSTANCE_TYPE \
  --subnet-id $SUBNET_ID \
  --security-group-ids $SG_ID \
  --count 1 \
  --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=webserver},{Key=Project,Value=cloud-project},{Key=Environment,Value=lab}]"
```

Antes, guardei os valores em variáveis (`SUBNET_ID`, `AMI_ID`, `INSTANCE_TYPE`, `SG_ID`) e confirmei cada uma com `echo`.

### 8. Confirmar que a instância está a correr

```bash
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,SubnetId,SecurityGroups[0].GroupId]" \
  --output table
```

### 9. Criar o bucket S3 e enviar um ficheiro

```bash
export BUCKET=cloud-project-assets
aws s3 mb s3://$BUCKET
echo "this is my first cloud project on AWS!" > cloud.txt
aws s3 cp cloud.txt s3://$BUCKET/
aws s3 ls s3://$BUCKET/
```

## Screenshots

**01 – Identidade no laboratório** (`screenshots/01-identity.png`)

![Identidade](screenshots/01-identity.png)

O `get-caller-identity` mostra a conta `000000000000` e o `root`, que confirmam ser um laboratório. Em cima vê-se também um erro meu (`config.sh: command not found`).

---


**02 – Subnets disponíveis** (`screenshots/02-subnets.png`)

![Subnets](screenshots/02-subnets.png)

Três subnets na `vpc-default`, uma por zona, todas com IP público.

---


**03 – AMIs disponíveis** (`screenshots/03-ami-list.png`)

![AMIs](screenshots/03-ami-list.png)

Quatro imagens oficiais da Amazon. Escolhi o Amazon Linux 2023.

---


**04 – Security Group criado** (`screenshots/04-security-group-created.png`)

![Security Group criado](screenshots/04-security-group-created.png)

Criação do `webserver-sg` na `vpc-default`. A consulta mostra o grupo ainda sem regras de entrada.

---


**05 – Regra da porta 80** (`screenshots/05-port-80-rule.png`)

![Porta 80](screenshots/05-port-80-rule.png)

A regra TCP 80 aberta a `0.0.0.0/0`. Este foi o primeiro Security Group, que depois foi recriado (ver "Problemas encontrados").


---


**06 – Lançamento da instância** (`screenshots/06-run-instances.png`)

![run-instances](screenshots/06-run-instances.png)

O comando `run-instances` com as variáveis. A saída mostra o `webserver-sg` associado.

---


**07 – Instância em execução** (`screenshots/07-instance-running.png`)

![Instância running](screenshots/07-instance-running.png)

O `describe-instances` mostra uma instância `running`, tipo `t3.micro`, na `subnet-default-c`.

---


**08 – Bucket S3 e ficheiro** (`screenshots/08-s3-bucket-upload.png`)

![Bucket S3](screenshots/08-s3-bucket-upload.png)

Criação do bucket, o erro do `echo` sem espaço e a listagem com o `cloud.txt` (39 bytes).

---

## Testes e validação

O que fiz:
- Confirmei a instância com `describe-instances`: estado `running`, tipo, AMI, subnet, zona, Security Group e tags iguais ao que escolhi.
- Confirmei uma só regra de entrada (TCP 80) no Security Group.
- Listei o bucket com `aws s3 ls` e vi o `cloud.txt` com 39 bytes.

O que **não** fiz:
- Não testei acesso HTTP (não há servidor web).
- Não verifiquei se o bucket é privado nem a sua região.
- Não consultei as regras de saída do Security Group.

## Problemas encontrados

1. **`--vpc-id` sem argumento:** a variável `VPC_ID` estava vazia. Resolvi com `export VPC_ID=vpc-default` e confirmei com `echo`.
2. **`InvalidGroup.NotFound` no `run-instances`:** o Security Group já não existia (o lab reiniciou). Recriei-o, obtive um ID novo e repeti o comando.
3. **`export INSTANCE_ID= i-...`:** o espaço depois do `=` deu `not a valid identifier`.
4. **`echo"..."` sem espaço:** deu `command not found`.
5. **`config.sh: command not found`:** tentei executar um ficheiro que não existe no lab.
6. **Variáveis perdidas:** as variáveis perdiam-se entre sessões, por isso tive de repetir os `export` e anotar os IDs.

## O que aprendi

- O AWS CLI permite fazer tudo pelo terminal, e as credenciais e a região podem vir de variáveis de ambiente.
- Uma AMI é o modelo para criar uma instância, e cada tipo de instância tem vCPU e memória diferentes.
- O Security Group controla o tráfego, e devo abrir só o necessário.
- O `run-instances` junta várias escolhas. Se um ID não existe ou uma variável está vazia, falha.
- Confirmo sempre com `echo` e `describe-*` antes de usar um ID.
- O S3 guarda ficheiros fora da instância, e `mb`, `cp` e `ls` usam endereços `s3://`.

## Limitações e melhorias futuras

Nada disto foi implementado. São ideias para o futuro:
- Instalar um servidor web e testar o acesso HTTP.
- Usar HTTPS (porta 443).
- Aceder à instância com SSM Session Manager, sem abrir a porta 22.
- Dar acesso da EC2 ao S3 com uma IAM Role.
- Bloquear o acesso público do bucket e ativar versionamento.
- Usar mais de uma zona de disponibilidade.
- Numa conta real, não usar o `root` e criar um utilizador IAM com permissões mínimas.
- Escolher a AMI mais recente por filtro, em vez de copiar o ID de uma lista.

---
*Projeto feito por Bruno Silva, dentro de ambiente controlado e emulado*
