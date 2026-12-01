# Automação de Testes E2E — SauceDemo com Playwright

Projeto de automação de testes End-to-End (E2E) com **Playwright** e **JavaScript** para validar o fluxo de autenticação na aplicação **SauceDemo** (Swag Labs).

## 🛠️ Tecnologias
* **Playwright** — Automação E2E
* **Node.js** — Ambiente de execução JavaScript
* **JavaScript (ES Modules)**

## 📁 Estrutura do Projeto
```text
playwright-automation/
├── tests/
│   └── example.spec.js      # Cenário automatizado de login
├── playwright-report/       # Relatórios HTML de execução
├── test-results/            # Artefatos e evidências dos testes
├── playwright.config.js     # Configurações globais do Playwright
├── package.json             # Dependências e scripts
└── .gitignore               # Arquivos ignorados pelo Git

🧪 Cenário Automatizado

Teste de login com sucesso (tests/example.spec.js)

Acessa https://www.saucedemo.com

Preenche o usuário ([data-test="username"]) com standard_user

Preenche a senha ([data-test="password"]) com secret_sauce

Clica no botão de login ([id="login-button"])

Valida o título da página (Swag Labs)

🚀 Como Executar

git clone [https://github.com/monteiro1922/playwritght_autmomation.git](https://github.com/monteiro1922/playwritght_autmomation.git)
cd playwritght_autmomation
npm install
npx playwright install
npx playwright test
