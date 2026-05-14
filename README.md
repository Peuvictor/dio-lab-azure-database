# ☁️ Configuração de Banco de Dados na Azure: SQL Database (Free Tier)

Este repositório contém a documentação e o passo a passo para o provisionamento de uma instância de banco de dados na **Microsoft Azure**, desenvolvido como entrega de desafio prático da **DIO (Digital Innovation One)**.

O objetivo deste guia é registrar a criação de um ambiente 100% gratuito, seguro e otimizado para contas de estudante (**Azure for Students**), contornando bloqueios de região e implementando travas automáticas de cobrança.

## 🛠️ Tecnologias e Arquitetura Utilizadas
*   **Microsoft Azure** (Portal)
*   **Azure SQL Database** (Camada: Gen5 - Sem servidor / Serverless)
*   **Gestão de Custos:** Oferta vitalícia de cota gratuita (100.000 vCore seconds/mês) com Auto-pause.

## 🚀 Passo a Passo Incremental: Provisionamento a Custo Zero

### Passo 1: Criação do Banco e Servidor
1. Acesse o **Portal da Azure** e busque por **SQL Databases**.
2. Clique em **Criar** e defina o Grupo de Recursos (ex: `rg-dio-lab`).
3. Defina o nome do banco de dados (ex: `db-dio-lab`).
4. Na aba de Servidor, clique em **Criar novo** e aplique as seguintes configurações:
   *   **Nome:** Nome único em letras minúsculas (ex: `server-pedro-dio`).
   *   **Localização:** Selecione **Brazil South** (O Leste dos EUA frequentemente bloqueia contas de estudante por falta de capacidade nos datacenters; alocar no Brasil resolve o gargalo de provisionamento).
   *   **Autenticação:** Escolha **Usar a autenticação de SQL** e defina suas credenciais administrativas.

### Passo 2: Aplicação da Oferta Gratuita e Trava de Segurança
Para garantir que o laboratório não consuma créditos da assinatura:
1. Retorne à aba "Noções Básicas" e localize a notificação de **Oferta Gratuita Aplicada** (100.000 segundos de vCore, 32 GB de dados).
2. Na seção **Behavior when free offer limit reached** (Comportamento ao atingir o limite grátis), selecione **obrigatoriamente**:
   *   **Auto-pause the database until next month:** Esta configuração funciona como uma blindagem financeira. Se o limite de processamento for atingido, o banco de dados desliga automaticamente e impede a cobrança de horas excedentes na fatura.

### Passo 3: Validação e Implantação
1. Avance para **Revisar + criar**.
2. Confirme se o resumo financeiro exibe o **Total estimado: Gratuito (US$ 0,00)**.
3. Clique em **Criar** para finalizar a implantação.

## 📸 Evidências do Desafio
As capturas de tela comprovando a configuração do ambiente, o custo zero e o *deploy* dos recursos na Azure encontram-se na pasta `/images` deste repositório (ex: `azure db.jpg`).

---
**Autor:** Pedro Victor Oliveira Guimarães
