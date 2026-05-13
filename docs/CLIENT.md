# Client (estrategias de autenticacao)

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

Concentra a logica de cliente IMAP/SMTP da gem. `Gmail::Client` (modulo) atua como registro de estrategias; `Gmail::Client::Base` carrega todo o comportamento compartilhado (conexao, mailbox, compose, deliver); subclasses (`Plain`, `XOAuth`, `XOAuth2`) sobrescrevem `login` e, quando precisam, `smtp_settings`.

## Superficie publica

### Registro

- `Gmail::Client.register(name, klass)` — registra subclasse com chave simbolica. (`lib/gmail/client.rb:18-20`)
- `Gmail::Client.new(name, *args)` — fabrica que delega a `clients[name].new(*args)`; levanta `UnknownClient` se nao registrado. (`lib/gmail/client.rb:22-27`)
- Estrategias registradas: `:plain` (`lib/gmail/client/plain.rb:22`), `:xoauth` (`lib/gmail/client/xoauth.rb:65`), `:xoauth2` (`lib/gmail/client/xoauth2.rb:37`).

### Excecoes

- `ConnectionError < SocketError` (`lib/gmail/client.rb:4`)
- `AuthorizationError < Net::IMAP::NoResponseError` (`lib/gmail/client.rb:6`)
- `DeliveryError < ArgumentError` (`lib/gmail/client.rb:8`)
- `UnknownClient < ArgumentError` (`lib/gmail/client.rb:10`)
- `EmailNotFound < ArgumentError` (`lib/gmail/client.rb:12`)

### Base#... (API herdada por todas as estrategias)

- `connect` / `connect!` — abre `Net::IMAP` em `imap.gmail.com:993` SSL e aplica patch ao parser (`lib/gmail/client/base.rb:23-29,32-34`).
- `login` / `login!` / `sign_in` — abstrato em `Base`; `NotImplementedError` se nao sobrescrito (`lib/gmail/client/base.rb:45-47`).
- `connection` / `conn` — faz login lazy e registra `at_exit { logout }` (`lib/gmail/client/base.rb:38-42`).
- `logged_in?`, `logout`, `disconnect` (`lib/gmail/client/base.rb:57-73`).
- `labels` — devolve `Gmail::Labels` memoizada (`lib/gmail/client/base.rb:77-79`).
- `compose(mail = nil, &block)` / `message` — monta `Mail` com SMTP configurado e remetente preenchido (`lib/gmail/client/base.rb:101-112`).
- `deliver(mail = nil, raise_errors = false, &block)` / `deliver!` — entrega via `Mail#deliver!` (`lib/gmail/client/base.rb:131-141`).
- `mailbox(name, &block)` / aliases `in_mailbox`, `in_label`, `label` — seleciona e/ou cede a `Gmail::Mailbox` (`lib/gmail/client/base.rb:158-177`).
- `inbox` — atalho para `mailbox("INBOX")` (`lib/gmail/client/base.rb:181-183`).
- `find(rfc822msgid)` — busca em `:all` por `X-GM-RAW rfc822msgid:...`, devolve `Message` ou levanta `EmailNotFound` (`lib/gmail/client/base.rb:190-200`).
- `mailboxes`, `inspect`, `fill_username`, `mail_domain` (`lib/gmail/client/base.rb:202-216`).

## Estrategias

| Estrategia | Classe | Construtor | Forma de login |
|---|---|---|---|
| `:plain` | `Gmail::Client::Plain` | `(username, password, options = {})` (`lib/gmail/client/plain.rb:6`) | `@imap.login(user, pass)` (`lib/gmail/client/plain.rb:12`) |
| `:xoauth` | `Gmail::Client::XOAuth` | `(username, options = {})` com `:token, :secret, :consumer_key, :consumer_secret` (`lib/gmail/client/xoauth.rb:11-18`) | `@imap.authenticate('XOAUTH', ...)` (`lib/gmail/client/xoauth.rb:21-25`) |
| `:xoauth2` | `Gmail::Client::XOAuth2` | `(username, token)` (`lib/gmail/client/xoauth2.rb:8-12`) | `@imap.authenticate('XOAUTH2', user, token)` (`lib/gmail/client/xoauth2.rb:15`) |

`XOAuth` e `XOAuth2` redefinem `smtp_settings` para usar o esquema correspondente (`lib/gmail/client/xoauth.rb:46-62`, `lib/gmail/client/xoauth2.rb:24-34`). `Plain` herda o `smtp_settings` de `Base` (`lib/gmail/client/base.rb:231-245`).

## Defaults de host/porta

- IMAP: `imap.gmail.com:993` SSL (`lib/gmail/client/base.rb:5-6`, conexao em `:24`).
- SMTP: `smtp.gmail.com:587` STARTTLS, timeouts de 120s (`lib/gmail/client/base.rb:9-10,231-245`).

## Invariantes visiveis

- `Base#initialize` cria `@mailbox_mutex` (`lib/gmail/client/base.rb:19`); toda mudanca de mailbox passa por `synchronize` (`lib/gmail/client/base.rb:159`).
- `Base#mailbox` mantem uma pilha `@mailbox_stack` para restaurar contexto apos bloco aninhado (`lib/gmail/client/base.rb:165-168`).
- `connect` reescreve o parser global do `Net::IMAP` toda vez que e chamado (`lib/gmail/client/base.rb:25`).
- `connection`/`conn` registra `at_exit { logout }` na primeira chamada apos login (`lib/gmail/client/base.rb:39`).
- `Plain#login` so marca `@logged_in = true` quando resposta IMAP tem `name == 'OK'` (`lib/gmail/client/plain.rb:12`); mesmo padrao em XOAuth/XOAuth2.

## Dependencias

- `lib/gmail/imap_extensions.rb` — `Base#connect` chama `patch_net_imap_response_parser`.
- `lib/gmail/labels.rb` — `Base#labels` e `Base#mailbox` (via `labels.localize`).
- `lib/gmail/mailbox.rb` — `Base#mailbox` instancia `Mailbox.new`.
- `lib/gmail/message.rb` — `Base#find` instancia `Message.new`.
- Externas: `mail` (`Mail.new`, `Mail#deliver!`), `gmail_xoauth` (`require` em `xoauth.rb:1` e `xoauth2.rb:1`).

## Lacunas conhecidas

- TBD: `compose` chama `mail.delivery_method(*smtp_settings)` (`lib/gmail/client/base.rb:108`) com tres elementos no array — `smtp_settings` retorna `[:smtp, {...}, {extras}]` (`lib/gmail/client/base.rb:231-245`). O terceiro hash (timeouts duplicados) e intencional?
- TBD: por que `Base#deliver` faz `rescue Object` (`lib/gmail/client/base.rb:134`) ao inves de `StandardError`?
- TBD: `XOAuth#access_token` (`lib/gmail/client/xoauth.rb:34-44`) depende de `OAuth::Consumer` / `OAuth::AccessToken` mas a gem `oauth` nao aparece no gemspec — vem transitivamente via `gmail_xoauth`?

## Testes

- `spec/gmail/client_spec.rb` — comportamento do registro e factory.
- `spec/gmail/client/base_spec.rb`, `plain_spec.rb`, `xoauth_spec.rb`, `xoauth2_spec.rb` — cobertura por estrategia.
