---
name: create-story
description: "Entrevista o usuário sobre uma feature/bug na gem `gmail` e cria uma story local em `.claude/stories/<id>.md`. Use quando o usuário pedir para 'criar uma story', 'abrir uma tarefa', 'planejar uma feature', ou rodar `/create-story <descrição>`. <example>Usuário: 'crie uma story para suporte a OAuth2 client credentials no Gmail::Client'. assistant: 'Invocando create-story para explorar o código, entrevistar você sobre escopo, e gravar a story em .claude/stories/.'</example>"
---

# create-story

Cria uma story local em arquivo markdown sob `.claude/stories/<id>.md`. **Não usa GitHub Issues, Trello, Linear ou qualquer tracker remoto.** Stories vivem só no repositório local desse usuário (a pasta `.claude/stories/` está no `.gitignore`).

## Argumentos

- **$ARGUMENTS** (obrigatório): descrição curta da feature/bug. Se vier vazio, peça uma descrição antes de prosseguir.

## Fluxo

### Fase 1 — Exploração paralela

Antes de entrevistar o usuário, descubra contexto. Lance até 3 sub-agents `Explore` em paralelo, cada um focado em uma área:

1. **Código relacionado em `lib/gmail/`**: encontre a(s) classe(s) provavelmente afetada(s) e leia seus métodos públicos.
2. **Features similares**: procure no `lib/gmail/` e `spec/gmail/` por implementações análogas que possam servir de template.
3. **Configuração / dependências**: cheque `gmail.gemspec`, `Gemfile`, `.rubocop.yml`, `.rubocop_todo.yml` para entender constraints (versão Ruby, dependências, regras de estilo).

Cada agent retorna um resumo de no máximo 10 linhas. Sintetize os achados antes de entrevistar.

### Fase 2 — Entrevista dinâmica via AskUserQuestion

As perguntas são contextuais, não um checklist fixo. Cubra estas categorias conforme aplicável:

- **História de usuário**: quem usa essa feature, qual problema resolve?
- **Escopo**: o que está dentro / fora?
- **Edge cases**: o que acontece quando a mailbox está vazia? Quando a conexão IMAP cai? Quando o token expira?
- **Integração**: quais classes em `lib/gmail/` mudam? Há impacto na API pública (breaking change)?
- **Backward compat**: a gem está em uso por terceiros — a mudança quebra consumidores existentes? Se sim, justifique.
- **Critérios de aceitação**: lista explícita de comportamentos verificáveis (cada um vira ou um spec ou um item no PR checklist).
- **Importância**: baixa, média, alta. Justifique.

Faça as perguntas em pt-BR. Não pergunte tudo de uma vez — vá em blocos pequenos e adapte com base nas respostas.

### Fase 3 — Atribua um ID

- Liste as stories existentes: `ls .claude/stories/ 2>/dev/null | grep -E '^[0-9]+\.md$' | sed 's/\.md$//' | sort -n | tail -1`.
- Próximo ID = (maior ID atual) + 1. Se a pasta está vazia, comece em `1`.
- O arquivo será `.claude/stories/<id>.md` (sem prefixo, sem padding — `1.md`, `2.md`, ..., `42.md`).

### Fase 4 — Escreva a story

Use o template abaixo. Salve em `.claude/stories/<id>.md`:

```markdown
---
id: <id>
title: <título curto, imperativo, sem ponto final>
status: draft
type: <feature | fix | chore | refactor>
importance: <low | medium | high>
created: <YYYY-MM-DD>
created_by: <email do usuário>
---

# <título>

## Contexto

<2-4 parágrafos: por que essa story existe, qual problema resolve, qual estado atual>

## História de usuário

Como <persona>, quero <ação>, para <benefício>.

## Escopo

### Dentro
- <item>
- <item>

### Fora
- <item>

## Áreas de código afetadas

- `lib/gmail/<arquivo>.rb` — <o que muda>
- `spec/gmail/<arquivo>_spec.rb` — <novos specs>

## Critérios de aceitação

- [ ] <comportamento verificável 1>
- [ ] <comportamento verificável 2>
- [ ] `bundle exec rspec` passa 100%
- [ ] `bundle exec rubocop -D` sem novos offenses fora da baseline
- [ ] README/CHANGELOG atualizados se a API pública muda

## Edge cases e considerações

- <edge case 1>
- <edge case 2>

## Notas
<qualquer info adicional do usuário>
```

### Fase 5 — Confirme com o usuário

Antes de salvar o arquivo, mostre o conteúdo final e peça confirmação. Aplique ajustes solicitados. Só então grave o arquivo.

### Fase 6 — Reporte

Após gravar, reporte:
- Caminho absoluto do arquivo criado.
- Próximos passos sugeridos: rodar `/implement-feature <id>` para começar a implementação.

## Regras

- **Sempre em pt-BR** (prosa). Identificadores, comandos e nomes de arquivo permanecem como no código.
- **Nunca crie a story sem confirmação final do usuário.**
- **Nunca preencha critérios de aceitação por conta própria** sem o usuário validar.
- **Sem assinatura de IA** no arquivo da story.
- **Não comite a story.** A pasta `.claude/stories/` está no `.gitignore` por design.
- Se a descrição inicial (`$ARGUMENTS`) estiver vaga, faça uma pergunta de esclarecimento antes da Fase 1.
