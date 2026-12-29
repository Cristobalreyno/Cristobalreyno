![Cristóbal González Reyno — Microbial genomics and bioinformatics](assets/villarrica.svg)

**PhD candidate · Universidad de La Frontera · Temuco, Chile** &nbsp; [ORCID](https://orcid.org/0009-0007-6867-9178) · [LinkedIn](https://www.linkedin.com/in/cristobalreyno/)

I’m a biotechnologist and interdisciplinary researcher with an **MSc in Applied Cellular and Molecular Biology** (highest distinction, 2024). I’m completing my **PhD in Sciences at Universidad de La Frontera, Chile**.

My work combines **experimental molecular biology, microbiology, genomics, bioinformatics and biostatistics**. I study microbial diversity and antimicrobial resistance in freshwater environments. In my doctoral research, I compare bacterial isolates from Lake Villarrica with public genomes to understand how gene content varies across strains and species.

My experience spans microbial isolation, nucleic acid extraction, molecular detection, next-generation sequencing and the analysis of genomic and metagenomic data. Drawing on my background in software development and database design, I build **bioinformatics tools and automated workflows** that make genomic analyses easier to reproduce and share.

My international experience includes doctoral research at **Xiamen University, China**, and specialised training at **Hiroshima University, Japan**, spanning microbial genomics, environmental microbiology and algal bloom monitoring.

## Research highlights

- **Comparative genomics** — I use Bactopia on Nextflow to assess bacterial genomes and Panaroo to compare gene content. I write Python scripts to study how the frequency of gene families varies among species.
- **Pipeline evaluation** — I compared 21 bacterial genome analysis pipelines across 76 criteria, including maintenance, provenance and recovery from interrupted runs. As first author, I presented *Beyond Feature Counts* at the Chilean Society for Bioinformatics meeting in Pucón and the Biological Society of Chile meeting in Valdivia in 2026.
- **Microbial ecology** — I analyse 16S and 18S amplicon data in R with phyloseq, vegan and NetCoMi to study microbial communities in aquatic environments.

## Research software

A single sample can have several sequencing runs. I build tools that preserve these relationships, flag incomplete records and help researchers trace data back to their source.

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

## Technical expertise

| Area | Methods and tools |
| --- | --- |
| Molecular biology | DNA and RNA extraction, PCR, qPCR, LAMP and nucleic acid quality assessment |
| Microbiology | Microbial isolation, cultivation and environmental microbiology |
| Sequencing | Library preparation and sequencing on Oxford Nanopore MinION, analysis of Illumina reads |
| Genomics | Comparative genomics, pangenomics, functional annotation and antimicrobial resistance |
| Microbial ecology | Metagenomics, metabarcoding and microbial community analysis |
| Biostatistics | Experimental design and statistical analysis in R and Jamovi |
| Programming | Python, R, Bash and SQL |
| Software development | Relational database design, SQLite, workflow automation, Git and automated testing with GitHub Actions |
| Scientific computing | Linux, high-performance computing, Slurm, Conda and Nextflow-based workflows |
| Environmental monitoring | Satellite imagery, chlorophyll-a time series and algal bloom analysis |

## Teaching and science outreach

- **Universidad de La Frontera** — I prepared and taught genomics practicals on sequence retrieval, read quality and interpretation of genomic data. I also covered digital PCR in teaching and previously assisted with courses in general biology and experimental design.
- **Universidad Católica de Temuco** — I taught research methodology, critical reading of scientific literature and quantitative data analysis.
- **Science outreach** — I took part in the Tour de las Ciencias and Explora activities in 2018, PROMUEVE-BIOREN (2022–2025) and SOMOS UFRO (2026), where I represented the Applied Microbial Ecology Laboratory.

## Selected training and certifications

| Year | Training | Institution |
| --- | --- | --- |
| 2025 | [Introduction to Genomic Technologies](https://www.coursera.org/verify/4MWU77W5YWPH) | Johns Hopkins University via Coursera |
| 2024 | Artificial Intelligence with a Gender Perspective · Workshop | Universidad de La Frontera |
| 2022 | Advances in Molecular Diagnostics · Bioinformatics Applied to Microbiome Research | Universidad de La Frontera, doctoral coursework |
| 2022 | Harmful algal bloom monitoring and forecasting | JICA and Hiroshima University |
| 2021 | Microbial Metagenomic Analysis | Universidad de La Frontera and SATREPS-MACH |
| 2019 | Java application development, database design and systems integration · Associate credential, valid 2019–2022 | Segacy, SFIA framework |
| 2017 | Fundamentals of Fluorescence Microscopy | Leica Microsystems |
| 2015 | Laboratory Biosafety | Mutual de Seguridad |
| 2014 | Design and Analysis of Multilevel Studies · Design and Analysis of Clinical Studies | Universidad de La Frontera, Faculty of Medicine |

## Selected publications

- Zhou et al. (2026). [Microbial communities in coastal seawater during *Heterosigma akashiwo* and *Alexandrium catenella* blooms in Chilean Patagonian fjords](https://doi.org/10.1016/j.marenvres.2026.107949). *Marine Environmental Research*, 217, 107949.
- Campos et al. (2023). [Structure and functional properties of bacterial communities in surface sediments of the recently declared nutrient-saturated Lake Villarrica in southern Chile](https://doi.org/10.1007/s00248-023-02173-2). *Microbial Ecology*, 86, 1513–1533.
