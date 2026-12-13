# Weather Cloudflare Worker

Cloudflare Worker que busca o clima atual de São Paulo a cada 5 minutos, guarda o resultado em um KV Namespace e o devolve em `GET /weather`.

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-f38020?logo=cloudflare&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20modules-f7df1e?logo=javascript&logoColor=black)
![Wrangler 4](https://img.shields.io/badge/Wrangler-4-f38020)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Exemplo de Worker com cron, KV e endpoint HTTP, para quem quer ver as três peças juntas. Precisa de uma conta na Cloudflare e de uma chave da [WeatherAPI](https://www.weatherapi.com/).

| Facilidade de uso | Status |
|---|---|
| Roda com uma chave | Exemplo |

## Funcionalidades

- Cron (`*/5 * * * *`) que consulta o endpoint `current.json` da WeatherAPI e grava o resultado no KV, na chave `latest`.
- `GET /weather` devolve o último resultado salvo, em JSON.
  - `404` (`No data`) enquanto o cron ainda não tiver rodado.
  - `503` se o binding `WEATHER_KV` não estiver configurado.
- Qualquer outra rota responde `Hello World!`.

## Exemplo de resposta

`fetchedAt` é o momento da coleta, em milissegundos, e `data` é a resposta da WeatherAPI sem alterações (abreviada e com valores ilustrativos):

```json
{
  "fetchedAt": 1731500000000,
  "data": {
    "location": { "name": "Sao Paulo", "region": "Sao Paulo", "country": "Brazil" },
    "current": {
      "temp_c": 24.0,
      "condition": { "text": "Partly cloudy" },
      "humidity": 65
    }
  }
}
```

## Como usar

### Rodar localmente

Requisitos: [Node.js](https://nodejs.org/) 18 ou mais novo (versões recentes do Wrangler 4 pedem uma LTS atual), npm, conta na Cloudflare e chave da WeatherAPI.

```bash
git clone https://github.com/skti-dev/weather-cloudflare-worker.git
cd weather-cloudflare-worker
npm install
cp .env.example .dev.vars   # preencha WEATHER_API_KEY
npx wrangler dev --test-scheduled
```

Em desenvolvimento o cron não dispara sozinho. Acione uma vez e consulte o resultado:

```bash
curl http://localhost:8787/__scheduled
curl http://localhost:8787/weather
```

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor local (`wrangler dev`) em http://localhost:8787 |
| `npm test` | Testes com Vitest (cobrem a rota padrão) |
| `npm run deploy` | Publica o Worker na sua conta |
| `npx wrangler tail` | Acompanha os logs do Worker publicado |

### Publicar na sua conta

```bash
npx wrangler login
npx wrangler kv namespace create "weather"   # coloque o id retornado em kv_namespaces, no wrangler.jsonc
npx wrangler secret put WEATHER_API_KEY
npm run deploy
```

O `id` de KV que está no `wrangler.jsonc` é o do namespace do autor: troque pelo seu. Depois do deploy, aguarde até 5 minutos pela primeira execução do cron.

## Configuração

| Variável | Obrigatória | Para que serve |
|---|---|---|
| `WEATHER_API_KEY` | Sim | Chave da WeatherAPI. Em produção é um secret; localmente fica em `.dev.vars` |
| `WEATHER_BASE_URL` | Sim | URL base da API. Já definida em `vars`, no `wrangler.jsonc` |
| `WEATHER_KV` | Sim | Binding do KV Namespace (`kv_namespaces`, no `wrangler.jsonc`) |

Modelo em `.env.example`. O `.dev.vars` já é ignorado pelo Git. Nunca coloque a chave no `wrangler.jsonc`.

Rodando a cada 5 minutos são 288 chamadas por dia: confira o limite do seu plano na WeatherAPI. A cidade (`Sao_Paulo`) está fixa em `src/index.js`, e o endpoint não envia cabeçalhos CORS.

## Stack

- [Cloudflare Workers](https://developers.cloudflare.com/workers/) e Workers KV
- JavaScript (ES modules)
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/) 4
- [Vitest](https://vitest.dev/) com `@cloudflare/vitest-pool-workers`

## Estrutura

```
src/index.js       # rotas (fetch) e cron (scheduled)
test/              # testes com Vitest
wrangler.jsonc     # cron, variáveis e binding de KV
.env.example       # variáveis esperadas
```

## Créditos e avisos

- Dados meteorológicos: [WeatherAPI](https://www.weatherapi.com/).

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
