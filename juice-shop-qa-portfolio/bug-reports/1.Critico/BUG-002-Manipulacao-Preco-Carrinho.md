# BUG-002: Alteração de valor colocando quantidade negativa no Carrinho

Severidade: Alta
Prioridade: Alta
Componente: Carrinho de Compras e Checkout

Descrição:
Dá para alterar o valor final da compra mudando a quantidade de itens para um número negativo na hora de atualizar o carrinho. O sistema aceita esse valor negativo e fecha a compra com um desconto totalmente errado, quebrando a lógica do negócio.

Passos para Reproduzir:
1. Fazer login no site e colocar qualquer produto no carrinho.
2. Ir para a página do carrinho de compras.
3. Usando a aba de Redes (Network) do navegador ou alterando o valor na tela, mudar a quantidade do produto para um número negativo (por exemplo: -10).
4. Avançar para a tela de pagamento.

Resultado Esperado:
O sistema deveria validar que ninguém pode comprar uma quantidade menor ou igual a zero de um produto. Se alguém tentar enviar um número negativo, o site deveria recusar na hora e dar um erro.

Resultado Atual:
O site aceita o número negativo, faz a conta diminuindo o valor total da compra e fecha o pedido gerando um saldo de crédito falso para o usuário, permitindo levar os produtos de graça.