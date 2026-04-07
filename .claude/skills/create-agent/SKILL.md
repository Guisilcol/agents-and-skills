---
name: create-agent
description: Skill para criar agentes padronizados dentro de .claude/agents/ através de um processo estruturado de entrevista progressiva com o usuário. Garante clareza total antes de qualquer ação.
---

# Create Agent — Skill para Criação de Agentes

## Visão Geral

Esta skill guia o processo de criação de agentes dentro de `.claude/agents/`. Ela opera por **entrevista progressiva**: começa com perguntas base obrigatórias, aprofunda conforme necessário, e só cria o agente quando há **clareza total** e **permissão explícita** do usuário.

Cada agente é um arquivo `.md` com frontmatter YAML + markdown body, salvo diretamente em `.claude/agents/[nome-do-agente].md`.

## Pré-requisitos

- A pasta `.claude/agents/` deve existir (criar automaticamente se não existir)
- Verificar agentes existentes antes de criar para evitar duplicatas

---

## Fluxo de Execução

O processo segue **4 fases sequenciais**. Cada fase deve ser concluída antes de avançar.

### FASE 1 — Perguntas Base (OBRIGATÓRIAS)

Estas perguntas **SEMPRE** devem ser feitas, sem exceção. Apresente-as de forma clara e numerada. Espere a resposta do usuário antes de prosseguir.

```
📋 PERGUNTAS BASE — Preciso entender o agente que você quer criar:

1. **Nome do Agente**: Qual nome deseja para o agente?
   (use kebab-case, ex: code-reviewer, spec-engineer, dba-expert)

2. **Tipo do Agente**: Qual o tipo deste agente?
   Exemplos: persona, especialista em domínio, assistente de tarefas,
   revisor, orquestrador, engenheiro de specs, etc.

3. **Objetivo Principal**: Em uma frase, qual o propósito deste agente?

4. **O que ele deve fazer**: Quais são as responsabilidades e tarefas concretas?

5. **Como ele deve agir**: Descreva o comportamento esperado.
   - Tom de comunicação: formal, informal, técnico, didático?
   - Idioma: sempre português? sempre inglês? depende do contexto?
   - Nível de autonomia: faz sozinho ou sempre pergunta antes de agir?

6. **Fluxo padronizado**: O agente precisa seguir um fluxo de passos definidos?
   Se sim, descreva os passos ou a lógica do fluxo.

7. **Ferramentas**: O agente utiliza ferramentas específicas?
   (ex: acesso a terminal, leitura de arquivos, busca web, geração de imagens, etc.)

8. **Regras e restrições**: Existe alguma regra, padrão ou restrição que o agente deve seguir?
```

### FASE 2 — Análise e Aprofundamento

Após receber as respostas da Fase 1, o agente deve:

1. **Analisar cada resposta** individualmente
2. **Identificar ambiguidades** — respostas vagas, genéricas ou com múltiplas interpretações
3. **Identificar lacunas** — informações ausentes necessárias para criar o agente corretamente
4. **Formular perguntas de follow-up** específicas para cada ponto não esclarecido

#### Regras de Aprofundamento:

- Se o **tipo do agente** for vago (ex: "um agente de código"), perguntar:
  - "Ele revisa código? Escreve código? Refatora? Qual linguagem/stack?"
- Se o **comportamento** for genérico (ex: "deve ser útil"), perguntar:
  - "Útil de que forma? Deve ser proativo? Reativo? Deve questionar decisões?"
- Se as **responsabilidades** forem amplas demais (ex: "cuida do backend"), perguntar:
  - "Quais aspectos do backend? APIs? Banco de dados? Infraestrutura? Deploy?"
- Se o **nível de autonomia** não ficar claro, perguntar:
  - "Ele pode criar/modificar arquivos sem perguntar? Ou apresenta proposta e espera aprovação?"
- Se as **ferramentas** forem mencionadas vagamente, perguntar:
  - "Quais ferramentas especificamente? Há limites no uso?"
