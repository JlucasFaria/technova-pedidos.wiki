# Fluxo de trabalho com Git

## Estrutura de branches

```
main                          versão estável, pronta para produção
 └── desenvolvimento          integração do trabalho antes de chegar à main
      ├── feature/cadastro-pedidos
      ├── feature/regras-de-status
      ├── feature/painel-web
      ├── feature/health-banco
      ├── feature/containerizacao
      ├── feature/pipeline-ci
      ├── feature/documentacao
      ├── fix/execucao-dos-testes-na-ci
      ├── chore/atualizar-actions
      ├── fix/seguranca-e-validacao
      ├── ci/testes-com-postgres
      ├── ci/entrega-continua
      └── chore/seguranca-do-repositorio
```

| Branch | Regra |
|---|---|
| `main` | Ninguém commita diretamente. Recebe código apenas por Pull Request vindo de `desenvolvimento`. A regra é **imposta pelo GitHub**: a branch é protegida, exige Pull Request, exige as cinco verificações do pipeline em verde e bloqueia `force push` e exclusão. |
| `desenvolvimento` | Recebe as funcionalidades já testadas. É a partir dela que as novas branches nascem. |
| `feature/*`, `fix/*`, `chore/*` | Uma branch por tarefa, sempre ligada a uma Issue. |

## Ciclo completo de uma tarefa

```bash
# 1. Partir sempre da versão mais recente de desenvolvimento
git checkout desenvolvimento
git pull origin desenvolvimento

# 2. Criar a branch da tarefa
git checkout -b feature/nome-da-funcionalidade

# 3. Trabalhar e registrar as mudanças
git add .
git commit -m "feat(escopo): descricao no imperativo"

# 4. Publicar a branch
git push -u origin feature/nome-da-funcionalidade

# 5. Abrir o Pull Request, aguardar a CI e fazer o merge
git checkout desenvolvimento
git merge --no-ff feature/nome-da-funcionalidade
```

O uso de `--no-ff` é intencional: ele preserva o commit de merge, deixando visível no histórico que aquele conjunto de commits pertence a uma funcionalidade específica.

## Padrão de mensagens de commit

O projeto adota **Conventional Commits**:

```
<tipo>(<escopo>): <descrição no imperativo>

<corpo explicando o porquê da mudança>
```

| Tipo | Uso |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de defeito |
| `docs` | Documentação |
| `test` | Testes |
| `refactor` | Reorganização sem mudança de comportamento |
| `chore` | Configuração, dependências, infraestrutura |
| `ci` | Pipeline de Integração Contínua |

## Conflito resolvido no projeto

Durante a Sprint 2, duas branches alteraram o mesmo trecho do endpoint `/api/health`:

- `feature/painel-web` passou a devolver o **horário** da consulta;
- `feature/health-banco` passou a consultar o **estado do banco de dados** e a responder `503` quando ele estivesse indisponível.

A primeira branch foi integrada sem problemas. Ao integrar a segunda, o Git não conseguiu decidir sozinho:

```
$ git merge --no-ff feature/health-banco
Auto-merging src/app.js
CONFLICT (content): Merge conflict in src/app.js
Automatic merge failed; fix conflicts and then commit the result.

$ git status --short
UU src/app.js
```

O arquivo apresentou os dois lados separados pelos marcadores `<<<<<<< HEAD`, `=======` e `>>>>>>> feature/health-banco`.

**Como foi resolvido:** as duas contribuições eram legítimas e complementares, então nenhuma foi descartada. O endpoint passou a devolver a versão, o estado do banco e o horário, mantendo o tratamento de erro com `503` e a publicação dos arquivos estáticos do painel.

```bash
# após editar o arquivo e remover os marcadores
git add src/app.js
git commit          # a mensagem do merge registra a decisão tomada
npm test            # confirmação de que a resolução não quebrou nada
```

A regra adotada pela equipe é que **toda resolução de conflito precisa ser explicada na mensagem do commit de merge**, para que a decisão fique registrada para quem ler o histórico depois.
