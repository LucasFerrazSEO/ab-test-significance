**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# ab-test-significance

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`ab-test-significance` is a free, open source calculator for the
statistical significance of a two-proportion A/B test (z-test). It reports
the p-value, the confidence interval of the difference and a warning when
the sample is too small. It is built for people testing service pages with
low traffic, where "3 more conversions" means nothing on its own. It runs
locally with the Python standard library only.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line A/B test significance calculator (two-proportion z-test) |
| Who it is for | People testing service pages with low traffic |
| Problem it solves | With a few hundred visitors per variant, a conversion difference that looks large can be only statistical noise |
| What it checks | P-value, confidence interval of the difference, significance at the chosen alpha, minimum sample per variant, small sample warning |
| Input | Visitors and conversions of the control and test variants, optional significance level (`--alfa`) |
| Output | Terminal report |
| Requirements | Python 3.9+, standard library only (no `scipy`) |
| Runs on | Locally |
| Report language | Brazilian Portuguese |
| Limitations | The z-test is a normal approximation and does not correct for multiple comparisons or for peeking |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| Online version | [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) (in Brazilian Portuguese) |
| How to cite | Cite this repository (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

Service provider websites rarely get the traffic of a large e-commerce
store. With a few hundred visitors per variant, a conversion difference
that looks large can be nothing more than statistical noise.
`ab-test-significance` calculates whether the observed difference is
statistically significant and, above all, warns you when the current
sample is too small to trust the result. That is the most common mistake
when people read an A/B test by eye.

## Installation

Python 3.9 or newer, standard library only (it uses `math`). No external
dependencies, `scipy` is not needed.

```bash
git clone https://github.com/LucasFerrazSEO/ab-test-significance.git
cd ab-test-significance
```

## Usage

**1. Run it with your test numbers**, visitors and conversions for each
variant:

```bash
python ab_test_significance.py --controle-visitantes 1000 --controle-conversoes 40 \
                                 --teste-visitantes 1000 --teste-conversoes 65
```

**2. Read the result.** Real output sample. The tool prints its report in
Brazilian Portuguese.

```
=== ab-test-significance ===

Controle: 40/1000 = 4.00%
Teste:    65/1000 = 6.50%
Diferença (teste - controle): +2.50 pontos percentuais
Alfa: 0.05 | Intervalo de confiança 95%: [+0.55%, +4.45%]
z = 2.506 | p-valor = 0.0122
Resultado: ESTATISTICAMENTE SIGNIFICATIVO ao nível de 0.05

Amostra mínima recomendada por variante para detectar esta diferença com 80% de poder: ~1250 visitante(s)
ATENÇÃO: a amostra atual está abaixo da mínima recomendada — o resultado pode ser ruído, mesmo que pareça significativo.

(Teste z de proporções, aproximação normal. Não corrige para múltiplas comparações nem para checagem repetida do resultado durante o teste.)
```

Note that even with a result that is "statistically significant" at the
5% level, the tool warns that the sample is below the recommended minimum
for that effect size. The two numbers together give the full diagnosis,
not either one alone.

**3. Change the significance level** if your threshold is not the default
5%:

```bash
python ab_test_significance.py --controle-visitantes 200 --controle-conversoes 8 \
                                 --teste-visitantes 210 --teste-conversoes 12 --alfa 0.10
```

## FAQ

**Is ab-test-significance really free?**
Yes. It is open source under the MIT license.

**What does "statistically significant" mean?**
It means the observed difference is unlikely to have happened by chance
alone, at the chosen confidence level. It does not necessarily mean the
effect is large or worth acting on. Combine it with the confidence
interval and the business context before you decide.

**Can I check the result every day until it becomes significant?**
It is not recommended (see Limitations below). "Peeking", checking
repeatedly before the planned end of the test, inflates the chance of a
false positive, even if each individual check looks correct.

**Do I need scipy or another statistics library?**
No. The tool implements the z-test and the normal distribution function
using only the `math` module from the standard library.

## Limitations

The two-proportion z-test is an approximation (it assumes a roughly normal
distribution). With a very small sample, or a conversion rate very close
to 0% or 100%, an exact test (Fisher) is more accurate. It does not
correct for multiple comparisons (testing several metrics at once raises
the chance of a false positive) or for peeking.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [O que é taxa de conversão?](https://lucasferrazseo.com/glossario/taxa-de-conversao/) (glossary entry, Lucas Ferraz SEO): what conversion rate is, how to calculate it by funnel stage and which range to expect by type of business.
- [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) (free online tool, Lucas Ferraz SEO): compares the conversion of two versions in the browser and shows whether the difference is significant at 95%.
- [Como medir a taxa de conversão do site da sua empresa](https://lucasferrazseo.com/blog/cro/taxa-de-conversao-do-site/) (article on the Lucas Ferraz SEO blog): how to calculate a site's conversion rate by adding form, WhatsApp and phone contacts per landing page.

## Related repositories

Other open source repositories by the same author:

- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): GA4 report of sessions and conversions from AI assistants, by real referrer.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Finds Google Search Console queries split across two or more URLs of a site.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Verified list of free and open source SEO tools by task, with license and limits.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/ab-test-significance/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).
