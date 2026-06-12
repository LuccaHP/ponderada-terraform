# Ponderada — Infraestrutura como Código (IaC) com Terraform

Documentação da atividade de **Infraestrutura como Código** utilizando o **Terraform** para
provisionar recursos na nuvem. O ambiente foi executado no **Terraform Sandbox** da HashiCorp, que
usa o **LocalStack** (emulador local da AWS) para simular os serviços da AWS sem gerar custos reais.

---

## 1. Ambiente utilizado

O sandbox vem com as seguintes ferramentas pré-instaladas (detalhes em
[terraform-sandbox/ARCHITECTURE.md](terraform-sandbox/ARCHITECTURE.md)):

| Ferramenta     | Propósito                                                                 |
| -------------- | ------------------------------------------------------------------------- |
| **Terraform**  | CLI de IaC usada para definir e provisionar a infraestrutura.             |
| **Docker**     | Executa o LocalStack em contêiner.                                        |
| **LocalStack** | Emulador local das APIs da AWS (porta `4566`).                            |
| **AWS CLI**    | Cliente AWS (aliased para `awslocal`) usado para inspecionar os recursos. |

Como o LocalStack é gratuito, há limitações de quais serviços podem ser provisionados — ver
[terraform-sandbox/LIMITATIONS.md](terraform-sandbox/LIMITATIONS.md).

---

## 2. Estrutura do código

Os arquivos de configuração do Terraform estão em [terraform-sandbox/](terraform-sandbox/):

| Arquivo                                                               | Função                                                                                                  |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| [main.tf](terraform-sandbox/main.tf)                                 | Define o recurso `aws_instance.web` (uma instância EC2 `t3.small`) e o output `instance_detail`.        |
| [terraform.tf](terraform-sandbox/terraform.tf)                       | Declara o provider `hashicorp/aws` na versão `5.87.0`.                                                   |
| [localstack_override.tf](terraform-sandbox/localstack_override.tf)   | Aponta o provider AWS para o LocalStack (`http://localhost:4566`) em vez da AWS real.                    |

Trecho central — [main.tf](terraform-sandbox/main.tf):

```hcl
resource "aws_instance" "web" {
  ami           = "test"
  instance_type = "t3.small"
}

output "instance_detail" {
  value = aws_instance.web.id
}
```

---

## 3. Passo a passo executado

Cada etapa abaixo traz **o propósito**, **o comando** e o **print do resultado** obtido no sandbox.

### 3.1 `terraform fmt` — Formatação

Padroniza a indentação e o estilo dos arquivos `.tf`, garantindo um código limpo e consistente.

```bash
terraform fmt
```

![Resultado do terraform fmt](images/01-fmt.png)

> O comando retorna sem alterações, indicando que os arquivos já estavam formatados corretamente.

### 3.2 `terraform init` — Inicialização

Inicializa o diretório de trabalho, baixa o provider `hashicorp/aws` (v5.87.0) e cria o
arquivo de lock (`.terraform.lock.hcl`).

```bash
terraform init
```

![Resultado do terraform init](images/02-init.png)

> Mensagem **"Terraform has been successfully initialized!"** confirma que o provider foi instalado
> e o ambiente está pronto.

### 3.3 `terraform validate` — Validação

Verifica se a sintaxe e a consistência interna da configuração estão corretas, antes de planejar.

```bash
terraform validate
```

![Resultado do terraform validate](images/03-validate.png)

> **"Success! The configuration is valid."** — a configuração é válida.

### 3.4 `terraform plan` — Planejamento

Mostra o plano de execução: quais recursos serão criados, alterados ou destruídos — **sem aplicar
nada ainda**. Funciona como uma pré-visualização segura.

```bash
terraform plan
```

![Resultado do terraform plan](images/04-plan.png)

> **`Plan: 1 to add, 0 to change, 0 to destroy`** — o Terraform criará 1 recurso
> (a instância EC2) e o output `instance_detail`.

### 3.5 `terraform apply` — Aplicação

Executa o plano e provisiona de fato os recursos. É solicitada uma confirmação explícita
(`yes`) antes da criação.

```bash
terraform apply
```

![Resultado do terraform apply](images/05-apply.png)

> Após digitar `yes`, a instância é criada em ~13s e o Terraform exibe
> **`Apply complete! Resources: 1 added`** com o output
> `instance_detail = "i-04ae2f505b2d17271"`.

---

## 4. Recursos provisionados na nuvem

Após o `apply`, foram inspecionados o estado do Terraform e o LocalStack para evidenciar o que foi
efetivamente provisionado.

### 4.1 Estado gerenciado pelo Terraform

```bash
terraform state list
```

![Resultado do terraform state list](images/06-state-list.png)

> O estado contém o recurso `aws_instance.web`, gerenciado pelo Terraform.

```bash
terraform show
```

![Resultado do terraform show](images/07-show.png)

### 4.2 Confirmação direto no LocalStack (AWS CLI)

Consulta às APIs do LocalStack para comprovar que a instância existe e está em execução.

```bash
aws --endpoint-url=http://localhost:4566 ec2 describe-instances
```

![Resultado do describe-instances](images/08-describe-instances.png)

### 4.3 Resumo dos itens provisionados

| Recurso                | Identificador / Valor                       | Detalhes                              |
| ---------------------- | ------------------------------------------- | ------------------------------------- |
| **Instância EC2**      | `i-04ae2f505b2d17271`                       | Tipo `t3.small`, AMI `test`, `running`|
| **Zona de disponib.**  | `us-east-1a`                                | Região `us-east-1`                    |
| **IP público**         | `54.214.211.30`                             | DNS `ec2-54-214-211-30.compute-1...`  |
| **IP privado**         | `10.108.160.43`                             | DNS `ip-10-108-160-43.ec2.internal`   |
| **Interface de rede**  | `eni-a915f73a103f88883`                     | Primary network interface             |
| **Volume EBS (root)**  | `vol-daf4232bf8930b4a0`                     | 8 GB, tipo `gp2`, `/dev/sda1`         |
| **VPC**                | `vpc-3b64d4a4c86ba4151`                     | Rede virtual da instância             |
| **Subnet**             | `subnet-2c1e170a88c058e0a`                  | Sub-rede da instância                 |
| **Security Group**     | `default` (`sg-cd9d23bc88fb0c3c7`)          | Grupo de segurança padrão             |
| **Output Terraform**   | `instance_detail = "i-04ae2f505b2d17271"`   | ID exposto pela configuração          |

---

## 5. Observações

- O **LocalStack** emula a AWS localmente: os recursos acima são **mockados** e **não geram custo**
  nem existem em uma conta AWS real.
- Para implantar em uma conta AWS real, basta remover o arquivo
  [localstack_override.tf](terraform-sandbox/localstack_override.tf) e configurar as credenciais
  (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`).

