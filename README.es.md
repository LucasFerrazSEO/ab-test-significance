[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# ab-test-significance

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`ab-test-significance` es una calculadora gratuita y de código abierto de la
significancia estadística de una prueba A/B de dos proporciones (prueba z).
Informa el p-valor, el intervalo de confianza de la diferencia y una
advertencia cuando la muestra es demasiado pequeña. Está pensada para quien
prueba páginas de servicio con poco tráfico, donde "3 conversiones más" no
significa nada por sí solo. Se ejecuta localmente y usa solo la biblioteca
estándar de Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Calculadora de significancia de pruebas A/B en línea de comandos (prueba z de dos proporciones) |
| Para quién es | Quien prueba páginas de servicio con poco tráfico |
| Problema que resuelve | Con unos pocos cientos de visitantes por variante, una diferencia de conversión que parece grande puede ser solo ruido estadístico |
| Qué verifica | P-valor, intervalo de confianza de la diferencia, significancia al alfa elegido, muestra mínima por variante, advertencia de muestra insuficiente |
| Entrada | Visitantes y conversiones de las variantes de control y de prueba, nivel de significancia opcional (`--alfa`) |
| Salida | Informe en la terminal |
| Requisitos | Python 3.9+, solo biblioteca estándar (sin `scipy`) |
| Dónde se ejecuta | Localmente |
| Idioma del informe | Portugués de Brasil |
| Limitaciones | La prueba z es una aproximación normal y no corrige las comparaciones múltiples ni la revisión repetida del resultado |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Versión en línea | [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) (en portugués de Brasil) |
| Cómo citar | Cite this repository (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

Los sitios web de prestadores de servicios rara vez reciben el tráfico de una
gran tienda en línea. Con unos pocos cientos de visitantes por variante, una
diferencia de conversión que parece grande puede no ser más que ruido
estadístico. `ab-test-significance` calcula si la diferencia observada es
estadísticamente significativa y, sobre todo, avisa cuando la muestra actual
es demasiado pequeña para confiar en el resultado. Ese es el error más común
cuando se lee una prueba A/B a ojo.

## Instalación

Python 3.9 o superior, solo biblioteca estándar (usa `math`). Sin
dependencias externas, no hace falta `scipy`.

```bash
git clone https://github.com/LucasFerrazSEO/ab-test-significance.git
cd ab-test-significance
```

## Uso

**1. Ejecútela con los números de su prueba**, visitantes y conversiones de
cada variante:

```bash
python ab_test_significance.py --controle-visitantes 1000 --controle-conversoes 40 \
                                 --teste-visitantes 1000 --teste-conversoes 65
```

**2. Lea el resultado.** Ejemplo de salida real. La herramienta imprime el
informe en portugués de Brasil.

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

Observe que, incluso con un resultado "estadísticamente significativo" al
nivel del 5%, la herramienta advierte que la muestra está por debajo del
mínimo recomendado para ese tamaño de efecto. Los dos números juntos dan el
diagnóstico completo, no uno solo.

**3. Cambie el nivel de significancia** si su umbral no es el 5% por
defecto:

```bash
python ab_test_significance.py --controle-visitantes 200 --controle-conversoes 8 \
                                 --teste-visitantes 210 --teste-conversoes 12 --alfa 0.10
```

## Preguntas frecuentes

**¿ab-test-significance es realmente gratuito?**
Sí. Es de código abierto bajo la licencia MIT.

**¿Qué significa "estadísticamente significativo"?**
Significa que es poco probable que la diferencia observada haya ocurrido solo
por azar, al nivel de confianza elegido. No significa necesariamente que el
efecto sea grande o que valga la pena actuar. Combínelo con el intervalo de
confianza y el contexto del negocio antes de decidir.

**¿Puedo revisar el resultado todos los días hasta que sea significativo?**
No se recomienda (vea Limitaciones más abajo). El "peeking", revisar
repetidamente antes del final previsto de la prueba, aumenta la probabilidad
de un falso positivo, aunque cada revisión individual parezca correcta.

**¿Necesito scipy u otra biblioteca de estadística?**
No. La herramienta implementa la prueba z y la función de distribución normal
usando solo el módulo `math` de la biblioteca estándar.

## Limitaciones

La prueba z de dos proporciones es una aproximación (supone una distribución
aproximadamente normal). Con una muestra muy pequeña, o una tasa de
conversión muy cercana al 0% o al 100%, una prueba exacta (Fisher) es más
precisa. No corrige comparaciones múltiples (probar varias métricas a la vez
aumenta la probabilidad de un falso positivo) ni el peeking.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é taxa de conversão?](https://lucasferrazseo.com/glossario/taxa-de-conversao/) (entrada del glosario de Lucas Ferraz SEO): qué es la tasa de conversión, cómo calcularla por etapa del embudo y qué rango esperar por tipo de negocio.
- [Calculadora de teste AB](https://lucasferrazseo.com/ferramentas/calculadora-de-teste-ab/) (herramienta en línea gratuita de Lucas Ferraz SEO): compara la conversión de dos versiones en el navegador y muestra si la diferencia es significativa al 95%.
- [Como medir a taxa de conversão do site da sua empresa](https://lucasferrazseo.com/blog/cro/taxa-de-conversao-do-site/) (artículo del blog de Lucas Ferraz SEO): cómo calcular la tasa de conversión del sitio sumando formulario, WhatsApp y llamadas por página de entrada.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Informe de GA4 con sesiones y conversiones que llegan desde asistentes de IA, por la fuente real.
- [gsc-cannibalization-finder](https://github.com/LucasFerrazSEO/gsc-cannibalization-finder): Encuentra consultas de Google Search Console repartidas entre dos o más URL del sitio.
- [free-open-source-seo-tools](https://github.com/LucasFerrazSEO/free-open-source-seo-tools): Lista verificada de herramientas de SEO gratuitas y de código abierto por tarea, con licencia y límites.

## Cómo contribuir

Los informes de errores y las sugerencias son bienvenidos en [GitHub Issues](https://github.com/LucasFerrazSEO/ab-test-significance/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Vea [LICENSE](LICENSE).
