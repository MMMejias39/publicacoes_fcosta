# publicacoes_fcosta

Repositório da skill **fcosta** — regras de criação e apresentação de conteúdo técnico para agentes de código.

## O que a skill cobre

- **Deck** 16:9 para reunião ou evento: capa, visão geral, linha do tempo, um slide por atividade, galerias, lições e encerramento.
- **Artigo** para periódico: título bilíngue, resumo/abstract, seções numeradas, figuras e tabelas com fonte, referências ABNT e apêndice.
- **Relatório técnico**: capa, ficha técnica, resumo, sumário com páginas reais, seções, referências e apêndice.
- **Vídeo vertical** 9:16: duração, enquadramento, áudio, legendas e licenciamento de trilha.

## Estrutura

```
skills/fcosta/
├── SKILL.md                      # decisão do entregável, regras e pipeline
├── LICENSE                       # MIT (viaja com a pasta)
└── references/
    ├── editorial.md              # especificações de deck, artigo, relatório e imagens
    ├── redacao-tecnica.md        # convenções de LaTeX: equações, figuras, referências
    └── qa-entregaveis.md         # checklist e catálogo sintoma → causa → correção
```

## Princípios

- **Autoria coletiva**: documentos institucionais não levam nome pessoal sem pedido explícito; declarações no plural.
- **Imagens com critério**: densidade mínima, sem cortar pessoas ou texto, crédito em toda figura e PNG em documentos.
- **Numeração consistente**: seções, figuras, tabelas e apêndices; referência no texto antes da figura; sumário com páginas reais.
- **Entrega verificada**: DOCX e PDF com a mesma numeração; renderização de todas as páginas; metadados preenchidos.
- **Sem dados de acervo**: a skill contém regras, não inventário de arquivos, mídia ou informação pessoal.

## Instalação

Copie a pasta para o diretório de skills do seu agente e abra uma nova sessão:

```bash
cp -r skills/fcosta ~/.dsh/skills/        # DeepSeek Harness
# ou
cp -r skills/fcosta .claude/skills/       # Claude Code
```

## Uso

Exemplos de pedido que acionam a skill:

- “Monte o deck de atividades em 16:9, com três fotos por atividade.”
- “Formate este relatório técnico com capa, ficha técnica e sumário paginado.”
- “Revise o artigo: numeração, figuras, referências ABNT e metadados.”
- “Faça o QA do DOCX e do PDF antes da entrega.”

## Manutenção

- `SKILL.md` concentra decisões e regras gerais.
- `references/editorial.md` detalha especificações por formato.
- `references/qa-entregaveis.md` concentra o checklist e as falhas conhecidas.
- `references/redacao-tecnica.md` é adaptado de `skills_gratis` (MIT), com commit de origem fixado no próprio arquivo.
- Alterações devem ser commitadas com mensagem descritiva e enviadas para `main`; versões em `CHANGELOG.md`.

## Requisitos

- Python 3.10+ com `python-docx`, `python-pptx` e `pillow` em venv.
- LaTeX (`latexmk`/`pdflatex`) e poppler (`pdftoppm`, `pdfinfo`).
- LibreOffice (`soffice`) para DOCX → PDF.
- `ffmpeg`/`ffprobe` para vídeo.

## Setup

```bash
python3 -m venv .venv
.venv/bin/pip install python-docx python-pptx pillow
```

## Contrato dos builders

Os builders são scripts locais versionados com o entregável, com entrada e saída explícitas:

- `build_docx.py`: lê `<fonte>.tex` (e figuras) e grava o DOCX do artigo.
- `build_relatorio.py`: lê a fonte e grava o DOCX do relatório.
- `build_deck.py`: lê o conteúdo do deck e grava o PPTX.

Se o builder não existir, reconstrua-o antes de editar o DOCX/PPTX à mão.

## Licença

MIT — ver [`LICENSE`](LICENSE).

## Créditos

As convenções de redação técnica em LaTeX foram adaptadas de **redacao-tecnica**, do repositório [MMMejias39/skills_gratis](https://github.com/MMMejias39/skills_gratis), sob licença MIT.
