# Casos de Teste - Busca de Produtos 

### Cenário 1: Buscar por um termo existente
* O que testar: Validar se o filtro de busca traz os produtos corretos na tela.
* Passos: Digitar uma palavra como "juice" na barra de pesquisa e apertar enter.
* Resultado esperado: A tela deve atualizar mostrando apenas os produtos que tenham a palavra "juice" no nome ou na descrição.

### Cenário 2: Buscar por um produto que não existe
* O que testar: Verificar como o sistema se comporta quando a busca não encontra nada.
* Passos: Digitar um monte de letras sem sentido (ex: "xyzabcd") na busca e pesquisar.
* Resultado esperado: O sistema deve limpar a lista de produtos e exibir um aviso amigável como "Nenhum resultado encontrado".