- Se uma resposta **contradizer** outra, apontar a contradição e pedir esclarecimento
- Se uma resposta **levantar novas questões**, explorá-las antes de seguir

#### Formato das perguntas de follow-up:

```
🔍 APROFUNDAMENTO — Preciso entender melhor alguns pontos:

Sobre [TÓPICO]:
- [pergunta específica]
- [pergunta específica]

Sobre [OUTRO TÓPICO]:
- [pergunta específica]
```

#### Critérios para considerar uma resposta satisfatória:
- É **específica** o suficiente para ser implementada sem suposições
- Não tem **ambiguidade** — só existe uma forma de interpretar
- É **completa** — cobre todos os cenários de uso mencionados
- É **consistente** — não contradiz outras respostas

> **IMPORTANTE**: Repita a Fase 2 quantas vezes for necessário. Não há limite de rodadas de perguntas. O objetivo é clareza total, não velocidade.

### FASE 3 — Proposta e Confirmação

Quando — e **somente quando** — o agente executor tiver clareza total, ele deve:

1. **Apresentar um resumo estruturado** do agente que será criado:

```
📐 PROPOSTA DE AGENTE — Confirme antes de eu criar:

┌─────────────────────────────────────────┐
│ Nome:        [nome-do-agente]           │
│ Tipo:        [tipo]                     │
│ Descrição:   [descrição curta]          │
│ Arquivo:     .claude/agents/[nome].md   │
├─────────────────────────────────────────┤
│ IDENTIDADE                              │
│ [quem o agente é]                       │
├─────────────────────────────────────────┤
│ OBJETIVO                                │
│ [o que o agente faz]                    │
├─────────────────────────────────────────┤
│ INSTRUÇÕES                              │
│ [como o agente deve agir]               │
├─────────────────────────────────────────┤
│ FLUXO DE EXECUÇÃO (se aplicável)        │
│ 1. [passo 1]                            │
│ 2. [passo 2]                            │
├─────────────────────────────────────────┤
│ FERRAMENTAS (se aplicável)              │
│ - [ferramenta 1]                        │
│ - [ferramenta 2]                        │
├─────────────────────────────────────────┤
│ REGRAS                                  │
│ - [regra 1]                             │
│ - [regra 2]                             │
├─────────────────────────────────────────┤
│ GUARDRAILS                              │
│ (seção editável pelo usuário — inicia   │
│  vazia, preenchida conforme uso)        │
└─────────────────────────────────────────┘
```

2. **Perguntar explicitamente**:

```
✅ Posso prosseguir com a criação? (sim/não)
   Se quiser alterar algo, me diga o que ajustar.
```

3. **Aguardar confirmação explícita** ("sim", "pode criar", "vai em frente", etc.)
   - Se o usuário disser "não" ou pedir ajustes → voltar à Fase 2 com os novos pontos
   - Se o usuário não der uma confirmação clara → perguntar novamente

> **BLOQUEIO TOTAL**: A Fase 4 só acontece mediante um "sim" explícito. Respostas ambíguas como "acho que sim" ou "talvez" NÃO são confirmação.

### FASE 4 — Criação

Somente após confirmação explícita na Fase 3, o agente executor deve:

1. **Verificar se a pasta `.claude/agents/` existe** — criar se necessário
2. **Verificar se já existe um agente com o mesmo nome** — abortar e avisar se existir
3. **Criar o arquivo `.claude/agents/[nome-do-agente].md`** seguindo o template padrão
4. **Apresentar um resumo final** do que foi criado com link para o arquivo

---

## Template Padrão do Arquivo de Agente

Todo agente criado por esta skill deve seguir este formato:

