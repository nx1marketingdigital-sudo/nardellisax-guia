# Runbook — ISIS/Íris em WhatsApp particular (Evolution API + n8n)

> Caminho escolhido: conectar a Íris a um **número com QR code** (fica no app do celular),
> via **Evolution API** (bridge não-oficial, self-host) + **chip dedicado**.
>
> ⚠️ **Leia antes de tudo:** automação de número via WhatsApp Web/QR **viola os Termos da
> Meta**. O risco real é **banimento do número** — maior em prospecção fria. Por isso a
> decisão certa foi **chip dedicado**: se cair, não leva junto seu WhatsApp pessoal.
> Eu monto todo o setup, mas o **pareamento do QR é físico e seu** (escanear com o celular).

---

## 0. Pré-requisitos

- [ ] **Chip dedicado** ativo, instalado no **WhatsApp Business app** de um celular (ou WhatsApp normal).
      Use **só** para a prospecção. Aqueça antes (ver §6).
- [ ] **Host com Docker** (uma VPS pequena já serve) com **HTTPS público** — o webhook precisa
      ser acessível pela internet, e o n8n também.
- [ ] **n8n no ar** (o mesmo do runbook Cloud API serve).
- [ ] Tracker preenchido com os números no formato **DDI+DDD+número, só dígitos** (ex.: `5511999998888`).

---

## 1. Subir a Evolution API (Docker)

`docker-compose.yml` mínimo (Evolution v2 usa Postgres + Redis):

```yaml
services:
  evolution-api:
    image: evoapicloud/evolution-api:latest
    ports:
      - "8080:8080"
    environment:
      - SERVER_URL=https://SEU-DOMINIO-EVOLUTION
      - AUTHENTICATION_API_KEY=TROQUE_POR_UMA_CHAVE_FORTE
      - DATABASE_ENABLED=true
      - DATABASE_PROVIDER=postgresql
      - DATABASE_CONNECTION_URI=postgresql://evolution:evolution@postgres:5432/evolution
      - CACHE_REDIS_ENABLED=true
      - CACHE_REDIS_URI=redis://redis:6379
      - CACHE_REDIS_PREFIX_KEY=evolution
      - CACHE_LOCAL_ENABLED=false
    depends_on: [postgres, redis]
    restart: always
  postgres:
    image: postgres:16
    environment:
      - POSTGRES_USER=evolution
      - POSTGRES_PASSWORD=evolution
      - POSTGRES_DB=evolution
    volumes: ["evo_pg:/var/lib/postgresql/data"]
    restart: always
  redis:
    image: redis:7
    restart: always
volumes:
  evo_pg:
```

```bash
docker compose up -d
```

> Coloque a Evolution atrás de HTTPS (reverse proxy/Traefik/Caddy). `SERVER_URL` deve ser a
> URL pública. Guarde a `AUTHENTICATION_API_KEY` — ela é o `apikey` de todas as chamadas.

---

## 2. Criar a instância da Íris

```bash
curl -X POST https://SEU-DOMINIO-EVOLUTION/instance/create \
  -H "apikey: SUA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "instanceName": "iris", "integration": "WHATSAPP-BAILEYS", "qrcode": true }'
```

A resposta traz um **QR em base64** (campo `qrcode.base64`).

---

## 3. Parear o QR (passo físico — seu celular)

1. Abra o base64 do QR no navegador (ou pegue de novo em
   `GET /instance/connect/iris` com header `apikey`).
2. No celular do **chip dedicado**: WhatsApp → **Aparelhos conectados → Conectar aparelho** → escaneie.
3. Confirme o status:
   ```bash
   curl https://SEU-DOMINIO-EVOLUTION/instance/connectionState/iris -H "apikey: SUA_API_KEY"
   ```
   Deve retornar `open`. Pronto — a Íris está logada nesse número.

---

## 4. Apontar o webhook da instância para o n8n

```bash
curl -X POST https://SEU-DOMINIO-EVOLUTION/webhook/set/iris \
  -H "apikey: SUA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "webhook": {
      "enabled": true,
      "url": "https://SEU-N8N/webhook/iris-evolution",
      "byEvents": false,
      "events": ["MESSAGES_UPSERT"]
    }
  }'
```

> Assim, toda mensagem recebida vira um POST no workflow `WF-Evolution-Webhook-Respostas`.

---

## 5. Importar os workflows no n8n

Importe os 3 arquivos `WF-Evolution-*.json` de `docs/n8n/` e finalize:

1. **Credencial "Header Auth"** (Evolution) — Name `apikey`, Value = sua API key.
   Ligue nos nós HTTP de envio e no webhook (se protegido).
2. **URL + instância** — nos nós HTTP, troque `SEU-EVOLUTION` e `COLE_INSTANCIA` (= `iris`).
3. **Credencial Google Sheets** + aba (igual ao outro runbook). O ID do tracker já vem preenchido.
4. **Path do webhook** — o nó Webhook usa `iris-evolution` (bate com o §4).

> Diferente da Cloud API, aqui o T1/T2 são **texto livre** (sem template/aprovação Meta).
> O texto já está pronto dentro dos nós de código.

---

## 6. Boas práticas anti-ban (não pule)

- **Aqueça o chip** por alguns dias antes: conversas reais, entrar em 1-2 grupos, receber msgs.
- **Volume baixo e humano:** com 6 leads é tranquilo. Evite rajada — deixe **delays** entre envios
  (o Schedule + o baixo volume já ajudam; se crescer, use um nó Wait aleatório 20–60s).
- **1º toque sem link** cru; peça permissão antes de mandar o guia (o texto já faz isso).
- **Responda rápido e manual** quando alguém responde (a Íris marca `Respondeu?=sim` e passa pra você).
- **Opt-out sagrado:** "SAIR/PARE/STOP" → `Opt-out=sim` → nunca mais dispara (webhook já trata).
- **Nunca** importe listas frias grandes nesse número. É prospecção 1:1, não disparo em massa.
- **Teste com o seu próprio número** antes dos leads reais.

---

## 7. Se o número cair (banimento)

- Como é **chip dedicado**, seu WhatsApp pessoal segue intacto.
- Plano B: migrar a operação para a **Cloud API oficial** (runbook `runbook-whatsapp-iris.md`),
  que não tem esse risco — ao custo de verificação Meta + templates aprovados.
