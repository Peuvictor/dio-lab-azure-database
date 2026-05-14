# ☁️ Configuração de Banco de Dados na Azure: PostgreSQL Flexible Server

Este repositório contém a documentação e o passo a passo para o provisionamento de uma instância de banco de dados na **Microsoft Azure**, desenvolvido como entrega de desafio prático da **DIO (Digital Innovation One)**.

O objetivo deste guia é registrar a criação de um ambiente seguro, escalável e otimizado para custo-benefício (ideal para o programa **Azure for Students**), focado no gerenciamento de **PostgreSQL** para aplicações web.

## 🛠️ Tecnologias Utilizadas
*   **Microsoft Azure** (Portal)
*   **Azure Database for PostgreSQL** (Flexible Server)
*   **GitHub Actions** (CI/CD para automação de migrações)

## 🚀 Passo a Passo Incremental: Provisionamento

### Passo 1: Criação da Instância (Otimização de Custos)
1. Acesse o **Portal da Azure** e busque por **Azure Database for PostgreSQL**.
2. Selecione a opção **Flexible Server** e inicie a criação.
3. Na aba **Basics**, aplique as seguintes configurações:
   *   **Workload type:** Selecione **Development** (pré-configurado para economizar recursos).
   *   **Compute + Storage:** Selecione o tier de computação **Burstable** e a menor instância disponível: **Standard_B1ms** (1 vCore, 2 GiB RAM).
   *   **Storage:** Reduza para o mínimo de **32 GB**. Desabilite o *Storage Auto-growth* para evitar custos surpresa.
   *   **High Availability:** Mantenha **desmarcado** (não necessário para desenvolvimento).
4. Cadastre com segurança o **Admin username** e a **Password**.

### Passo 2: Configuração de Regras de Firewall (Networking)
Para garantir que o banco se comunique de forma externa com segurança:
1. Na aba **Networking**, ative **Public access (allowed IP addresses)**.
2. Marque a caixa **Allow public access from any Azure service within Azure to this server**. Isso garante que pipelines (como o GitHub Actions) consigam acessar a infraestrutura.
3. Clique em **+ Add current client IP address** para liberar o acesso da sua máquina local para testes e execução de scripts.

### Passo 3: Proteção de Credenciais via GitHub Secrets
Jamais insira strings de conexão diretamente no código.
1. No repositório do GitHub, navegue até **Settings > Secrets and variables > Actions**.
2. Cadastre uma variável chamada `DATABASE_URL`.
3. Utilize o formato padrão de conexão com a flag SSL obrigatória da Azure:
   `postgres://<USUARIO>:<SENHA>@<NOME_DO_SERVIDOR>.postgres.database.azure.com:5432/<NOME_DO_BANCO>?sslmode=require`

## 💡 Dicas de Sobrevivência (Gestão de Créditos)
*   **Pausar a Computação:** Quando a aplicação não estiver sendo ativamente desenvolvida, acesse o painel da Azure e clique em **Stop** no servidor. Isso suspende os custos do *vCore* (o recurso mais caro), mantendo a cobrança apenas sobre os centavos do disco de 32GB.
*   **Alerta de 7 Dias:** A Microsoft Azure reinicia servidores "Stopados" automaticamente após 7 dias de inatividade. Monitore o painel semanalmente.

---
**Autor:** Pedro Victor Oliveira Guimarães
