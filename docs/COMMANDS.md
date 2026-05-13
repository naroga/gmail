# Comandos

> **Baseline** — gerado a partir do codigo em 2026-05-13.
> Revisado por: TBD. Refine antes de tratar como referencia autoritativa.

Origem: `Rakefile` na raiz do projeto.

## Tasks Rake

| Comando | Descricao | Fonte |
|---|---|---|
| `bundle exec rake` | Default — roda a suite RSpec | `Rakefile:33` (`task :default => :spec`) |
| `bundle exec rake spec` | Roda a suite RSpec | `Rakefile:26` |
| `bundle exec rake rdoc` | Gera documentacao API em `rdoc/` a partir de `README*` e `lib/**/*.rb` | `Rakefile:15-20` |
| `bundle exec rake obfuscate` | Ofusca `spec/account.yml` em `spec/account.yml.obfus` (uso para gravar credenciais em testes) | `Rakefile:36-40` |
| `bundle exec rake deobfuscate` | Imprime o conteudo desofuscado de `spec/account.yml.obfus` | `Rakefile:42-44` |
| `bundle exec rake release` (e tasks correlatas) | Tasks padrao do `Bundler::GemHelper.install_tasks` | `Rakefile:22` |

## Comandos diretos

| Comando | Descricao |
|---|---|
| `bundle install` | Instala dependencias (`Gemfile` -> gemspec + `coveralls`). |
| `bundle exec rspec` | Roda a suite sem passar pelo Rake. |
| `bundle exec rubocop` | Lint (config em `.rubocop.yml` + `.rubocop_todo.yml`). |

## Lacunas conhecidas

- TBD: nao ha `Makefile` ou `justfile`; tudo passa por Rake. Falta uma task `rake lint`?
- TBD: `rake release` (via `Bundler::GemHelper.install_tasks`) publica no rubygems.org com qual credencial / quem tem permissao no fork buzzmonitor?
