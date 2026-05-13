# ADRs (Architecture Decision Records)

> **Baseline** — diretorio criado em 2026-05-13. Sem ADRs registrados ainda.

ADRs documentam **por que** decisoes arquiteturais foram tomadas — contexto e alternativas que nao ficam visiveis no codigo. Use-os para decisoes que voce ou um colega gostaria de entender 6 meses depois.

## Quando criar um ADR

- Adotar / trocar uma dependencia critica.
- Mudar a forma como uma camada se comunica com outra.
- Decidir nao fazer algo que parece obvio (ex.: "por que nao migramos para X").
- Aceitar uma divida tecnica conhecida em troca de prazo.

## Template

Crie um arquivo em `docs/ADR/NNNN-titulo-em-kebab.md` (numerado sequencialmente), copiando:

```markdown
# NNNN. Titulo curto

- **Status:** proposto | aceito | substituido por ADR-XXXX | descontinuado
- **Data:** YYYY-MM-DD
- **Decisores:** @fulano, @ciclano

## Contexto

O que motivou a decisao? Quais restricoes / pressoes externas existiam?

## Decisao

O que foi decidido. Use voz ativa: "Vamos usar X", nao "consideramos usar X".

## Consequencias

- Positivas: o que melhora.
- Negativas: o que piora ou fica como divida.
- Neutras: o que muda sem ser bom nem ruim.

## Alternativas consideradas

Por que rejeitamos cada uma — em uma frase.
```

## Nao gere ADRs automaticamente

O codigo mostra **o que** foi feito. ADRs explicam **por que**. Se voce nao consegue justificar a decisao, espere ate ter mais contexto antes de escrever o ADR.
