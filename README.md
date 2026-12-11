# Hi, I'm Ricardo 👋

**Master's student researcher in AI Systems Medicine at Institute of Science Tokyo (Science Tokyo)** — I apply machine learning, data science, and software engineering to large-scale biological data.

My main work is computational: analysing single-cell long-read RNA-seq data to resolve full-length isoforms in CHD8-associated autism, supported by wet-lab disease modelling (CHD8 knockout iPS cells and brain organoids). I taught myself programming, worked as a software engineer intern for 1.5 years, and hold a Certified Bioinformatics Engineer credential (Japanese Society for Bioinformatics).

## 🔬 Research focus

- **Single-cell long-read RNA-seq** — full-length isoform resolution that short-read, bulk sequencing cannot provide
- **Isoform and splicing analysis** — isoform-level transcriptome analysis of CHD8-associated autism across public datasets, supported by CHD8 knockout iPS cell and brain organoid models
- Affiliation: Shimizu Lab, Department of AI Systems Medicine, M&D Data Science Center — [lab profile](https://shimizuhideyuki-lab.org/ricardo/)

## 🛠️ Technical skills

- **Programming:** Python · R · Bash · TypeScript · JavaScript
- **Bioinformatics:** STAR · Salmon · featureCounts · DESeq2 · rMATS · SUPPA2 · IsoformSwitchAnalyzeR · StringTie · bowtie2 · MACS2 · Seurat · Scanpy
- **Computing:** HPC batch pipelines (Grid Engine task arrays) · conda · Git / GitHub
- **ML / data:** scikit-learn (model comparison, cross-validation, hyperparameter tuning) · pandas · Streamlit
- **Software engineering:** Next.js · React · Tailwind CSS · three.js — 1.5-year internship building a DX solution web application (Akari Inc., Sep 2024 – Mar 2026)

## 📂 Selected projects

### [chd8-isoform-reanalysis](https://github.com/ricardolin44/chd8-isoform-reanalysis)
Pipeline for an isoform- and splicing-level reanalysis of public CHD8 RNA-seq and ChIP-seq data. Work in progress: results will be released with the write-up. The question is whether loss of CHD8 changes *which isoforms* of a gene are expressed, not only how much, and whether those changes agree across independent datasets, developmental stages and models.
- **RNA-seq:** STAR and Salmon, gene-level DESeq2, and splicing and isoform-switch analysis with rMATS, SUPPA2 and IsoformSwitchAnalyzeR. Isoform switching is tested on both GENCODE and a StringTie-assembled transcriptome, annotated with CPC2 and Pfam/HMMER.
- **Checks on the results:** rMATS and SUPPA2 calls are matched by exact genomic coordinates. A permutation null reruns rMATS on shuffled sample labels and reuses cached junction counts, so each draw takes minutes instead of re-reading every BAM file.
- **Engineering:** runs as Grid Engine task arrays on an HPC cluster, with guards against silent failures such as unpinned thread counts and missing output read as zero hits.
- **Data:** eight public datasets, covering mouse Chd8 models from embryo to adult, human CHD8+/- cerebral organoids and CHD8 ChIP-seq.

### [Bioinformatics](https://github.com/ricardolin44/Bioinformatics)
My learning and practice repository from 2024, in Python and R.
- **Survey-shortening classifier** (`Projects/MedicalExamination`), my own ML project: compares random forest, k-NN and SVM by 5-fold cross-validated macro AUC on about 1,080 responses to a 93-question survey. It tunes the random forest with grid search, ranks the questions by feature importance, and estimates how few questions are needed to reach 0.90 AUC.
- Practice with bulk and single-cell RNA-seq analysis (DESeq2, Seurat, Scanpy: PCA, clustering, UMAP, marker genes) on standard tutorial datasets, plus bioimaging with Fiji and Rosalind problem solving.
- A drug-discovery bioactivity workflow (ChEMBL, Lipinski descriptors, pIC50), followed from Chanin Nantasenamat's (Data Professor) computational drug discovery tutorial.

### [PeriodicTable](https://github.com/ricardolin44/PeriodicTable)
Periodic Table Explorer ([live demo](https://periodic-table-ochre.vercel.app/periodic-table)), an interactive periodic table built with Next.js 14, TypeScript, Tailwind CSS and three.js (React Three Fiber).
- Recolour the table by any property, drag a temperature slider to watch elements melt and boil, and open any element to see its properties and a 3D atom you can rotate.
- Works on phones, tablets and desktops, supports full keyboard navigation, and passes an axe accessibility audit.
- Serves the element data as a JSON API.

## 🎤 Research presentations (2026)

- *Elucidation of the Molecular Basis of CHD8-Associated ASD Pathogenesis Through Single-Cell Long-Read RNA-seq* — BMB2026 (49th Annual Meeting of the Molecular Biology Society of Japan), Yokohama — Science Pitch session and poster
- *Isoform-Level Analysis of Public Transcriptome Data in CHD8-Haploinsufficient Models of Autism Spectrum Disorder* — CBI Society Annual Meeting 2026, Tokyo — code: [chd8-isoform-reanalysis](https://github.com/ricardolin44/chd8-isoform-reanalysis)
- *Single-Cell Long-Read RNA-seq Analysis for CHD8-Related ASD* — Annual Meeting of the Japanese Society for Bioinformatics 2026, Sagamihara
- Co-author: *Isoform Rhapsody: An Innovative Sequencing Method for Single-Cell Full-Length mRNA Profiling* — CBI 2026 / BMB2026

## 🌱 Background in one paragraph

International student from Indonesia in Japan since 2020 (MEXT scholar). Engineering training at Miyakonojo Kosen and Science Tokyo (B.Eng., Life Science and Technology; Takamiya Prize, top-10 faculty award), software engineer intern at Akari Inc., now a Master's researcher in the Shimizu Lab (through March 2028).

## 📫 Reach me

- LinkedIn: https://www.linkedin.com/in/ricardo-a2a627190
- Lab page: https://shimizuhideyuki-lab.org/ricardo/
