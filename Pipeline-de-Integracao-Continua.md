# Pipeline de Integração Contínua

Ferramenta utilizada: **GitHub Actions**. Definição em [`.github/workflows/ci.yml`](https://github.com/JlucasFaria/technova-pedidos/blob/main/.github/workflows/ci.yml).

## Quando o pipeline é executado

| Gatilho | Situação |
|---|---|
| `push` em `main` e `desenvolvimento` | Sempre que código é integrado a uma branch principal |
| `pull_request` para `main` e `desenvolvimento` | Antes do merge, validando a proposta de mudança |
| `workflow_dispatch` | Execução manual pela aba Actions |

## Etapas

```
Verificação de código
        │
        ├──────────────────────────┐
        ▼                          ▼
Testes automatizados        Testes de integração
  ──► Node 20               com PostgreSQL
  ──► Node 22                      │
        │                          │
        └────────────┬─────────────┘
                     ▼
      Build e validação da imagem Docker
                     │
                     ▼
      Publicação no GitHub Container Registry
                     │            (apenas em push na main)
                     ▼
              Resumo do pipeline
```

### 1. Verificação de código

Baixa o repositório, instala as dependências com `npm ci` (respeitando o `package-lock.json`) e executa a análise de sintaxe com `npm run lint`. Falha aqui interrompe todo o restante.

A verificação usa o script [`scripts/verificar-sintaxe.js`](https://github.com/JlucasFaria/technova-pedidos/blob/main/scripts/verificar-sintaxe.js), que descobre sozinho todos os arquivos JavaScript do projeto. A versão anterior checava apenas dois arquivos fixos, então qualquer arquivo novo passava sem verificação — inclusive o painel web, onde um defeito de segurança passou despercebido.

### 2. Testes automatizados

Executa a suíte com `npm test` em uma **matriz** com Node.js 20 e 22, em paralelo. Rodar em mais de uma versão foi uma decisão deliberada: foi exatamente isso que revelou uma incompatibilidade real do comando de testes, corrigida no commit `fix(ci): tornar a execucao dos testes compativel com o node 20`.

O `fail-fast: false` garante que, se uma versão falhar, a outra continua rodando — assim o desenvolvedor descobre de uma vez se o problema é geral ou específico de uma versão.

### 3. Testes de integração com PostgreSQL

Sobe um serviço `postgres:16-alpine` — a mesma imagem usada pelo `docker-compose` — e executa `npm run test:postgres` contra ele.

Esta etapa existe porque a suíte anterior rodava apenas no modo memória, e havia defeitos que **só se manifestavam com banco de verdade**: consultas com identificador inválido, tipos das colunas e valores acima dos limites de `VARCHAR(120)` e `NUMERIC(10,2)`. A automação estava validando um cenário mais fácil do que o real.

Os testes de PostgreSQL são ignorados quando a variável `DATABASE_URL` não está definida, então o `npm test` local continua funcionando sem exigir banco.

### 4. Build e validação da imagem Docker

Esta é a etapa que dá confiança para publicar. Ela:

1. constrói a imagem a partir do `Dockerfile`, marcando-a com o hash do commit;
2. sobe um container a partir dessa imagem;
3. consulta `http://localhost:3000/api/health` e exige a resposta `200`, tentando novamente até a aplicação responder;
4. exibe os logs do container (mesmo em caso de falha, graças ao `if: always()`);
5. remove o container ao final.

Não basta o código compilar e os testes passarem: a aplicação precisa **subir de verdade dentro do container** e responder.

> A validação usava uma espera fixa de 8 segundos, que falharia caso a aplicação demorasse um segundo a mais para subir e desperdiçaria tempo quando ela subisse antes. A tentativa repetida encerra assim que a aplicação responde.

### 5. Publicação no GitHub Container Registry

Primeiro passo da **Entrega Contínua**. A imagem aprovada por todas as etapas anteriores é publicada no registro de containers, etiquetada com `latest` e com o SHA do commit:

```bash
docker pull ghcr.io/jlucasfaria/technova-pedidos:latest
docker run -d -p 3000:3000 ghcr.io/jlucasfaria/technova-pedidos:latest
```

Roda apenas em `push` na `main`, para não publicar imagem de Pull Request. A autenticação usa o `GITHUB_TOKEN` da própria execução, sem necessidade de cadastrar credenciais no repositório.

Antes disso, o pipeline construía a imagem, validava e a descartava — a imagem que subiria em produção seria reconstruída depois, manualmente, sem garantia de ser a mesma que passou pelas verificações.

### 6. Resumo do pipeline

Publica no `GITHUB_STEP_SUMMARY` uma tabela com o resultado de cada etapa, o commit e a branch, para leitura rápida direto na aba Actions.

## Análise de segurança do código

Além do pipeline principal, o repositório executa o workflow [`codeql.yml`](https://github.com/JlucasFaria/technova-pedidos/blob/main/.github/workflows/codeql.yml), que faz **análise estática** em busca de padrões conhecidos de vulnerabilidade. Roda a cada integração e semanalmente.

Enquanto os testes verificam se a aplicação faz o que deveria, o CodeQL procura o tipo de falha que passou despercebida na primeira versão do painel web.

O [Dependabot](https://github.com/JlucasFaria/technova-pedidos/blob/main/.github/dependabot.yml) complementa a dupla, acompanhando semanalmente as dependências npm, as actions do pipeline e a imagem base do `Dockerfile`, e abrindo um Pull Request para cada atualização — que passa pelas mesmas validações de qualquer outra mudança.

## Como ler o resultado

| Sinal | Significado |
|---|---|
| Check verde no Pull Request | Todas as etapas passaram; o merge está liberado |
| Check vermelho | Alguma etapa falhou; abra a execução na aba Actions e leia o log da etapa marcada |
| Check amarelo | O pipeline ainda está em execução |

A branch `main` está protegida: além do Pull Request obrigatório, cinco verificações do pipeline precisam estar verdes para o merge ser liberado, e `force push` e exclusão da branch estão bloqueados.

## O pipeline em ação

Três situações reais foram capturadas pela automação, antes de qualquer código chegar à `main`:

1. **Incompatibilidade da suíte de testes com o Node.js 20** — o padrão glob usado no comando de testes só é interpretado pelo Node.js 22. A etapa de testes ficou vermelha na matriz e a correção foi feita na branch `fix/execucao-dos-testes-na-ci`.
2. **Avisos de depreciação das actions** — as versões `v4` das actions oficiais usavam um runtime já depreciado pelo GitHub; foram atualizadas para `v5` na branch `chore/atualizar-actions`.
3. **Defeitos que só apareciam com banco real** — descobertos na revisão que originou a versão 1.0.1 e que motivaram a criação da etapa 3. O que antes passava despercebido agora falha no pipeline.

Esse é exatamente o comportamento esperado da Integração Contínua: **o erro aparece na automação, não no cliente**.
