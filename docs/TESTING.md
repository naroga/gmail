# Testes

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

## Stack

- Runner: RSpec (>= 3.1) — gemspec `gmail.gemspec:25`.
- Cobertura: Coveralls — `Coveralls.wear!` em `spec/spec_helper.rb:9`.
- Lint: RuboCop (>= 0.34.2), config em `.rubocop.yml`, baseline grandfathered em `.rubocop_todo.yml`.

## Layout

```
spec/
  spec_helper.rb         # carrega gmail, configura RSpec + Coveralls
  gmail_spec.rb          # cobre Gmail.new / Gmail.connect
  gmail/                 # specs por unidade (1:1 com lib/gmail/)
    client_spec.rb
    imap_extensions_spec.rb
    labels_spec.rb
    mailbox_spec.rb
    message_spec.rb
    client/
      base_spec.rb
      plain_spec.rb
      xoauth_spec.rb
      xoauth2_spec.rb
  support/
    imap_mock.rb         # patch global em Net::IMAP para record/replay
    obfuscation.rb       # de/serializa account.yml.obfus
  recordings/            # YAML com respostas IMAP gravadas
```

## Mock IMAP (record/replay)

`spec/support/imap_mock.rb` redefine `Net::IMAP#send_command` e `Net::IMAP#idle` (`spec/support/imap_mock.rb:32,69-73`) para:

1. Em modo **replay**, ler `spec/recordings/<grupo>/<descricao>.yml` e devolver respostas pre-gravadas. Se nao houver gravacao para um comando, levanta `'Could not find recording'` (`spec/support/imap_mock.rb:108-110`) — excecao: `LOGOUT` e tolerado por causa de `at_exit`.
2. Em modo **record** (primeira execucao sem YAML), executa de verdade contra o IMAP e grava as respostas no arquivo (`spec/support/imap_mock.rb:118-137`).

`Spec::ImapMock.configure_rspec!(config)` (`spec/support/imap_mock.rb:149-153`) instala um `around(:each)` global. O caminho do arquivo deriva do nome do grupo + descricao do exemplo (`spec/support/imap_mock.rb:158-167`).

## Credenciais

`spec/spec_helper.rb:48-55` resolve `TEST_ACCOUNT` em ordem:

1. `spec/account.yml` (claro, gitignored).
2. `spec/account.yml.obfus` (ofuscado via `Spec::Obfuscation`).
3. Caso contrario, levanta `'account.yml file not found'`.

Em CI / replay o arquivo ofuscado existe (`spec/account.yml.obfus`); credenciais reais nao sao necessarias porque o IMAP esta mockado.

## Como rodar

```
bundle install
bundle exec rspec
# ou
bundle exec rake spec
```

`Rakefile:25-31` registra `RSpec::Core::RakeTask.new(:spec)` e define `task :default => :spec`.

## Compatibilidade entre versoes de Ruby

`spec/support/imap_mock.rb:84-100` normaliza diferencas na codificacao YAML entre Ruby 1.9, 2.0 e 2.1+ — gravacoes antigas continuam valendo apos atualizar Ruby.

## Lacunas conhecidas

- TBD: a variavel global `TEST_ACCOUNT` (`spec/spec_helper.rb:51,53`) e comentada como dividia mover; nao foi feito ainda.
- TBD: nao ha `.simplecov` — cobertura roda so via Coveralls (`spec/spec_helper.rb:9`). Existe relatorio local? (Pasta `coverage/` aparece mas e gitignored.)
- TBD: `IDLE` em replay (`spec/support/imap_mock.rb:32-51`) tem `wait(0.1)` hardcoded — testes lentos em maquina carregada?
