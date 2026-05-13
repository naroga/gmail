# Mailbox

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

Representa uma pasta IMAP do Gmail. Traduz filtros idiomaticos Ruby (`:unread`, `:flagged`, `:since => ...`) em comandos `UID SEARCH` IMAP e materializa `Gmail::Message` para cada UID encontrado.

## Superficie publica

- `Mailbox.new(gmail, name = "INBOX")` — decodifica/encoda o nome via `Net::IMAP.{decode,encode}_utf7`. (`lib/gmail/mailbox.rb:22-26`)
- `name`, `encoded_name` — leitores. (`lib/gmail/mailbox.rb:19-20`)
- `fetch_uids(*args)` — devolve array de UIDs apos `UID SEARCH`. (`lib/gmail/mailbox.rb:28-58`)
- `emails(*args, &block)` / aliases `search`, `find` — materializa `Message` para cada UID. (`lib/gmail/mailbox.rb:75-83`)
- `emails_in_batches(*args, &block)` / aliases `search_in_batches`, `find_in_batches` — itera em fatias de 100 UIDs usando `uid_fetch` com `Message::PREFETCH_ATTRS`. (`lib/gmail/mailbox.rb:85-94`, `lib/gmail/mailbox.rb:170-176`)
- `count(*args)` — `emails(*args).size`. (`lib/gmail/mailbox.rb:105-107`)
- `expunge` — `EXPUNGE` na mailbox atual. (`lib/gmail/mailbox.rb:110-112`)
- `wait(options = {}, &block)` / `wait_once(options = {}, &block)` — usa IMAP `IDLE` ate receber `EXISTS`. (`lib/gmail/mailbox.rb:114-152`)
- `inspect`, `to_s` (`lib/gmail/mailbox.rb:154-160`).
- Helpers gerados dinamicamente para cada chave de `MAILBOX_ALIASES` (`:all`, `:seen`, `:unseen`, `:read`, `:unread`, `:flagged`, `:unflagged`, `:starred`, `:unstarred`, `:deleted`, `:undeleted`, `:draft`, `:undrafted`) — cada um chama `emails(<simbolo>, ...)`. (`lib/gmail/mailbox.rb:162-166`)

## Sintaxe de busca

`fetch_uids` aceita primeiro argumento simbolico (mapeado em `MAILBOX_ALIASES`, `lib/gmail/mailbox.rb:3-17`) seguido por hash de opcoes. Chaves reconhecidas (`lib/gmail/mailbox.rb:35-48`):

| Opcao | Token IMAP |
|---|---|
| `:after` | `SINCE <data>` |
| `:before` | `BEFORE <data>` |
| `:on` | `ON <data>` |
| `:from` | `FROM <addr>` |
| `:to` | `TO <addr>` |
| `:subject` | `SUBJECT <s>` |
| `:label` | `LABEL <s>` |
| `:attachment` | `HAS attachment` |
| `:search` / `:body` | `BODY <s>` |
| `:uid` | `UID <id>` |
| `:gm` | `X-GM-RAW <s>` |
| `:message_id` | `X-GM-MSGID <s>` |
| `:query` | tokens adicionais concatenados |

Se o primeiro argumento e Hash, e equivalente a `fetch_uids(:all, hash)` (`lib/gmail/mailbox.rb:53-54`). Caso contrario, levanta `ArgumentError`.

## Dependencias

- `Gmail::Client::Base#mailbox` e `Base#conn` — `@gmail.mailbox(name) { @gmail.conn.uid_search(...) }` (`lib/gmail/mailbox.rb:50-52`).
- `Gmail::Message` e `Message::PREFETCH_ATTRS` — instanciacao em `emails` e `find_for_slice` (`lib/gmail/mailbox.rb:77,171-175`).
- `Net::IMAP` — `decode_utf7`, `encode_utf7`, `format_date`, `ContinuationRequest`, `UntaggedResponse`.

## Invariantes visiveis

- `name` e armazenado decodificado; `encoded_name` (usado em `SELECT`) e UTF-7 modificado (`lib/gmail/mailbox.rb:23-24`).
- `MAILBOX_ALIASES` e congelado (`lib/gmail/mailbox.rb:17`); buscas que mutam o array fazem `.dup` antes (`lib/gmail/mailbox.rb:33`).
- Toda chamada SEARCH e embrulhada por `@gmail.mailbox(name) do ... end` (`lib/gmail/mailbox.rb:50-52`) — garante `SELECT` correto antes de buscar.
- `wait_once` define `idle_timeout` default de `29 * 60` segundos (`lib/gmail/mailbox.rb:121`).
- `wait` faz `loop { wait_once }` — nunca retorna por si so (`lib/gmail/mailbox.rb:115-118`).

## Lacunas conhecidas

- TBD: `emails_in_batches` referencia uma variavel local `uids` (`lib/gmail/mailbox.rb:86-88`) que nao foi atribuida no metodo — parece bug latente (deveria chamar `fetch_uids`?).
- TBD: `wait_once` usa `Thread.new` dentro do callback `idle` (`lib/gmail/mailbox.rb:130-135`) sem `join`; o que garante limpeza se o cliente desconectar durante IDLE?
- TBD: por que `MAILBOX_ALIASES` mapeia `:starred -> FLAGGED` e nao usa o label `\Starred` do Gmail?

## Testes

- `spec/gmail/mailbox_spec.rb` — busca, count, expunge, etc.
- Gravacoes IMAP em `spec/recordings/gmail_mailbox/`.
