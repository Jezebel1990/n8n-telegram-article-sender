# Envio de Artigos via Telegram (n8n)

## 📌 Descrição

Este projeto foi desenvolvido com **n8n** e tem como objetivo automatizar o envio de artigos para o **Telegram**.  
O workflow lê uma lista de arquivos/artigos não enviados a partir de uma planilha, envia **um item por vez** para um canal do Telegram e realiza a **notificação e atualização do status de envio**.

---

## 🧩 Workflow Overview

![Workflow Overview](docs/workflow.jpg)

---

## ⚙️ Funcionamento do Workflow

O fluxo executa os seguintes passos:

1. **Agendamento**
   - Executa de segunda a sexta-feira em um horário pré-definido.

2. **Leitura da planilha**
   - Busca, no Google Sheets, apenas os artigos com status **“Não Enviado”**.

3. **Controle de envio**
   - Limita o envio a **1 artigo por execução**, evitando envios em massa.

4. **Envio para o Telegram**
   - Publica o artigo no canal configurado, incluindo título, descrição e link.

5. **Validação**
   - Verifica se o envio para o Telegram foi realizado com sucesso.

6. **Notificação**
   - Envia uma notificação confirmando o sucesso do envio.

7. **Atualização de status**
   - Atualiza o status do artigo na planilha para **“Enviado”**.

---

## 🧩 Tecnologias Utilizadas

- [n8n](https://n8n.io/)
- Google Sheets
- Telegram Bot API
- HTTP Request (para notificações externas)

---

## 🚀 Benefícios

- Automação completa do envio de conteúdos
- Controle de envios duplicados
- Organização e rastreabilidade por status
- Fácil manutenção e escalabilidade

---

## 📊 Estrutura dos Dados (Planilha)

O workflow consome dados de uma planilha no **Excel ou Google Sheets**, utilizada como fonte de controle dos envios.

### Campos Utilizados

| Campo | Descrição |
|------|----------|
| **Título** | Título do artigo a ser enviado |
| **Descrição** | Resumo do conteúdo do artigo |
| **URL** | Link para o artigo completo |
| **Status** | Controle do envio (`Não Enviado` ou `Enviado`) |

### Exemplo de Registros

| Título | Descrição | URL | Status |
|------|----------|-----|--------|
| Automatizando Builds com Jenkins e Docker na Azure | Automação de builds e testes com Jenkins e Docker em VM no Azure. | https://www.linkedin.com/pulse/automatizando-builds-com-jenkins-e-docker-na-azure-jezebel-guedes-dcokf | Enviado |
| Escalando Aplicações no AKS com HPA e Cluster Autoscaler | Escalonamento automático no AKS com HPA, Cluster Autoscaler e monitoramento. | https://www.linkedin.com/pulse/escalando-aplica%C3%A7%C3%B5es-azure-kubernetes-service-aks-com-jezebel-guedes-x0luf | Enviado |
| Instalando NGINX em VM Linux no Azure | Provisionamento de VM Linux no Azure com instalação do NGINX. | https://www.linkedin.com/pulse/instalando-servi%C3%A7o-nginx-em-uma-m%C3%A1quina-virtual-linux-jezebel-guedes-ijone | Não Enviado |

### Regras de Processamento

- Apenas registros com **Status = "Não Enviado"** são selecionados.
- O workflow envia **um artigo por execução**, garantindo controle e evitando duplicidades.
- Após confirmação de envio no Telegram, o status é atualizado automaticamente para **"Enviado"**.

---

## 👩‍💻 Autora
Feito com ❤️ por [Jezebel Guedes](https://www.linkedin.com/in/jezebel-guedes/) 👋Vamos nos conectar!