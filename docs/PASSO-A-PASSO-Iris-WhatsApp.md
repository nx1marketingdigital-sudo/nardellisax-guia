# 🎷 Passo a passo — Conectar a Íris no WhatsApp (sem enrolação)

Feito pra você, Alexandre, do jeito bem explicado. Não precisa saber programar.
Onde tiver 👉 é uma ação sua. Onde tiver 🆘 é onde vale chamar um dev pra 30 min de ajuda.

---

## Primeiro, entenda as 4 peças (2 minutos de leitura)

Imagine a Íris como uma recepcionista. Ela precisa de 4 coisas:

1. **📱 O chip (a "boca e o ouvido")** — um número de celular novo, só pra prospecção.
   É por ele que a Íris fala e escuta no WhatsApp.
2. **🌉 A Evolution (a "ponte")** — um programinha que liga o WhatsApp desse chip à internet,
   pra um robô poder usar. Ela mora num **servidor** (um computador ligado 24h na nuvem).
3. **🧠 O n8n (o "cérebro")** — decide *quem* recebe mensagem, *quando* e *o quê*. Você já tem.
4. **📋 A planilha (a "agenda")** — a lista de leads. Já está pronta, é a
   [Prospecção — Íris (WhatsApp) — Tracker](https://docs.google.com/spreadsheets/d/1ICZ9WsGZkolflk3NXPJfb41sHKJ8-yWEdula0NQjYn4/edit).

O fluxo: **planilha → cérebro (n8n) → ponte (Evolution) → chip → lead**. E a resposta do
lead volta pelo mesmo caminho, ao contrário.

> ⚠️ Lembrete: como a Íris usa um número comum (não o oficial da Meta), existe **risco de
> banimento** desse número. Por isso ele é **dedicado**: se cair, seu WhatsApp pessoal
> continua intacto.

---

## PARTE 1 — O chip 📱 (15 min)

1. 👉 Compre/ative um **chip novo** (qualquer operadora). Pode ser um eSIM ou chip físico.
2. 👉 Coloque num celular e instale o **WhatsApp Business** (o verdinho com a maletinha).
3. 👉 Ative o número normalmente (recebe o SMS, cria o perfil).
4. 👉 Configure um perfil simples: nome **"Alexandre Nardelli — Sax"**, foto, e uma
   saudação. Isso ajuda a parecer humano (e reduz risco de bloqueio).
5. 👉 **Use esse número como gente por 3–5 dias antes de automatizar**: mande e receba
   algumas mensagens de verdade (peça pra família/amigos te chamarem). Isso "aquece" o chip.

✅ Fim da Parte 1: você tem um número novo, ativo, no WhatsApp Business, aquecendo.

---

## PARTE 2 — O servidor e a Evolution 🌉 (a parte técnica — 30 a 60 min)

Aqui a Evolution precisa morar num servidor na nuvem. Vou te dar o **caminho mais fácil**,
com painel visual (quase sem comando preto de terminal).

### 2.1 — Contratar um servidor com painel

1. 👉 Contrate uma **VPS** (servidor na nuvem). Sugestão fácil no Brasil: **Hostinger VPS**
   (tem plano com o painel **Easypanel** de 1 clique). Pegue o plano mais simples (2 GB de RAM já serve).
2. 👉 Na hora de escolher o "template/sistema", selecione uma opção com **Easypanel** ou
   **Docker** já instalado. (A Hostinger tem "VPS com Easypanel" pronto.)
3. 👉 Anote: o **IP do servidor**, o **usuário** e a **senha** que eles te mandam por e-mail.

> 🆘 Se travar aqui, é o ponto ideal pra pedir ajuda: "instalar Easypanel numa VPS e apontar
> um domínio". Um dev resolve em ~30 min. Depois disso você toca sozinho.

### 2.2 — Instalar a Evolution pelo painel (Easypanel)

O Easypanel tem a Evolution na lojinha de templates — instala clicando:

1. 👉 Acesse o Easypanel pelo navegador (o endereço eles te dão, tipo `http://SEU-IP:3000`).
   Crie sua conta de admin.
2. 👉 Clique em **Create → Template** e procure por **"Evolution API"**. Clique em instalar.
3. 👉 Ele vai pedir uma **API KEY** (uma senha do robô). 👉 Invente uma forte e **anote**.
   Ex.: `iris-2026-uma-senha-bem-grande`.
4. 👉 O Easypanel cria pra você um **endereço público** (URL) da Evolution, tipo
   `https://evolution-seuprojeto.easypanel.host`. 👉 **Anote essa URL.**

Você agora tem 2 coisas guardadas: a **URL da Evolution** e a **API KEY**. Guarde bem.

> 📝 Se preferir o jeito manual (sem painel), o arquivo técnico com o `docker-compose` está
> em `whatsapp-particular-evolution.md`. Mas o Easypanel acima é bem mais fácil.

✅ Fim da Parte 2: a Evolution está no ar, com URL e API KEY anotadas.

---

## PARTE 3 — Criar a "Íris" e ligar no chip (QR Code) 🔗 (10 min)

Agora a gente cria a instância (a "linha" da Íris) e conecta no seu chip.
A Evolution normalmente tem um **Manager** (uma telinha visual). Vamos por ela:

1. 👉 No navegador, abra a URL da Evolution e adicione **`/manager`** no fim
   (ex.: `https://evolution-seuprojeto.easypanel.host/manager`).
2. 👉 Ele pede a **API KEY** — cole a que você anotou.
3. 👉 Clique em **"Instance" → "Create Instance"**. No nome, digite: **`iris`**. Confirme.
4. 👉 A Íris aparece na lista. Clique nela → vai aparecer um **QR Code** na tela.
5. 👉 Pegue o **celular do chip dedicado**: WhatsApp Business → **⋮ (menu) → Aparelhos
   conectados → Conectar um aparelho** → **escaneie o QR Code** da tela do computador.
6. 👉 Pronto: o status muda pra **"conectado" (open)**. A Íris agora *é* aquele WhatsApp.

✅ Fim da Parte 3: a Íris está logada no seu chip. (Ainda não dispara nada — falta o cérebro.)

---

## PARTE 4 — Ligar a Íris no n8n (o cérebro) 🧠 (20 min)

Aqui a gente importa os 3 fluxos prontos que eu já montei e preenche 4 campinhos.

### 4.1 — Importar os fluxos
1. 👉 No seu n8n, clique em **Workflows → Import from File**.
2. 👉 Importe estes 3 arquivos (estão na pasta `docs/n8n/` do projeto):
   - `WF-Evolution-Disparo-T1.json`
   - `WF-Evolution-Disparo-T2.json`
   - `WF-Evolution-Webhook-Respostas.json`

### 4.2 — Criar as 2 credenciais (as "chaves")
1. **Evolution (a chave do robô):** 👉 no n8n vá em **Credentials → New → "Header Auth"**.
   - Name: `apikey`
   - Value: *(a API KEY que você anotou na Parte 2)*
   - Salve como **"Evolution API (apikey)"**.
2. **Google Sheets (a chave da planilha):** 👉 **Credentials → New → "Google Sheets OAuth2"**
   e conecte sua conta Google (a mesma da planilha). Salve como **"Google Sheets (Íris)"**.

### 4.3 — Preencher os 3 fluxos (em cada um dos 3)
Abra cada fluxo e ajuste:
1. 👉 Nos blocos **"Ler tracker" / "Marcar…"**: selecione a credencial **Google Sheets (Íris)**
   e, no campo *Sheet*, clique e escolha a aba da planilha (é a única).
2. 👉 No bloco **"Enviar…"**: selecione a credencial **Evolution API (apikey)** e, no campo
   **URL**, troque:
   - `SEU-EVOLUTION` → pela sua URL da Evolution (sem `https://` repetido)
   - `COLE_INSTANCIA` → por **`iris`**
   Exemplo final da URL:
   `https://evolution-seuprojeto.easypanel.host/message/sendText/iris`
3. 👉 Salve cada fluxo (canto superior direito).

### 4.4 — Avisar a Evolution pra onde mandar as respostas (webhook)
As respostas dos leads precisam voltar pro n8n. Duas formas:
- **Fácil (pelo Manager):** 👉 no Manager da Evolution, abra a instância `iris` → **Webhook**
  → cole a URL do fluxo *WF-Evolution-Webhook-Respostas* (no n8n, abra esse fluxo, clique no
  bloco **Webhook** e copie a **Production URL**) → marque o evento **MESSAGES_UPSERT** → salve.
- 🆘 Se o Manager não tiver essa tela, é 1 comando — peça ajuda ou me chame que te passo.

✅ Fim da Parte 4: cérebro ligado na ponte, e as respostas voltando.

---

## PARTE 5 — Preencher os números na planilha 📋 (5 min)

1. 👉 Abra o [tracker](https://docs.google.com/spreadsheets/d/1ICZ9WsGZkolflk3NXPJfb41sHKJ8-yWEdula0NQjYn4/edit).
2. 👉 Na coluna **WhatsApp**, coloque o número de cada lead **só com números, com o 55 na frente**:
   - Certo: `5544999998888`  ❌ Errado: `(44) 99999-8888`
3. 👉 Confira a coluna **IG?** (Jovino e Passos Martins = `não`; os outros = `sim`).

✅ Fim da Parte 5: a agenda da Íris está completa.

---

## PARTE 6 — Testar com VOCÊ antes dos leads 🧪 (5 min)

**Nunca** dispare pros leads sem testar em você primeiro.
1. 👉 Na planilha, crie uma linha de teste com **seu próprio WhatsApp** (formato `55...`),
   IG? = `não`, Status_T1 = `pendente`.
2. 👉 No n8n, abra o fluxo **WF-Evolution-Disparo-T1** e clique em **"Test workflow"**.
3. 👉 Veja se **chega a mensagem no seu WhatsApp**. Chegou? 🎉 Funcionou.
4. 👉 Apague a linha de teste da planilha.

---

## PARTE 7 — Ligar de vez ✅ (2 min)

1. 👉 Nos 3 fluxos, ligue a chavinha **"Active"** (canto superior direito).
   - T1 e T2 passam a rodar sozinhos nos horários (dia útil, 9h e 10h).
   - O webhook fica sempre ouvindo respostas.
2. 👉 A partir daqui: quando um lead responde, a planilha marca **Respondeu? = sim** e a Íris
   **para de cobrar** aquele lead — a conversa vira **sua**, humana.

---

## Colinha final (o que você tem que ter anotado)

| Coisa | Onde consegue | Anotado? |
|---|---|---|
| Número do chip dedicado | Operadora | ⬜ |
| URL da Evolution | Easypanel (Parte 2) | ⬜ |
| API KEY da Evolution | Você inventou (Parte 2) | ⬜ |
| Instância | é `iris` | ✅ |
| Planilha (tracker) | link acima | ✅ |

## Regras de ouro (pra não ser banido)
- Número **só** pra isso, aquecido antes.
- Volume baixo, jeito humano, **responder rápido** quem responde.
- "SAIR/PARE" → nunca mais manda (a Íris já respeita isso sozinha).
- Deu ruim com o número? Seu WhatsApp pessoal está a salvo — e existe o plano oficial
  (Cloud API) documentado em `runbook-whatsapp-iris.md`.

---
### Onde pedir ajuda 🆘
Os únicos pontos que podem travar são: **contratar a VPS + Easypanel** (Parte 2) e talvez o
**webhook** (Parte 4.4). São ~30–40 min de um dev. Todo o resto é clicar seguindo este guia.
