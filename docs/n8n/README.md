# Workflows n8n da Íris — como importar e finalizar

Há **duas variantes** — escolha UMA conforme o canal:

- **Cloud API oficial** (`WF-Disparo-*` / `WF-Webhook-Respostas`) → runbook `runbook-whatsapp-iris.md`.
  Número dedicado à API, templates aprovados, sem risco de ban.
- **Evolution API / número particular** (`WF-Evolution-*`) → runbook `whatsapp-particular-evolution.md`.
  Chip dedicado com QR, texto livre, risco de ban (não-oficial).

Ambas usam o **tracker no Google Sheets** como fonte de verdade (ID já pré-preenchido nos nós).

## Variante A — Cloud API oficial (via HTTP → Graph API)

| Arquivo | O que faz | Gatilho |
|---------|-----------|---------|
| `WF-Disparo-T1.json` | Dispara o T1 para leads **sem IG** ainda pendentes (Jovino, Passos Martins) | Cron, dia útil 09h |
| `WF-Disparo-T2.json` | Dispara o T2 para quem recebeu T1, **não** respondeu e cujo `Data_T2` já chegou | Cron, dia útil 10h |
| `WF-Webhook-Respostas.json` | Verifica o webhook da Meta (GET) e marca `Respondeu? = sim` / opt-out (POST) | Webhook `iris-wa` |

## Variante B — Evolution API (número particular, texto livre)

| Arquivo | O que faz | Gatilho |
|---------|-----------|---------|
| `WF-Evolution-Disparo-T1.json` | T1 em **texto livre** para leads sem IG | Cron, dia útil 09h |
| `WF-Evolution-Disparo-T2.json` | T2 em texto livre para quem não respondeu | Cron, dia útil 10h |
| `WF-Evolution-Webhook-Respostas.json` | Recebe `MESSAGES_UPSERT` da Evolution e marca `Respondeu?`/opt-out | Webhook `iris-evolution` |

> Na variante B, os textos já estão prontos dentro dos nós de código (sem template Meta).
> Finalize: credencial **Header Auth** (`apikey`), URL da Evolution e nome da instância (`iris`).
> Detalhes no runbook `whatsapp-particular-evolution.md`.

---

## (Variante A) Detalhes

> ⚙️ O ID do tracker já vem preenchido: `1ICZ9WsGZkolflk3NXPJfb41sHKJ8-yWEdula0NQjYn4`
> ([abrir planilha](https://docs.google.com/spreadsheets/d/1ICZ9WsGZkolflk3NXPJfb41sHKJ8-yWEdula0NQjYn4/edit)).

## Importar
No n8n: **Workflows → ⋯ → Import from File** (um de cada vez). Ou cole o JSON em
**Import from URL/Clipboard**.

## Finalizar depois de importar (5 pontos)
Como credenciais e IDs não podem viajar no arquivo, ajuste em cada workflow:

1. **Credencial Google Sheets** — nos nós "Ler tracker" / "Marcar…", selecione sua
   credencial `Google Sheets OAuth2` (o placeholder é `PREENCHER`).
2. **Aba da planilha** — no campo *Sheet*, reconfirme a aba (o valor `gid=0` aponta pra
   primeira aba; clique e selecione pra validar o schema das colunas).
3. **Credencial WhatsApp** — nos nós "Enviar template…", selecione sua credencial
   `WhatsApp API` (token permanente do System User).
4. **Phone Number ID** — na URL dos nós HTTP, troque `COLE_PHONE_NUMBER_ID` pelo seu
   Phone Number ID. Confira a versão da Graph API (está em `v21.0`).
5. **Nomes dos templates** — os JSONs usam `iris_t1_prospeccao` e `iris_t2_followup`.
   Eles precisam estar **aprovados** na Meta com esses nomes (ou ajuste no nó) e idioma `pt_BR`.

## Configurar o webhook na Meta
- Callback URL = URL de produção do nó **"Meta verify (GET)"** (ex.: `https://SEU-N8N/webhook/iris-wa`).
- Verify token = `iris_verify_2026` (trocável no nó "Responder hub.challenge").
- Assine o campo **`messages`**.
- Os dois nós de webhook (GET e POST) compartilham o path `iris-wa` de propósito.

## Detalhes importantes
- **Formato do número:** a Meta manda o remetente como dígitos com DDI, sem `+`
  (ex.: `5511999998888`). Preencha a coluna `WhatsApp` do tracker **no mesmo formato**,
  senão o `WF-Webhook-Respostas` não casa a linha. Os nós de envio já limpam não-dígitos.
- **Pausa automática:** ao marcar `Respondeu? = sim`, os filtros do T2/T3 excluem o lead.
- **Opt-out:** respostas como "SAIR/PARE/STOP" viram `Opt-out = sim` → nunca mais dispara.
- **Teste primeiro com o seu número** antes de rodar nos leads reais.
- **Datas em dia útil:** `Data_T2`/`Data_T3` são calculados pulando fim de semana.

> ⚠️ Versões de nó (`typeVersion`) podem pedir um clique de revalidação conforme a sua
> versão do n8n. Se algum nó abrir "amarelo", reabra e salve — os parâmetros já estão lá.
