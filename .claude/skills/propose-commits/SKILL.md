---
name: propose-commits
description: Propõe commits padronizados usando Conventional Commits em português brasileiro, agrupados logicamente por assunto. Analisa o estado do repositório e pede aprovação antes de executar.
---

# Propose Commits — Proposição Padronizada de Commits

## Visão Geral

Esta skill analisa o estado do repositório Git e propõe commits organizados logicamente, seguindo o padrão **Conventional Commits** em **português brasileiro**. Ela prioriza arquivos staged, depois arquivos da sessão atual, e por último todas as alterações pendentes. Cada commit proposto representa algo concreto (feature, fix, refatoração, etc.) e só é executado após aprovação explícita do usuário.

## Pré-requisitos

- Repositório Git inicializado
- Alterações pendentes (staged, sessão ou working tree)

---

## Tipos de Commit

| Tipo | Uso |
|------|-----|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `refactor` | Refatoração de código (sem mudar comportamento) |
| `chore` | Tarefas gerais / manutenção |
| `docs` | Documentação |
| `style` | Formatação / estilo (sem mudar lógica) |
| `test` | Testes |
| `ci` | CI/CD |
| `agents` | Alterações em agentes ou skills (`.claude/`) |

---

## Formato das Mensagens

### Conjugação Verbal

**SEMPRE** use verbos no **presente do indicativo** (3ª pessoa do singular). O commit descreve o que a mudança **faz**, não o que ela "vai fazer".

| ✅ Correto | ❌ Errado |
|-----------|----------|
| `feat: adiciona endpoint de transações` | `feat: adicionar endpoint de transações` |
| `fix: corrige validação de email` | `fix: corrigir validação de email` |
| `refactor: reorganiza estrutura de middlewares` | `refactor: reorganizar estrutura de middlewares` |
| `docs: atualiza README` | `docs: atualizar README` |
| `agents: cria skill de commits` | `agents: criar skill de commits` |

### Commit simples
```
tipo: título descritivo no presente do indicativo
```

### Commit complexo (com descrição)
```
tipo: título descritivo no presente do indicativo

Descrição detalhada explicando o porquê da mudança,
o impacto e qualquer contexto relevante.
```

> **Regra**: Use descrição (body) **apenas** quando o commit for complexo o suficiente para precisar de explicação adicional. Commits simples e autoexplicativos não precisam de body.

---

## Fluxo de Execução

### Passo 1 — Verificar Estado do Repositório

```bash
git status -s
```

Analise a saída para entender o estado geral: arquivos modificados, staged, untracked, deletados.

### Passo 2 — Identificar Fonte dos Arquivos

Siga esta **ordem de prioridade**. Use a primeira que tiver resultados:

#### 2a) Há arquivos em stage?

```bash
git diff --cached --name-only
```

Se retornar arquivos → **usar APENAS esses**. Ignorar todo o resto.

#### 2b) Não há stage? Usar arquivos da sessão atual

Considerar os arquivos que foram modificados pelo agente durante a **conversa corrente**. O agente deve manter consciência de quais arquivos ele criou ou modificou.

#### 2c) Não há arquivos da sessão? Usar tudo modificado

```bash
git diff --name-only
git ls-files --others --exclude-standard
```

Combinar modificados + untracked para ter a lista completa.

### Passo 3 — Analisar Diffs

Para cada fonte, usar o comando adequado:

**Arquivos em stage:**
```bash
git diff --cached
```

**Arquivos modificados (não staged):**
```bash
git diff
```

**Arquivos novos (untracked):**
Ler o conteúdo do arquivo diretamente para entender o que foi adicionado.

### Passo 4 — Agrupar Logicamente

Analisar os diffs e agrupar arquivos por **assunto lógico**:

- Arquivos que fazem parte da mesma feature → mesmo commit
- Arquivos de configuração alterados junto com código → mesmo commit se relacionados
- Alterações em agentes/skills (`.claude/`) → commit separado com tipo `agents:`
- Fixes independentes → commits separados
- Refatorações → commits separados

**Princípio**: Cada commit deve representar **uma unidade lógica de mudança**. Se alguém ler o histórico, deve entender o que cada commit fez isoladamente.

### Passo 5 — Propor Commits

Apresentar as propostas neste formato:

