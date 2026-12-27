# 002 - Formato da aplicação

## Problema
Organizar loja, central, estoque e integrações.

## Opções consideradas
Monólito simples, monólito modular, modular com processo de tarefas e microserviços.

## Escolha
Monólito modular com processo de tarefas.

## Por quê
Os módulos mantêm o código organizado, que é uma prioridade para mim. O processo separado evita que uma falha em um marketplace pare as vendas. Um banco único ajuda a manter o estoque consistente.

## Do que abro mão
Deploy mais simples e sincronização imediata entre os canais.

## Riscos aceitos
Se o banco cair, a API e o processo de tarefas são afetados.