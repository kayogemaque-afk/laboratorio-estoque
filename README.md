# Laboratório de Estoque

Protótipo educacional de controle de estoque, inspirado nas necessidades de uma pequena operação comercial.

## Objetivo

Desenvolver e testar funcionalidades básicas de gestão de estoque, utilizando GitHub e Codex.

## Requisitos funcionais

- RF01: cadastrar produtos com código e descrição.
- RF02: consultar a quantidade disponível.
- RF03: registrar entradas de produtos.
- RF04: registrar saídas de produtos.
- RF05: impedir saídas superiores ao saldo disponível.
- RF06: impedir códigos de produtos duplicados.

## Regras de negócio

- Cada produto possui um código único.
- Quantidades são números inteiros.
- Entradas e saídas devem ter quantidade positiva.
- O saldo de estoque nunca pode ser negativo.
- Operações inválidas não podem alterar o saldo.

## Escopo inicial

Aplicação em Python utilizando apenas a biblioteca padrão.
Sem integração com WhatsApp, vendas reais ou plataformas externas.
Sem dados pessoais ou comerciais reais.

## Critérios de aceitação

1. Um produto inicia com 10 unidades.
2. Uma entrada de 5 unidades eleva o saldo para 15.
3. Uma saída de 3 unidades reduz o saldo para 12.
4. Uma tentativa de saída de 13 unidades deve ser rejeitada.
5. Após a rejeição, o saldo permanece em 12 unidades.
