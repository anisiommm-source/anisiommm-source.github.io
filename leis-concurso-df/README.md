# Leis do concurso

App com 597 questões das leis pedidas no edital 1/2026 da SEEC-DF (Planejamento Urbano e Infraestrutura, banca Consulpam). Dessas, 148 já caíram em prova e mostram a banca, o ano, o órgão e o cargo. Outras 75 são mais difíceis que as da prova, em três níveis. Cada resposta mostra o artigo e uma explicação completa: o que a lei diz, por que as outras alternativas não servem e uma dica para guardar. Funciona sem internet depois de instalado.

**Abrir:** https://anisiommm-source.github.io/leis-concurso-df/

## Instalar no Android

1. Abra o endereço no Chrome.
2. Toque em **Instalar no celular** e siga os passos que aparecem.

O progresso fica guardado só no aparelho. No fim da tela inicial há botões para salvar e restaurar uma cópia.

## O que tem

| Parte da prova | Norma | Questões | De prova | Acima da prova |
|---|---|---|---|---|
| Geral | Lei Orgânica do DF, fundamentos, organização e administração | 112 | 35 | 16 |
| Geral | Lei Complementar 840/2011, deveres, punições e processo disciplinar | 116 | 36 | 18 |
| Geral | Código de Ética, Decreto 37.297/2016 | 57 | 11 | 8 |
| Geral | II Plano Distrital de Políticas para as Mulheres, Decreto 42.590/2021 | 60 | 17 | 6 |
| Geral | Lei Maria da Penha, Lei 11.340/2006 | 115 | 36 | 14 |
| Engenheiro | Georreferenciamento, Lei 10.267/2001 e Decreto 4.449/2002 | 42 | 12 | 4 |
| Engenheiro | Retificação de registro, Lei 10.931/2004, art. 59 | 25 | 0 | 3 |
| Engenheiro | Política Ambiental do DF, Lei 41/1989 e Decreto 12.960/1990 | 61 | 0 | 6 |
| Engenheiro | NBR 13133 e NBR 14166, conceitos gerais | 9 | 1 | 0 |

## Arquivos

- `index.html`: o app inteiro.
- `questoes.json`: uma questão por linha. `n` é o número, `a` a lei, `t` o artigo, `q` o enunciado, `o` as alternativas, `r` a posição da resposta certa (a primeira é 0), `e` o resumo da resposta, `x` a explicação completa (uma marca por linha, descrita no próprio `index.html`), `p` a prova em que caiu (`banca|ano|órgão|cargo`), `f` uma observação sobre a prova e `d` o nível (1 a 3) das questões acima da prova. Sem `o`, a questão é de certo (0) ou errado (1). Questão nova entra no fim, com o próximo número, para não misturar o progresso de quem já usa.
- `sw.js`: guarda os arquivos no aparelho. A cada mudança em qualquer arquivo, aumente o número em `VERSAO`, senão quem já instalou continua na versão antiga.

## Origem

As questões de prova vieram das listas públicas do Gran Questões, do caderno do SLU-DF 2019 com justificativas do Cebraspe e da prova comentada da Guarda de Sobral 2026. O enunciado foi reescrito com outras palavras, e as de cinco alternativas ficaram com quatro. A resposta foi conferida no texto da lei; o gabarito da banca só foi lido nas questões que avisam.

As outras questões foram escritas a partir do texto oficial das leis (SINJ-DF e Planalto), lido de 28 de dezembro de 2026 a 2 de janeiro de 2027. As 75 acima da prova juntam duas ou mais regras num caso, pedem conta de prazo ou trocam uma palavra da lei. O nível é uma estimativa: não vem da banca. Elas ficam fora dos simulados comuns e das rodadas de questões novas, até as do nível da prova acabarem. Material de estudo, sem vínculo com a banca nem com o GDF. As fontes Besley e Atkinson Hyperlegible Next usam a licença SIL Open Font (`fontes/OFL.txt`).
