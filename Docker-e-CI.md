# Docker e Integração Contínua

O Docker foi utilizado para padronizar o ambiente de execução da aplicação.

A pipeline de Integração Contínua foi criada utilizando GitHub Actions.

A automação realiza:

- checkout do código
- configuração do Node.js
- instalação das dependências
- execução dos testes automatizados