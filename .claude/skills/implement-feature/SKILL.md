---
name: implement-feature
description: "Orquestra a implementação de uma story local da gem `gmail`. Lê `.claude/stories/<id>.md`, quebra em sub-tasks com isolamento por arquivo, lança agents em ondas, abre PR ao final. Use quando o usuário rodar `/implement-feature <id>` ou pedir 'implemente a story X'. <example>Usuário: '/implement-feature 3'. assistant: 'Lendo .claude/stories/3.md, planejando ondas, criando branch e lançando backend-implementer.'</example>"
---

# implement-feature

Orquestrador para implementar uma story local. **O orquestrador NÃO edita código de aplicação.** Ele apenas:
- Lê a story.
- Planeja ondas e sub-tasks.
- Cria branch.
- Lança agents (`backend-implementer`).
- Acompanha CI / revisão.
- Invoca `/open-pull-request` no final.

## Argumentos

- **$ARGUMENTS** (obrigatório): ID da story (ex: `3` → lê `.claude/stories/3.md`). Se vazio, peça o ID.

## Pré-condições

- `gh` autenticado (`gh auth status`).
- Working tree limpo (`git status` sem mudanças não comitadas).
- Story existe em `.claude/stories/<id>.md`.
- Branch base = `master` (default branch desta gem).

Se qualquer condição falhar, pare e reporte ao usuário.

## Fluxo

### Fase 1 — Leia a story

- Leia `.claude/stories/<id>.md` integralmente.
- Confirme com o usuário o resumo: título, escopo, critérios de aceitação. Se algo estiver vago, pergunte antes de planejar.

### Fase 2 — Planeje as ondas

Quebre a story em **sub-tasks com isolamento por arquivo**: nenhuma sub-task da mesma onda toca o mesmo arquivo de outra.

Regras de ondas:
- **Onda 1** — fundações. Para uma gem Ruby pura sem DB, isto tipicamente é: novas classes/módulos em `lib/gmail/`, helpers compartilhados, refactors que outras sub-tasks dependerão.
- **Onda 2+** — features que dependem da Onda 1. Cada sub-task numa onda roda em paralelo.
- Specs ficam na MESMA sub-task da implementação que testam (não numa sub-task separada).
- README/CHANGELOG ficam na ÚLTIMA onda (depois que todo o código está pronto), numa sub-task de docs.
- Máximo 6 sub-tasks por story. Se passar disso, sugira ao usuário quebrar a story.

Apresente o plano (ondas + sub-tasks + arquivos por sub-task) e peça aprovação antes de prosseguir.

### Fase 3 — Crie a branch

- Formato: `<id>-<kebab-description>` (ex: `3-oauth2-client-credentials`).
- `git checkout master && git pull --ff-only origin master`.
- `git checkout -b <branch>`.
- `git push -u fork <branch>` (a remote pessoal é `fork`; `origin` é read-only para o usuário).

### Fase 4 — Materialize sub-tasks

Para cada sub-task, crie um arquivo em `.claude/stories/<id>/sub-<n>.md` com este template:

```markdown
---
parent: <id>
sub: <n>
wave: <número-da-onda>
status: pending
agent: backend-implementer
---

# Sub-task <n>: <título>

## Arquivos sob responsabilidade desta sub-task
- `lib/gmail/<arquivo>.rb`
- `spec/gmail/<arquivo>_spec.rb`

## Requisitos
<o que esta sub-task entrega, em termos verificáveis>

## Critérios de aceitação
- [ ] <item 1>
- [ ] <item 2>
- [ ] `bundle exec rspec spec/gmail/<arquivo>_spec.rb` passa
- [ ] `bundle exec rubocop -D lib/gmail/<arquivo>.rb spec/gmail/<arquivo>_spec.rb` sem novos offenses

## Dependências
<lista de sub-tasks de ondas anteriores que esta depende, se houver>
```

Crie a pasta `.claude/stories/<id>/` se não existir.

### Fase 5 — Execute ondas sequencialmente

Para cada onda, em ordem:

1. Para cada sub-task na onda, lance **um agent fresh `backend-implementer` em paralelo**, passando o caminho da sub-task como contexto. Use Task tool com `subagent_type: backend-implementer`.
2. Espere todas as sub-tasks da onda completarem.
3. Para cada sub-task concluída, verifique:
   - `status: done` no arquivo da sub-task.
   - Commit existe na branch tocando apenas os arquivos declarados.
4. Rode a suíte completa após cada onda: `bundle exec rspec && bundle exec rubocop -D`. Se quebrou, lance um agent corretor antes de avançar para a próxima onda.

**Nunca reuse agents entre ondas.** Cada onda recebe agents frescos.

### Fase 6 — Verificação final

Após a última onda:
- `bundle exec rspec` — 100% verde.
- `bundle exec rubocop -D` — sem novos offenses fora da baseline.
- Se a API pública mudou, verifique que `README.md` e `CHANGELOG.md` foram atualizados.

Se algo falhar, lance um `backend-implementer` corretor focado no problema.

### Fase 7 — Abra o PR

Invoque o skill `/open-pull-request`. O skill detecta a story-id pelo nome da branch e monta o PR.

### Fase 8 — Loop de CI

**TBD:** este repo não tem GitHub Actions no `master` ainda (introduzido pela PR #1). Após PR #1 mergear, este fluxo passa a observar checks com `gh pr checks --watch` e lançar corretores em falha. Por enquanto, só rode os comandos locais (`rspec`, `rubocop`) e considere "verde local" suficiente.

### Fase 9 — Loop de revisão

Após o PR aberto:
- `gh pr view <num> --comments` para ler comentários acionáveis.
- Para cada comentário acionável, lance um `backend-implementer` para endereçar — escopo restrito ao arquivo apontado.
- Comente no PR resolvendo cada thread.

## Regras

- **Sempre em pt-BR** na comunicação com o usuário e em mensagens de commit/PR.
- **Sem assinatura de IA** em commits ou no PR.
- **PR sempre contra `master`** (default branch do `buzzmonitor/gmail`).
- **PR push vai pra `fork`** (`naroga/gmail`), não `origin` (`buzzmonitor/gmail` é read-only).
- **Nunca rode `git push --force` em master.**
- **Commits sempre stage explícito** — `git add <arquivo>`, nunca `git add .`.
- **Formato de commit:** `#<story-id> <type>(<scope>): <descrição>`.
- **Stories e sub-tasks NÃO são comitadas** — `.claude/stories/` está no `.gitignore`.
