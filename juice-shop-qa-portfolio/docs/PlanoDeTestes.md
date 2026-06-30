# Plano de Testes — OWASP Juice Shop

Este documento define o escopo de tudo o que foi planejado para testar o sistema.

### O que foi testado (No Escopo)
* Fluxos principais de usuário: cadastro, login, busca de produtos, adição ao carrinho e finalização de pedido.
* Validação de campos sensíveis para evitar entradas de dados que possam quebrar a aplicação ou expor privilégios de acesso.

### O que não foi testado (Fora do Escopo)
* Testes de desempenho e estresse com múltiplos usuários simultâneos.
* Integração real com gateways de pagamento (foi testado apenas o fluxo simulado).

### Critérios de Sucesso
* Todas as funcionalidades principais (caminho feliz) precisam funcionar sem erros de tela.
* Falhas críticas encontradas que permitam acesso indevido ou quebra de lógica comercial devem ser registradas e encaminhadas para correção imediata.