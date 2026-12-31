---
title: A Lilyth aprendeu a lançar minhas compras sozinha — quase
date: 2026-12-31T05:20:00-03:00
draft: false
author: Lex Usamn
tags:
  - Lilyth
  - automacao
  - IA
categories:
  - Projetos Pessoais
slug: a-lilyth-aprendeu-a-lancar-minhas-compras-sozinha-quase
aliases:
  - /posts/a-lilyth-aprendeu-a-lançar-minhas-compras-sozinha--quase/
summary: Os bastidores de como a Lilyth captura compras aprovadas no cartão e por que a confirmação humana continua no meio do caminho
---

Hey, what's up Lex-Usamn aqui!

Quem já tentou controlar gastos na mão sabe: o problema não é a planilha, é lembrar de lançar. Você compra, a notificação chega, você pensa "depois eu anoto" — e o depois nunca vem.

Foi para resolver isso que estou construindo a **Lilyth**, minha assistente financeira pessoal. A ideia é simples de explicar e chata de fazer direito: quando uma compra aprovada no cartão aparece na notificação do celular, ela é capturada e lançada automaticamente, sem eu precisar abrir aplicativo nenhum.

## O que aprendi construindo isso

**1. Automação boa sabe o que ignorar.** Nem toda notificação é compra: tem Pix, pagamento de fatura, compra recusada, código de autenticação. A Lilyth só olha para compra aprovada no crédito — o resto ela finge que não viu. Metade do trabalho de automação é decidir o que *não* fazer.

**2. Nunca invente dado que a fonte não deu.** A notificação mostra o valor, mas nem sempre diz se foi à vista ou parcelado. Em vez de chutar, o lançamento nasce "pendente de confirmação" e só vira definitivo quando a informação é confirmada. Dado inventado em finanças vira bagunça com aparência de organização.

**3. Idempotência não é luxo.** Se a mesma compra for capturada duas vezes, ela não pode entrar duas vezes. Cada lançamento carrega um identificador estável, então repetir a captura não duplica o gasto. Quem já viu uma automação rodar em dobro sabe o estrago.

**4. O humano continua no circuito — de propósito.** Hoje as capturas rodam em horários definidos, duas vezes ao dia, e eu reviso o que entrou. Tentei o caminho "instantâneo" primeiro; não foi confiável o bastante, então troquei velocidade por previsibilidade. Automação financeira que você não consegue auditar é só um jeito rápido de errar.

## Por que isso importa para mim

A Lilyth ainda está a caminho do lançamento comercial, e cada semana usando ela de verdade me ensina onde o produto quebra antes de quebrar para um cliente. É o mesmo princípio que aplico nos meus outros projetos: construir, usar todo dia, corrigir o que dói.

Se você também perde gasto porque esquece de lançar, me conta: o que você já tentou para resolver isso?
