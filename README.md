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

## Algumas questões…

Fica como a reflexão as seguintes questões, que vão te ajudar a entender o que deseja para sua carreira e o que deseja explorar mais sobre o Cypress ou até mesmo sobre outras ferramentas. Sintam-se à vontade para fazerem postagens colocando seu ponto de vista ou até mesmo compartilhando novas informações a respeito de pipeline de testes.

1 - Até que ponto devemos aprender sobre configuração de pipelines como QAs?
No momento atual com agents que ajudam, e muito, a parte manual e trabalhosa de configuração dos pipelines os QAs devem não só entender como os pipelines funcionam mas também entender como os agents podem contribuir no gerenciamento desses processos agilizando entregas e diminuindo os custos.

2 - Qual ferramenta/recurso do Cypress Cloud achou mais interessante? - Controle centralizado dos testes - Dashboard de analise

3 - Quais outras ferramentas no mercado existem que também possuem esse tipo de integração com pipelines de testes? Pesquise algumas e resuma. - TravisCI: Plataforma com foco na DX porém também oferece formas de integrações com plataformas de testes como o Cypress Cloud - Codemagic: Plataforma focada em CI/CD para aplicativos mobiles e Flutter também pode ser usada para integrar testes - Jenkins: Plataforma amplamente utilizada por empresas que gostam de controlar todos os aspectos do CI/CD - Firebase: Plataforma integrada com o desenvolvimento de aplicativos mobile com suporte a testes integrados dentro da própria ferramenta com o gerenciamento de testes e execuções
