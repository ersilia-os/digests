# Ersilia model incorporation digest — November 2026

**Models incorporated:** 1 — 1 Annotation  
**Status:** 1 Ready  
**Hub total:** 269 models incorporated by 2026-11-30  
**Prepared:** 2026-12-03 from the Hub catalogue

## The models

### Annotation — 1 model

| Model | Tag | Author | What it does | Links |
|---|---|---|---|---|
| [`eos9bll`](https://github.com/ersilia-os/eos9bll)<br>Macroscopic pKa and Protonation States | 🧪 Property calculation or prediction | **Sören von Bülow et al.**<br>Bind Research<br>*preprint 2026* | Predicts a small molecule's protonation states: its net charge at pH 1.2, 4.5, 6.8 and 7.4, and its macroscopic pKa for each net-charge step from +4 to −4. pKasso enumerates the protonation microstates and combines two existing predictors, the original MolGpKa graph network and a Uni-pKa transformer that the authors re-trained with experimental pKa data compiled by IUPAC, after removing entries that overlap their benchmarks. On six experimental benchmark sets (Novartis acids and bases, SAMPL6–8 and Manchester) the authors report a mean absolute error of 0.61 pKa units for this mixed mode, and their published predictions with the single Uni-pKa fold the Hub serves average 0.61 too; Ersilia's CPU run of that configuration gave 0.62. The authors validated it on small organic molecules only. | [Paper](https://doi.org/10.26434/chemrxiv.15011954/v1)<br>[Code](https://github.com/bindresearch/pkasso) |

