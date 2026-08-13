# Lacan — Uma leitura por conceitos

Volume I de *Teoria Psicanalítica — Estudo Sistemático*.

## Estrutura

```
book/
  metadata.yaml          metadados EPUB (título, série, idioma, direitos)
  00-abertura.md         nota de método e convenções
  01-bloco-i.md          Imaginário e constituição do eu
  02-bloco-ii.md         Simbólico
  ...                    um arquivo por bloco, prefixo numérico define a ordem
  98-indice-termos.md    GERADO — não editar à mão
  99-glossario.md        os 34 termos, com links bidirecionais
  termos.yaml            remissivas: sinônimos e formas em francês → âncora
assets/
  css/epub.css           folha de estilo do EPUB
  img/svg/               fonte dos diagramas
  img/png/               versão embarcada, 2x
build/
  build.sh               compila
  gerar-indice.py        regenera o índice remissivo
dist/
  lacan.epub             saída
```

## Compilar

```bash
bash build/build.sh
```

Requer `pandoc` (≥ 3.0) e `python3`. Saída em `dist/lacan.epub`.

**Kindle** — enviar o `.epub` por Send to Kindle (e-mail ou app). A Amazon converte para KFX; a busca e o sumário sobrevivem à conversão.
**iPhone** — abrir o `.epub` direto no Apple Books, ou no app Kindle após o envio.

## Convenções de escrita

Estas convenções são o que mantém o livro compilável e o índice funcional. Vale segui-las mesmo em rascunho.

### Âncora de conceito

Todo conceito recebe um título com id explícito, prefixo `c-`, sem acento:

```markdown
## O estádio do espelho {#c-estadio-do-espelho}
```

É o alvo do índice remissivo. Sem isso o conceito não é indexável.

### Blocos estruturais

```markdown
::: {.terreno}
Terreno firme. / Terreno reconstruído a partir de comentadores.
:::

::: {.datacao}
Advertência cronológica.
:::

::: {.eop-block}
Aproximação em linguagem corrente, seguida de alegoria.
:::

::: {.nota-leandro}
Intervenção atribuída.
:::
```

Os rótulos ("Terreno —", "Datação —", "Em outras palavras —", "L. —") são inseridos pela CSS. Não escrevê-los no texto.

### Citação

Três blocos em sequência, sempre nesta ordem:

```markdown
::: {.cit-fr lang=fr}
«texto original»
:::

::: {.cit-trad}
"tradução"
:::

::: {.cit-ref}
*Écrits*, Seuil, 1966, p. 94
:::
```

Quando a localização exata não for conhecida, o bloco `.cit-ref` diz isso explicitamente em vez de trazer uma referência aproximada.

### Termos bilingues

O francês entra **no corpo do texto**, não em atributo — atributos não são alcançados pela busca do Kindle. Itálico para o termo francês, redondo para o português.

### Remissivas

`book/termos.yaml`, uma por linha:

```yaml
moi: c-estadio-do-espelho
lalangue: c-lalangue
alíngua: c-lalangue
```

O gerador avisa no terminal se uma remissiva aponta para âncora inexistente.

## Restrições do formato

Coisas que **não** funcionam num EPUB refluível e que não adianta tentar:

- Número de página. Não existe. Índice remissivo é por âncora e link.
- Margem lateral. As intervenções atribuídas são blocos recuados, não notas de margem.
- Cor como único portador de significado. O modo escuro do Kindle destrói isso.
- Fontes embarcadas e layout fixo. O leitor sobrescreve.
- SVG. Suporte irregular no KFX — os diagramas vão como PNG a 2x, com o SVG guardado como fonte editável.

## Nota sobre direitos

O livro contém citação direta de obra sob direito autoral (Lacan; traduções Seuil e Zahar). As citações são curtas e localizadas, em função de comentário. O objeto é de uso pessoal.
