# Subir Instancia EC2 instalar , conectar a instancia , instalar o docker, baixar a imagem e rodar o container com a aplicação. 

## 🖥️ Fase 1: Provisionamento da Instância EC2

### Passo 1.1: Navegar para EC2

1. No console AWS, busque por "EC2"
2. Clique em "EC2"

### Passo 1.2: Lançar instância

1. Clique em "Launch Instance"
2. Configure:

#### Nome e tags
- **Name**: `meu-website-server`

#### Imagem de aplicação e sistema operacional
- **AMI**: Amazon Linux 2023 (Free tier eligible)

*[Espaço para print: Seleção da AMI]*

#### Tipo de instância
- **Instance type**: t2.micro (Free tier eligible)

*[Espaço para print: Seleção do tipo de instância]*

#### Par de chaves
- Clique em "Create new key pair"
- **Key pair name**: `meu-website-key`
- **Key pair type**: RSA
- **Private key file format**: .pem (Linux/Mac) ou .ppk (Windows/PuTTY)
- Clique em "Create key pair" e salve o arquivo

⚠️ **IMPORTANTE**: Guarde este arquivo com segurança! Você precisará dele para acessar a EC2.

*[Espaço para print: Criação do key pair]*

#### Configurações de rede
- **VPC**: Default
- **Subnet**: No preference
- **Auto-assign public IP**: Enable
- **Firewall (security groups)**: Create security group
  - **Security group name**: `meu-website-sg`
  - **Description**: Security group for website

#### Regras do Security Group
Adicione as seguintes regras:

| Type | Protocol | Port Range | Source |
|------|----------|------------|--------|
| SSH  | TCP      | 22         | My IP  |
| HTTP | TCP      | 80         | 0.0.0.0/0 |

*[Espaço para print: Configuração do Security Group]*

#### Configurar armazenamento
- **Volume**: 8 GiB gp3 (padrão)

### Passo 1.3: Configurar IAM Role (Permissões para ECR)

#### Criar IAM Role
1. Em "Advanced details", encontre "IAM instance profile"
2. Clique em "Create new IAM profile"
3. Ou vá para IAM Console e:
   - Clique em "Roles" → "Create role"
   - **Trusted entity**: AWS service
   - **Use case**: EC2
   - **Permissions**: Adicione `AmazonEC2ContainerRegistryReadOnly`
   - **Role name**: `EC2-ECR-Role`

*[Espaço para print: Criação do IAM Role]*

4. Volte para a configuração da EC2 e selecione o role criado

### Passo 6.4: Revisar e lançar

1. Revise todas as configurações
2. Clique em "Launch instance"
3. Aguarde a instância inicializar (status: running)

*[Espaço para print: Instância EC2 rodando]*

### Passo 6.5: Anotar informações importantes

Anote:
- **Public IP**: Ex: 54.123.45.67
- **Instance ID**: Ex: i-0abc123def456789

---

## 🚀 Fase 2: Deploy na EC2

### Passo 2.1: Conectar à instância EC2

#### No Linux/Mac:
```bash
# Ajustar permissões da chave
chmod 400 meu-website-key.pem

# Conectar via SSH
ssh -i meu-website-key.pem ec2-user@54.123.45.67
```

#### No Windows (usando PuTTY):
1. Converta a chave .pem para .ppk usando PuTTYgen
2. Use PuTTY para conectar com a chave .ppk

Você verá:
```
   ,     #_
   ~\_  ####_        Amazon Linux 2023
  ~~  \_#####\
  ~~     \###|
  ~~       \#/ ___   https://aws.amazon.com/linux/amazon-linux-2023
   ~~       V~' '->
    ~~~         /
      ~~._.   _/
         _/ _/
       _/m/'
[ec2-user@ip-172-31-xx-xx ~]$
```

*[Espaço para print: Conexão SSH estabelecida]*

### Passo 2.2: Instalar Docker na EC2

```bash
# Atualizar pacotes
sudo yum update -y

# Instalar Docker
sudo yum install docker -y

# Iniciar serviço Docker
sudo systemctl start docker

# Habilitar Docker no boot
sudo systemctl enable docker

# Adicionar ec2-user ao grupo docker
sudo usermod -a -G docker ec2-user

# Verificar instalação
docker --version
```

### Passo 2.3: Fazer logout e login novamente

```bash
# Sair
exit

# Conectar novamente
ssh -i meu-website-key.pem ec2-user@54.123.45.67
```

### Passo 2.4: Autenticar Docker com ECR na EC2

```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com
```

*[Espaço para print: Login ECR na EC2]*

### Passo 2.5: Pull da imagem do ECR

```bash
docker pull 123456789012.dkr.ecr.us-east-1.amazonaws.com/meu-website:v1.0
```

Você verá:
```
v1.0: Pulling from meu-website
Status: Downloaded newer image for 123456789012.dkr.ecr.us-east-1.amazonaws.com/meu-website:v1.0
```

*[Espaço para print: Pull concluído]*

### Passo 2.6: Executar o container

```bash
docker run -d -p 80:80 --name meu-website-prod --restart always 123456789012.dkr.ecr.us-east-1.amazonaws.com/meu-website:v1.0
```

#### 🎓 Parâmetros importantes:
- **--restart always**: Reinicia o container se a EC2 reiniciar
- **-p 80:80**: Mapeia porta 80 (padrão HTTP)

### Passo 2.7: Verificar se está rodando

```bash
# Verificar container
docker ps

# Verificar logs
docker logs meu-website-prod
```

*[Espaço para print: Container rodando na EC2]*

---

## ✅ Verificação e Testes

### Teste 1: Acessar pelo navegador

1. Abra seu navegador
2. Digite o IP público da EC2: `http://54.123.45.67`
3. Seu website deve aparecer! 🎉

*[Espaço para print: Website funcionando na AWS]*

### Teste 2: Verificar logs na EC2

```bash
# Logs do container
docker logs -f meu-website-prod

# Status do container
docker stats meu-website-prod
```

### Teste 3: Testar reinicialização

```bash
# Parar o container
docker stop meu-website-prod

# Verificar se parou
docker ps

# Iniciar novamente
docker start meu-website-prod

# Verificar se voltou
docker ps
```
