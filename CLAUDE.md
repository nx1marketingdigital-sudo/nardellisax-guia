# CLAUDE.md — Regras do projeto (nardellisax-guia)

Projeto comercial do **Alexandre Nardelli** (saxofonista & educador, @nardellisax).
Funil: **isca** (`index.html` — guia "Aprenda a Ouvir") → **venda** (`aulas.html` — aulas de sax).
Leads gravam no Supabase (tabela `leads`, chave anon só de INSERT) e caem no WhatsApp.

---

## 🔁 REGRA OBRIGATÓRIA DE FINALIZAÇÃO DE SESSÃO

Sempre que o Alexandre pedir para **finalizar / encerrar a sessão**, NÃO basta commitar e dar push.
Antes de encerrar, entregar **a Retrospecção da Sessão** neste formato:

### 1. ✅ O que foi feito
Lista objetiva das entregas da sessão (arquivos, funcionalidades, commits).

### 2. ⚠️ Erros / o que travou
Honestidade total: o que eu errei, o que gerou retrabalho, o que travou o fluxo.
Sem maquiar. Incluir a causa raiz de cada erro.

### 3. 📌 Pendências
O que ficou em aberto (placeholders, dados que faltam, decisões do Alexandre).

### 4. ➡️ Próximo passo sugerido
Qual o elo lógico seguinte do trabalho comercial.

### 5. 💾 Estado do Git
Confirmar: árvore limpa, commit(s) da sessão, branch sincronizada com o remoto.

**Só considerar a sessão encerrada depois de entregar os 5 itens acima.**

---

## Convenções do projeto
- **Não inventar dados comerciais:** preço, condições e depoimentos só com dados reais do Alexandre. Enquanto não tiver, usar placeholder marcado com `[EDITAR]`.
- **Não gerar/alterar rostos** de pessoas reais.
- Manter o **padrão visual** entre as páginas (paleta marrom/dourado, tipografia serif, foto do Alexandre).
- Todo lead deve gravar no Supabase com um `origem` que identifique a página de entrada.
- Desenvolver sempre na branch designada da sessão; commitar e dar push ao finalizar.
