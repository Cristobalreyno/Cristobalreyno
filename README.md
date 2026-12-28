![Cristóbal González Reyno — Microbial genomics and bioinformatics](assets/villarrica.svg)

**PhD candidate · Universidad de La Frontera · Temuco, Chile** &nbsp; [ORCID](https://orcid.org/0009-0007-6867-9178) · [LinkedIn](https://www.linkedin.com/in/cristobalreyno/)

I study **genomic diversity and antimicrobial resistance in freshwater bacteria**. I sequence bacteria isolated from Lake Villarrica sediments in southern Chile using Oxford Nanopore MinION and compare their genomes with public assemblies to see which genes they share and which vary across strains.

I’m a biotechnologist with an **MSc in Applied Cellular and Molecular Biology** (highest distinction, 2024). I’m completing my PhD in the Applied Microbial Ecology Laboratory at Universidad de La Frontera.

## Research software

**How many distinct samples are in a sequencing dataset?** Counting runs can give the wrong answer because a single sample can have several runs. I build Python tools that preserve those relationships and make missing or conflicting records visible.

| Software | What it does |
| --- | --- |
| [**Genomes Metadata Fetcher**](https://github.com/Cristobalreyno/Genomics) · [v2.1](https://github.com/Cristobalreyno/Genomics/releases/tag/v2.1) | Matches NCBI assemblies to Datasets reports by versioned accession. Keeps records with missing reports and flags them for review. [Automated checks](https://github.com/Cristobalreyno/Genomics/actions/workflows/check.yml) |
| [**Sequencing Metadata Curator**](https://github.com/Cristobalreyno/sequencing-metadata-curator) | Links studies, samples, experiments and runs in SQLite so repeated runs do not inflate sample counts. |
| [**PubMed Record Retriever**](https://github.com/Cristobalreyno/pubmed-record-retriever) | Checks returned PubMed IDs against the requested IDs and saves verified records locally so interrupted searches can resume. |
| [**Coastal Bloom Events**](https://github.com/Cristobalreyno/coastal-bloom-events) | Summarises satellite chlorophyll-a events by year, keeping 300 m and 4 km observations separate. |

The curator and PubMed retriever are development previews. Both include synthetic examples, as does Coastal Bloom Events.

## Research across Chile, China and Japan

- **Xiamen University, China · 2025–2026** — During my doctoral research stay, I analysed satellite chlorophyll-a time series to study coastal algal blooms. This work inspired Coastal Bloom Events.
- **Universidad de La Frontera, Chile · 2021–2023** — As a research assistant on a Chile–China collaboration, I analysed genomic and metagenomic data from lake sediments in both countries.
- **Hiroshima University, Japan · October–November 2022** — I completed a JICA training programme through SATREPS-MACH on monitoring and forecasting harmful algal blooms for aquaculture and coastal fisheries in Chile.

## Methods and teaching

I run **Bactopia on Nextflow** for bacterial genome analysis and use **Panaroo** to compare gene content across strains. For microbial community studies, I analyse 16S and 18S amplicon data in **R** with phyloseq, vegan and NetCoMi. I use Bash and Slurm on Linux, Conda for environments and GitHub Actions for automated tests.

- **Pipeline evaluation** — I compared 21 bacterial genome analysis pipelines for input compatibility, maintenance, provenance and recovery after interrupted runs. I presented this work in Pucón and Valdivia in 2026.
- **Genomics teaching** — At Universidad de La Frontera, I taught students how to retrieve sequences from NCBI, assess read quality and interpret genome and metagenome results.

### Selected courses

- [Introduction to Genomic Technologies](https://www.coursera.org/verify/4MWU77W5YWPH) · Johns Hopkins University via Coursera, 2025
- Microbial Metagenomic Analysis · Universidad de La Frontera and SATREPS-MACH, 2021

## Selected publications

- Zhou et al. (2026). [Microbial communities in coastal seawater during *Heterosigma akashiwo* and *Alexandrium catenella* blooms in Chilean Patagonian fjords](https://doi.org/10.1016/j.marenvres.2026.107949). *Marine Environmental Research*, 217, 107949.
- Campos et al. (2023). [Structure and functional properties of bacterial communities in surface sediments of the recently declared nutrient-saturated Lake Villarrica in southern Chile](https://doi.org/10.1007/s00248-023-02173-2). *Microbial Ecology*, 86, 1513–1533.
