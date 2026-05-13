# gmail — Diretrizes para agentes

Este arquivo restringe o comportamento do Claude neste repositório. Leia-o no
início de cada sessão. Em caso de dúvida, pergunte — não infira do
treinamento nem assuma convenções locais sem verificar.

O repositório é um fork em `buzzmonitor/gmail` da gem Ruby `gmail`
(interface IMAP/SMTP para o Gmail). O upstream original
(`oandrevictor/gmail`) é apenas referência — **não envie nada para
`upstream`**.

## Índice de documentação

Ainda não existe um diretório `docs/`. A ser preenchido quando houver
material a documentar; até lá use `README.md` e `CHANGELOG.md` como
referências canônicas.

## Regras centrais de fluxo

### Antes de começar

- Procure por implementações existentes antes de escrever código novo.
  Duplicação custa mais do que reuso levemente imperfeito.
- Se a documentação (este arquivo, `README.md` ou `CHANGELOG.md`) contradisser
  o código, **pergunte** qual lado é o correto. Não reconcilie em silêncio:
  a divergência costuma esconder bug ou requisito esquecido.
- Para mudanças não triviais, exponha o plano antes de implementar.

### Durante o trabalho

- Siga as convenções do arquivo que está editando. Se o arquivo tem um
  estilo, mantenha-o. Em particular, esta base usa `hash_rockets` (`:key =>`)
  e aspas simples — veja `.rubocop.yml`.
- **Sem falhas silenciosas, sem fallbacks improvisados.** O que está quebrado
  deve gritar para ser consertado. Não engula exceções; não mascare config
  faltando com defaults; não use `rescue` que apenas swallow do erro.
- **Postura de TDD: pragmática.** Escreva testes para qualquer lógica não
  trivial em `lib/gmail/**`. Exceções aceitáveis: ajustes puramente de estilo,
  bumps de versão, mudanças de metadados de gemspec, mudanças que só tocam
  `spec/support/**` ou `Rakefile`.
- Mudanças que afetam a API pública da gem precisam de entrada correspondente
  no `CHANGELOG.md` na mesma alteração.

### Antes de concluir uma tarefa

- Rode `bin/precommit` e garanta que passa. Ele encadeia `bundle exec rubocop`
  e `bundle exec rspec` — o mesmo gate que o CI roda em PRs. Se falhar por
  motivos não relacionados à sua mudança, sinalize — não contorne.
- Há 5 falhas pré-existentes em `rspec` no `master`. Elas permanecem visíveis
  de propósito (não foram silenciadas). Sua mudança não pode **adicionar
  novas falhas**, mas não é necessário consertar as antigas para concluir
  uma tarefa não relacionada.
- Não execute `bundle exec rubocop --auto-correct` em massa sem revisar — o
  `.rubocop_todo.yml` grandfathera dívida legada; reescrever tudo de uma vez
  esconde regressões reais.

### Commits e PRs

- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`,
  `test:`. Subject ≤ 72 caracteres, modo imperativo, **em inglês** (a história
  do projeto é em inglês; mantenha consistência).
- Títulos e corpos de PR neste fork são escritos **em pt-BR**. Caminhos de
  arquivo, nomes de commit, código e identificadores permanecem em inglês.
- **Sempre crie branch de feature** — nunca commite direto em `master`.
  Convenção: `chore/...`, `fix/...`, `feat/...`.
- Faça stage explícito por caminho. Nunca `git add .` ou `git add -A` — eles
  varrem estado sujo não relacionado (`vendor/bundle/`, `.bundle/`,
  `coverage/`, etc.).
- Um PR por mudança lógica. Não misture refatorações não relacionadas.
- PRs deste fork são abertos contra `buzzmonitor/gmail:master`, vindo de
  `naroga:<branch>` (o remote `fork` aponta para `naroga/gmail`).
  **Nunca envie para `upstream`.**
- Cada PR deve mirar `master` (o branch padrão) e conter **apenas** os
  commits do seu próprio escopo. Se você ramificou de outro branch de
  feature, faça `git rebase --onto master <branch-pai>` antes de pushar.

### Quando encontrar documentação desatualizada

Se você encontrar docs que não batem com a realidade, **não atualize em
silêncio**. Pergunte qual lado é o correto: a doc ou o código. A divergência
costuma indicar bug real ou requisito perdido.

### Atualizando este arquivo

Quando adicionar uma nova regra, processo ou convenção que sessões futuras
precisam seguir, anexe-a aqui. Quando adicionar um doc a `docs/`, registre-o
no índice acima. Mantenha este arquivo como fonte única da verdade para o
comportamento do agente.

## Comandos do stack

- Testes: `bundle exec rspec`
- Lint: `bundle exec rubocop`
- Precommit (encadeia os dois acima): `bin/precommit`
- Build da gem: `bundle exec rake build` (raramente necessário — releases
  são tarefa do upstream original)

## Contexto do projeto

- **Maturidade:** gem de uso interno via fork. O upstream
  (`gmailgem/gmail`) está marcado como descontinuado e a versão pinada aqui
  é `0.7.0`. Trate o código como estável: preserve compatibilidade
  retroativa salvo instrução explícita em contrário, e prefira correções
  cirúrgicas a refatorações amplas.
- **CI:** GitHub Actions roda RuboCop + RSpec em PRs (veja
  `.github/workflows/pr-checks.yml`). RuboCop está pinado em `~> 0.58.1`
  para preservar o baseline de `.rubocop_todo.yml`.
- **Remotes:**
  - `origin` → `buzzmonitor/gmail` (somente leitura para o usuário)
  - `fork` → `naroga/gmail` (destino dos pushes)
  - `upstream` → `oandrevictor/gmail` (somente referência; não pushar)
