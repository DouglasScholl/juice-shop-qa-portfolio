# Casos de Teste - Cadastro de Usuário

### Cenário 1: Criar conta com sucesso
* O que testar: Garantir que um novo usuário consegue se cadastrar preenchendo os dados válidos.
* Passos: Ir em registrar, digitar um e-mail novo, escolher uma senha, selecionar a pergunta de segurança com uma resposta e clicar em cadastrar.
* Resultado esperado: O sistema deve salvar o cadastro e mandar o usuário para a tela de login com uma mensagem de sucesso.

### Cenário 2: Tentar cadastrar um e-mail que já existe
* O que testar: Verificar se o sistema impede contas duplicadas com o mesmo e-mail.
* Passos: Tentar fazer o cadastro usando um e-mail que já foi cadastrado antes no sistema.
* Resultado esperado: O site deve exibir um alerta avisando que aquele e-mail já está em uso e não permitir a criação da conta.

### Cenário 3: Errar a confirmação de senha
* O que testar: Validar se o sistema checa se as duas senhas digitadas são iguais.
* Passos: Digitar uma senha no primeiro campo e uma senha totalmente diferente no campo de confirmação.
* Resultado esperado: O sistema deve mostrar um aviso de que as senhas não batem e travar o botão de envio.