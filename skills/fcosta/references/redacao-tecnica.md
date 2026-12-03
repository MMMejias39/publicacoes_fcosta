# redação técnica (LaTeX) — regras complementares

Baseado em **redacao-tecnica** de [MMMejias39/skills_gratis](https://github.com/MMMejias39/skills_gratis), commit `45b50f6`, sob licença MIT — adaptado para esta skill. Cobre prosa e equacionamento em documentos longos e numerados; compilação/render ficam no checklist.

## 1. Equações

- Toda equação numerada em `\begin{equation}\label{eq:<prefixo>}...\end{equation}` — nunca solta em `$...$`/`$$...$$`; sem linha em branco dentro do ambiente.
- Prefixo de label estável e documentado (ex.: `eq:c<capítulo>-<n>` com `\numberwithin`); preserve labels existentes.
- **Cada equação cita `\eqref{}` de si mesma no parágrafo anterior**; explicar o conceito sem o número não basta.
- Equação nova entra ao fim do capítulo/subseção — no meio, renumera em cascata todos os labels seguintes.
- Referência sempre por `\eqref{}`, nunca “Equação 9.6” hardcoded; encadeie com vírgulas (`Eqs.~\eqref{a}, \eqref{b}`).
- Antes de símbolo novo, cheque colisão na nomenclatura; significado distinto só em contextos disjuntos, com nota explícita.

## 2. Figuras e tabelas

- `\label{fig:...}`/`\label{tab:...}` referenciados por `Figura~\ref{}`/`Tabela~\ref{}` **antes** de aparecerem.
- `\caption[curta]{longa}` quando houver lista de figuras/tabelas.
- Tabela em `booktabs` (`\toprule`/`\midrule`/`\bottomrule`), sem `\hline` nem barras verticais; texto largo em `>{\raggedright\arraybackslash}p{Xcm}`.
- Largura de figura em 2–4 categorias por tipo (gráfico, diagrama, composta, retrato), não ad-hoc.
- Float com `[htbp]`, nunca só `[h]`.
- Imagem de terceiros só com licença livre verificada na página real, com autor/fonte/licença no `\caption{}`.
- Figura nova só entra depois de vista no render.

## 3. Prosa e estrutura

- Aspas tipográficas do idioma (dois acentos graves abrem, dois apóstrofos fecham), exceto em `verbatim`; confira se `babel` trata `"` como shorthand.
- Termo estrangeiro recorrente ou acrônimo novo no `\hyphenation{}`; primeira ocorrência com o original e glossário.
- Regra do projeto sobre marca de autoria/ferramenta é documentada e sem exceção.
- Padronize abertura de capítulo em página nova; documente exceções.
- Título longo pode colidir com cabeçalho (`fancyhdr`) sem aviso: use `\markboth{<curta>}{}`.
- Seção não numerada também precisa de `\markboth{}{}`.
- Seção de fechamento por capítulo mantém o mesmo formato em todos.

## 4. Veracidade de referências

- Nenhuma referência nova sem verificação em fonte real (editora, DOI, edição de norma); nunca de memória ou de LLM anterior.
- Norma citada só como texto segue o mesmo rigor de edição/emenda.
- Referência já validada no projeto: copie a chave verbatim.
- Todo dado factual tem fonte rastreável; sem fonte, marque como estimativa.

## 5. Exercícios e prosa didática

1. Toda ferramenta usada na resolução está no enunciado ou foi ensinada no capítulo.
2. Entregue o que foi pedido; aproximação só como comentário depois da resposta exata.
3. Enunciado sem redundância/ambiguidade; cada grandeza uma vez, com o tipo certo.
4. Toda conta refeita à mão.
5. A conclusão decorre do calculado.
6. A resolução não contradiz a prosa do capítulo.

## 6. Antes de declarar pronto

- Compilar até estabilizar (`latexmk`), 0 erros, 0 referências indefinidas, 0 labels duplicados.
- Nenhum overfull **novo** em relação ao baseline documentado.
- Renderizar as páginas e inspecionar cabeçalho, tabela, figura e legenda.
- Varredura barata: aspas retas, `\eqref{}` ausente antes da equação, “Equação N.N” hardcoded.
