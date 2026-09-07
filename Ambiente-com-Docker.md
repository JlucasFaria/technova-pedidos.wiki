# Ambiente com Docker

## Por que utilizar containers neste projeto

O problema mais citado pela equipe da TechNova era o "na minha máquina funciona". Cada desenvolvedor tinha uma versão diferente do Node.js, o PostgreSQL era instalado manualmente e o servidor de produção tinha ainda outra configuração.

O container resolve isso empacotando, junto com o código, **tudo aquilo de que a aplicação precisa para rodar**: a versão exata do runtime, as dependências e as variáveis de ambiente. A imagem que roda na máquina do desenvolvedor é exatamente a mesma que o pipeline valida e que subiria em produção.

Ganhos concretos para este projeto:

| Ganho | Como aparece na prática |
|---|---|
| Ambiente idêntico em qualquer máquina | `docker compose up -d --build` sobe tudo, sem instalar Node.js ou PostgreSQL localmente |
| Banco de dados reproduzível | O `init.sql` cria as tabelas e a massa inicial automaticamente na primeira subida |
| Isolamento | A aplicação não conflita com outras versões instaladas na máquina |
| Descarte e recriação sem medo | `docker compose down -v` apaga tudo e um novo `up` recria o ambiente do zero |
| Integração com a CI | O pipeline constrói a mesma imagem e valida o container antes de aprovar o código |

## Estrutura do ambiente

```
docker compose
├── technova-api   (imagem própria, construída pelo Dockerfile)
│   porta 3000 → painel web e API
│   depende do banco estar saudável para iniciar
└── technova-db    (postgres:16-alpine)
    porta 5432
    volume persistente dados-postgres
    executa db/init.sql na primeira subida
```

## O Dockerfile

A imagem é construída em **dois estágios**:

1. **Estágio de dependências** — instala apenas as dependências de produção com `npm ci --omit=dev`.
2. **Estágio final** — copia as dependências já resolvidas e o código da aplicação.

Decisões aplicadas:

- **Imagem base `node:20-alpine`**: reduz drasticamente o tamanho final em relação à imagem padrão.
- **Multi-stage**: nenhuma dependência de desenvolvimento vai para a imagem final.
- **`USER node`**: a aplicação não roda como root dentro do container.
- **`HEALTHCHECK`**: o próprio Docker consulta `/api/health` e marca o container como `unhealthy` se a aplicação parar de responder.
- **`.dockerignore`**: impede que `node_modules`, `.git` e os testes entrem na imagem.

## Comandos do dia a dia

```bash
docker compose up -d --build     # constrói a imagem e sobe o ambiente
docker compose ps                # lista os containers e o estado de saúde
docker compose logs -f api       # acompanha os logs da aplicação
docker images                    # confere a imagem gerada
docker exec -it technova-db psql -U technova -d pedidos -c "SELECT * FROM pedidos;"
docker compose down              # encerra os containers
docker compose down -v           # encerra e apaga também o volume do banco
```

## Verificação de que o ambiente subiu

```bash
curl http://localhost:3000/api/health
```

```json
{
  "status": "ok",
  "servico": "technova-pedidos",
  "versao": "1.0.0",
  "banco": { "modo": "postgres", "conectado": true },
  "horario": "2026-09-07T20:45:12.331Z"
}
```

O campo `banco.modo` com o valor `postgres` confirma que a API está conversando com o container do banco de dados, e não com o armazenamento em memória usado no modo de desenvolvimento.
