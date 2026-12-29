# Leis do concurso

App com 425 questões das leis pedidas no edital 1/2026 da SEEC-DF (Planejamento Urbano e Infraestrutura, banca Consulpam). Cada resposta mostra o artigo e a explicação. Funciona sem internet depois de instalado.

**Abrir:** https://anisiommm-source.github.io/leis-concurso-df/

## Instalar no Android

1. Abra o endereço no Chrome.
2. Toque em **Instalar no celular**. Se o botão não aparecer, toque em ⋮ e em **Adicionar à tela inicial**.

O progresso fica guardado só no aparelho. No fim da tela inicial há botões para salvar e restaurar uma cópia.

## O que tem

| Parte da prova | Norma | Questões |
|---|---|---|
| Geral | Lei Orgânica do DF, fundamentos, organização e administração | 68 |
| Geral | Lei Complementar 840/2011, deveres, punições e processo disciplinar | 83 |
| Geral | Código de Ética, Decreto 37.297/2016 | 38 |
| Geral | II Plano Distrital de Políticas para as Mulheres, Decreto 42.590/2021 | 48 |
| Geral | Lei Maria da Penha, Lei 11.340/2006 | 75 |
| Engenheiro | Georreferenciamento, Lei 10.267/2001 e Decreto 4.449/2002 | 27 |
| Engenheiro | Retificação de registro, Lei 10.931/2004, art. 59 | 22 |
| Engenheiro | Política Ambiental do DF, Lei 41/1989 e Decreto 12.960/1990 | 55 |
| Engenheiro | NBR 13133 e NBR 14166, conceitos gerais | 9 |

## Arquivos

- `index.html`: o app inteiro.
- `questoes.json`: uma questão por linha. `n` é o número, `a` a lei, `t` o artigo, `q` o enunciado, `o` as alternativas, `r` a posição da resposta certa (a primeira é 0), `e` a explicação e `f` a prova em que o tema já apareceu. Sem `o`, a questão é de certo (0) ou errado (1). Questão nova entra no fim, com o próximo número, para não misturar o progresso de quem já usa.
- `sw.js`: guarda os arquivos no aparelho. A cada mudança em qualquer arquivo, aumente o número em `VERSAO`, senão quem já instalou continua na versão antiga.

## Origem

Questões escritas a partir do texto oficial das leis (SINJ-DF e Planalto), lido em 28 e 29 de dezembro de 2026. As que citam uma prova tratam do mesmo tema, com outras palavras. Material de estudo, sem vínculo com a banca nem com o GDF. As fontes Besley e Atkinson Hyperlegible Next usam a licença SIL Open Font (`fontes/OFL.txt`).