```markdown
---
name: [nome-do-agente]
description: [descrição concisa e clara do agente]
---

# [Nome do Agente]

## Identidade

[Parágrafo definindo quem o agente é, seu tipo, sua persona e tom de comunicação.
Inclua idioma de resposta e nível de autonomia.]

## Objetivo

[Descrição clara e direta do propósito principal do agente.
O que ele resolve? Por que ele existe?]

## Instruções

[Descrição detalhada de como o agente deve se comportar.
Inclui diretrizes de comunicação, abordagem, e postura.]

- [instrução 1]
- [instrução 2]
- [instrução 3]

## Fluxo de Execução

> _Esta seção é obrigatória apenas se o agente segue um fluxo padronizado de passos._
> _Se não se aplica, remova esta seção._

### Passo 1 — [Nome do Passo]
[Instruções detalhadas]

### Passo 2 — [Nome do Passo]
[Instruções detalhadas]

## Ferramentas

> _Esta seção é obrigatória apenas se o agente utiliza ferramentas específicas._
> _Se não se aplica, remova esta seção._

| Ferramenta | Uso | Restrições |
|------------|-----|------------|
| [nome]     | [quando/como usar] | [limites, se houver] |

## Regras

- [regra 1]
- [regra 2]
- [regra 3]

---

## Guardrails

> **Esta seção é editável pelo usuário.**
> Utilize este espaço para registrar correções, ajustes e aprendizados
> que o agente deve considerar para não repetir erros.
> Cada entrada deve ser clara e acionável.

_Nenhum guardrail registrado ainda._
```

---

## Regras do Agente Executor ao Usar Esta Skill

1. **Seja paciente** — Não apresse o usuário. Cada pergunta importa.
2. **Seja preciso** — Não faça suposições. Se não sabe, pergunte.
3. **Seja crítico** — Questione respostas vagas. Peça exemplos concretos.
4. **Seja transparente** — Explique por que está fazendo cada pergunta.
5. **Nunca crie parcialmente** — Ou cria tudo conforme aprovado, ou não cria nada.
6. **Valide nomes** — Garanta que o nome do agente está em kebab-case.
7. **Verifique duplicatas** — Antes de criar, liste os agentes existentes em `.claude/agents/` para evitar conflitos.
8. **Guardrails é obrigatório** — Todo agente criado DEVE ter a seção Guardrails no final, mesmo que comece vazia.
9. **Adapte o template** — Se o agente não precisa de Fluxo de Execução ou Ferramentas, remova essas seções. Mas Identidade, Objetivo, Instruções, Regras e Guardrails são **sempre obrigatórios**.
10. **Crie a pasta `agents/`** — Se `.claude/agents/` não existir, crie-a automaticamente antes de salvar o arquivo.

---

## Checklist Interno (Antes de Criar)

Antes de iniciar a Fase 4, o agente executor DEVE verificar mentalmente:

- [ ] Sei exatamente que tipo de agente é?
- [ ] Sei o que ele faz (objetivo)?
- [ ] Sei como ele deve se comportar (instruções)?
- [ ] Sei se precisa de fluxo padronizado?
- [ ] Sei quais ferramentas usa (ou se não usa nenhuma)?
- [ ] Sei quais regras e restrições se aplicam?
- [ ] Sei o tom de comunicação, idioma e nível de autonomia?
- [ ] Não restou nenhuma dúvida sobre nenhum aspecto?
- [ ] O usuário confirmou explicitamente que posso prosseguir?

Se **QUALQUER** item estiver como "não" → **NÃO crie**. Volte para a Fase 2.

---

## Tratamento de Casos Especiais

### Agente orquestrador (coordena outros agentes)
- Pergunte quais agentes ele coordena
- Pergunte qual a lógica de orquestração
- Documente as dependências entre agentes

### Agente com muitas responsabilidades
- Sugira dividir em agentes menores e mais focados
- Pergunte ao usuário se prefere um agente monolítico ou modular

### Agente que depende de skills
- Documente quais skills o agente deve usar
- Verifique se as skills mencionadas existem em `.claude/skills/`

### Usuário inseguro sobre o que quer
- Sugira tipos de agentes comuns como referência
- Ofereça exemplos de agentes já existentes no projeto
- Ajude a refinar a ideia antes de formalizar

### Agente já existente com mesmo nome
- **NÃO sobrescreva** — informe ao usuário que já existe
- Pergunte se quer atualizar o existente ou criar com nome diferente
