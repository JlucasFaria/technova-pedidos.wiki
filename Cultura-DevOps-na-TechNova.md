# Cultura DevOps na TechNova

## A situação encontrada

A consultoria foi contratada após a diretoria constatar que os prazos de entrega estavam sendo perdidos com frequência e que problemas simples chegavam ao cliente. O levantamento inicial identificou os seguintes pontos:

| Problema | Impacto no dia a dia |
|---|---|
| Código trocado por e-mail, pen drive e pastas compartilhadas | Versões diferentes circulando ao mesmo tempo; trabalho refeito e código sobrescrito |
| Ausência de controle de versão | Impossível saber quem alterou o quê, quando e por quê; nenhum caminho de volta após um erro |
| Ambientes diferentes entre desenvolvedores e produção | O clássico "na minha máquina funciona"; falhas que só aparecem depois da publicação |
| Banco de dados instalado manualmente | Scripts de criação de tabelas perdidos; cada máquina com um estado diferente |
| Testes executados manualmente, quando alguém lembrava | Defeitos identificados apenas pelo cliente |
| Publicação manual dependente de uma única pessoa | Gargalo, risco operacional e entregas fora do horário comercial |
| Conhecimento não documentado | Cada novo integrante demorava dias até conseguir rodar o projeto |

## O que é a Cultura DevOps

DevOps não é uma ferramenta nem um cargo: é uma cultura de trabalho que aproxima desenvolvimento e operação, apoiada em três pilares práticos.

1. **Colaboração** — o trabalho é visível para todos, discutido em Pull Requests e registrado em Issues.
2. **Automação** — tudo que é repetitivo e sujeito a erro humano vira código: build, testes, criação do ambiente e publicação.
3. **Melhoria contínua** — cada falha vira uma correção registrada, um teste novo e uma etapa a mais no pipeline.

## A proposta aplicada neste projeto

| Problema encontrado | Prática DevOps adotada | Onde ver no repositório |
|---|---|---|
| Perda de código e falta de rastreabilidade | Versionamento com Git e repositório remoto no GitHub | Histórico de commits e branches |
| Trabalho desorganizado e sem visibilidade | Fluxo `main` / `desenvolvimento` / `feature/*`, Pull Requests, Issues, Milestones, Labels e Projects | Abas Issues, Pull requests e Projects |
| Ambientes divergentes | Containerização da aplicação e do banco com Docker e Docker Compose | `Dockerfile` e `docker-compose.yml` |
| Banco criado manualmente | Script de criação de tabelas executado automaticamente pelo container | `db/init.sql` |
| Testes esquecidos | Suíte automatizada executada a cada push e Pull Request | `tests/` e aba Actions |
| Publicação manual e arriscada | Pipeline que constrói a imagem e valida o container antes da integração | `.github/workflows/ci.yml` |
| Conhecimento concentrado em poucas pessoas | README, guia de contribuição, documentação da API e esta Wiki | `README.md`, `CONTRIBUTING.md`, `docs/api.md` |

## Resultados observados no piloto

- **Rastreabilidade completa**: cada linha de código está ligada a um commit, o commit a um Pull Request e o Pull Request a uma Issue.
- **Defeitos detectados antes da entrega**: a validação de quantidade zerada ([#6](https://github.com/JlucasFaria/technova-pedidos/issues/6)) foi encontrada por um teste automatizado, e a incompatibilidade da suíte com o Node.js 20 foi encontrada pelo próprio pipeline — as duas antes de qualquer código chegar à `main`.
- **Ambiente reproduzível**: um único comando (`docker compose up -d --build`) sobe a aplicação e o banco com as tabelas criadas, em qualquer máquina.
- **Onboarding mais rápido**: o tempo para um novo integrante rodar o projeto caiu de dias para minutos.

## Próximos passos recomendados

A consultoria recomenda evoluir da Integração Contínua para a Entrega Contínua, conforme registrado na milestone **Sprint 4 — Evolução do produto**:

1. Publicar a imagem versionada em um registro de containers a cada merge na `main`.
2. Implantar automaticamente em um ambiente de homologação.
3. Adicionar autenticação e monitoramento da aplicação em execução.
