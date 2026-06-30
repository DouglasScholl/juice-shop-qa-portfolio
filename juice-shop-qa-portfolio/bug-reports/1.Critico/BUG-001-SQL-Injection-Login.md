# BUG-001: Login no sistema sem senha usando código no campo de e-mail

Severidade: Crítica
Prioridade: Alta
Componente: Tela de Login

Descrição:
O formulário de login deixa o usuário entrar no sistema mesmo sem ele saber uma senha de verdade. Colocando um código de texto padrão no campo de e-mail, a segurança é burlada e o sistema dá acesso direto logo na conta do administrador.

Passos para Reproduzir:
1. Abrir o site do Juice Shop e ir para a página de Login.
2. No campo de Email, digitar exatamente isto: ' OR 1=1 --
3. No campo de Senha, digitar qualquer coisa (como 12345).
4. Clicar no botão de Log in.

Resultado Esperado:
O sistema deveria identificar que aquele texto no e-mail é inválido, bloquear o acesso e mostrar um aviso padrão de "E-mail ou senha incorretos".

Resultado Atual:
O sistema aceita o código digitado, confunde o banco de dados e loga o usuário direto na conta do administrador (admin@juice-sh.op) sem checar a senha.