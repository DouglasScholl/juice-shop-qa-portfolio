# Casos de Teste - Carrinho de Compras 

### Cenário 1: Adicionar produto ao carrinho
* O que testar: Verificar se o produto vai para a lista de compras corretamente.
* Passos: Escolher um produto na página inicial, clicar em "Adicionar ao carrinho" e abrir a tela do carrinho.
* Resultado esperado: O produto deve aparecer na lista com a quantidade "1" e o valor total deve ser atualizado.

### Cenário 2: Aumentar a quantidade do produto
* O que testar: Validar se o sistema recalcula os valores ao mudar as quantidades.
* Passos: No carrinho, clicar no botão de "+" para mudar a quantidade de 1 para 2.
* Resultado esperado: O preço total daquele item e o valor geral da compra devem dobrar de forma correta.

### Cenário 3: Remover produto do carrinho
* O que testar: Garantir que o item sai da lista quando o usuário desiste da compra.
* Passos: Clicar no botão de lixeira/excluir ao lado do produto dentro do carrinho.
* Resultado esperado: O produto deve sumir da tela e o valor total do carrinho deve zerar.