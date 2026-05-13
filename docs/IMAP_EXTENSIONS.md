# ImapExtensions

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Proposito

`Net::IMAP::ResponseParser` da stdlib nao conhece as extensoes Gmail (`X-GM-LABELS`, `X-GM-MSGID`, `X-GM-THRID`). Este modulo monkey-patcha o parser para reconhece-las, mais um `String#unescape` auxiliar para limpar nomes de label que vem com escapes.

## Superficie publica

- `Gmail::ImapExtensions.patch_net_imap_response_parser(klass = Net::IMAP::ResponseParser)` (`lib/gmail/imap_extensions.rb:5`) — abre `klass` via `class_eval` e redefine:
  - `msg_att(n = -1)` — substitui a versao da stdlib adicionando os tres atributos Gmail no `case` (`lib/gmail/imap_extensions.rb:8-53`).
  - `x_gm_labels_data` — parser de header para o atributo de labels (`lib/gmail/imap_extensions.rb:56-61`).
  - `x_gm_label_list` — parser de lista de labels com regexp customizada (`lib/gmail/imap_extensions.rb:66-87`).
  - `extract_labels_response` — extrai manualmente a secao `(...)` apos `X-GM-LABELS` para contornar limitacoes do reader da stdlib (`lib/gmail/imap_extensions.rb:91-113`).
- `Gmail::ImapExtensions.add_unescape(klass = String)` (`lib/gmail/imap_extensions.rb:120`) — adiciona `String#unescape` via maquina de estados.

## Constantes

- `LABELS_FLAG_REGEXP = /\\([^\x80-\xff(){ \x00-\x1f\x7f%"\\]+)/n` (`lib/gmail/imap_extensions.rb:3`) — extrai tokens iniciados por `\` (ex.: `\Inbox`, `\Sent`).

## Quando o patch e aplicado

- Chamado em `Gmail::Client::Base#connect` (`lib/gmail/client/base.rb:25`) toda vez que uma conexao IMAP nova e aberta. O patch e idempotente apenas porque sobrescreve com a mesma definicao — o `class_eval` global afeta qualquer outro consumidor de `Net::IMAP` no mesmo processo.

## Dependencias

- `Net::IMAP::ResponseParser` da stdlib Ruby.
- Tokens internos do parser (`T_LPAR`, `T_RPAR`, `T_SPACE`, `T_ATOM`).

## Invariantes visiveis

- O `case token.value` em `msg_att` (`lib/gmail/imap_extensions.rb:21-49`) lida com `ENVELOPE`, `FLAGS`, `INTERNALDATE`, `RFC822*`, `BODY*`, `UID`, `X-GM-LABELS`, `X-GM-MSGID`, `X-GM-THRID`; qualquer outro atributo levanta `parse_error` (`lib/gmail/imap_extensions.rb:48`). Atributos novos do Gmail/IMAP nao sao reconhecidos sem editar essa lista.
- `x_gm_label_list` atualiza `@pos` manualmente (`lib/gmail/imap_extensions.rb:71`) para nao confundir o reader do parser.
- Labels comecando com `\` viram simbolos capitalizados (`flag.first.first.capitalize.untaint.intern`, `lib/gmail/imap_extensions.rb:81`). Demais entram como string.
- `String#unescape` (`lib/gmail/imap_extensions.rb:125-152`) trata apenas o subconjunto `\\, ", n, t, r, f, v, 0, a`; outros escapes ficam com o backslash literal.

## Lacunas conhecidas

- TBD: comentario `# Cargo-cult code warning: no idea why the regexp works` (`lib/gmail/imap_extensions.rb:38`) — significa que o regex herdado de `oxos/gmail-oauth-thread-stats` nunca foi validado de novo. Risco em quebras silenciosas com nomes inusuais de label.
- TBD: `.untaint` (`lib/gmail/imap_extensions.rb:81`) e no-op a partir de Ruby 2.7 e removido em 3.2. Quebra em Ruby moderno?
- TBD: `patch_net_imap_response_parser` reescreve o metodo global; rodar duas conexoes nao-Gmail no mesmo processo apos esse patch tem efeitos colaterais?

## Testes

- `spec/gmail/imap_extensions_spec.rb` — parsing das extensoes.
