# iBureau

Protótipo em Node.js que busca projetos de lei no site do Legislador (pesquisa fixa pelo termo "transporte"), guarda os resultados no MongoDB e mostra cada projeto num card, com um modal de detalhes.

## Recap (2020)

- **13/02/2020**: o projeto entrou em dois commits: o app Express com views em Pug, o raspador (`scripts/update.js`, com `cheerio` e `iconv-lite` para o texto em ISO-8859-1), a gravação no MongoDB com hash para detectar mudanças (`scripts/db.js`) e um README mínimo.
- De 2020 a 2022 só o Dependabot mexeu no repo: 9 PRs de atualização de dependências (1 fechada, 8 abertas, a mais recente de 10/12/2022).
- Parado: sem commits desde 13/02/2020.

## Stack

Node.js · Express 4.16 · Pug 2 · `less-middleware` · MongoDB (driver `mongodb` 3 e `mongoose` 5) · `cheerio` · `iconv-lite`.

## Como rodar

Precisa de um MongoDB acessível; o padrão em `scripts/db.js` é `mongodb://localhost:27017`, banco e coleção `test`.

```bash
npm install
npm start          # ou: npm run nodemon
# abra http://localhost:3000 (porta via PORT)
```

O código usa o pacote `request`, que não está nas dependências do `package.json` (vem só como dependência transitiva no `package-lock.json`).

## Rotas

| Rota | O que faz |
|---|---|
| `GET /` | lista os projetos gravados no MongoDB |
| `GET /update` | dispara a raspagem e atualiza o banco; responde `{ ok: 1 }` |
| `GET /get?url=…` | busca a página indicada e devolve o endereço do documento |

## Configuração

- Banco: `scripts/db.js`
- Busca e raspagem: `scripts/update.js` e `scripts/legisladorHelper.js`

Histórico em [`CHANGELOG.md`](CHANGELOG.md).
