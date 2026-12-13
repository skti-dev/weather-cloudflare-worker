# Weather Cloudflare Worker

Cloudflare Worker que, a cada 5 minutos, busca o clima atual de São Paulo na [WeatherAPI](https://www.weatherapi.com/), salva o resultado em um KV Namespace e o expõe no endpoint HTTP `GET /weather`.

## Funcionalidades

- **Cron agendado** (`*/5 * * * *`): chama `GET {WEATHER_BASE_URL}/current.json?q=Sao_Paulo&key={WEATHER_API_KEY}` e grava a resposta no KV sob a chave `latest`.
- **Endpoint `GET /weather`**: devolve o último resultado salvo, em JSON.
  - `503` se o binding `WEATHER_KV` não estiver configurado.
  - `404` (`No data`) enquanto o cron ainda não tiver rodado.
- Qualquer outra rota responde `Hello World!`.

## Stack

- [Cloudflare Workers](https://developers.cloudflare.com/workers/) (JavaScript, ES modules)
- Cloudflare Workers KV
- [Wrangler](https://developers.cloudflare.com/workers/wrangler/) 4
- [Vitest](https://vitest.dev/) + `@cloudflare/vitest-pool-workers` para testes

## Variáveis de ambiente e bindings

| Nome               | Tipo                    | Onde fica                           | Descrição                                                               |
| ------------------ | ----------------------- | ----------------------------------- | ----------------------------------------------------------------------- |
| `WEATHER_BASE_URL` | variável (`vars`)       | `wrangler.jsonc`                    | URL base da API. Já vem definida como `https://api.weatherapi.com/v1`.  |
| `WEATHER_API_KEY`  | secret                  | `wrangler secret put` / `.dev.vars` | Chave da sua conta na WeatherAPI. Nunca coloque em `wrangler.jsonc`.    |
| `WEATHER_KV`       | binding de KV Namespace | `wrangler.jsonc` (`kv_namespaces`)  | Namespace onde o último resultado é salvo.                              |

O arquivo `.env.example` lista as variáveis esperadas. Para desenvolvimento local, crie um arquivo `.dev.vars` na raiz (já ignorado pelo Git) com a sua chave:

```
WEATHER_API_KEY=sua-chave-aqui
```

Se `WEATHER_BASE_URL` ou `WEATHER_API_KEY` estiverem ausentes, o cron apenas registra um erro no log e não faz a chamada.

## Como rodar

Pré-requisitos: Node.js, uma conta na Cloudflare e uma chave da [WeatherAPI](https://www.weatherapi.com/).

```bash
npm install

# login na Cloudflare (confira com `npx wrangler whoami`)
npx wrangler login

# crie o KV Namespace e coloque o `id` retornado em `kv_namespaces` no wrangler.jsonc
npx wrangler kv namespace create "weather"

# servidor local em http://localhost:8787
npm run dev
```

Em desenvolvimento o cron não dispara sozinho. Para acioná-lo manualmente, rode `npx wrangler dev --test-scheduled` e acesse `http://localhost:8787/__scheduled`.

Depois que o cron rodar ao menos uma vez:

```bash
curl http://localhost:8787/weather
```

### Testes

```bash
npm test
```

### Deploy

```bash
# cadastre a chave da API como secret (o valor é pedido no terminal)
npx wrangler secret put WEATHER_API_KEY

npm run deploy

# acompanhe os logs das execuções do cron
npx wrangler tail
```

Em produção: `curl https://<seu-worker>.workers.dev/weather` (aguarde até 5 minutos pela primeira execução do cron).

## Exemplo de resposta

O valor salvo no KV (e devolvido por `/weather`) tem o formato abaixo. `fetchedAt` é o timestamp, em milissegundos, do momento da coleta, e `data` é a resposta do endpoint `current.json` da WeatherAPI, sem alterações (abreviada aqui):

```json
{
  "fetchedAt": 1731500000000,
  "data": {
    "location": { "name": "Sao Paulo", "...": "..." },
    "current": { "temp_c": 24.0, "...": "..." }
  }
}
```

## Observações

- Rodando a cada 5 minutos, são 288 chamadas por dia à WeatherAPI; confira os limites do seu plano.
- A cidade (`Sao_Paulo`) está fixa em `src/index.js`.
- O endpoint não envia cabeçalhos CORS; para consumi-lo direto do navegador, eles precisariam ser adicionados no handler `fetch`.

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
