# Estratégia de Testes

Aqui está descrita a forma como os testes foram pensados e executados no dia a dia.

### Tipos de Teste Utilizados
* Testes Funcionais Manuais: Para validar as regras de negócio diretamente na interface do usuário (frontend).
* Testes de Caixa-Preta: Executados sem olhar o código-fonte por trás, simulando exatamente a experiência de um usuário real.
* Testes de Segurança Exploratórios: Focados em entender os limites do sistema, enviando dados inválidos ou inesperados nos campos de texto.

### Abordagem de Trabalho
O foco inicial foi garantir que as telas principais funcionassem perfeitamente para o usuário comum. Em seguida, a estratégia mudou para tentar quebrar a lógica do sistema, usando ferramentas do próprio navegador para entender como as requisições eram enviadas ao servidor.