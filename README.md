# Portfólio de Garantia de Qualidade (QA) — OWASP Juice Shop

Este repositório reúne o planejamento, a estratégia e a execução de testes que realizei na aplicação OWASP Juice Shop. O objetivo principal deste projeto é demonstrar minhas habilidades práticas em mapear cenários de teste, identificar falhas de lógica de negócio, documentar bugs de forma clara e estruturar um ciclo completo de validação de software.

## Estrutura do Projeto

O repositório foi organizado de forma modular para refletir o fluxo real de trabalho de um analista de QA:

* docs/: Contém o planejamento estratégico, o escopo dos testes, a definição do ambiente local e o relatório final com as recomendações de melhoria.
* test-cases/: Divisão dos cenários de teste mapeados por módulos do sistema, como Autenticação, Carrinho de Compras e Segurança.
* bug-reports/: Relatórios técnicos das falhas encontradas, classificados por níveis de severidade (Crítica, Alta, Média e Baixa).

## Resumo dos Testes Realizados

A abordagem de testes mesclou a validação funcional tradicional (garantir que o sistema faz o que deveria fazer no fluxo comum) com testes exploratórios focados em segurança e integridade das regras de negócio. 

Os principais pontos identificados e documentados foram:
1. Falhas de validação de dados direto no servidor (backend), permitindo a alteração de valores e quantidades de produtos no carrinho.
2. Fragilidade na segurança de autenticação, permitindo o acesso ao sistema sem a necessidade de uma senha válida através de códigos inseridos nos campos de texto.
3. Falta de políticas de complexidade para o cadastro de novos usuários, aceitando senhas fracas que comprometem as contas criadas.

## Como Visualizar a Documentação

Para entender o processo completo que executei, recomendo seguir a ordem abaixo:
1. Comece pelo Planejamento e Estratégia em docs/TestPlan.md e docs/TestStrategy.md.
2. Veja os cenários detalhados em test-cases/.
3. Analise como os problemas foram reportados em bug-reports/.