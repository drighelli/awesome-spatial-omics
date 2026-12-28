# awesome-spatial-omics [![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)

This wants to be a community maintained repository for collecting single-cell spatial omics resources to stay updated with this fast-growing field. 

Any [contribution](https://github.com/drighelli/awesome-spatial-omics/blob/main/CONTRIBUTING.md) is really appreciated.

At the moment we distinguish these main sections:

- Spatial Omics Technologies
  - Spatial Transcriptomics
  - Spatial Multi Modal
  - Others (if any)
- Spatial Omics Methods & Tools
  - Spatial Transcriptomics Methods & Tools
  - Spatial Multi Modal Methods & Tools
  - Others (if any)

This repo is inspired to the [Mike Love's Awesome Multi Omics](https://github.com/seandavi/awesome-single-cell) and the [Sean Davis' Awesome Single Cell](https://github.com/mikelove/awesome-multi-omics) ones.

## Spatial Omics Technologies

This section is referred to all the technologies that can be collected regarding the spatial omics field, each of this subsections could collect two main families of this technologies, spot-based and molecular-based.

### Spatial Transcriptomics
|Spot-Based||||
|:-|:-|:-|:-|
|2016|[10x Visium](https://www.10xgenomics.com/products/spatial-gene-expression)|Allows the detection of transcripts at spatial spot level| [Ståhl et al.](https://science.sciencemag.org/content/353/6294/78.long)|  
|2019|HDST|High-definition spatial transcriptomics with 2-μm resolution|[Vickovic et al.](https://www.nature.com/articles/s41592-019-0548-y)|


|Molecular-based||||
|:-|:-|:-|:-|
|2014|[seqFISH](https://www.seqfish.com/technology)|Allows the detection of transcripts at spatial level| [Lubeck et Al.](https://www.nature.com/articles/nmeth.2892) |
|2015|[MERFISH](http://zhuang.harvard.edu/merfish.html)|Multiplexed smFISH with error-robust barcodes| [Chen et al.](https://science.sciencemag.org/content/348/6233/aaa6090) |

### Spatial MultiModal
|Year|Title|Description|Reference|
|:-:|:--|:--|:--|
|YYYY|[10x Spatial Proteomics co-detection](https://www.10xgenomics.com/products/spatial-proteomics)|Allows the co-detection of proteins and transcripts at spatial level| Ref | 
|2020|High-Spatial-Resolution Multi-Omics Sequencing via Deterministic Barcoding in Tissue| detection of transcripts and proteins on a chip-placed tissue slice|[Liu et al 2020](https://www.cell.com/cell/fulltext/S0092-8674(20)31390-8)|


### Others (if any)
|Year|Title|Description|Reference|
|:-:|:--|:--|:--|
|2021| Spatially mapped single-cell chromatin accessibility | spatial ATAC | [Thornton et al. 2021](https://www.nature.com/articles/s41467-021-21515-7)|

## Spatial Omics Methods & Tools

This section is intended not only for papers, but also for packages, methods, approaches or guidelines for Spatial Omics data analysis and integration.
Following subsection will be subsequently divided by argument while collecting them.

### Spatial Transcriptomics Methods & Tools
|Year|Title|Language|Description|Reference|
|:-:|:--|:-:|:--|:--|
|2026|[Spatial Transcriptomics Data Atlas](https://spatial.kilianmaire.com)|Web, REST, MCP|Open catalogue of over 7,000 published spatial transcriptomics studies, searchable by tissue, species, condition and platform, with links to the data the authors deposited (CC BY 4.0, REST API and MCP server).|[Maire 2026](https://doi.org/10.5281/zenodo.24391974)|
|2021|[Giotto](http://spatialgiotto.rc.fas.harvard.edu/)|R|Toolbox for integrative analysis and visualization of spatial expression data|[Dries et al. 2021](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02286-2)|
|2025|[FlashDeconv](https://github.com/cafferychen777/flashdeconv)|Python|High-performance spatial deconvolution using randomized sketching. Processes 1M spots in ~3 min with linear O(N) scaling.|[Yang et al. 2025](https://doi.org/10.64898/2025.12.22.696108)|
|2025|[DeepSpot](https://github.com/ratschlab/DeepSpot)|Python|Predicts spatial transcriptomics from H&E images using spatial context and pathology foundation models.|[Nonchev et al. 2025](https://www.medrxiv.org/content/10.1101/2025.02.09.25321567v3)|
|2025|[DeepSpot2Cell](https://github.com/ratschlab/DeepSpot2Cell)|Python|Predicts virtual single-cell spatial transcriptomics from H&E images using spot-level supervision.|[Nonchev et al. 2025](https://openreview.net/forum?id=ofCkwXQKaz)|
|2025|[ChatSpatial](https://github.com/cafferychen777/ChatSpatial)|Python|MCP server enabling spatial transcriptomics analysis via natural language. Integrates 60+ methods for spatial domains, deconvolution, cell communication, trajectory analysis across Visium, Xenium, MERFISH.|[PyPI](https://pypi.org/project/chatspatial/) / [Docs](https://cafferychen777.github.io/ChatSpatial/)|
|2026|[DeepSpot-M](https://github.com/ratschlab/DeepSpotM)|Python|Multimodal foundation model for transcriptome-wide virtual spatial transcriptomics from histology.|[Nonchev et al. 2026](https://www.medrxiv.org/content/10.64898/2026.06.19.26356060v1)|
|2026|[DeepSpot-M kidney (KPMP)](https://github.com/ratschlab/projects2026-kidney-kpmp-analysis)|Python|Virtual spatial transcriptomics from H&E for KPMP kidney biopsies, linking histopathology to molecular programs of kidney injury, repair, fibrosis and kidney function.|[Nonchev et al. 2026](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1)|
|2026|[KPMP virtual spatial transcriptomics atlas](https://huggingface.co/datasets/ratschlab/KPMP_virtual_spatial_transcriptomics_atlas)|-|Dataset: DeepSpot-M predicted spatial gene expression (19,338 genes) for 1,534 H&E kidney biopsy slides from 476 KPMP participants, with clinical and histopathological annotations.|[Nonchev et al. 2026](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1)|
|2026|[KPMP Xenium virtual spatial transcriptomics](https://huggingface.co/datasets/ratschlab/KPMP_Xenium_virtual_spatial_transcriptomics)|-|Dataset: DeepSpot-M predicted spatial gene expression (19,338 genes) for ~1.64M cells in 49 KPMP Xenium kidney sections, with the measured Xenium panel.|[Nonchev et al. 2026](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1)|
|2026|[AESTETIK](https://github.com/ratschlab/aestetik)|Python|Convolutional autoencoder for multi-modal spatial transcriptomics representation learning with morphology and topology.|[Nonchev et al. 2026](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btag316/8692433)|

### Spatial Multi Modal Methods & Tools

### Others (if any)
|Year|Title|Language|Description|Reference|
|:-:|:--|:-:|:--|:--|
|2020| [MISTy](https://saezlab.github.io/misty/)| R |Multiview Intercellular SpaTial modeling framework for knowledge extraction and analysis of highly multiplexed, spatially resolved omics data.|[Tanevski et al.](https://www.biorxiv.org/content/10.1101/2020.05.08.084145v1.full.pdf)|
|2026|[AbScout, PanelScout and Methods Writer](https://suyogpathare.com/#tools)|JavaScript|Browser tools for planning spatial experiments: antibody search and panel building for multiplex tissue imaging, gene-list coverage across Xenium and CosMx panels, and methods text and channel metadata organized by the MITI reporting standard.|[Zenodo](https://doi.org/10.5281/zenodo.24326636) / [GitHub](https://github.com/suyogpathare/panel-design-tools)|
|2026|[spatial-sanctuary](https://github.com/Lukecele/spatial-oncology-master)|Python|Mathematical modeling and reaction-diffusion framework (Helmholtz/Bessel equations) to estimate spatial pharmacological sanctuaries in EGFR-mutant NSCLC under Osimertinib. Includes clinical cohort (MSKCC) analysis and interactive simulator.|[Zenodo](https://doi.org/10.5281/zenodo.23623653) / [Hugging Face](https://huggingface.co/spaces/Lucace/spatial-oncology-simulator)|
