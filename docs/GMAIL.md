# Gmail (entrada / fabrica)

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

Modulo de topo (`lib/gmail.rb`). Carrega dependencias (`net/imap`, `net/smtp`, `mail`), declara autoloads para os submodulos e expoe `Gmail.new` / `Gmail.new!` como fabrica de clientes ja conectados e logados.

## Superficie publica

- `Gmail.new(*args, &block)` — constroi cliente, chama `connect` + `login`, opcionalmente cede ao bloco e desloga ao final. (`lib/gmail.rb:41-48`)
- `Gmail.new!(*args, &block)` — variante que usa `connect!` / `login!` (levantam excecao em falha). (`lib/gmail.rb:51-58`)
- `Gmail.connect` / `Gmail.connect!` — aliases dos dois acima. (`lib/gmail.rb:49,59`)

## Convencoes de chamada

- O primeiro argumento define a estrategia: se nao for `Symbol`, e tratado como autenticacao `:plain`. (`lib/gmail.rb:42`)
- Aceita chamada por bloco (com `client` cedido); quando bloco passa, `logout` e chamado automaticamente. (`lib/gmail.rb:63-69`)

## Dependencias

- `gmail/version` (autoload), `gmail/client`, `gmail/labels`, `gmail/mailbox`, `gmail/message` (`lib/gmail.rb:12-16`).
- Bibliotecas padrao: `net/imap`, `net/smtp`, `mail`, `date`, `time` (`lib/gmail.rb:1-5`).
- Compatibilidade Ruby antigo: requer `smtp_tls` se `RUBY_VERSION < "1.8.7"` (`lib/gmail.rb:7-9`).

## Invariantes visiveis

- `new` sempre faz `connect` antes de `login` (`lib/gmail.rb:43-45`); chamadores nao precisam orquestrar isso.
- Quando bloco e fornecido, o cliente e deslogado mesmo em retorno normal — porem nao ha `ensure` em volta do `yield`, entao excecoes pulam o `logout`. (`lib/gmail.rb:63-69`)

## Lacunas conhecidas

- TBD: por que nao ha `ensure` ao redor do `yield client` (`lib/gmail.rb:64-67`)? Excecoes deixariam o IMAP/SMTP aberto.
- TBD: o suporte a `RUBY_VERSION < "1.8.7"` (`lib/gmail.rb:7`) ainda e exercitado em CI?

## Testes

- `spec/gmail_spec.rb` cobre o construtor publico (descobre estrategia, repassa argumentos, lida com bloco).
