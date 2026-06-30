# BUG-004: Versão exata do sistema visível em local público

Severidade: Baixa
Prioridade: Baixa
Componente: Rodapé da Página Principal / Logs do Console

Descrição:
A aplicação exibe o número exato da versão do software no rodapé ou nas mensagens internas do console do navegador. Mostrar essa informação facilita a vida de pessoas mal-intencionadas, que podem procurar por vulnerabilidades conhecidas especificamente para aquela versão do sistema.

Passos para Reproduzir:
1. Acessar a página principal do site.
2. Rolar a tela até o final (rodapé) ou abrir a aba de Console no menu de desenvolvedor do navegador.
3. Observar o texto informativo com o número da versão do sistema.

Resultado Esperado:
Informações sobre versões de tecnologias e códigos internos não devem ficar expostas para usuários comuns ou em ambientes de produção. O ideal é ocultar esses dados.

Resultado Atual:
A versão exata (ex: v12.9.3) está visível publicamente para qualquer visitante do site.