# BUG-003: Sistema aceita a criação de senhas muito simples no cadastro

Severidade: Média
Prioridade: Média
Componente: Tela de Registro / Cadastro de Usuário

Descrição:
A tela de cadastro de novos usuários não valida a força da senha digitada. O sistema permite criar contas usando senhas extremamente óbvias e inseguras, como "123", o que facilita que contas de usuários sejam descobertas por tentativas de adivinhação.

Passos para Reproduzir:
1. Ir até a tela de registro de novos usuários.
2. Preencher um e-mail válido e a pergunta de segurança.
3. No campo de senha, digitar apenas: 123
4. Clicar no botão para finalizar o cadastro.

Resultado Esperado:
O sistema deveria exigir uma política mínima de segurança para senhas (por exemplo, pelo menos 8 caracteres, contendo letras e números) e recusar o cadastro se a senha for muito fraca.

Resultado Atual:
O cadastro é realizado com sucesso sem dar nenhum aviso, expondo a conta do usuário a riscos básicos de segurança.