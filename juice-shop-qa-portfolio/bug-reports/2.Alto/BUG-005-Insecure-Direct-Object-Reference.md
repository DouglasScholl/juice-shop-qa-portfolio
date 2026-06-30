# BUG-005: Acesso direto aos dados de outros usuários mudando o ID na URL

Severidade: Alta
Prioridade: Alta
Componente: Página de Perfil / Endpoints de Usuário

Descrição:
O sistema permite visualizar e alterar informações cadastrais de outras pessoas simplesmente trocando o número de identificação (ID) do usuário que aparece na barra de endereços ou na requisição. O backend não checa se o usuário logado realmente tem permissão para ver aqueles dados.

Passos para Reproduzir:
1. Fazer login com uma conta comum (ex: usuário com ID 5).
2. Acessar a página de configurações de perfil.
3. Na barra de endereços ou interceptando a requisição pelo navegador, alterar o final da URL de /home/profile?id=5 para /home/profile?id=2.
4. Pressionar Enter ou liberar a requisição.

Resultado Esperado:
O sistema deveria verificar que o usuário logado (ID 5) não é o dono da conta de ID 2, bloquear a visualização na hora e mostrar uma mensagem de "Acesso Negado".

Resultado Atual:
A página carrega normalmente e exibe na tela todos os dados pessoais, e-mail e respostas de segurança do usuário de ID 2, permitindo inclusive alterar os dados dele.