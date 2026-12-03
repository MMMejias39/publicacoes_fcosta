---
name: fcosta
description: "Regras de criação e apresentação de conteúdo técnico: decks, artigos, relatórios e vídeo vertical — estrutura, autoria coletiva, política de imagens, numeração, referências e QA de DOCX/PDF/PPTX/vídeo."
whenToUse: "Antes de criar ou revisar deck, artigo, relatório ou vídeo técnico; ao definir estrutura, imagens, numeração, citações, metadados ou checklist de entrega."
---

# Criação e apresentação de conteúdo técnico

## Escopo

Quatro formatos, com regras próprias: **deck** (apresentação), **artigo** (periódico), **relatório técnico** (documento institucional) e **vídeo vertical** (peça curta). Não há app nem CI: a produção usa scripts locais (`ffmpeg`, `python-pptx`, `python-docx`, LaTeX), mantidos junto do entregável.

Convenções detalhadas: `references/editorial.md`. QA e catálogo de falhas: `references/qa-entregaveis.md`.

## Decidir o entregável

| Pedido | Formato | Estrutura mínima |
|---|---|---|
| Apresentar em reunião/evento | PPTX 16:9 | capa, visão geral, linha do tempo, um slide por atividade, galerias, lições, encerramento |
| Publicar em revista | Artigo (PDF/DOCX) | título PT/EN, autoria, resumo/abstract, palavras-chave, seções numeradas, figuras/tabelas com fonte, referências ABNT, apêndice |
| Registrar atividades internamente | Relatório técnico (DOCX/PDF) | capa, ficha técnica, resumo, **sumário com páginas**, seções numeradas, figuras/tabelas, referências, apêndices |
| Peça curta em vídeo | MP4 9:16 | 60 s, fecho nos 20–30 s finais, legendas legíveis, trilha licenciada |

- **Artigo ≠ relatório.** Artigo é para submissão externa (revisão por pares, abstract, linguagem de periódico). Relatório é documento institucional (ficha técnica, sumário, aprovação).
- Na dúvida, pergunte o formato antes de produzir; converter um no outro sem pedido é erro.
- O deck não substitui o documento: são artefatos independentes, com numeração e fontes próprias.
- Entregável em Word: o DOCX é o editável; o PDF é a prova de layout. Gere os dois e confira a paginação.

## Autoria e crédito

- Documentos institucionais têm **autoria coletiva** (equipe, divisão ou organização), nunca o nome de uma pessoa sem pedido explícito.
- Não coloque nome pessoal na capa, nos metadados do PDF/DOCX, nas declarações ou no campo “autor correspondente”.
- Declarações no plural (“os autores declaram”); contribuições descritas como concepção coletiva.
- Toda imagem com crédito: acervo institucional, autor e licença CC, ou fonte indicada. Sem fonte, não entra.

## Estrutura e numeração

- Seções numeradas (1, 2, 3…), subseções (4.1…), figuras (Figura 1…), tabelas (Tabela 1…), apêndices (A).
- Referencie figuras/tabelas no texto **antes** de aparecerem (“A Figura 3 registra…”), nunca “a figura abaixo”.
- Ao inserir figura/tabela no meio, a numeração seguinte muda: use referências automáticas ou recalcule o mapa; não hardcode.
- Sumário com **páginas reais**, nunca “—” ou campo de TOC não atualizado.
- Cabeçalho: identificação do documento à esquerda, instituição/ano à direita. Rodapé: “p. X de Y”. Capa sem cabeçalho/rodapé.
- Apêndice começa em página nova; legenda e tabela não se separam.

## Imagens e figuras

- **Densidade é requisito de qualidade**: deck com 3 fotos por atividade (1 grande + 2 menores) e galerias de 6; documento com ≥ 10 figuras, incluindo compostas. Exceção: acervo só de pôster/tela admite 1–2 imagens bem enquadradas.
- **Nunca cortar pessoas nem texto**: pôsteres, banners e telas entram inteiros (contain com fundo desfocado); fotos de grupo não perdem rostos nas bordas.
- Capturas de tela: recortar a moldura/UI antes de usar; não publicar interface visível.
- **DOCX e PDF: PNG sem perdas.** JPEG reescalado pode criar linhas brancas horizontais; converter para PNG e inserir em tamanho fixo.
- Figura/tabela sempre com número, legenda e fonte.

## Vídeo vertical

- 1080×1920, 30 fps, H.264; alvo de 60 s, com o fecho ocupando os 20–30 s finais.
- Áudio: reduzir ruído antes de normalizar (`highpass` → denoise → `loudnorm`); voz à frente da trilha, ducking sob as falas.
- Só trilha com licença verificada; crédito nos comentários/descrição.
- Legendas legíveis, sem cobrir rostos ou texto de apoio.

## Pipeline

- **Artigo**: `.tex` → PDF (`latexmk -pdf -interaction=nonstopmode -halt-on-error <arquivo>.tex`); `.tex` → DOCX (builder). Nunca converter o DOCX do artigo em PDF.
- **Relatório**: fonte → DOCX (builder) → PDF (conversor de escritório). Sumário em duas passagens: DOCX → PDF → páginas reais → regravar → converter.
- **Deck**: `python-pptx` via builder; recalcular `n`/`total` ao inserir slides.
- Builders versionados junto do entregável; o DOCX não é editado à mão.

## QA antes de entregar

Checklist completo em `references/qa-entregaveis.md`. Mínimo:

1. Reabrir o DOCX: títulos, figuras, tabelas, notas e metadados (incluindo `comments`/datas).
2. Converter em PDF e renderizar todas as páginas; procurar tabela cortada, figura órfã, legenda separada, cabeçalho colidindo.
3. Conferir sumário contra o PDF e paridade de figuras/tabelas DOCX ↔ PDF.
4. PDF LaTeX: nenhum overfull **novo** em relação ao baseline, 0 referências indefinidas, bookmarks corretos.
5. PPTX: contagem de slides, rodapé e foto em cada slide de atividade.

## Referências

| Arquivo | Leia quando |
|---|---|
| references/redacao-tecnica.md | Antes de escrever/editar prosa, equação, figura ou tabela em LaTeX longo |
| references/editorial.md | Especificações de deck, artigo, relatório, fotos, sumário, tabelas, metadados e pipeline |
| references/qa-entregaveis.md | Antes de declarar pronto: checklist e catálogo sintoma → causa → correção |

## Créditos

As convenções de redação técnica em LaTeX foram adaptadas de **redacao-tecnica**, de [MMMejias39/skills_gratis](https://github.com/MMMejias39/skills_gratis), sob licença MIT. Esta skill é distribuída sob MIT — o texto está em `LICENSE`, na própria pasta da skill.
