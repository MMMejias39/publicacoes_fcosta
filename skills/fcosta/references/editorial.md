# editorial — especificações de criação e apresentação

Regras de forma, sem vínculo com acervo, pessoas ou organizações específicas.

## 1. Deck (PPTX 16:9)

- **Tamanho/paleta**: 13,333 × 7,5 in; duas cores institucionais + acento; Calibri (Carlito é metricamente compatível quando Calibri não está instalada); fundo claro.
- **Sequência**: capa com imagem → visão geral com números → linha do tempo → um slide por atividade → galerias → lições transversais → encerramento.
- **Slide de atividade**: etiqueta “Atividade NN · mês/ano”; título curto (≤ 2 linhas); uma frase de abertura; **3 bullets** de até ~90 caracteres; rodapé com parceiro/link.
- **Fotos por atividade**: 1 grande (5,0 × 3,1 in) + 2 pequenas (2,45 × 2,32 in). Atividade com uma única imagem usa foto grande inteira (5,0 × 5,55 in).
- **Galerias**: 2 slides de 6 fotos (grade 3 × 2) para o material que não coube.
- **Pôsteres/telas**: *contain* com fundo desfocado, nunca recorte que coma texto.
- **Rodapé**: `NN / total` conferido depois de inserir/remover slides.

## 2. Artigo para periódico

- **Folha de rosto**: área e tipo, título em português e inglês, autoria, afiliação, correspondência, data de submissão.
- **Resumo/abstract** de 150–250 palavras; palavras-chave/keywords (4–6).
- **Periódico-alvo**: confirmar template, limite de páginas, idioma e sistema de submissão; volume, número, DOI e ISSN são atribuídos pela editoria — não invente.
- **Seções**: introdução; contexto e referencial; metodologia; atividades (subseções por formato); resultados e discussão; considerações finais; agradecimentos; referências; apêndice.
- **Figuras**: ≥ 10, com legendas numeradas e fonte; pares do mesmo eixo em figura composta (a)/(b).
- **Tabelas**: `booktabs` no LaTeX; no DOCX, bordas superior/inferior e cabeçalho em negrito.
- **Referências**: ABNT autor-data; cada URL/edição verificada antes de entrar; não citar norma sem edição confirmada.
- **Metadados**: título, autor coletivo, assunto, palavras-chave, idioma `pt-BR`.

## 3. Relatório técnico

- **Capa**: instituição, tipo (“RELATÓRIO TÉCNICO”), título, subtítulo, autoria coletiva, local e ano. Sem cabeçalho/rodapé.
- **Ficha técnica**: título, nº do relatório, versão, data, elaboração, instituição, abrangência, classificação. Número e versão são definidos com o solicitante.
- **Resumo e palavras-chave** (sem abstract, salvo pedido).
- **Sumário com páginas reais** (ver §5).
- **Corpo**: 1 Introdução · 2 Contexto · 3 Metodologia · 4 Atividades · 5 Resultados e discussão · 6 Considerações finais · Agradecimentos · Lista de abreviaturas · Referências · Apêndice A.
- **Cabeçalho**: identificação do relatório à esquerda, instituição à direita; **rodapé** “p. X de Y”.
- **Linguagem**: “este relatório”, “os autores”; não usar “artigo”, “submissão”, “abstract” nem declaração de conflito de interesse de periódico.
- **Apêndice**: começa em página nova; tabela e fonte juntas.

## 4. Política de imagens

- **Densidade mínima**: deck com 3 fotos por atividade + galerias; documento com ≥ 10 figuras (≈ 13 fotos, contando compostas), quando o acervo permitir. Acervo só de pôster/tela admite 1–2 imagens inteiras e legíveis.
- **Seleção**: pessoas e ambiente antes de telas; capturas só quando o conteúdo for a evidência.
- **Enquadramento**: *cover* só para cenas; grupos, pôsteres, banners e telas usam *contain* com fundo desfocado.
- **Capturas de redes/UI**: recortar a moldura (setas, barras, indicador de carrossel) antes de usar.
- **Formato em documento**: PNG sem perdas, em tamanho fixo. JPEG reescalado pode criar linhas brancas horizontais.
- **Crédito**: toda figura com fonte (“acervo institucional”, autor e licença CC, ou fonte indicada).

## 5. Sumário paginado (duas passagens)

1. Gerar o DOCX com o sumário e páginas provisórias (`—`), uma linha por título.
2. Converter em PDF e localizar a página de cada título com `pdftotext` página a página.
3. Regravar o DOCX com os números encontrados (mesma quantidade de linhas = layout estável).
4. Converter de novo e conferir 3–4 entradas contra o PDF.

Campo TOC do Word sem atualização não serve como entrega.

## 6. Tabelas e figuras no DOCX

- **Larguras fixas** por tabela; `autofit = False`; soma ≤ largura útil (A4 com margens 2,7 cm → 15,6 cm).
- **Não partir linha**: `cantSplit` em cada linha + `keep_with_next` nas células, exceto a última linha.
- **Legenda acima da tabela**, fonte abaixo; na figura: imagem → legenda → fonte, com `keep_with_next`.
- **Larguras de figura** em categorias fixas (ex.: 14 cm composta, 10,2 cm simples, 8,6 cm retrato/pôster).
- **Numeração automática**: inserir figura/tabela no meio renumera as seguintes; em LaTeX use `\label`/`\ref`; no DOCX recalcule o mapa.
- **Tabela de siglas** fora de ambiente de tabela no LaTeX também precisa de tratamento próprio no parser do DOCX.

## 7. Metadados e autoria

- Autor coletivo em capa, DOCX (`core_properties.author`) e PDF (`pdfauthor`).
- Nunca deduzir autoria de quem escreveu o texto-base.
- **Paridade DOCX ↔ PDF**: mesmo título, autor, assunto e palavras-chave. Apagar `comments` default (“generated by python-docx”), ajustar `created`/`modified`/`last_modified_by`.
- Título/assunto/palavras-chave acentuados; no LaTeX, escapes (`\~ao`, `\'e`).

## 8. Pipeline e comandos

A **pasta do entregável** é a que contém o `.tex`/fonte e os `build_*.py`; se não estiver no projeto, peça o caminho ou localize com `find`.

1. **Artigo**
   - PDF: `latexmk -pdf -interaction=nonstopmode -halt-on-error <arquivo>.tex` (o `latexmk` resolve as passagens; não fixe “3 passes”).
   - DOCX: builder que lê o `.tex` — `cd <pasta> && .venv/bin/python build_docx.py`.
   - Nunca converter o DOCX do artigo em PDF.
2. **Relatório**
   - DOCX: `cd <pasta> && .venv/bin/python build_relatorio.py`.
   - PDF: `soffice --headless --convert-to pdf --outdir . <arquivo>.docx` (ou o conversor de escritório do ambiente). O PDF nasce do DOCX.
   - Sumário em duas passagens (§5).
3. **Deck**: `cd <pasta> && ~/.venvs/presenter/bin/python build_deck.py`; recalcular `n`/`total`.
4. Mudou o `.tex`? Regerar PDF + DOCX do artigo; mudou o relatório? Regerar DOCX + PDF e refazer o sumário.
5. Builders versionados junto do entregável; o DOCX não é editado à mão. O venv precisa de `python-docx` e `pillow`.
