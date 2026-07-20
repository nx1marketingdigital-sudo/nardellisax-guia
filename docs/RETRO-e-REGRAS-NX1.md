# Retrospectiva da sessão + Regras Gerais da NX1

> Escrito após montar o canal WhatsApp da Íris. Objetivo: registrar honestamente os erros e
> riscos reais desta sessão, corrigir o que dá, e virar cada um numa **regra reutilizável**
> para qualquer operação da NX1 (não só a nardellisax).

---

## Parte 1 — O que deu errado / poderia ter dado (honesto)

### 🔴 E1. Registrei afirmação como fato (integridade de dado)
No tracker, marquei `Status_T1 = enviado` para Saliture/Ballerini/Pinheiros/Nidalis **sem
nenhuma evidência** — a tarefa afirmou que o T1 saiu por DM, e eu transformei isso numa célula
definitiva. Busquei os 6 nomes em Drive/Gmail/ClickUp/Notion: **zero registro**.
- **Impacto:** um "enviado" falso faz o T2 disparar em cima de quem talvez nunca recebeu T1.
- **Corrigido:** o tracker agora diz "CONFORME INFORMADO — sem registro no sistema (verificar)".

### 🔴 E2. Ambiguidade de identidade não resolvida
No começo achei que "nardellisax" fosse o cliente **Nardelli Empreendimentos** (imóveis) —
era a marca pessoal de sax do Alexandre. Depois, "Íris" virou "ISIS" na fala do usuário e eu
segui presumindo ser o mesmo agente.
- **Impacto:** operar com a identidade errada contamina tudo (cliente, tom, dados).
- **Mitigado:** confirmei a marca antes de agir e sinalizei o Íris/ISIS — mas não tive
  confirmação explícita.

### 🟠 E3. Placeholder que "parece pronto" mas quebra silenciosamente
Nos workflows n8n, o campo da aba da planilha ficou como `gid=0`. Isso **não resolve sozinho**:
se o usuário não selecionar a aba na UI, a leitura volta **0 linhas sem erro** — parece que
"funcionou", mas não fez nada.
- **Impacto:** falha invisível. O pior tipo.
- **Ação:** documentado como "reconfirmar na UI"; vira regra R5/R6 abaixo.

### 🟠 E4. Ponto único de falha no casamento de respostas
O webhook marca `Respondeu?` casando pelo número no formato `55...`. Qualquer divergência de
formato = a resposta do lead **não é registrada** e a Íris continua cobrando quem já respondeu.
- **Impacto:** constrangimento com o lead, imagem da marca.
- **Ação:** formato documentado; vira regra R4/R5.

### 🟠 E5. Automação sem trava de escala
Os disparos não têm limite de volume nem delay. Com 6 leads é inofensivo; com uma lista grande
viraria rajada → **banimento** (ainda mais no número não-oficial).
- **Ação:** vira regra R4 (toda automação nasce com trava).

### 🟡 E6. Ação no espaço do cliente sem combinar local
Criei a planilha no Drive do Alexandre sem confirmar nome/pasta exatos (estava dentro do plano
aprovado, mas o ideal é combinar antes).
- **Ação:** vira regra R7.

### 🟡 E7. Compliance de prospecção fria (LGPD/ToS)
O plano é prospecção fria por WhatsApp — sensível na LGPD e contra os Termos da Meta no número
particular. Sinalizei o risco, mas ele **permanece** e depende de base legal.
- **Ação:** vira regra R3.

### ✅ O que foi bem feito (manter)
- Parei e **não fabriquei** dados/respostas quando não existiam.
- **Não enviei** nenhuma mensagem (ação externa) sem confirmação.
- Declarei os riscos (ban/ToS/LGPD) de forma clara antes de o cliente investir.
- Tudo versionado no git, com resumo do que ficou pendente para o humano.

---

## Parte 2 — Regras Gerais da NX1 (para não repetir)

> Valem para qualquer agente (Rafa, Van, Alex, Íris…) e qualquer cliente.

**R1 — Verdade acima de entrega.**
Nunca registrar como fato o que não foi verificado na fonte. Afirmação do cliente ou da tarefa
entra rotulada como *"informado, não verificado"* até checar. Preferir entregar menos e honesto
a entregar completo e inventado.

**R2 — Fonte antes de construir.**
Antes de montar automação/planilha/relatório, confirmar que os dados e sistemas citados
**existem**. Se não existem, dizer isso e alinhar — não preencher o vazio com suposição.

**R3 — Ação externa exige aprovação + base legal.**
Enviar mensagem, publicar, prospectar ou contatar terceiros só com aprovação explícita e base
legal (LGPD). Prospecção fria precisa de vínculo legítimo (formulário, indicação, evento) e
opt-out. Na dúvida, perguntar antes.

**R4 — Automação nasce com trava.**
Todo disparo tem: opt-out automático, limite de volume, delay entre envios e um "kill switch"
(liga/desliga fácil). Escala silenciosa é proibida — se o volume pode crescer sozinho, trava.

**R5 — Falha tem que gritar.**
Preferir erro visível a erro silencioso. "0 resultados", "não casou", "credencial vazia" devem
**alertar**, nunca passar como sucesso. Todo fluxo tem um teste com o próprio número/dado antes
de ir pra produção.

**R6 — Placeholder é óbvio e listado.**
Todo campo que o humano precisa preencher usa marca inequívoca (`PREENCHER`, `COLE_...`) e entra
num checklist de finalização. Nunca deixar um default que *parece* pronto mas quebra.

**R7 — O espaço do cliente é do cliente.**
Criar/renomear/mover/apagar arquivos no Drive/Notion/ClickUp do cliente só com **local e nome
combinados**. Antes de sobrescrever ou apagar algo que não foi você que criou, olhar o conteúdo
e confirmar.

**R8 — Risco declarado uma vez, com clareza.**
Quando um caminho tem risco (ban, custo, jurídico, irreversível), declarar de forma direta,
registrar a decisão do cliente e seguir. Sem alarmismo repetido, sem esconder.

**R9 — Conferir identidade antes de operar.**
Confirmar nome do agente, do cliente e da marca antes de agir. Íris ≠ ISIS, nardellisax ≠
Nardelli Empreendimentos. Nome parecido não é confirmação.

**R10 — Rastreabilidade sempre.**
Entrega versionada (git) + resumo do que foi feito, do que **não** foi, e do que ficou pendente
para o humano. Quem abrir depois entende o estado sem adivinhar.

---

## Parte 3 — Pendências desta sessão (para o humano)
- [ ] Verificar de fato se Saliture/Ballerini/Pinheiros/Nidalis receberam o T1 e se responderam
      (o "enviado" está como *informado, não verificado*).
- [ ] Confirmar: **Íris e ISIS são o mesmo agente?**
- [ ] Preencher os números no tracker (formato `55...`) — dado que a NX1 tem, eu não.
- [ ] Definir a **base legal** da prospecção (R3) antes do primeiro disparo real.
