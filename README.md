# trilha-cypress-api-automation

Esse repositório engloba o código criado para o curso de automação web api da trilha de Cypress da DIO.

[![Minha primeira execução com actions](https://github.com/nson22/trilha-cypress-api-automation/actions/workflows/cypress.yml/badge.svg?branch=part2&event=push)](https://github.com/nson22/trilha-cypress-api-automation/actions/workflows/cypress.yml)

[![Trilha Cypress DIO](https://img.shields.io/endpoint?url=https://cloud.cypress.io/badge/simple/mn1tot/part2&style=plastic&logo=cypress)](https://cloud.cypress.io/projects/mn1tot/runs)

# O que o projeto testa?

Cenários de teste da [API Restful Booker: auth e booking](https://restful-booker.herokuapp.com/apidoc/index.html)

# O pipeline

1. A esteira de execução é iniciada após um `push` ou `pull request` da branch `part-2`
2. Ou através do `workflow_dispatch`

# Segredos

Devem ser configurados em `Settings → Secrets and variables → Actions`:

1. `CYPRESS_PROJECT_ID`
2. `CYPRESS_RECORD_KEY`

# Execução local

1. `git clone https://github.com/nson22/trilha-cypress-api-automation`
2. `npm i`
3. `npm run run-api-tests-local`
