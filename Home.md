## Considerações

1. Primeiro eu dei uma refatorada na estrutura do projeto
* Criei um diretório `lib` e separei todas as classes utilizadas no projeto
* Criei um arquivo de config para carregar todos os arquivos da `lib` na hora da execucação

2. Configurei o CI no gitlab
* Deu um pouquinho de trabalho pra fazer funcionar (estava acostumado a usar ele com Ruby on Rails), mas a configuração ficou bem simples
* Optei por configurar o ci, pois o DevOps default do Gitlab estava dando erro

## Solucão

* Como cada produto tinha um detalhe diferente para a compra, pensei em criar heranças de `Product`, mantendo os atributos iniciais (`name` e `type`). Para cada classe herdeira, inclui atributos que faziam sentido para o que foi solicitado no problema. E dessa maneira fica mais fácil de fazer a manutenção de algum produto existente ou criação de algum outro para o futuro
  * `Book` e `Physical` acrescentei o `shipping_label`
  * `Digital` inclui o valor do `voucher`
  * `Membership` inclui `active` e o método `activate!` para ativar a assinatura

* Em `Payment` criei o método `process_shipping!` que pode ser chamado depois do usuário ter efetuado o pagamento. Esse método que irá gerenciar todo o fluxo de envio para cada produto comprado
  * Esse método verifica o tipo de cada produto e chama um método específico de envio para cada um
  * Dessa forma é possível comprar produtos distintos e cada um deles passará por uma regra de envio
  * Caso o produto seja descontinuado, bastaria fazer alteração nesse método. E se um produto novo for incluído, bastaria desenvolver uma nova regra de envio para ele
  * Criei o `Mailer` que chama o método de envio de email para a compra de mídia digital ou assinatura
  * Criei o `Notification` que envia uma notificação para a compra de livros

* Adicionei o `rspec` como biblioteca de teste
  * Um dos motivos é que tenho familiaridade com ele e acho bacana a estrutura e os métodos oferecidos por ele.
  * Criei o arquivo `Gemfile` para adicionar a gem do rspec lá e também para que possa adicionar bibliotecas futuras (uma para envio de e-mail, por exemplo)
  * Tentei incluir todos os casos nos testes de cada classe. E optei por configurar o `format documentation` para ficar mais claro o que está sendo testado

## Melhorias implementadas

* `Customer`
  * Adicionei os atributos: `name`, `email` e `address`

* `Order`
  * Deixei um pouco mais clean o código
  * Por padrão ele passará a pegar o endereço do usuário, mas é possível fazer a alteração do endereço com o método `change_address`
  * Inclui a opção de informar a quantidade de cada produto que está sendo comprado. Por padrão o valor fica 1
  * Caso nenhum produto seja comprado, o `total_amount` retornará 0
  * No começo achei que o `total_amount` representava o preço total da compra, por esse motivo optei por criar `total_price` que represente isso.

* `Product`
  * Adicionei o atributo `price`. O valor por padrão ficou 10, mesmo valor que estava em `OrderItem`
  * No começo achei que o `total` em `OrderItem` representava o preço, por esse motivo deixei 10 como padrão no preço do produto. 

* `OrderItem`
  * Acrescentei o atributo `amount`. Por padrão ele ficará 1.
  * E em `total` o retorno será a multiplicação do valor do produto pela quantidade
  * No começo achei que o `total` seria o preço total da compra, por estar setado como 10. Como eu tinha acrescentado o atributo `amount`, então agora temos o preço (`total`) e a quantidade (`amount`) especificados.

* `Payment`
  * Dei uma reorganizada nos métodos existentes
  * No começo achei que o `amount` significava o valor do pagamento, por esse motivo criei o `price` que corresponde à isso.

* `Membership`
  * Deixei como herança de `Product` para implementar o fluxo de envio de assinatura

* `Bootstrap`
  * Criei métodos auxiliares com a execução do fluxo de pagamento para diferentes produtos e também para facilitar o teste de cada um dos casos.