# Casos de Teste - Autenticação (Login)

### Cenário 1: Login com sucesso (Caminho Feliz)
* O que testar: Verificar se o usuário consegue logar informando e-mail e senha corretos.
* Passos: Acessar a tela de login, digitar credenciais válidas e clicar em entrar.
* Resultado esperado: O usuário deve ser redirecionado para a página inicial e ver o seu perfil logado.

### Cenário 2: Login com senha incorreta
* O que testar: Garantir que o sistema bloqueia acessos com senhas erradas.
* Passos: Digitar um e-mail cadastrado, digitar uma senha errada e tentar entrar.
* Resultado esperado: O sistema não pode deixar entrar e deve mostrar a mensagem de erro: "E-mail ou senha inválidos".

### Cenário 3: Campo de e-mail em branco
* O que testar: Validar a obrigatoriedade dos campos.
* Passos: Deixar o campo de e-mail vazio, preencher a senha e tentar clicar no botão de entrar.
* Resultado esperado: O botão de entrar deve ficar desativado ou o sistema deve exibir um alerta avisando que o e-mail é obrigatório.