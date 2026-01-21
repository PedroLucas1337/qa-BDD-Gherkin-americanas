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
