# Runbook — Canal WhatsApp da Íris (Cloud API + n8n)

> **Íris** = agente de prospecção do `@nardellisax` (marca pessoal de sax / musicoterapia
> do Alexandre Nardelli). Este runbook destrava o canal WhatsApp para que a Íris possa
> disparar os toques de prospecção (T1, T2, T3) de forma automatizada e rastreável.
>
> **Escopo:** WhatsApp Business Platform (Cloud API, hospedada pela Meta) + n8n para
> orquestração + planilha de tracker como fonte de verdade dos leads.
>
> Última revisão: 2026-07-20.

---

## 0. Checklist rápido — "o que falta para a Íris ficar apta a disparar"

Marque cada item. Enquanto houver `❌`, a Íris **não** deve disparar nada.

| # | Item | Status | Bloqueia? |
|---|------|--------|-----------|
| 1 | **Número de telefone** dedicado (não pode estar num WhatsApp/WhatsApp Business "normal" do celular) | ❌ a definir | Sim |
| 2 | **Meta Business Account** (Business Manager) criado | ❌ a confirmar | Sim |
| 3 | **Verificação do negócio** na Meta (Business Verification) | ❌ a fazer | Sim (para sair do limite baixo) |
| 4 | **WhatsApp Business Account (WABA)** + app conectado | ❌ a criar | Sim |
| 5 | **Display name** aprovado para o número | ❌ | Sim |
| 6 | **Token permanente** (System User) com permissões de messaging + management | ❌ | Sim |
| 7 | **Phone Number ID** e **WABA ID** anotados | ❌ | Sim |
| 8 | **Webhook** configurado (callback URL + verify token) e assinando o campo `messages` | ❌ | Sim (para captar respostas) |
| 9 | **Templates T1/T2/T3 aprovados** (mensagem cold = obriga template) | ❌ | Sim |
| 10 | **n8n** no ar + credencial "WhatsApp Business Cloud" configurada | ❌ | Sim |
| 11 | **Tracker de leads** preenchido (números, IG?, status) | ⚠️ estrutura pronta, dados a preencher | Sim |
| 12 | **Opt-out + LGPD** (base de consentimento e palavra de descadastro) definidos | ❌ | Sim (compliance) |

> **Regra de ouro:** disparo cold (lead que nunca te mandou mensagem) **só sai via
> template aprovado**. Texto livre só é permitido dentro da janela de 24h depois que o
> lead responde. Isso muda toda a estratégia (ver §5 e §6).

---

## 1. Arquitetura

```
                 ┌──────────────────────────┐
                 │  Tracker (Google Sheet)  │  ← fonte de verdade dos leads
                 │  Prospecção — Íris        │     (nome, WhatsApp, IG?, T1/T2, respondeu?)
                 └────────────┬─────────────┘
                              │  read/write
              ┌───────────────┴────────────────┐
              │              n8n                │
              │  • WF-Disparo T1 (schedule)     │
              │  • WF-Disparo T2 (schedule)     │──► WhatsApp Cloud API (Meta)
              │  • WF-Webhook respostas         │◄── webhook "messages"
              └───────────────┬────────────────┘
                              │  notifica
                       (e-mail / Slack)  ← opcional, avisa você quando um lead responde
```

- **Fonte de verdade:** o tracker (planilha). A Íris nunca "inventa" leads; ela lê a planilha.
- **Envio:** n8n chama a Cloud API da Meta com o template certo.
- **Retorno:** o webhook recebe as respostas e marca `Respondeu? = sim`, **pausando a cadência** daquele lead.

---

## 2. Pré-requisitos na Meta (o que "verificação Meta" significa)

### 2.1 Contas
1. **Meta Business Account** (business.facebook.com) — a "empresa" guarda-chuva.
2. Dentro dela, um **App** do tipo *Business* em developers.facebook.com com o produto **WhatsApp** adicionado.
3. Isso cria automaticamente uma **WhatsApp Business Account (WABA)**.

