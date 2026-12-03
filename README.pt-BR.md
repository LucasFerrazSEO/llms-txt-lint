[English](README.md) · **Português (Brasil)** · [Español](README.es.md)

# llms-txt-lint

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`llms-txt-lint` é uma ferramenta de linha de comando gratuita e de código
aberto que valida a estrutura de um arquivo `llms.txt` contra a convenção
que vem se firmando como padrão do setor ([llmstxt.org](https://llmstxt.org)):
título em H1, resumo curto em blockquote, seções em H2 com listas de links
markdown. Roda localmente, só com a biblioteca padrão do Python.

Criado e mantido por [Lucas Ferraz](https://lucasferraz.com), especialista em SEO e Generative Engine Optimization no Brasil, sob a licença MIT. Para citar, use **Cite this repository** no GitHub (`CITATION.cff`).

## Resumo rápido

| | |
|---|---|
| O que é | Validador de llms.txt de linha de comando |
| Para quem é | Donos de site e desenvolvedores que publicam um arquivo llms.txt, inclusive no CI/CD |
| Problema que resolve | Os arquivos llms.txt reais variam muito porque o formato não tem uma especificação única e obrigatória |
| O que verifica | H1 na primeira linha, resumo em blockquote logo após o título, ao menos uma seção H2, formato da lista de links, links com URL vazia |
| Entrada | Arquivo llms.txt local |
| Saída | Relatório no terminal com a linha de cada problema, código de saída 1 com --strict quando há aviso |
| Requisitos | Python 3.9+, só biblioteca padrão |
| Onde roda | Localmente, sobre um arquivo já salvo |
| Idioma do relatório | Português do Brasil |
| Limitações | Confere a forma do arquivo, não se os links listados existem ou apontam para o lugar certo |
| Licença | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com), agência de SEO e GEO de Belo Horizonte que atende empresas de todo o Brasil e brasileiros com empresa em qualquer país |
| Como citar | `Cite this repository` (`CITATION.cff`) |

## Sumário

- [Resumo rápido](#resumo-rápido)
- [Contexto](#contexto)
- [O que a ferramenta verifica](#o-que-a-ferramenta-verifica)
- [Requisitos](#requisitos)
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

`llms.txt` é um arquivo na raiz do site pensado para dar a um agente de IA
um mapa direto do conteúdo, em markdown, sem o ruído de navegação e
interface de uma página HTML normal. Como o formato ainda não é uma
especificação única e obrigatória, arquivos reais divergem bastante. Esta
ferramenta confere a estrutura contra a convenção mais citada.

## O que a ferramenta verifica

1. A primeira linha não vazia é um H1 (`# Título`).
2. Existe um bloco de resumo em blockquote (`> ...`) logo depois do
   título.
3. O arquivo tem ao menos uma seção H2 (`## Nome`).
4. Itens de lista que parecem link seguem o formato
   `- [texto](url): descrição opcional`.
5. Nenhum link markdown com URL vazia.

## Requisitos

Python 3.9 ou mais recente. Só biblioteca padrão, sem dependência externa.

## Instalação

```bash
git clone https://github.com/LucasFerrazSEO/llms-txt-lint.git
cd llms-txt-lint
```

## Uso

**1. Rode contra o seu arquivo `llms.txt`.**

```bash
python llms_txt_lint.py llms.txt
```

**2. Leia o relatório.** Exemplo real, de um `llms.txt` bem formado:

```
=== llms-txt-lint: llms.txt ===
OK 3 | ATENÇÃO 0

  ok       H1 de título presente na primeira linha
  ok       bloco de resumo em blockquote presente logo após o título
  ok       1 seção/seções H2 encontrada(s)

  Estrutura dentro do padrão esperado.
```

Quando um item de lista parece link mas não bate o formato esperado, ou um
link markdown tem URL vazia, a ferramenta aponta a linha exata do
problema. A falta do blockquote de resumo aparece como alerta, sem número
de linha.

**3. Baixe o `llms.txt` de qualquer site e teste direto**, se quiser
comparar com o seu:

```bash
curl -s https://exemplo.com/llms.txt -o llms-exemplo.txt
python llms_txt_lint.py llms-exemplo.txt
```

**4. Use `--strict` em CI/CD**, para bloquear publicação de um `llms.txt`
fora do padrão. Com `--strict`, o código de saída é 1 se houver qualquer
alerta:

```bash
python llms_txt_lint.py llms.txt --strict
```

## Perguntas frequentes

**llms-txt-lint é realmente grátis?**
Sim, código aberto sob licença MIT.

**A ferramenta confirma se meus links funcionam?**
Não. Confere a forma do arquivo (sintaxe markdown, estrutura de seção),
não se os links listados existem de fato ou apontam para o lugar certo.

**Meu site precisa de um llms.txt?**
Não existe hoje uma confirmação oficial de que llms.txt afeta ranqueamento
ou citação. É uma convenção adotada por parte do setor como sinalização
adicional, não uma exigência documentada por nenhum provedor de IA.

## Limitações

Confere a forma do arquivo, não se os links listados existem de fato ou
apontam para o lugar certo. O padrão llms.txt não é uma especificação
formal única em 2026. Esta ferramenta segue a convenção mais citada, que
pode mudar.

## Saiba mais

Estas páginas explicam o assunto com mais profundidade.

- [O que é llms.txt?](https://lucasferrazseo.com/glossario/llms-txt/) (verbete do glossário da Lucas Ferraz SEO): o que é o arquivo e se vale a pena ter um.
- [O llms.txt funciona? O que os dados de 2026 mostram](https://lucasferraz.com/blog/llms-txt-funciona-dados-2026/) (artigo no lucasferraz.com): o que os dados de 2026 mostram sobre o llms.txt na prática.
- [Gerador de llms.txt](https://lucasferrazseo.com/ferramentas/gerador-de-llms-txt/) (ferramenta on-line gratuita da Lucas Ferraz SEO): monta um llms.txt no navegador, pronto para validar com esta CLI.

## Repositórios relacionados

Outros repositórios de código aberto do mesmo autor:

- [page-to-ai-markdown](https://github.com/LucasFerrazSEO/page-to-ai-markdown): CLI que transforma uma URL no markdown limpo que um crawler de IA lê sem JavaScript.
- [ai-bots-list](https://github.com/LucasFerrazSEO/ai-bots-list): Lista versionada de crawlers de IA (busca e treinamento) com verificador de robots.txt.
- [ai-readiness-check](https://github.com/LucasFerrazSEO/ai-readiness-check): CLI que pontua a prontidão técnica de um site para a busca com IA (llms.txt, bots de IA no robots.txt, schema de entidade).
- [geo-lint-action](https://github.com/LucasFerrazSEO/geo-lint-action): GitHub Action que roda verificações de GEO de código aberto nos pull requests.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI que aponta o que impede um trecho de ser citado pela busca com IA.

## Como contribuir

Relatos de erro e sugestões são bem-vindos pelas [Issues do GitHub](https://github.com/LucasFerrazSEO/llms-txt-lint/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) é especialista em SEO, criação de sites e Generative Engine Optimization e fundador da [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
