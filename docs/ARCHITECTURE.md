# Arquitetura

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Visao geral

A gem `gmail` expoe uma interface Ruby sobre IMAP e SMTP para contas Google. O ponto de entrada e o metodo de classe `Gmail.new` (`lib/gmail.rb:41`), que escolhe uma estrategia de autenticacao (`:plain`, `:xoauth`, `:xoauth2`) e devolve um `Gmail::Client::Base` ja conectado e logado. A partir do cliente, o consumidor navega por `mailbox` -> `message` ou compoe e envia via `compose` / `deliver`.

O codigo de runtime mora todo em `lib/gmail/` (1114 linhas no total). Nao ha banco de dados nem servidor; a "stack" e: `net/imap`, `net/smtp` e a gem `mail` (`lib/gmail.rb:1-3`).

## Arvore (dois niveis)

```
gmail/
  lib/
    gmail.rb               # bootstrap + Gmail.new
    gmail/
      client.rb            # registro de estrategias + erros
      client/              # estrategias de autenticacao (base, plain, xoauth, xoauth2)
      mailbox.rb           # abstracao de caixa / busca IMAP
      message.rb           # wrapper de mensagem + flags + labels
      labels.rb            # listagem / criacao / localizacao de labels
      imap_extensions.rb   # patch no parser do Net::IMAP para X-GM-*
      version.rb
  spec/
    gmail_spec.rb
    gmail/                 # specs por unidade
    support/               # imap_mock + obfuscation
    recordings/            # YAML de respostas IMAP gravadas
```

## Fluxo de uma chamada tipica

1. `Gmail.new(:plain, user, pass)` (`lib/gmail.rb:41`) constroi `Gmail::Client::Plain` via `Gmail::Client.new(:plain, ...)` (`lib/gmail/client.rb:22`).
2. `Base#connect` abre `Net::IMAP` em `imap.gmail.com:993` SSL e aplica `Gmail::ImapExtensions.patch_net_imap_response_parser` (`lib/gmail/client/base.rb:24-25`).
3. `Plain#login` chama `@imap.login(username, password)` (`lib/gmail/client/plain.rb:11-12`).
4. `gmail.mailbox(name)` localiza o nome via `Labels#localize` (`lib/gmail/client/base.rb:160`) e seleciona a pasta IMAP (`switch_to_mailbox` -> `conn.select`, `lib/gmail/client/base.rb:220-225`).
5. `Mailbox#emails(:unread, opts)` monta um array de tokens IMAP SEARCH (`lib/gmail/mailbox.rb:31-49`) e instancia `Message` para cada UID.
6. `Message` faz lazy-fetch de `UID/ENVELOPE/BODY[]/FLAGS/X-GM-LABELS/X-GM-MSGID/X-GM-THRID` (`lib/gmail/message.rb:3`) e delega metodos desconhecidos para `envelope` ou `Mail::Message` (`lib/gmail/message.rb:171-189`).

## Concorrencia

`Base` instancia um `Mutex` em `initialize` (`lib/gmail/client/base.rb:19`) e protege `mailbox` com `synchronize` (`lib/gmail/client/base.rb:159`). Ha tambem uma pilha `@mailbox_stack` para suportar chamadas aninhadas em bloco (`lib/gmail/client/base.rb:165-168`).

## Lacunas conhecidas

- TBD: a gem suporta multi-thread real? O mutex serializa apenas `mailbox`, mas `Message#fetch` tambem reentra em `mailbox` (`lib/gmail/message.rb:204-208`).
- TBD: o caminho `at_exit { logout }` em `Base#connection` (`lib/gmail/client/base.rb:39`) interage com `@imap.disconnect`?
