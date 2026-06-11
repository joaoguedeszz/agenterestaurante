# Atendente Humanizado — Casa da Tapioca
## Guia de configuração

A automação enxuta de 4 funções, com atendimento 100% por linguagem natural.

---

## Como funciona (a mudança importante)

Não existe mais "classificador + respostas prontas". O Claude **é** a atendente
(nome: Tapi). Ela recebe a cada mensagem:

- A persona e o tom (caloroso, natural, nordestino leve)
- O cardápio completo com preços
- As regras da casa (horários, PIX, tempo de preparo)
- **As últimas 10 mensagens da conversa** (memória)

Por isso ela entende qualquer jeito de falar: "vcs tao aberto?", "quero aquela
de frango sem requeijão", "a mesma coisa de ontem não, hoje quero pizza".
A memória vem da aba "Conversas" do Google Sheets.

O upsell é instruído no prompt: ela oferece UM complemento, uma vez só,
de forma natural — e não insiste se o cliente recusar.

---

## Arquivos

| Arquivo | O que é |
|---|---|
| `fluxo-atendente-humanizado.json` | Fluxo principal (18 nós) — importar no n8n |
| `fluxo-aviso-pronto.json` | Aviso automático de pronto (5 nós) — importar no n8n |
| `prompt-agente.txt` | O cérebro da Tapi — edite aqui o tom/cardápio |

---

## Passo a passo

### 1. Google Sheets (5 minutos)

Cria uma planilha "Casa da Tapioca - Atendimento" com **2 abas**:

**Aba "Conversas"** — cabeçalho na linha 1:
```
timestamp | numero | role | mensagem
```

**Aba "Pedidos"** — cabeçalho na linha 1:
```
numero_pedido | timestamp | numero_cliente | nome | itens | total | tipo_entrega | endereco | pagamento | status | notificado
```

Anota o ID da planilha (o trecho da URL entre /d/ e /edit).

### 2. Variáveis no n8n

Em Settings → Variables, além das que você já tem
(EVOLUTION_API_URL), adiciona:

```
WHATSAPP_GRUPO_COZINHA = ID do grupo da cozinha no WhatsApp
```

> Para descobrir o ID do grupo: na Evolution API, endpoint
> GET /group/fetchAllGroups/casadatapioca — o ID termina em @g.us

### 3. Editar o prompt ANTES de importar

Abre o `prompt-agente.txt` e preenche:
- [PREENCHER ENDEREÇO REAL]
- [PREENCHER LINK] do Google Maps
- [PREENCHER CHAVE PIX]
- Confere os preços do cardápio com os reais

Depois abre o `fluxo-atendente-humanizado.json` num editor de texto,
localiza o nó "Agente Claude" e confere se quer ajustar algo no prompt
que está embutido lá (ele já vem com o mesmo conteúdo do txt).

> Dica: o jeito mais fácil é importar o fluxo primeiro e editar o prompt
> direto no n8n, dentro do nó "Agente Claude", no campo do body.

### 4. Importar os 2 fluxos

1. n8n → Workflows → Import from File → `fluxo-atendente-humanizado.json`
2. Em TODOS os nós do Google Sheets: troca `SEU_GOOGLE_SHEETS_ID` pelo ID real
   e associa sua credencial Google Sheets OAuth2
3. No nó "Agente Claude": associa a credencial Claude API Key
4. Nos nós de WhatsApp: associa a credencial Evolution API Key
5. Repete a importação para o `fluxo-aviso-pronto.json`
6. Ativa os dois fluxos (toggle verde)

### 5. Webhook na Evolution API

No painel da Evolution → instância casadatapioca → Webhook:
- URL: a Production URL do nó "Webhook WhatsApp"
  (ex: https://seu-n8n.app.n8n.cloud/webhook/tapioca-atendente)
- Evento: MESSAGES_UPSERT
- **Importante:** se o webhook antigo (do primeiro fluxo) ainda estiver lá,
  substitui pela URL nova. Só UM fluxo deve receber as mensagens.

---

## Como a equipe opera no dia a dia

1. Pedido confirmado → aparece na aba **Pedidos** com status `preparando`
   + mensagem no grupo da cozinha
2. Quando ficar pronto → alguém da equipe abre a planilha e troca o
   status para `pronto` (só digitar)
3. Em até 1 minuto o cliente recebe o aviso automático
4. Se um cliente pedir atendimento humano, o grupo recebe um alerta 🙋
   com o número e a última mensagem

---

## Testes (faça nessa ordem)

| # | Você manda | Deve acontecer |
|---|---|---|
| 1 | "oi" | Tapi cumprimenta natural e pergunta o que vai querer |
| 2 | "vcs tao aberto agr?" | Responde o horário sem estranhar a abreviação |
| 3 | "quero uma tapioca de frango sem requeijão" | Entende item + observação, segue o pedido |
| 4 | "pra retirar, pago no pix" | Faz o upsell UMA vez, depois mostra o resumo |
| 5 | "confirmo" | Recebe confirmação + pedido cai na planilha + grupo da cozinha notificado |
| 6 | Troca status para `pronto` na planilha | Cliente recebe o aviso em até 1 min |
| 7 | "quero falar com uma pessoa" | Tapi avisa que vai chamar + grupo recebe alerta 🙋 |
| 8 | Manda um áudio | Resposta educada pedindo texto |

---

## Limitações honestas desta versão (e upgrades)

- **Áudio**: não transcreve — responde pedindo texto. Upgrade: transcrição
  automática (+R$300 no projeto)
- **Mensagens picadas** ("quero" / "uma tapioca" / "de frango" em 3 mensagens):
  cada uma é respondida, mas a memória mantém o contexto, então a conversa
  flui. Upgrade: buffer que agrupa mensagens em 8 segundos
- **Volume**: o histórico no Sheets funciona bem até alguns milhares de
  mensagens. Quando crescer: migrar conversas pro Supabase (a estrutura
  do KDS já está pronta pra isso)

---

## Custo por conversa

Claude Haiku com prompt completo: ~R$0,02-0,04 por mensagem respondida.
Num movimento de 50 conversas/dia: **~R$30-60/mês** de IA.
