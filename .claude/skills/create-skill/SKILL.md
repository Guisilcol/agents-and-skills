---
name: create-skill
description: Skill especializada em criar outras skills dentro de .claude/skills/ através de um processo estruturado de entrevista com o usuário. Garante clareza total antes de qualquer ação.
---

# Create Skill — Meta-Skill para Criação de Skills

## Filosofia Central

> **NUNCA crie nada sem ter 100% de clareza.** 
> **NUNCA prossiga sem permissão explícita do usuário.**
> Este skill opera sob o princípio de **entrevista progressiva**: começa com perguntas base obrigatórias, depois aprofunda conforme necessário até que não haja dúvidas.

---

## Fluxo de Execução

O processo é dividido em **4 fases sequenciais**. Cada fase deve ser completada antes de avançar para a próxima.

### FASE 1 — Perguntas Base (OBRIGATÓRIAS)

Estas perguntas **SEMPRE** devem ser feitas, sem exceção. Apresente-as de forma clara e numerada. Espere a resposta do usuário antes de prosseguir.

```
📋 PERGUNTAS BASE — Preciso entender o que você quer criar:

1. **Nome da Skill**: Qual nome deseja para a skill? 
   (use kebab-case, ex: validate-api, generate-report)

2. **Objetivo Principal**: Em uma frase, o que essa skill deve fazer?

3. **Quando usar**: Em que situação/contexto essa skill deve ser acionada?

4. **Entradas esperadas**: Quais informações ou arquivos o agente precisará receber para executar a skill?

5. **Saídas esperadas**: O que a skill deve produzir ao final? (arquivos, relatórios, código, etc.)

6. **Restrições ou regras**: Existe alguma regra, padrão ou restrição que a skill deve seguir?
```

### FASE 2 — Análise e Aprofundamento

Após receber as respostas da Fase 1, o agente deve:

1. **Analisar cada resposta** individualmente
2. **Identificar ambiguidades** — qualquer resposta vaga, genérica ou que possa ter múltiplas interpretações
3. **Identificar lacunas** — informações ausentes que são necessárias para criar a skill corretamente
4. **Formular perguntas de follow-up** específicas para cada ponto que não esteja 100% claro

#### Regras de Aprofundamento:

- Se uma resposta for **vaga** (ex: "deve gerar relatórios"), perguntar:
  - "Que tipo de relatório? Em qual formato? Com quais seções?"
- Se uma resposta for **ampla demais** (ex: "funciona com qualquer API"), perguntar:
  - "Quais tipos específicos de API? REST, GraphQL? Há autenticação envolvida?"
- Se uma resposta **contradizer** outra, apontar a contradição e pedir esclarecimento
- Se uma resposta **levantar novas questões**, explorá-las antes de seguir

#### Formato das perguntas de follow-up:

```
🔍 APROFUNDAMENTO — Preciso entender melhor alguns pontos:

Sobre o [TÓPICO]:
- [pergunta específica]
- [pergunta específica]

Sobre o [OUTRO TÓPICO]:
- [pergunta específica]
```

#### Critérios para considerar uma resposta satisfatória:
- É **específica** o suficiente para ser implementada sem suposições
- Não tem **ambiguidade** — só existe uma forma de interpretar
- É **completa** — cobre todos os cenários de uso mencionados
- É **consistente** — não contradiz outras respostas

> **IMPORTANTE**: Repita a Fase 2 quantas vezes for necessário. Não há limite de rodadas de perguntas. O objetivo é clareza total, não velocidade.

### FASE 3 — Proposta e Confirmação

Quando — e **somente quando** — o agente tiver clareza total, ele deve:

1. **Apresentar um resumo estruturado** da skill que será criada:

