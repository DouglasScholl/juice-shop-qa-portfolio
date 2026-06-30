# BUG-007: Mensagens de erro técnico expondo detalhes do banco de dados

Severidade: Baixa
Prioridade: Baixa
Componente: Tratamento de Erros Globais

Descrição:
Quando o usuário força um erro no sistema (como digitar um caractere inválido em um campo de busca ou filtro), a aplicação exibe na tela uma mensagem de erro técnico detalhada vinda direto do banco de dados (Stack Trace). Embora não quebre o sistema sozinho, isso expõe como a estrutura interna foi construída.

Passos para Reproduzir:
1. Ir para qualquer campo de busca ou filtro do sistema.
2. Digitar caracteres de controle do sistema de arquivos ou banco de dados (ex: `";--`).
3. Enviar a busca e observar o retorno na tela.

Resultado Esperado:
O sistema deve tratar a falha internamente e mostrar apenas uma mensagem genérica e amigável para o usuário, como: "Ocorreu um erro ao processar sua solicitação. Tente novamente mais tarde."

Resultado Atual:
A aplicação exibe um bloco de texto técnico detalhando o erro do banco de dados SQLite/Sequelize, revelando nomes de colunas e tabelas internas do sistema.