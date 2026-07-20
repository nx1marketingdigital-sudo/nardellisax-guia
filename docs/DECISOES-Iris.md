# Decisões de canal — Íris (log)

Registro das decisões estratégicas sobre os canais da Íris. Segue R8/R10 (decisão
declarada e rastreável).

## jul/2026 — Retomada

### Canal ativo agora: **Instagram (DM)**
- Prospecção passa a ser **apenas no Instagram** por enquanto.
- A Íris deve **tomar conta da DM** dos leads com IG: Saliture, Ballerini, Pinheiros, Nidalis.
- **Pendência técnica:** isso exige a **Instagram Messaging API** (webhook de mensagens +
  permissão `instagram_manage_messages`, revisão de app na Meta) para capturar respostas,
  marcar o tracker e, se quiser, auto-responder. **Ainda não montado.**
- ⚠️ **Limite atual:** as ferramentas conectadas aqui (Meta) só acessam **anúncios e posts**,
  não a caixa de DM. Ou seja, ninguém "lê a DM" sem essa integração — nem manual por parte da IA.

### Canal em espera: **WhatsApp**
- Decisão: usar **app pago (Z-API)** — gateway gerenciado (bridge não-oficial, mesma função
  da Evolution, porém hospedado por eles).
- **Status: ADIADO** — não iniciar agora, retomar em outra sessão.
- Impacto: **Jovino e Passos Martins** (sem Instagram) só serão prospectados quando o WhatsApp
  entrar. Até lá, ficam **em espera**.

## Próximos passos (quando retomar)
- [ ] Montar a automação de **DM do Instagram** (runbook + workflow n8n), para a Íris cuidar
      das DMs e o tracker registrar quem respondeu.
- [ ] Ativar o **Z-API** para o WhatsApp (adaptar os workflows para os endpoints dele).
- [ ] Preencher contatos no tracker (handles de IG dos 4 leads; números dos 2 sem IG).
