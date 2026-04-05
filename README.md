# Spec-Driven Development (SDD)

Workflow profissional para criar aplicações com IA (Claude Code) sem os problemas do vibe coding.

> **Fonte:** [Como eu uso o Claude Code (Workflow Anti-Vibe Coding)](https://youtu.be/Ea5yaWGqoHQ) — Deborah Folloni
> **Artigo:** [dfolloni.substack.com/p/como-eu-uso-o-claude-code-workflow](https://dfolloni.substack.com/p/como-eu-uso-o-claude-code-workflow)
> **Créditos:** Dex Horthy (HumanLayer) — conceitos de Context Engineering

---

## O que é

Um processo em 4 etapas para desenvolver software com IA de forma profissional. Criado como antídoto aos problemas recorrentes do vibe coding: código bagunçado, duplicação, falta de modularização e gafes de segurança.

A Deborah Folloni usou esse workflow para construir o [Epic](https://goepic.dev) — uma aplicação com 3.000+ usuários, lançada em 90 dias, com zero linhas de código escritas manualmente.

## As 4 Etapas

```
/spec → /break → /plan (por task) → /execute (por task)
```

### Etapa 1 — `/spec` (Descrever o Produto)

Cria um documento de produto (`spec.md`) listando todas as **páginas**, **componentes** e **comportamentos** da aplicação.

- Documento de PRODUTO, não técnico
- Não menciona arquivos, banco ou implementação
- Lista o que o usuário vê e faz

**Antídoto para:** falta de clareza sobre o que construir.

### Etapa 2 — `/break` (Quebrar em Tasks)

Pega a spec e quebra em muitas tasks pequenas — uma por comportamento, uma por página (protótipo).

- Cada task é um arquivo na pasta `issues/`
- Protótipos (UI) vêm primeiro na ordem
- Comportamentos (funcional) vêm depois
- Gera `architecture.md` automaticamente com regras de organização e segurança

**Antídoto para:** janela de contexto lotada. Tasks pequenas = IA não engasga.

### Etapa 3 — `/plan` (Planejar Cada Task)

Para CADA task, faz research no codebase e em docs externas, depois expande o issue file com:

- Cenários (happy path, edge case, erro)
- Tabelas do banco de dados
- Lista EXATA de arquivos a criar e modificar
- Componentes existentes a reutilizar (importar, não recriar)
- Dependências externas com docs
- Checklist de implementação

**Antídoto para:** código duplicado, reinvenção da roda, IA mexendo em arquivo errado.

### Etapa 4 — `/execute` (Implementar Cada Task)

Implementa UMA task seguindo EXATAMENTE o plano. Segue `architecture.md` para organização e segurança.

Regras:
- **Thin client, fat server** — lógica no backend, nunca no frontend
- **Isolamento por comportamento** — cada behavior na sua pasta
- **Importar, não recriar** — usa componentes existentes
- **Só mexer no que foi planejado** — se não tá no plano, não toca

**Antídoto para:** cobertor de pobre (arruma um, quebra outro), gafes de segurança.

---

## Os 5 Problemas do Vibe Coding

| Problema | O que acontece | Solução SDD |
|----------|----------------|-------------|
| **IA engasga** | Task grande demais lota contexto, qualidade cai | `/break` — tasks pequenas preservam contexto |
| **Código bagunçado** | IA complica o simples, reinventa a roda | `/plan` — research encontra padrões comprovados |
| **Duplica código** | IA esquece componente que já criou | `/plan` — seção "Código Reutilizável" lista o que importar |
| **Não obedece** | Sem instrução clara, IA adivinha arquivo errado | `/plan` — lista EXATA de arquivos a criar/modificar |
| **Cobertor de pobre** | Arruma uma coisa, quebra outra | `architecture.md` — isolamento por comportamento |
| **Gafes de segurança** | Chaves e lógica no frontend | `architecture.md` — regra thin client/fat server |

---

## Como Usar

### Opção 1: Instalar como skill do Claude Code

Copie a pasta `skill/` para `~/.claude/skills/sdd/`:

```bash
git clone https://github.com/okjpg/spec-driven-dev.git
cp -r spec-driven-dev/skill/ ~/.claude/skills/sdd/
```

Depois, use `/sdd` no Claude Code para iniciar o workflow.

### Opção 2: Usar como referência

Leia o `SKILL.md` e adapte o processo para seu próprio workflow com qualquer ferramenta de IA.

---

## Artefatos Gerados

```
projeto/
├── spec.md                  ← documento de produto (páginas, componentes, behaviors)
├── architecture.md          ← organização, segurança, convenções
├── issues/
│   ├── 001-prototype-page-login.md      ← protótipo (UI only)
│   ├── 002-prototype-page-chat.md       ← protótipo (UI only)
│   ├── 003-behavior-send-message.md     ← task funcional (planejada + executada)
│   ├── 004-behavior-stream-response.md  ← task funcional
│   └── ...
└── references/              ← docs de apoio opcionais
    └── design-system.md
```

## Fluxo para Agentes

Se você é um agente executando esse workflow:

```
1. Receber descrição do produto do usuário
2. Rodar /spec → gerar spec.md → aguardar aprovação
3. Rodar /break → gerar issues/ + architecture.md → aguardar aprovação
4. Para cada issue (na ordem numérica):
   a. Rodar /plan [issue] → expandir com research → aguardar aprovação
   b. Rodar /execute [issue] → implementar → marcar checkboxes
   c. Repetir para próxima issue
5. Se contexto ficar pesado: salvar progresso, sugerir /clear e retomar
```

**Regra de ouro:** NUNCA pular etapas.

---

## Referências

- [Como eu uso o Claude Code (Workflow Anti-Vibe Coding)](https://youtu.be/Ea5yaWGqoHQ) — Deborah Folloni (vídeo)
- [Artigo no Substack](https://dfolloni.substack.com/p/como-eu-uso-o-claude-code-workflow) — Deborah Folloni
- [Epic](https://goepic.dev) — Produto construído com esse workflow
- [HumanLayer](https://github.com/humanlayer/humanlayer) — Dex Horthy, Context Engineering
- [Prompts originais](https://github.com/humanlayer/humanlayer/tree/main/.claude/commands) — research, plan, implement

## Licença

MIT