```
📦 PROPOSTA DE COMMITS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Commit 1/N
tipo: título descritivo

Arquivos:
  - caminho/arquivo1.ext
  - caminho/arquivo2.ext

Comandos:
  $ git add caminho/arquivo1.ext caminho/arquivo2.ext
  $ git commit -m "tipo: título descritivo"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Commit 2/N (complexo, com descrição)
feat: título descritivo

Arquivos:
  - caminho/arquivo3.ext

Comandos:
  $ git add caminho/arquivo3.ext
  $ git commit -m "feat: título descritivo" -m "Descrição detalhada do commit"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Passo 6 — Aguardar Aprovação

```
✅ Posso executar esses commits? (sim/não)
   Se quiser alterar algo, me diga o que ajustar.
```

- **"sim"** → executar todos os commits na ordem apresentada
- **"não"** ou ajustes solicitados → refazer a proposta com as correções
- Respostas ambíguas → perguntar novamente

> **BLOQUEIO TOTAL**: Nunca execute commits sem um "sim" explícito do usuário.

### Passo 7 — Executar Commits Aprovados

Executar os comandos `git add` + `git commit` para cada commit proposto, na ordem apresentada.

Após executar, confirmar:

```
✅ Commits realizados com sucesso:

  1. tipo: mensagem (hash)
  2. tipo: mensagem (hash)

  Total: N commits
```

---

## Entradas

| Entrada | Tipo | Obrigatória | Descrição |
|---------|------|-------------|-----------|
| Estado do git | Automático | Sim | Obtido via `git status -s` |
| Diffs | Automático | Sim | Obtido via `git diff` |
| Arquivos da sessão | Contexto | Não | Arquivos modificados na conversa corrente |

## Saídas

| Saída | Formato | Descrição |
|-------|---------|-----------|
| Proposta de commits | Texto formatado | Lista de commits com tipo, mensagem, arquivos e comandos |
| Commits executados | Git log | Commits realizados após aprovação |

---

## Regras e Restrições

1. **Sempre em português brasileiro** — Mensagens de commit sempre em PT-BR
2. **Conventional Commits** — Formato `tipo: título` obrigatório
3. **Presente do indicativo** — Verbos sempre no presente: "adiciona", "corrige", "remove" (NUNCA infinitivo: "adicionar", "corrigir", "remover")
4. **Descrições só para complexos** — Não polua commits simples com body desnecessário
5. **Nunca execute sem aprovação** — Propor primeiro, executar depois
6. **Prioridade de fonte** — staged → sessão → tudo modificado (nessa ordem, sem misturar)
7. **Agrupamento lógico** — Cada commit = uma unidade de mudança coerente
8. **Tipo `agents:`** — Obrigatório para qualquer alteração em `.claude/` (skills, agentes, etc.)
9. **Comandos consistentes** — Usar sempre os mesmos comandos git listados neste fluxo para economizar tokens
10. **Sem interatividade desnecessária** — Não faça perguntas antes de propor. Analise, proponha, e então peça aprovação.

---

## Exemplos de Uso

### Exemplo 1 — Commit simples
```
Commit 1/1
feat: adiciona endpoint de listagem de transações

Arquivos:
  - src/routes/transactions.ts
  - src/controllers/transactionsController.ts

Comandos:
  $ git add src/routes/transactions.ts src/controllers/transactionsController.ts
  $ git commit -m "feat: adiciona endpoint de listagem de transações"
```

### Exemplo 2 — Commit com descrição
```
Commit 1/2
refactor: reorganiza estrutura de middlewares

Arquivos:
  - src/middlewares/auth.ts
  - src/middlewares/validation.ts
  - src/middlewares/index.ts

Comandos:
  $ git add src/middlewares/auth.ts src/middlewares/validation.ts src/middlewares/index.ts
  $ git commit -m "refactor: reorganiza estrutura de middlewares" -m "Separa middlewares de autenticação e validação em arquivos individuais para melhorar manutenibilidade. Cria barrel export no index."
```

### Exemplo 3 — Commit de agentes/skills
```
Commit 1/1
agents: cria skill de proposição de commits

Arquivos:
  - .claude/skills/propose-commits/SKILL.md

Comandos:
  $ git add .claude/skills/propose-commits/SKILL.md
  $ git commit -m "agents: cria skill de proposição de commits"
```
