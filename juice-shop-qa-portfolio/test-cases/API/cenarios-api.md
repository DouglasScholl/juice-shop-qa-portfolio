# Casos de Teste - Testes de API Backend 

### Cenário 1: Buscar lista de produtos via API (GET)
* O que testar: Validar se o endpoint público de produtos está respondendo corretamente.
* Passos: Enviar uma requisição do tipo GET para o endereço de listagem de produtos da API (ex: `/api/Quantitys/`).
* Resultado esperado: A API deve retornar o código de sucesso HTTP 200 e uma lista no formato JSON com todos os dados dos produtos.

### Cenário 2: Tentar acessar dados de outro usuário sem token (Bloqueio de API)
* O que testar: Garantir que o backend protege os dados dos usuários contra acessos diretos de fora.
* Passos: Tentar enviar uma requisição GET para o endpoint de informações de perfil de um usuário específico sem mandar o código de autorização (Token JWT) no cabeçalho.
* Resultado esperado: O backend deve recusar o acesso imediatamente, retornando um código de erro HTTP 401 (Não Autorizado).