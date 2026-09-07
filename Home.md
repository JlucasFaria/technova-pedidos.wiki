# Wiki — TechNova Pedidos

Documentação do projeto-piloto de adoção da **Cultura DevOps** na **TechNova Soluções em Software**.

Esta Wiki reúne o conhecimento que antes existia apenas na cabeça de algumas pessoas da equipe: como o projeto é organizado, como o time trabalha, como o ambiente sobe e como a automação funciona.

## Índice

| Página | O que você encontra |
|---|---|
| [Cultura DevOps na TechNova](Cultura-DevOps-na-TechNova) | O diagnóstico da situação anterior e a proposta da consultoria |
| [Fluxo de trabalho com Git](Fluxo-de-Trabalho-com-Git) | Branches, padrão de commits, Pull Requests e resolução de conflitos |
| [Ambiente com Docker](Ambiente-com-Docker) | Como a aplicação e o banco de dados sobem em containers |
| [Pipeline de Integração Contínua](Pipeline-de-Integracao-Continua) | O que o pipeline executa e como interpretar o resultado |
| [Documentação da API](Documentacao-da-API) | Endpoints, modelo de dados e exemplos de requisição |

## Acesso rápido

- Repositório: [JlucasFaria/technova-pedidos](https://github.com/JlucasFaria/technova-pedidos)
- Quadro de tarefas: [Projects](https://github.com/JlucasFaria/technova-pedidos/projects)
- Execuções do pipeline: [Actions](https://github.com/JlucasFaria/technova-pedidos/actions)
- Painel da aplicação (local): http://localhost:3000

## Como subir o projeto em um comando

```bash
git clone https://github.com/JlucasFaria/technova-pedidos.git
cd technova-pedidos
docker compose up -d --build
```
