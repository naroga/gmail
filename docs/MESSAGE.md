# Message

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

Wrapper para uma mensagem IMAP individual identificada por UID em uma `Mailbox`. Faz lazy-fetch dos atributos (envelope, body, flags, labels) e delega o resto para `Mail::Message`. Encapsula tambem operacoes de flag/label (read, star, archive, delete, spam, move).

## Superficie publica

### Construtor

- `Message.new(mailbox, uid, _attrs = nil)` — `mailbox` referencia o `Gmail::Mailbox`; `_attrs` permite injetar atributos ja buscados (usado por `Mailbox#emails_in_batches`). (`lib/gmail/message.rb:8-13`)

### Identidade

- `uid`, `msg_id` / `message_id`, `thr_id` / `thread_id` — lazy-fetch via `fetch(...)` (`lib/gmail/message.rb:15-27`).

### Conteudo

- `envelope`, `message` / `raw_message`, `flags`, `labels` — todos lazy (`lib/gmail/message.rb:29-44`).
- `as_json` — exclui chave `"gmail"` (`lib/gmail/message.rb:167-169`).

### Operacoes de flag

- `flag(name)` / `unflag(name)` — IMAP `UID STORE +FLAGS` / `-FLAGS` (`lib/gmail/message.rb:47-60`).
- `mark(flag)` — atalho para `:read`, `:unread`, `:deleted`, `:spam` ou outros via `flag` (`lib/gmail/message.rb:63-72`).
- `read?`, `read!`, `unread!`, `starred?`, `star!`, `unstar!` (`lib/gmail/message.rb:75-102`).

### Operacoes de label (semantica Gmail)

- `add_label(name)` / aliases `label`, `label!`, `add_label!` — `UID STORE +X-GM-LABELS` (`lib/gmail/message.rb:144-149`).
- `remove_label(name)` / `remove_label!` — `UID STORE -X-GM-LABELS` (`lib/gmail/message.rb:154-160`).
- `spam!` — adiciona `\Spam` (`lib/gmail/message.rb:106-108`).
- `delete!` — adiciona `\Trash` (`lib/gmail/message.rb:112-114`).
- `archive!` — remove `\Inbox` apos re-localizar mensagem por `message_id` (`lib/gmail/message.rb:125-127`).
- `unarchive!` / `unspam!` / `undelete!` — re-adiciona `\Inbox` por `message_id` (`lib/gmail/message.rb:129-133`).
- `move_to(name, from = nil)` / aliases `move`, `move!`, `move_to!` — adiciona `name` e opcionalmente remove `from` (`lib/gmail/message.rb:135-141`).

### Atributos pre-fetch

`PREFETCH_ATTRS = ["UID", "ENVELOPE", "BODY.PEEK[]", "FLAGS", "X-GM-LABELS", "X-GM-MSGID", "X-GM-THRID"]` (`lib/gmail/message.rb:3`) — usado por `Mailbox#emails_in_batches` para um unico fetch em fatias de 100 UIDs.

## Tipos relacionados

| Tipo | Arquivo | Funcao |
|---|---|---|
| `Message::NoLabelError < RuntimeError` | `lib/gmail/message.rb:6` | Definido mas nao levantado em nenhum lugar dentro de `lib/`. |

## Dependencias

- `Mail::Message` — parser real do corpo via `Mail.new(fetch("BODY[]"))` (`lib/gmail/message.rb:34`).
- `Gmail::Mailbox` — leitura via `@mailbox.name`; instancia recebe `mailbox` no construtor.
- `Gmail::Client::Base` — extraido com `mailbox.instance_variable_get("@gmail")` (`lib/gmail/message.rb:11`); `@gmail.conn`, `@gmail.mailbox`, `@gmail.find` sao usados.
- `Net::IMAP.encode_utf7` — labels passam por encode antes de ir para `X-GM-LABELS` (`lib/gmail/message.rb:146,157`).

## Invariantes visiveis

- Toda escrita (`flag`, `unflag`, `add_label`, `remove_label`) ocorre dentro de `@gmail.mailbox(@mailbox.name) do ... end` (`lib/gmail/message.rb:48,55,145,156`), garantindo `SELECT` correto.
- Toda escrita chama `clear_cached_attributes` (`lib/gmail/message.rb:50,57,148,159`), invalidando cache local (`@msg_id`, `@thr_id`, `@envelope`, `@message`, `@flags`, `@labels`) (`lib/gmail/message.rb:193-201`).
- `archive!` / `unarchive!` re-localizam a mensagem por `message_id` antes de aplicar o label (`lib/gmail/message.rb:125-131`). Comentario inline (`lib/gmail/message.rb:118-124`) explica que `X-GM-LABELS` exclui a mailbox selecionada — ver doc completo no arquivo.
- `method_missing` delega primeiro para `envelope` e depois para `message` (`Mail`), mas nao chama `super` quando ambos respondem — interface "extensa" implicita (`lib/gmail/message.rb:171-179`).

## Lacunas conhecidas

- TBD: `NoLabelError` (`lib/gmail/message.rb:6`) e exportada mas nunca raised — codigo morto?
- TBD: o comentario `# UGLY` em `lib/gmail/message.rb:11` indica que o acoplamento `mailbox.instance_variable_get("@gmail")` deveria ser substituido por um acessor. Risco de regressao se `Mailbox` mudar.
- TBD: `as_json` chama `super(except: ["gmail"])` (`lib/gmail/message.rb:168`) mas nao ha `as_json` em `Object` por padrao — depende de `active_support`?
- TBD: `delete!` apenas marca `\Trash` (`lib/gmail/message.rb:112-114`); para purga real e necessario `Mailbox#expunge` separado?

## Testes

- `spec/gmail/message_spec.rb` — flags, labels, move, archive.
- Gravacoes IMAP em `spec/recordings/gmail_message/`.
