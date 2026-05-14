---
name: open-pull-request
description: "Abre um PR para a branch atual contra `master` do `buzzmonitor/gmail`, com título e corpo em pt-BR, inferindo o ID da story local quando aplicável. Use quando o usuário pedir 'abra um PR', 'crie a pull request', ou rodar `/open-pull-request`. <example>Usuário: 'abra o PR'. assistant: 'Inferindo story-id pelo nome da branch, montando título e corpo em pt-BR, e abrindo PR contra master via gh pr create.'</example>"
---

# open-pull-request

Abre um pull request para a branch atual, com título imperativo curto e corpo estruturado em pt-BR. Não usa labels nem reviewers automáticos (este repo ainda não tem taxonomia de labels estabelecida).

## Pré-condições

- `gh` autenticado (`gh auth status`).
- Branch atual **não é** `master`.
- Working tree limpo (todos os commits feitos).
- Remote `fork` configurado apontando para o fork pessoal (`naroga/gmail`).

Se algo falhar, pare e reporte.

## Fluxo

### Fase 1 — Colete contexto

Rode em paralelo:
- `git status` — confirme working tree limpo.
- `git log master..HEAD --oneline` — lista de commits que vão pro PR.
- `git diff master...HEAD --stat` — magnitude da mudança.
- `git branch --show-current` — nome da branch.
- `git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null` — checa se tem upstream.

Se não houver commits além de `master`, pare e reporte.

### Fase 2 — Push se necessário

Se a branch não tem upstream OU tem commits locais não pushados:
- `git push -u fork <branch>` (sempre `fork`, **nunca** `origin`).

`origin` é `buzzmonitor/gmail` e o usuário `naroga` é read-only lá.

### Fase 3 — Infira metadados

- **Story-id**: extraia do nome da branch se o formato for `<id>-<descrição>` (ex: `3-oauth2-client-credentials` → `3`). Se não bater o padrão, deixe vazio.
- **Tipo**: olhe o primeiro commit para inferir (`feat:` / `fix:` / `chore:` / `refactor:`).
- **Escopo**: olhe os arquivos modificados em `lib/gmail/` para o nome da classe mais afetada.

### Fase 4 — Escreva o título

- Curto (sob 70 caracteres).
- Imperativo, em pt-BR.
- Sem prefixo `#<id>` (vai no corpo).
- Sem ponto final.
- Exemplos:
  - `feat(client): adicionar suporte a OAuth2 client credentials`
  - `fix(mailbox): corrigir contagem de mensagens em mailbox vazia`
  - `chore: bootstrap do toolkit de agents (.claude/agents + .claude/skills)`

### Fase 5 — Escreva o corpo

Template em pt-BR (omita seções não aplicáveis):

```markdown
## Contexto
<1-3 parágrafos: o que motivou a mudança>

## Mudanças
- <ponto 1>
- <ponto 2>

## Story relacionada
<id>: `.claude/stories/<id>.md` (local — não comitada).
<Se a branch não veio de uma story local, escreva "Sem story local associada.">

## Como testar
- [ ] `bundle exec rspec`
- [ ] `bundle exec rubocop -D`
- [ ] <passos manuais relevantes, se houver>

## Notas de revisão
<qualquer alerta para o revisor: tradeoffs, riscos, áreas a olhar com atenção>

## Dependências de outros PRs
<se este PR depende de outro aberto, liste aqui. Ex: "Depende da PR #2 (CLAUDE.md) mergear antes para os agents lerem as convenções.">
```

### Fase 6 — Confirme com o usuário

Mostre título + corpo. Aplique ajustes. Só então crie o PR.

### Fase 7 — Crie o PR

```bash
gh pr create \
  --repo buzzmonitor/gmail \
  --base master \
  --head naroga:<branch> \
  --title "<título>" \
  --body-file <arquivo-temporário-com-o-corpo>
```

Use HEREDOC ou arquivo temporário para preservar a formatação do corpo.

### Fase 8 — Reporte

Após criar, reporte:
- URL do PR.
- Confirmação de que está contra `master` e contém só os commits da branch atual.

## Regras

- **Sempre em pt-BR** (título e corpo).
- **Sem assinatura `Co-Authored-By: Claude...`** ou similar.
- **PR sempre contra `master`** do `buzzmonitor/gmail`.
- **Push sempre para `fork`** (`naroga/gmail`).
- **Não atribua reviewers automaticamente** — deixe o usuário decidir.
- **Não adicione labels automaticamente** — este repo ainda não tem taxonomia de labels.
- **Não use `--draft`** salvo se o usuário pedir.
- **Cheque que o PR contém SÓ commits desta branch** — se aparecerem commits estranhos, pare e investigue (provavelmente a branch foi rebased contra a coisa errada).
