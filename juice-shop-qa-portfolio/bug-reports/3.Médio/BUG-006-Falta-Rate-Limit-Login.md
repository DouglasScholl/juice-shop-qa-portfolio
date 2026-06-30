# BUG-006: Falta de limite de tentativas de acesso na tela de login

Severidade: Média
Prioridade: Média
Componente: Segurança da Tela de Login

Descrição:
A tela de login não possui um limite máximo para tentativas erradas de senha. Isso permite que um atacante use ferramentas automatizadas para testar milhares de senhas por minuto na conta de um usuário (ataque de força bruta) sem que o sistema bloqueie o IP ou a conta temporariamente.

Passos para Reproduzir:
1. Acessar a tela de login.
2. Inserir o e-mail de um usuário válido.
3. Digitar senhas erradas seguidamente por mais de 20 vezes consecutivas.

Resultado Esperado:
Após 5 ou 10 tentativas erradas seguidas, o sistema deveria bloquear temporariamente os acessos daquele e-mail ou exigir um desafio visual (como um Captcha) para provar que não é um robô.

Resultado Atual:
O sistema aceita todas as tentativas indefinidamente, respondendo individualmente cada uma delas sem gerar nenhum tipo de bloqueio ou atraso de segurança.