# Casos de Teste - Segurança 

### Cenário 1: Testar texto com código (XSS) no campo de busca
* O que testar: Verificar se o sistema aceita códigos maliciosos na barra de pesquisa.
* Passos: Na barra de busca de produtos, digitar um código de teste (ex: <script>alert(1)</script>) e apertar enter.
* Resultado esperado: O sistema deve tratar aquilo como um texto normal e dizer "Nenhum produto encontrado", sem abrir nenhuma janela de alerta ou executar o código.

### Cenário 2: Acesso direto a páginas restritas pela URL
* O que testar: Garantir que páginas de administração não estão visíveis para qualquer um.
* Passos: Sem fazer login, tentar digitar direto na barra de endereços do navegador o caminho da tela de administração (ex: /#/administration).
* Resultado esperado: O sistema deve barrar o acesso e mandar o usuário de volta para a tela de login ou mostrar um erro de "Acesso negado".