### 2.2 Número de telefone
- Precisa ser um número que **não esteja ativo** no app WhatsApp/WhatsApp Business comum.
  - Opção A: número novo (chip dedicado / VoIP que receba SMS ou ligação).
  - Opção B: migrar um número existente — exige **apagar** a conta dele no app WhatsApp antes.
- Cadastre o número em *WhatsApp → API Setup*, receba o código por SMS/voz e verifique.
- Defina o **Display name** (nome de exibição). Ele passa por aprovação da Meta
  (regras: coerente com a marca, sem só emoji, etc.). Sugestão: `Nardelli Sax` ou `Aprenda a Ouvir`.

### 2.3 Business Verification (o passo que destrava volume)
- Em *Configurações do Business → Central de Segurança → Verificação do negócio*.
- Pede documento do negócio/CNPJ ou comprovação equivalente. Para pessoa física/marca pessoal,
  siga o fluxo disponível (pode exigir abrir um CNPJ/MEI — decisão sua).
- **Por que importa:** número **não verificado** começa com limite baixo
  (≈ 250 conversas iniciadas/24h). Após verificar e aquecer, sobe para **1.000/dia** e escala.
  Para prospecção de 6 leads isso é irrelevante em volume, mas a verificação também
  **destrava recursos** e reduz risco de bloqueio.

### 2.4 Token permanente (não use o token temporário de 24h)
1. Em *Business → Usuários → Usuários do sistema*, crie um **System User** (ex.: `iris-bot`).
2. Dê a ele acesso ao App e à WABA.
3. Gere token com as permissões:
   - `whatsapp_business_messaging`
   - `whatsapp_business_management`
4. Guarde: **Token**, **Phone Number ID**, **WABA ID**. (Vão para a credencial do n8n.)

> ⚠️ Trate o token como senha. Não commite em repositório. No n8n ele fica na credencial (cofre).

---

## 3. Webhook (captar as respostas dos leads)

Sem webhook, a Íris dispara mas fica cega às respostas — e você corre o risco de mandar T2
para quem já respondeu. Configuração:

1. No **App → WhatsApp → Configuration → Webhook**:
   - **Callback URL:** a URL do nó Webhook do n8n (ex.: `https://SEU-N8N/webhook/iris-wa`).
   - **Verify token:** uma string secreta sua (ex.: `iris_verify_2026`).
2. A Meta faz um `GET` de verificação enviando `hub.mode`, `hub.verify_token`, `hub.challenge`.
   O n8n precisa **responder com o `hub.challenge`** se o verify token bater (ver §4.3).
3. **Assine o campo `messages`** (e opcionalmente `message_template_status_update` para saber
   quando um template é aprovado/reprovado).

---

## 4. n8n — workflows

Pré: n8n no ar (cloud ou self-host) com HTTPS público (o webhook exige URL acessível pela Meta).
Instale/atualize e crie a credencial nativa **"WhatsApp Business Cloud"** com o token permanente
e o Phone Number ID.

### 4.1 WF-Disparo-T1 (prospecção inicial)
```
Schedule Trigger (ex.: 1x/dia, horário comercial)
  → Google Sheets: Read (tracker)  [filtra: Status_T1 vazio E Canal_T1 = WhatsApp]
  → Loop / Split In Batches (respeita rate limit; 6 leads é trivial)
  → WhatsApp Business Cloud: Send Template  (template T1, variáveis = {{nome}})
  → Google Sheets: Update Row  (Status_T1 = enviado, Data_T1 = hoje, Próx_Ação = T2, Data_T2 = hoje+2d úteis)
```
- **Segmentação com/sem IG** (ver §5): filtre `IG? = não` para o T1 sair pelo WhatsApp.
  Para quem tem IG, o T1 foi via DM do Instagram — no WhatsApp esses entram como **T2/reforço**.

### 4.2 WF-Disparo-T2 (follow-up)
```
Schedule Trigger (diário, manhã)
  → Google Sheets: Read  [filtra: Data_T2 <= hoje E Respondeu? != sim E Status_T1 = enviado E Status_T2 vazio]
  → WhatsApp Business Cloud: Send Template  (template T2)
  → Google Sheets: Update Row  (Status_T2 = enviado, Data_T2_real = hoje, Data_T3 = hoje+3d úteis)
```

