# Changelog

Mudanças relevantes do projeto, no formato [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/). Não há tags nem releases; o `package.json` está na 1.0.0.

## [Não lançado]

### Alterado
- Dependabot abriu PRs de atualização de dependências entre 19/07/2020 e 10/12/2022 (`lodash`, `bl`, `pug`, `pug-code-gen`, `bson`, `path-parse`, `express`, `qs`). A #1 foi fechada; as #2 a #9 seguem abertas, sem merge.

## [2020-02-13]

### Adicionado
- App Express (`app.js`, `bin/www`) com views em Pug e estilos via `less-middleware`.
- Raspador da pesquisa de projetos do Legislador (termo "transporte"), com conversão de ISO-8859-1 e extração de título, data, texto e link de detalhes.
- Gravação no MongoDB com hash por projeto: insere os novos, atualiza só os que mudaram.
- Rotas `/`, `/update` e `/get`; tela com cards e modal de detalhes.
- README com os comandos para rodar.
