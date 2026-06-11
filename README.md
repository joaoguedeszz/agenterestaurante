# 🍽️ Agente de IA para Atendimento de Restaurantes

Um agente de inteligência artificial desenvolvido com **n8n, Claude AI e WhatsApp**, capaz de atender clientes de forma natural, responder dúvidas e conduzir pedidos completos através de conversa.

## 🚀 Funcionalidades

### 💬 Atendimento Humanizado

* Responde perguntas sobre cardápio, horários, endereço e formas de pagamento.
* Entende linguagem natural, gírias e abreviações.
* Mantém o contexto da conversa.

### 🛒 Gestão de Pedidos

* Recebe pedidos diretamente pelo WhatsApp.
* Solicita informações necessárias para entrega ou retirada.
* Pergunta a forma de pagamento.
* Apresenta um resumo final antes da confirmação.

### 📈 Oferta de Complementos

* Sugere um único item complementar durante o atendimento.
* Realiza a sugestão de forma natural e sem insistência.

### 🔔 Notificação de Pedido Pronto

* Monitora alterações de status em uma planilha.
* Envia automaticamente uma mensagem ao cliente quando o pedido estiver pronto.

### 🙋 Encaminhamento para Atendimento Humano

* Detecta solicitações de atendimento humano.
* Identifica reclamações e situações que exigem intervenção da equipe.
* Envia alerta para os responsáveis.

---

## 🧠 Como Funciona

O agente utiliza uma arquitetura baseada em memória contextual.

A cada nova mensagem, ele recebe:

* Informações da empresa
* Cardápio atualizado
* Regras de atendimento
* Histórico recente da conversa

Isso permite respostas mais naturais e uma experiência semelhante à de um atendente humano.

---

## ⚙️ Tecnologias Utilizadas

* n8n
* Claude AI
* WhatsApp API
* Google Sheets
* Webhooks
* JSON

---

## 🔒 Recursos Técnicos

* Proteção contra loops de mensagens.
* Tratamento de falhas no retorno da IA.
* Envio seguro de mensagens com caracteres especiais.
* Fluxo validado e totalmente conectado.

---

## 📌 Benefícios

* Atendimento 24 horas por dia.
* Redução do tempo de resposta.
* Automatização do processo de pedidos.
* Melhor experiência para o cliente.
* Fácil adaptação para diferentes restaurantes.

---

## 📄 Licença

Projeto desenvolvido para demonstração técnica e uso comercial.
