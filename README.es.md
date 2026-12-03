[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# llms-txt-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`llms-txt-lint` es una herramienta de línea de comandos gratuita y de código
abierto que valida la estructura de un archivo `llms.txt` según la convención
que se está convirtiendo en el estándar de la industria
([llmstxt.org](https://llmstxt.org)): un título H1, un resumen breve en un
blockquote y secciones H2 con listas de enlaces en markdown. Se ejecuta
localmente y usa solo la biblioteca estándar de Python.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Validador de llms.txt de línea de comandos |
| Para quién es | Propietarios de sitios y desarrolladores que publican un archivo llms.txt, también en CI/CD |
| Problema que resuelve | Los archivos llms.txt reales varían mucho porque el formato no tiene una especificación única y obligatoria |
| Qué verifica | H1 en la primera línea, resumen en blockquote justo después del título, al menos una sección H2, formato de la lista de enlaces, enlaces con URL vacía |
| Entrada | Archivo llms.txt local |
| Salida | Informe en la terminal con la línea de cada problema, código de salida 1 con --strict cuando hay advertencias |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, sobre un archivo ya guardado |
| Idioma del informe | Portugués de Brasil |
| Limitaciones | Verifica la forma del archivo, no si los enlaces listados existen o apuntan al lugar correcto |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Qué verifica](#qué-verifica)
- [Requisitos](#requisitos)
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

`llms.txt` es un archivo en la raíz del sitio pensado para darle a un agente
de IA un mapa directo del contenido, en markdown, sin el ruido de navegación
e interfaz de una página HTML normal. El formato todavía no es una
especificación única y obligatoria, por lo que los archivos reales varían
mucho. Esta herramienta verifica la estructura según la convención más
citada.

## Qué verifica

1. La primera línea no vacía es un H1 (`# Title`).
2. Un bloque de resumen en blockquote (`> ...`) aparece justo después del título.
3. El archivo tiene al menos una sección H2 (`## Name`).
4. Los elementos de lista que parecen enlaces siguen el formato
   `- [text](url): optional description`.
5. Ningún enlace markdown tiene la URL vacía.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/llms-txt-lint.git
cd llms-txt-lint
```

## Uso

La herramienta imprime su informe en portugués de Brasil.

**1. Ejecútala sobre tu archivo `llms.txt`.**

```bash
python llms_txt_lint.py llms.txt
```

**2. Lee el informe.** Salida real de ejemplo de un `llms.txt` bien formado:

```
=== llms-txt-lint: llms.txt ===
OK 3 | ATENÇÃO 0

  ok       H1 de título presente na primeira linha
  ok       bloco de resumo em blockquote presente logo após o título
  ok       1 seção/seções H2 encontrada(s)

  Estrutura dentro do padrão esperado.
```

Cuando un elemento de lista parece un enlace pero no coincide con el formato
esperado, o un enlace markdown tiene la URL vacía, la herramienta indica la
línea exacta. La ausencia del blockquote de resumen se informa como
advertencia, sin número de línea.

**3. Descarga el `llms.txt` de cualquier sitio y pruébalo**, si quieres
compararlo con el tuyo:

```bash
curl -s https://exemplo.com/llms.txt -o llms-exemplo.txt
python llms_txt_lint.py llms-exemplo.txt
```

**4. Usa `--strict` en CI/CD** para bloquear la publicación de un `llms.txt`
que no siga la convención. Con `--strict`, el código de salida es 1 si hay
alguna advertencia:

```bash
python llms_txt_lint.py llms.txt --strict
```

## Preguntas frecuentes

**¿llms-txt-lint es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿La herramienta confirma que mis enlaces funcionan?**
No. Verifica la forma del archivo (sintaxis markdown, estructura de
secciones), no si los enlaces listados existen o apuntan al lugar correcto.

**¿Mi sitio necesita un llms.txt?**
Hoy no hay confirmación oficial de que llms.txt influya en el posicionamiento
ni en las citas. Es una convención adoptada por parte de la industria como
señal adicional, no un requisito documentado por ningún proveedor de IA.

## Limitaciones

Verifica la forma del archivo, no si los enlaces listados existen o apuntan
al lugar correcto. El estándar llms.txt no es una especificación formal única
en 2026. Esta herramienta sigue la convención más citada, que puede cambiar.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [O que é llms.txt?](https://lucasferrazseo.com/glossario/llms-txt/) (entrada del glosario de Lucas Ferraz SEO): qué es el archivo y si vale la pena tenerlo.
- [O llms.txt funciona? O que os dados de 2026 mostram](https://lucasferraz.com/blog/llms-txt-funciona-dados-2026/) (artículo en lucasferraz.com): lo que muestran los datos de 2026 sobre llms.txt en la práctica.
- [Gerador de llms.txt](https://lucasferrazseo.com/ferramentas/gerador-de-llms-txt/) (herramienta en línea gratuita de Lucas Ferraz SEO): arma un llms.txt en el navegador, listo para validar con esta CLI.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que convierte una URL en el markdown limpio que un crawler de IA lee sin JavaScript.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (búsqueda y entrenamiento) con verificador de robots.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que puntúa la preparación técnica de un sitio para la búsqueda con IA (llms.txt, bots de IA en robots.txt, schema de entidad).
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que ejecuta verificaciones de GEO de código abierto en los pull requests.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI que señala lo que impide que un fragmento sea citado por la búsqueda con IA.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/llms-txt-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).
