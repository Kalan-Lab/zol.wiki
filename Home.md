## Contents

* [0. overview of major result files](https://github.com/Kalan-Lab/zol/wiki/0.-overview-of-major-result-files)
* [1. more info on prepTG](https://github.com/Kalan-Lab/zol/wiki/1.-more-info-on-prepTG)
* [2. more info on fai](https://github.com/Kalan-Lab/zol/wiki/2.-more-info-on-fai)
* [3. more info on zol](https://github.com/Kalan-Lab/zol/wiki/3.-more-info-on-zol)
* [4. basic usage examples](https://github.com/Kalan-Lab/zol/wiki/4.-basic-usage-examples)
* [4.1 selecting parameters for fai and zol](https://github.com/Kalan-Lab/zol/wiki/4.1.-selecting-parameters-for-fai-and-zol)
* [5. tutorial ‐ a detailed walkthrough](https://github.com/Kalan-Lab/zol/wiki/5.-tutorial-%E2%80%90-a-detailed-walkthrough)
* [5.1 tutorial for using zol with output from fast.genomics and CAGECAT](https://github.com/Kalan-Lab/zol/wiki/5.1-tutorial-for-using-zol-with-output-from-fast.genomics-and-CAGECAT)
* [5.2 tips and recs for gene cluster neighborhood visualization](https://github.com/Kalan-Lab/zol/wiki/5.2-tips-and-recs-for-gene-cluster-neighborhood-visualization)
* [5.3 visualization of 1000s of gene clusters using cgc or cgcg](https://github.com/Kalan-Lab/zol/wiki/5.3-visualization-of-1000s-of-gene-clusters-using-cgc-or-cgcg)
* [5.4 horizontal or lateral transfer assessment of gene clusters using salt](https://github.com/Kalan-Lab/zol/wiki/5.4-horizontal-or-lateral-transfer-assessment-of-gene-clusters-using-salt)
* [5.5 tutorial on detection of homologs and their contexts from a single protein query](https://github.com/Kalan-Lab/zol/wiki/5.5-tutorial-on-detection-of-homologs-and-their-contexts-from-a-single-protein-query)
* [6. dependencies](https://github.com/Kalan-Lab/zol/wiki/6.-dependencies)
* [7. premade prepTG dbs](https://github.com/Kalan-Lab/zol/wiki/7.-premade-prepTG-dbs)
* [9. more info on assessing BGC-ome novelty for a strain using abon](https://github.com/Kalan-Lab/zol/wiki/9.-more-info-on-abon)
* [9.2 more info on assessing phage-ome novelty for a strain using atpoc](https://github.com/Kalan-Lab/zol/wiki/9.2-more-info-on-atpoc)
* [9.3 more info on assessing plasmid-ome novelty for a strain using apos](https://github.com/Kalan-Lab/zol/wiki/9.3-more-info-on-apos)

## What's new in v1.8.0

> [!IMPORTANT]
> **All long option names now use hyphens instead of underscores** (e.g. `--draft-mode`, not `--draft_mode`), and `--cpus` has been replaced by `-c`/`--threads` in every program. Scripts written for older versions will need to be updated - old-style flags are now rejected as unrecognized arguments.

* **New evolutionary statistics in zol:** McDonald-Kreitman test statistics (Dn, Ds, Pn, Ps, neutrality index, direction of selection, and Fisher's exact P-value) when comparative analysis is requested, and gene-wide dN/dS estimates (MG94 and FUBAR-based) when selection analysis is requested.
* **New annotation database:** DefenseFinder models for anti-phage defense system genes.
* **Interactive zol heatmap:** zol now writes `Final_Results/Heatmap_Overview.html` instead of a static PDF heatmap.
* **No more R dependency:** static figures in fai, cgc, and salt are now created with matplotlib.
* **New color tracks in cgc and cgcg:** bgc_score, viral_score, busted_pval, avg_nuc_identity, avg_prot_identity, std_prot_identity, and prot_nuc_identity_ratio.
* **New fai options:** `-dic`/`--diamond-index-chunks` and `-skpv`/`--skip-key-protein-validation`.

## Overview of Programs in the *zol* Suite:

### Prepare Target Genomes (prepTG)

**`prepTG`** processes and performs gene-calling or gene-mapping on an input set of genomes to ease and optimize downstream searches using fai. It can take in as input either FASTA files or GenBank files with CDS features. If FASTA files are provided it will by default use pyrodigal to make gene calls; however, if genomes are eukaryotic and the user provides a reference proteome, then miniprot will be used to perform gene mapping - to allow for processing of eukaryotic genomes without gene calling available.

### Find Additional Instances (fai)

**`fai`** is a program to search for additional instances of a gene-cluster or genomic locus in some set of target genomes. Inspired by cblaster, CORASON, ClusterFinder, MultiGeneBlast, etc. It leverages DIAMOND alignment similar to [cblaster](https://github.com/gamcil/cblaster) and runs fairly rapidly (allowing it to scale to thousands of genomes and even work on metagenomic assemblies). fai features some key differentiating options relative to other software: (i) can assess syntenic similarity of candidate homologous gene clusters to the query gene cluster, (ii) can allow for looser criteria thresholds for gene cluster detection in target genomes if multiple neighborhoods are identified as homologous and on scaffold edges (thus improving fragmented gene cluster identification due to assembly issues) - similar to lsaBGC-Expansion, (iii) filter secondary neighborhoods - e.g. homologous gene neighborhoods to the query which meet the criteria but are not the best match.

### Zoom on Locus (zol)

**`zol`** is a program to create table reports showing ortholog group conservation, annotation, and evolutionary stats for any gene-cluster or locus of interest. At its core it performs ortholog group inference de novo across gene-cluster instances similar to [CORASON](https://github.com/nselem/corason), but uses an InParanoid-like algorithm. Tables are similar but currently more in-depth and feature some different statistics than lsaBGC-PopGene reports. zol produces an interactive heatmap overview, but for more publication-ready figures - please see cgc or cgcg - which can produce summarized visualizations of large numbers of homologous gene clusters. If fai is used for finding the gene cluster instances to input into zol, then zol can also filter genes or gene cluster instances which are potentially incomplete due to being located near a scaffold edge. zol also has an option to use skani to select representative gene clusters and ease computational requirements, together with an option for re-inflation to incorporate proteins from non-representative gene cluster instances into ortholog groups using DIAMOND blastp. Skipping InParanoid-type ortholog group determination is also an option if users are limited in memory and aiming to process thousands of gene clusters, in which case DIAMOND cluster is used to determine protein clusters. 

> [!IMPORTANT]
> Critically, ***with the development of some key options, together, fai and zol enable high-throughput detection of orthologs across multi-species datasets comprising of thousands of genomes.***

### cgc & cgcg

cgc and cgcg are commandline tools to generate publication quality figures from zol results. cgc produces a collapsed gene cluster with bar plots shown for select quantitative statistics computed in zol atop a consensus gene cluster representation. cgcg produces a network visual of ortholog groups (nodes) where edges represent information on syntenic ordering information. 

### abon, atpoc, and apos

abon, atpoc, and apos allow users to check if BGCs, temperate phages, and plasmids from their favorite strain/genome are conserved or novel relative to other genomes available from the isolate's respective genus.

### salt

salt is a program to assess support for lateral/horizontal transfer per gene cluster instance detected by fai. It reports stats such as codon usage dissimilarity between gene clusters genes and genes in the background genome, whether plasmid/virus-associated proteins are found on the same scaffold as the gene cluster instance, and how distant the gene cluster instances is from transposons.

### zol-scape

[BiG-SCAPE](https://github.com/medema-group/BiG-SCAPE) is a great and light-weight program for systematically inferring gene cluster families (GCFs) based on domain sequences. zol-scape is a simple wrapper to run zol for all GCFs determined by BiG-SCAPE and complement [CORASON](https://github.com/nselem/corason) visual results. We also have zol integrated into [*lsa*BGC-Pan](https://github.com/Kalan-Lab/lsaBGC-Pan), which similarly to BiG-SCAPE determines GCFs but has some differences in functionality and approach. 

![zol_overview](https://github.com/Kalan-Lab/zol/assets/4260723/36b95c57-f490-49b7-861b-317e2c82fe21)
