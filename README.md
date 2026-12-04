# coretune-gpu-kb

Acervo curado de recomendacoes de overclock por modelo de GPU, lido pelo CoreTune
quando o usuario clica em "Atualizar acervo de GPUs".

## Regras do arquivo `gpu-kb.json`

- Formato fixo: `format`, `updated`, `entries`. Campo desconhecido rejeita o arquivo inteiro.
- Cada entrada: `id`, `vendor` (`amd`, `nvidia` ou `intel`), `model` (minusculas, com numero),
  `family` (opcional), `advice` (`recommended`, `low-gain` ou `not-recommended`),
  `maxLevel` (`safe` ou `moderate`), `text` (curto, sem valores com unidade), `source`
  (URL https da fonte) e `checked` (ano-mes).
- Nunca guardar valores de MHz, mV ou percentuais. Os valores sempre vem do driver do usuario.
- Uma entrada so vale se for igual ou mais restritiva que a base embutida no app.
- Toda entrada precisa de fonte verificavel.
