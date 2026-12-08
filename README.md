# trilha-cypress-api-automation

Esse repositório engloba o código criado para o curso de automação web api da trilha de Cypress da DIO.

[![Minha primeira execução com actions](https://github.com/nson22/trilha-cypress-api-automation/actions/workflows/cypress.yml/badge.svg?branch=part2&event=push)](https://github.com/nson22/trilha-cypress-api-automation/actions/workflows/cypress.yml)

[![Trilha Cypress DIO](https://img.shields.io/endpoint?url=https://cloud.cypress.io/badge/simple/mn1tot/part2&style=plastic&logo=cypress)](https://cloud.cypress.io/projects/mn1tot/runs)

# O que o projeto testa?

Cenários de teste da [API Restful Booker: auth e booking](https://restful-booker.herokuapp.com/apidoc/index.html)

# O pipeline

O workflow [cypress.yml](.github/workflows/cypress.yml) roda no GitHub Actions.

## Quando é executado

1. Após um `push` ou `pull request` na branch `part2`
2. Manualmente, pelo `workflow_dispatch`: aba **Actions** → **Minha primeira execução com actions** → botão **Run workflow**

## Etapas

1. **Checkout**: baixa o código do repositório no runner (`ubuntu-latest`)
2. **Set up Node.js**: configura o Node 18
3. **Cypress run**: a action oficial `cypress-io/github-action` instala as dependências e executa os testes no Chrome com `--record`, enviando o resultado para o [Cypress Cloud](https://cloud.cypress.io/projects/mn1tot/runs)

# Segredos

Devem ser configurados em `Settings → Secrets and variables → Actions`:

1. `CYPRESS_PROJECT_ID`
2. `CYPRESS_RECORD_KEY`

# Execução local

1. `git clone https://github.com/nson22/trilha-cypress-api-automation -b part2`
2. `cd trilha-cypress-api-automation`
3. `npm i`
4. `npm run run-api-tests-local`

A execução local não grava no Cypress Cloud, por isso não precisa dos segredos.
