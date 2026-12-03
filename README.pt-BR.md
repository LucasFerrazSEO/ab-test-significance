[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# ab-test-significance

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`ab-test-significance` é uma calculadora gratuita e de código aberto de
significância estatística de um teste A/B de duas proporções (teste z),
com p-valor, intervalo de confiança da diferença e o aviso de amostra
insuficiente. É pensada para quem testa página de serviço com tráfego
baixo, onde "deu 3 conversões a mais" não quer dizer nada sozinho. Roda
localmente, só com a biblioteca padrão do Python.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Calculadora de significância de teste A/B em linha de comando (teste z de duas proporções) |
| Para quem é | Quem testa página de serviço com tráfego baixo |
| Problema que resolve | Com poucas centenas de visitantes por variante, uma diferença de conversão que parece grande pode ser só ruído estatístico |
| O que verifica | P-valor, intervalo de confiança da diferença, significância no alfa escolhido, amostra mínima por variante, aviso de amostra insuficiente |
| Entrada | Visitantes e conversões das variantes de controle e de teste, nível de significância opcional (`--alfa`) |
| Saída | Relatório no terminal |
| Requisitos | Python 3.9+, só biblioteca padrão (sem `scipy`) |
| Onde roda | Localmente |
| Idioma do relatório | Português do Brasil |
| Limitações | O teste z é uma aproximação normal e não corrige para múltiplas comparações nem para checagem repetida do resultado |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Versão online | [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) |
| Como citar | Cite this repository (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [Instalação](#instalação)
- [Uso](#uso)
- [Perguntas frequentes](#perguntas-frequentes)
- [Limitações](#limitações)
- [Saiba mais](#saiba-mais)
- [Repositórios relacionados](#repositórios-relacionados)
- [Como contribuir](#como-contribuir)
- [Autor](#autor)
- [Licença](#licença)

## Contexto

Site de prestador de serviço raramente tem o volume de tráfego de um
e-commerce grande. Com poucas centenas de visitantes por variante, uma
diferença de conversão que parece grande pode não passar de ruído
estatístico. `ab-test-significance` calcula se a diferença observada é
estatisticamente significativa e, principalmente, avisa quando a amostra
atual é pequena demais para confiar no resultado. Esse é o erro mais comum
de quem interpreta teste A/B de olho.

## Instalação

Python 3.9 ou mais recente, só biblioteca padrão (usa `math`). Sem
dependência externa, não precisa de `scipy`.

```bash
git clone https://github.com/LucasFerrazSEO/ab-test-significance.git
cd ab-test-significance
```

## Uso

**1. Rode com os números do seu teste**, visitantes e conversões de cada
variante:

```bash
python ab_test_significance.py --controle-visitantes 1000 --controle-conversoes 40 \
                                 --teste-visitantes 1000 --teste-conversoes 65
```

**2. Leia o resultado.** Exemplo real de saída:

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

Repare: mesmo com resultado "estatisticamente significativo" ao nível de
5%, a ferramenta avisou que a amostra está abaixo da mínima recomendada
para aquele tamanho de efeito. Os dois números juntos é que dão o
diagnóstico completo, não um sozinho.

**3. Ajuste o nível de significância**, se o seu critério não for o padrão
de 5%:

```bash
python ab_test_significance.py --controle-visitantes 200 --controle-conversoes 8 \
                                 --teste-visitantes 210 --teste-conversoes 12 --alfa 0.10
```

## Perguntas frequentes

**ab-test-significance é realmente grátis?**
Sim, código aberto sob licença MIT.

**O que significa "estatisticamente significativo"?**
Significa que a diferença observada é improvável de ter surgido só por
acaso, ao nível de confiança escolhido. Não significa necessariamente que
o efeito é grande ou que vale a pena. Combine com o intervalo de confiança
e o contexto de negócio antes de decidir.

**Posso ficar checando o resultado todo dia até dar significativo?**
Não é recomendado (veja Limitações abaixo). "Peeking" (checar repetidas
vezes antes do fim do teste planejado) infla a chance de falso positivo,
mesmo que cada checagem individual pareça correta.

**Preciso de scipy ou outra biblioteca de estatística?**
Não. A ferramenta implementa o teste z e a função de distribuição normal
usando só o módulo `math` da biblioteca padrão.

## Limitações

O teste z de proporções é uma aproximação (assume distribuição
aproximadamente normal). Com amostra muito pequena ou taxa de conversão
muito próxima de 0% ou 100%, um teste exato (Fisher) é mais correto. Não
corrige para múltiplas comparações (testar várias métricas ao mesmo tempo
aumenta a chance de falso positivo) nem para "peeking".

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é taxa de conversão?](https://lucasferrazseo.com/glossario/taxa-de-conversao/) (verbete do glossário da Lucas Ferraz SEO): o que é taxa de conversão, como calcular por etapa do funil e qual faixa esperar por tipo de negócio.
- [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) (ferramenta on-line gratuita da Lucas Ferraz SEO): compara a conversão de duas versões no navegador e mostra se a diferença é significativa a 95%.
- [Como medir a taxa de conversão do site da sua empresa](https://lucasferrazseo.com/blog/cro/taxa-de-conversao-do-site/) (artigo do blog da Lucas Ferraz SEO): como calcular a taxa de conversão do site somando formulário, WhatsApp e ligação por página de entrada.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Relatório do GA4 com sessões e conversões vindas de assistentes de IA, pela origem real.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encontra consultas do Google Search Console divididas entre duas ou mais URLs do site.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista conferida de ferramentas de SEO gratuitas e de código aberto por tarefa, com licença e limites.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/ab-test-significance/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
