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
        ▼
Testes automatizados  ──►  Node 20   (em paralelo)
                      ──►  Node 22
        │
        ▼
Build e validação da imagem Docker
        │
        ▼
Resumo do pipeline
```

### 1. Verificação de código

Baixa o repositório, instala as dependências com `npm ci` (respeitando o `package-lock.json`) e executa a análise de sintaxe. Falha aqui interrompe todo o restante.

### 2. Testes automatizados

Executa a suíte com `npm test` em uma **matriz** com Node.js 20 e 22, em paralelo. Rodar em mais de uma versão foi uma decisão deliberada: foi exatamente isso que revelou uma incompatibilidade real do comando de testes, corrigida no commit `fix(ci): tornar a execucao dos testes compativel com o node 20`.

O `fail-fast: false` garante que, se uma versão falhar, a outra continua rodando — assim o desenvolvedor descobre de uma vez se o problema é geral ou específico de uma versão.

### 3. Build e validação da imagem Docker

Esta é a etapa que dá confiança para publicar. Ela:

1. constrói a imagem a partir do `Dockerfile`, marcando-a com o hash do commit;
2. sobe um container a partir dessa imagem;
3. consulta `http://localhost:3000/api/health` e exige a resposta `200`;
4. exibe os logs do container (mesmo em caso de falha, graças ao `if: always()`);
5. remove o container ao final.

Não basta o código compilar e os testes passarem: a aplicação precisa **subir de verdade dentro do container** e responder.

### 4. Resumo do pipeline

Publica no `GITHUB_STEP_SUMMARY` uma tabela com o resultado de cada etapa, o commit e a branch, para leitura rápida direto na aba Actions.

## Como ler o resultado

| Sinal | Significado |
|---|---|
| Check verde no Pull Request | Todas as etapas passaram; o merge está liberado |
| Check vermelho | Alguma etapa falhou; abra a execução na aba Actions e leia o log da etapa marcada |
| Check amarelo | O pipeline ainda está em execução |

## O pipeline em ação

Duas falhas reais foram capturadas pela automação durante o projeto, antes de qualquer código chegar à `main`:

1. **Incompatibilidade da suíte de testes com o Node.js 20** — o padrão glob usado no comando de testes só é interpretado pelo Node.js 22. A etapa de testes ficou vermelha na matriz e a correção foi feita na branch `fix/execucao-dos-testes-na-ci`.
2. **Avisos de depreciação das actions** — as versões `v4` das actions oficiais usavam um runtime já depreciado pelo GitHub; foram atualizadas para `v5` na branch `chore/atualizar-actions`.

Esse é exatamente o comportamento esperado da Integração Contínua: **o erro aparece na automação, não no cliente**.
