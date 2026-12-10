# Genealogy of turtle (Testudinata) phylogenetic matrices

Interactive graph of how the morphological character matrices used in turtle phylogenetics descend from one another.

**View it:** https://omateusFCT.github.io/turtle-matrix-genealogy/

Each node is a published study with a character matrix, placed at its year of publication. Each link runs from a source matrix to the matrix derived from it. The graph covers 165 studies (1974–2026) and highlights matrices that include *Euclastes*, *Protostega*, *Angolachelys* or *Toxochelys*.

## Contents

| File | What it holds |
|---|---|
| `index.html` | The interactive page (one file, data included; loads D3 v7 from cdnjs) |
| `data/studies.csv` | One row per study: matrix sizes (characters × taxa), focal genera, source, full reference |
| `data/links.csv` | One row per link: source and derived study, link type, coding identity, basis |

## Method

- **Sources.** 138 studies come from the NEXUS files in Graeme T. Lloyd's archive of morphological matrices (https://www.graemetlloyd.com/), grouped by paper. Further studies (2009–2026, including two MSc theses and one preprint) were added from the literature; their matrix sizes and stated sources were read in the papers themselves.
- **Stated links.** The methods section of the derived study names the source matrix.
- **Inferred links.** For every pair of matrices sharing at least six taxa, the proportion of identical codings over the shared characters was computed (ignoring missing data), and each matrix was linked to the most similar earlier matrix. Identity ≥ 0.85 is shown as a strong link; 0.70–0.85, or a probable but unconfirmed source, as weak. This only detects matrices that keep the character order of their source; reordered or merged matrices appear only when the paper says so.

## Caveats

The list is not exhaustive: Lloyd's archive covers studies up to about 2020, and later work was added selectively. Still to be confirmed: the matrix sizes of Zvonok et al. 2024, Anquetin & André 2020 (number of taxa), Sterli et al. 2025 and Chatterji et al. 2026; the source matrix of Raselli 2018 and of Sterli & de la Fuente 2013; and the reference of Peters et al. 2019. For the most recent additions, presence of the focal genera was inherited from the source matrix and not checked terminal by terminal.

Corrections and missing studies are welcome: open an issue here or write to omateus@fct.unl.pt.

## Citation

Please cite the original studies (references in `data/studies.csv`) and Lloyd's archive when using these data. To cite this compilation, see `CITATION.cff`.

Compiled by Octávio Mateus (NOVA School of Science and Technology, FCT NOVA / GeoBioTec). Last updated: 10 December 2026.
