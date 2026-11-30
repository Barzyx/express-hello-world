# README

This is the [Express](https://expressjs.com) [Hello world](https://expressjs.com/en/starter/hello-world.html) example

The app in this repo is deployed at Cyclic

## Deployment

Follow the steps below:

Create a new web service with the following values:
  * Build Command: `yarn`
  * Start Command: `node app.js`

That's it! Your web service will be live on your Render URL as soon as the build finishes.
https://dashboard.render.com/web/srv-dc6rik59fdbs73f2e2sg/deploys/dep-dc6rikl9fdbs73f2e3lg

## Laboratório: Deploy de API Node.js Express na Render

**Aluno:** João Gabriel

- **Site online:** https://express-hello-world-9f6q.onrender.com
- **Repositório:** https://github.com/Barzyx/express-hello-world

### Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/req` | Retorna `Yo!` |
| GET | `/meunome` | Retorna `Meu nome é João Gabriel` |
| GET | `/tico` | Retorna `teco` |
| GET | `/pokemons` | Lista em JSON com 10 Pokémon do Ash |
| POST | `/series` | Lista em JSON com 3 séries favoritas |
| GET | `/bug` | Gera um erro de propósito (status 500) para simular um bug em produção |
| GET | `/pokeapi/:nome` | Consome a PokeAPI e retorna dados do Pokémon (ex.: `/pokeapi/pikachu`) |

### Como testar

- GET: abrir a rota no navegador, por exemplo https://express-hello-world-9f6q.onrender.com/tico
- POST: `curl -X POST https://express-hello-world-9f6q.onrender.com/series`

Observação: no plano Free da Render, a primeira requisição depois de um tempo sem uso pode demorar cerca de 50 segundos.
