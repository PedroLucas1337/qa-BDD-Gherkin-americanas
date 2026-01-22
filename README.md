# 🧪 QA Study Case — Lojas Americanas (BDD + Reporte de Bugs)

Este repositório apresenta um **estudo de caso em Qualidade de Software (QA)** utilizando o site das **Lojas Americanas** como base **exclusivamente educacional**.

O objetivo é demonstrar minha atuação como QA em:
- Escrita de **cenários BDD (Gherkin)**
- **Execução de testes manuais**
- **Testes exploratórios**
- **Reporte de bugs e sugestões de melhoria**
- Organização de documentação para GitHub

---

## 🎯 Objetivos do Estudo
- Validar fluxos críticos de um e-commerce
- Identificar falhas funcionais e de usabilidade
- Aplicar conceitos de heurísticas e princípios de testes
- Demonstrar pensamento analítico e visão de qualidade

---

## 🧰 Tipos de Teste Aplicados
- Testes Funcionais  
- Testes Exploratórios  
- Testes de Usabilidade  
- Testes Negativos  
- Testes Baseados em Heurísticas (ALTER FACE)

---

## 📋 Ferramentas Utilizadas
- Escrita de cenários: **BDD / Gherkin**
- Reporte de bugs: **Jira (simulado)**
- Versionamento e documentação: **GitHub**
- Navegador: **Google Chrome**

---

## 🔐 Feature: Login do Usuário

```gherkin
Feature: Login do Usuário
  Como um usuário do sistema
  Quero realizar login
  Para acessar as funcionalidades da plataforma

  Scenario: Login com credenciais válidas
    Given que o usuário acessa a página de login
    When ele informa usuário e senha válidos
    Then ele é redirecionado para a página inicial

  Scenario: Login com credenciais inválidas
    Given que o usuário acessa a página de login
    When ele informa um usuário ou senha inválidos
    Then o sistema exibe a mensagem "Oops, o usuário ou senha devem ser válidos"

  Scenario: Login sem preenchimento de campos
    Given que o usuário acessa a página de login
    When ele não preenche os campos de usuário e senha
    Then o sistema exibe a mensagem "Oops, preencha o usuário e senha"






Feature: Compra de Produto
  Como um usuário autenticado
  Quero comprar produtos
  Para finalizar minha compra com sucesso

  Scenario: Compra realizada com sucesso
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And preenche corretamente os dados do cartão
    Then o sistema exibe a mensagem "Compra realizada com sucesso"

  Scenario: Falha na compra por dados inválidos
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And preenche os dados do cartão de forma incorreta
    Then o sistema exibe a mensagem "Falha na compra! Preencha seus dados corretamente"

  Scenario: Falha na compra sem preenchimento dos dados
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And não preenche os dados do cartão
    Then o sistema exibe a mensagem "Falha na compra! Preencha seus dados"
Feature: Compra de Produto
  Como um usuário autenticado
  Quero comprar produtos
  Para finalizar minha compra com sucesso

  Scenario: Compra realizada com sucesso
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And preenche corretamente os dados do cartão
    Then o sistema exibe a mensagem "Compra realizada com sucesso"

  Scenario: Falha na compra por dados inválidos
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And preenche os dados do cartão de forma incorreta
    Then o sistema exibe a mensagem "Falha na compra! Preencha seus dados corretamente"

  Scenario: Falha na compra sem preenchimento dos dados
    Given que o usuário está autenticado e possui acesso aos produtos
    When ele adiciona um produto ao carrinho
    And não preenche os dados do cartão
    Then o sistema exibe a mensagem "Falha na compra! Preencha seus dados"
```
