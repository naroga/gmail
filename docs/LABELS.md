# Labels

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

Lista, cria, remove e localiza labels do Gmail via IMAP. "Localizar" significa traduzir um simbolo padrao (`:Inbox`, `:All`, `:Drafts`, `:Sent`, `:Trash`, `:Important`, `:Junk`, `:Flagged`) no nome real da pasta na conta — esse nome varia por idioma da interface Gmail.

## Superficie publica

- `Labels.new(connection)` — espera um `Net::IMAP` conectado. (`lib/gmail/labels.rb:7-9`)
- `connection` / `conn` (alias) (`lib/gmail/labels.rb:4-5`).
- `all` / aliases `list`, `to_a` — lista recursiva de labels (descobre sub-labels via `LIST`). (`lib/gmail/labels.rb:12-23`)
- `each(*args, &block)` — itera sobre `all`; `Labels` inclui `Enumerable` (`lib/gmail/labels.rb:3,32-34`).
- `exists?(label)` / `exist?` (alias) (`lib/gmail/labels.rb:37-40`).
- `create(label)` / aliases `new`, `add` — `CREATE` UTF-7; retorna booleano (`rescue StandardError`). (`lib/gmail/labels.rb:43-47`)
- `delete(label)` / `remove` (alias) — `DELETE` UTF-7; booleano. (`lib/gmail/labels.rb:52-56`)
- `localize(label)` — ver tabela abaixo. (`lib/gmail/labels.rb:68-78`)
- `sublabels_or_label(label)` — helper recursivo (publico mas marcado pelo uso interno). (`lib/gmail/labels.rb:26-30`)

## Localizacao de labels

`localize` (`lib/gmail/labels.rb:68-78`) aplica `to_sym.capitalize` na entrada:

- `:Inbox` -> `'INBOX'` (literal).
- `:All`, `:Drafts`, `:Sent`, `:Trash`, `:Important`, `:Junk`, `:Flagged` -> nome real na conta, descoberto via `LIST "" "*"` e filtrando pelos atributos especiais de mailbox (`@mailboxes.select { |box| box.attr.include? type }`).
- Qualquer outro valor -> retornado sem mudanca.

`@mailboxes` e memoizado por instancia (`lib/gmail/labels.rb:71`).

## Dependencias

- `Net::IMAP` — `LIST`, `CREATE`, `DELETE`, `encode_utf7`, `decode_utf7`.
- Usada por `Gmail::Client::Base#labels` (memoiza uma instancia, `lib/gmail/client/base.rb:77-79`) e `Base#mailbox` (chama `localize`, `lib/gmail/client/base.rb:160`).

## Invariantes visiveis

- Nomes de label passam por `encode_utf7` antes de ir para `CREATE`/`DELETE` (`lib/gmail/labels.rb:44,53`).
- `all` retorna lista achatada com cada linha de `label[:name]` decodificada de UTF-7 separadamente (`lib/gmail/labels.rb:18-21`) — comportamento estranho mas intencional: trata nomes com `\n` como labels distintos. TBD se chega a acontecer na pratica.
- `create` / `delete` silenciam `StandardError` e devolvem `false` (`lib/gmail/labels.rb:45,54`) — chamadores nao tem feedback do motivo da falha.

## Lacunas conhecidas

- TBD: `all` re-percorre a arvore via `LIST "" "%"` + recursao em `sublabels_or_label` — para contas com milhares de labels isso pode ser lento. Existe limite?
- TBD: `localize` para tipos desconhecidos devolve a string original — pode mascarar typos (ex.: `:Inox`). Intencional?
- TBD: o `each_line` em `all` (`lib/gmail/labels.rb:19`) parece defensivo demais; em que cenario `label[:name]` conteria mais de uma linha?

## Testes

- `spec/gmail/labels_spec.rb` — `localize` por tipo, gravacoes em `spec/recordings/gmail_labels/`.
