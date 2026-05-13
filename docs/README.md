# Documentacao

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Cada arquivo aqui e uma referencia rapida para humanos e agentes. Revise antes de tratar como autoritativo.

## Visao geral

- [`ARCHITECTURE.md`](./ARCHITECTURE.md) — Mapa geral da gem, fluxo de uma chamada tipica.

## Modulos (unidades de codigo em `lib/gmail/`)

- [`GMAIL.md`](./GMAIL.md) — Ponto de entrada (`Gmail.new`, autoloads).
- [`CLIENT.md`](./CLIENT.md) — Cliente base + estrategias de autenticacao (`plain`, `xoauth`, `xoauth2`).
- [`MAILBOX.md`](./MAILBOX.md) — Abstracao de pasta IMAP e busca por filtros.
- [`MESSAGE.md`](./MESSAGE.md) — Mensagem individual: flags, labels, archive/delete.
- [`LABELS.md`](./LABELS.md) — Listagem, criacao e localizacao de labels.
- [`IMAP_EXTENSIONS.md`](./IMAP_EXTENSIONS.md) — Patch no parser do `Net::IMAP` para `X-GM-*`.

## Operacoes

- [`COMMANDS.md`](./COMMANDS.md) — Tarefas Rake e comandos diretos.
- [`TESTING.md`](./TESTING.md) — Estrategia de testes (RSpec + mock IMAP record/replay).

## Decisoes

- [`ADR/`](./ADR/README.md) — Architecture Decision Records (vazio; ver template).