### 4.3 WF-Webhook-Respostas
```
Webhook (GET + POST)
  → IF método = GET  → responde hub.challenge (verificação Meta)  [Respond to Webhook]
  → IF método = POST → parseia entry[].changes[].value.messages[]
        → extrai telefone do remetente + texto
        → Google Sheets: Update Row (match por telefone) → Respondeu? = sim, Data_Resposta = agora, Próx_Ação = HUMANO
        → (opcional) Notifica você por e-mail/Slack: "Lead X respondeu: <texto>"
```
- Ao marcar `Respondeu? = sim`, os filtros dos WF-T2/T3 **excluem** esse lead → cadência pausa sozinha.
- Se o lead pedir descadastro (ex.: "PARE", "SAIR"), marque `Opt-out = sim` e **nunca** mais dispare.

---

## 5. Segmentação de leads (com IG × sem IG)

| Segmento | Leads | T1 (primeiro toque) | Papel do WhatsApp |
|----------|-------|---------------------|-------------------|
| **Com Instagram** | Saliture, Ballerini, Pinheiros, Nidalis | DM do Instagram | **T2/reforço** e conversa após resposta |
| **Sem Instagram** | **Jovino, Passos Martins** | **WhatsApp (Íris faz o T1)** | Canal principal de prospecção |

- Os 4 com IG receberam T1 por DM; o próximo passo deles é o **T2** (previsto 22/07 — ver nota de data abaixo).
- Jovino e Passos Martins **não têm IG** → a Íris faz o **T1 direto no WhatsApp** assim que o canal
  estiver apto e os números estiverem na planilha.

> **Nota de data:** a solicitação falava em "T2 vencidos (22/07)". Na data desta revisão (**20/07**),
> 22/07 ainda está **no futuro (2 dias)** — o T2 está *agendado*, não vencido. O tracker registra
> `Data_T2 = 22/07` e o WF-Disparo-T2 dispara sozinho nesse dia (para quem não respondeu).
> **Antes de qualquer T2, confirme no tracker a coluna `Respondeu?`** — quem respondeu sai da fila.

---

## 6. Templates de mensagem (copy) — ver `templates-mensagens-iris.md`

Como são disparos cold, **T1 e T2 precisam ser templates aprovados** na Meta
(*WhatsApp → Message Templates*), categoria **MARKETING** (ou UTILITY se o conteúdo se
enquadrar). Envie para aprovação com antecedência (pode levar de minutos a ~24h).
A copy sugerida (com variável `{{1}} = nome`) está no arquivo `templates-mensagens-iris.md`.

---

## 7. Compliance (LGPD) — não pular

- **Base legal:** tenha um motivo legítimo para o contato (ex.: interesse manifestado, indicação).
  Prospecção fria por WhatsApp para quem nunca interagiu é área sensível — prefira leads com
  algum vínculo (formulário, evento, indicação).
- **Identificação:** a Íris deve se identificar como do Alexandre Nardelli logo no T1.
- **Opt-out fácil:** ofereça saída ("responda SAIR para não receber mais") e respeite (§4.3).
- **Registro:** o tracker guarda data/canal de cada toque — serve de log de tratamento.

---

## 8. Gate final — "apta a disparar?"

A Íris só está apta quando **todos** verdes:
- [ ] Número verificado + display name aprovado
- [ ] Business verification concluída (ou ciente do limite baixo temporário)
- [ ] Token permanente + Phone Number ID + WABA ID na credencial do n8n
- [ ] Webhook verificado e assinando `messages`
- [ ] Templates T1/T2 **aprovados**
- [ ] Tracker com números e segmentação preenchidos
- [ ] WF-Disparo-T1, WF-Disparo-T2, WF-Webhook publicados e testados com **1 número seu** primeiro

> **Teste sempre com o seu próprio número antes de disparar para leads reais.**
