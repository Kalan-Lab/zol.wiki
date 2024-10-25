## Welcome to the zol (&fai) wiki!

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
* [5.3 visualization of 1000s of gene clusters using cgc](https://github.com/Kalan-Lab/zol/wiki/5.3-visualization-of-1000s-of-gene-clusters-using-cgc)
* [5.4 horizontal or lateral transfer assessment of gene clusters using salt](https://github.com/Kalan-Lab/zol/wiki/5.4-horizontal-or-lateral-transfer-assessment-of-gene-clusters-using-salt)
* [6. dependencies](https://github.com/Kalan-Lab/zol/wiki/6.-dependencies)
* [7. premade prepTG dbs](https://github.com/Kalan-Lab/zol/wiki/7.-premade-prepTG-dbs)
* [8. overview of prior updates](https://github.com/Kalan-Lab/zol/wiki/8.-overview-of-prior-updates)
* [9. more info on assessing BGC-ome novelty for a strain using abon](https://github.com/Kalan-Lab/zol/wiki/9.-more-info-on-abon)
* [9.2 more info on assessing phage-ome novelty for a strain using atpoc](https://github.com/Kalan-Lab/zol/wiki/9.2-more-info-on-atpoc)
* [9.3 more info on assessing plasmid-ome novelty for a strain using apos](https://github.com/Kalan-Lab/zol/wiki/9.3-more-info-on-apos)

## Program descriptions

### Prepare Target Genomes (prepTG)

**`prepTG`** processes and performs gene-calling or gene-mapping on an input set of genomes to ease and optimize downstream searches using fai.

### Find Additional Instances (fai)

**`fai`** is a program to search for additional instances of a gene-cluster or genomic locus in some set of target genomes. Inspired by cblaster, CORASON, ClusterFinder, MultiGeneBlast, etc. It leverages DIAMOND alignment similar to [cblaster](https://github.com/gamcil/cblaster) and runs fairly rapidly (allowing it to scale to thousands of genomes and even work on metagenomic assemblies). fai features some key differentiating options relative to other software: (i) can assess syntenic similarity of candidate homologous gene clusters to the query gene cluster, (ii) can allow for looser criteria thresholds for gene cluster detection in target genomes if multiple neighborhoods are identified as homologous and on scaffold edges (thus improving fragmented gene cluster identification due to assembly issues) - similar to lsaBGC-Expansion, (iii) filter secondary neighborhoods - e.g. homologous gene neighborhoods to the query which meet the criteria but are not the best match.

### Zoom on Locus (zol)

**`zol`** is a program to create table reports showing ortholog group conservation, annotation, and evolutionary stats for any gene-cluster or locus of interest. At it's core it performs ortholog group inference de novo across gene-cluster instances similar to [CORASON](https://github.com/nselem/corason), but uses an InParanoid-like algorithm. Tables are similar but currently more in-depth and feature some different statistics than lsaBGC-PopGene reports. zol produces a basic heatmap, but for visualizations of gene-clusters we recommend other tools such as [clinker](https://github.com/gamcil/clinker), [pyGenomeViz](https://github.com/moshi4/pyGenomeViz), [CORASON](https://github.com/nselem/corason), and [gggenomes](https://github.com/thackl/gggenomes), which we think the in-depth spreadsheet complements nicely. We also provide examples of how zol and skani can be used to select representative gene clusters for such visual investigations. 

Critically, ***with the development of some key options, together, fai and zol enable high-throughput detection of orthologs across multi-species datasets comprising of thousands of genomes.***

![zol_overview](https://github.com/Kalan-Lab/zol/assets/4260723/36b95c57-f490-49b7-861b-317e2c82fe21)