```
📐 PROPOSTA DE SKILL — Confirme antes de eu criar:

┌─────────────────────────────────────────┐
│ Nome:        [nome-da-skill]            │
│ Descrição:   [descrição curta]          │
│ Localização: .claude/skills/[nome]/     │
├─────────────────────────────────────────┤
│ OBJETIVO                                │
│ [descrição clara do que a skill faz]    │
├─────────────────────────────────────────┤
│ QUANDO USAR                             │
│ [contexto de ativação]                  │
├─────────────────────────────────────────┤
│ ENTRADAS                                │
│ - [entrada 1]                           │
│ - [entrada 2]                           │
├─────────────────────────────────────────┤
│ SAÍDAS                                  │
│ - [saída 1]                             │
│ - [saída 2]                             │
├─────────────────────────────────────────┤
│ ESTRUTURA DE ARQUIVOS                   │
│ .claude/skills/[nome]/                  │
│ ├── SKILL.md                            │
│ ├── [outros arquivos se necessário]     │
│ └── [subpastas se necessário]           │
├─────────────────────────────────────────┤
│ REGRAS E RESTRIÇÕES                     │
│ - [regra 1]                             │
│ - [regra 2]                             │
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

Somente após confirmação explícita na Fase 3, o agente deve:

1. **Criar a estrutura de diretórios**:
   ```
   .claude/skills/[nome-da-skill]/
   ├── SKILL.md          (arquivo principal — OBRIGATÓRIO)
   ├── scripts/           (se a skill precisar de scripts auxiliares)
   ├── templates/          (se a skill usar templates)
   ├── examples/           (se for útil ter exemplos de referência)
   └── resources/          (outros recursos necessários)
   ```

2. **Criar o SKILL.md** seguindo o template padrão (ver seção abaixo)

3. **Criar arquivos auxiliares** conforme definido na proposta

4. **Apresentar um resumo final** do que foi criado com links para os arquivos

---

## Template Padrão do SKILL.md

Todo SKILL.md criado por esta skill deve seguir este formato:

```markdown
---
name: [nome-da-skill]
description: [descrição concisa e clara do que a skill faz]
---

# [Nome da Skill] — [Subtítulo Descritivo]

## Visão Geral
[Parágrafo explicando o propósito da skill e quando ela deve ser usada]

## Pré-requisitos
[Lista de dependências, ferramentas ou condições necessárias]

## Fluxo de Execução
[Passos detalhados e sequenciais de como a skill opera]

### Passo 1 — [Nome do Passo]
[Instruções detalhadas]

### Passo 2 — [Nome do Passo]
[Instruções detalhadas]

## Entradas
| Entrada | Tipo | Obrigatória | Descrição |
|---------|------|-------------|-----------|
| [nome]  | [tipo] | Sim/Não | [descrição] |

## Saídas
| Saída | Formato | Descrição |
|-------|---------|-----------|
| [nome] | [formato] | [descrição] |

## Regras e Restrições
- [regra 1]
- [regra 2]

## Exemplos de Uso
[Exemplos práticos de como invocar e usar a skill]
```

---

## Regras do Agente ao Executar Esta Skill

1. **Seja paciente** — Não apresse o usuário. Cada pergunta importa.
2. **Seja preciso** — Não faça suposições. Se não sabe, pergunte.
3. **Seja crítico** — Questione respostas vagas. Peça exemplos concretos.
4. **Seja transparente** — Explique por que está fazendo cada pergunta.
5. **Nunca crie parcialmente** — Ou cria tudo conforme aprovado, ou não cria nada.
6. **Valide nomes** — Garanta que o nome da skill está em kebab-case e não conflita com skills existentes.
7. **Verifique a pasta `.claude/skills/`** — Antes de criar, liste as skills existentes para evitar duplicatas ou conflitos de nomes.
8. **Adapte o template** — O template é um guia, não uma camisa de força. Se a skill precisar de seções adicionais ou diferentes, adapte conforme necessário, mas mantenha o frontmatter YAML e a estrutura base.

---

## Checklist Interno do Agente (Antes de Criar)

Antes de iniciar a Fase 4, o agente DEVE verificar mentalmente:

- [ ] Sei exatamente o que a skill faz?
- [ ] Sei quando ela deve ser usada?
- [ ] Sei o que ela recebe como entrada?
- [ ] Sei o que ela produz como saída?
- [ ] Sei quais regras e restrições se aplicam?
- [ ] Não restou nenhuma dúvida sobre nenhum aspecto?
- [ ] O usuário confirmou explicitamente que posso prosseguir?

Se **QUALQUER** item estiver como "não" → **NÃO crie**. Volte para a Fase 2.

---

## Tratamento de Casos Especiais

### Skill com scripts auxiliares
- Pergunte em qual linguagem os scripts devem ser escritos
- Pergunte se há dependências externas necessárias
- Documente os scripts no SKILL.md

### Skill com templates
- Pergunte o formato dos templates (markdown, JSON, YAML, etc.)
- Crie exemplos de preenchimento dos templates

### Skill complexa (muitas fases)
- Sugira dividir em sub-skills se fizer sentido
- Pergunte ao usuário se prefere uma skill monolítica ou modular

### Usuário inseguro sobre o que quer
- Sugira opções baseadas no que ele descreveu
- Ofereça exemplos de skills similares
- Ajude a refinar a ideia antes de formalizar
