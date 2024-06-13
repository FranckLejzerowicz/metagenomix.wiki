Softwares currently available to use in `metagenomix`. To use a software in your pipeline, write its name as indicated after each point below in the [pipeline configuration](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pipeline.md) file.

Note that some tools are *holistic*, meaning that will run on all samples or all groups of samples that are pooled for co-assembly (please read about the [co-assembly pooling mechanism](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pooling.md)). Such holistic softwares are labelled with a cyclone emoji :cyclone:, and softwares that are not yet implemented are labelled with the construction emoji :construction:.

# Sequence filtering

* [**filtering**](https://github.com/FranckLejzerowicz/metagenomix/blob/fe55f40528488696008cbf5c564184cbf679f2bf/metagenomix/tools/preprocess.py#L1001) performs the filtering of fastq files so that every sequences that aligns to any of the passed databases is discarded

# Pre-processing

* [**count**](https://github.com/FranckLejzerowicz/metagenomix/blob/fe55f40528488696008cbf5c564184cbf679f2bf/metagenomix/tools/preprocess.py#L201) was developed for `metagenomix` specifically to count the reads in sequence data files
* [**fastqc**](https://github.com/s-andrews/FastQC) A quality control analysis tool for high throughput sequencing data
* [**fastp**](https://github.com/OpenGene/fastp) provide fast all-in-one preprocessing for FastQ files. This tool is developed in C++ with multithreading supported to afford high performance ([paper](https://doi.org/10.1093/bioinformatics/bty560))
* [**atropos**](https://github.com/jdidion/atropos) for specific, sensitive, and speedy trimming of NGS reads ([paper](http://journal.embnet.org/index.php/embnetjournal/article/view/200))
* [**cutadapt**](https://github.com/marcelm/cutadapt) finds and removes adapter sequences, primers, poly-A tails and other types of unwanted sequence from your high-throughput sequencing reads ([paper](https://doi.org/10.7717/peerj.3720))
* [**kneadata**](https://github.com/biobakery/kneaddata) performs quality control on metagenomic and metatranscriptomic sequencing data.
* [**hifiadapterfilt**](https://github.com/sheinasim/HiFiAdapterFilt) Convert .bam to .fastq and remove reads with remnant PacBio adapter sequences ([paper](https://doi.org/10.1186/s12864-022-08375-1))
* [**mapdamage2**](https://ginolhac.github.io/mapDamage/) tracks and quantify damage patterns in ancient DNA sequences ([paper](https://doi.org/10.1093/bioinformatics/btt193))
* :construction: [**berokka**](https://github.com/tseemann/berokka) trims, circularises and orients long read bacterial genome assemblies (no paper yet)

# Ecological distance measure

* :cyclone: [**simka**](https://github.com/GATB/simka) is a *de novo* comparative metagenomics tool that represents each dataset as a k-mer spectrum and compute several classical ecological distances between them ([paper](https://doi.org/10.7717/peerj-cs.94))

# Paired-read merging

* [**flash**](https://github.com/genome-vendor/FLASH) Merge paired-end reads from next-generation sequencing experiments ([paper](https://doi.org/10.1093/bioinformatics/btr507))
* [**pear**](https://github.com/tseemann/PEAR) Assembles Illumina paired-end reads if the DNA fragment sizes are smaller than twice the length of reads ([paper](https://doi.org/10.1093/bioinformatics/btt593))
* [**ngmerge**](https://github.com/harvardinformatics/NGmerge) Operates on paired-end high-throughput sequence reads in two distinct "stitch" and "adapter-removal" modes ([paper](https://doi.org/10.1186/s12859-018-2579-2))
* [**bbmerge**](https://sourceforge.net/projects/bbmap) Merge two overlapping paired reads into a single read ([paper](https://doi.org/10.1371/journal.pone.0185056))

# Alignment

* [**bowtie2**](https://github.com/BenLangmead/bowtie2) Perform sequence alignment against custom, bowtie2-formatted databases ([paper](https://doi.org/10.1038/nmeth.1923))
* [**minimap2**](https://github.com/lh3/minimap2) aligns DNA or mRNA sequences against a large reference database ([paper](https://doi.org/10.1093/bioinformatics/bty191))
* :construction: [**salmon**](https://github.com/COMBINE-lab/salmon) Wicked-fast transcript quantification from RNA-seq data ([paper](https://doi.org/10.1038/nmeth.4197))
* :construction: [**kallisto**](https://github.com/pachterlab/kallisto) quantifying abundances of transcripts from RNA-Seq data and other sequencing reads using pseudoalignment ([paper](https://doi.org/10.1038/nbt.3519))

# Reads mapping

For this general task were developed two "softwares" (i.e., names to add in the [pipeline configuration file](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pipeline.md)) to align the sequences obtained as output of any step onto the sequences obtained as output of another step (as long as both outputs are generated first in the order of pipeline config):
* **mapping_\*** will align the specific [preprocessing](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares#pre-processing) reads specified as suffix, using different aligners, such as [BWA](https://bio-bwa.sourceforge.net), [bowtie2](https://bowtie-bio.sourceforge.net/bowtie2/index.shtml), [minimap2](https://github.com/lh3/minimap2) (see [user-parameters configuration file](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/parameters.md)):
  - **mapping_fastp** will map the (suffix=) [**fastp**](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares#pre-processing) reads (if obtained in the pipeline configuration)
  - **mapping_filtering** will map the (suffix=) [**filtering**](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares#sequence-filtering) reads (if obtained in the pipeline configuration)
  - **mapping_<etc>** ...
* **[pysam](https://pysam.readthedocs.io/en/latest/api.html)_\*** can only be used after **mapping_\***, as it is meant to count the mapped reads, but this is possible for any target specified as suffix ([docs](https://github.com/pysam-developers/pysam)):
  - ***pysam** (default: no suffix) will count reads for each of the entries used as reference for the above **mapping** (e.g., reads per contig, if **mapping_fastp** was done on an assembly).
  - ***pysam_prodigal** (suffix: [**prodigal**](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares#protein-prediction)) will count reads for each of the proteins predicted based on the contigs used as reference (if **mapping_fastp** was done on the assembly used to predict protein).
  - ***pysam_metawrap_refine** (suffix: [**metawrap_refine**](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares#binning)) will count reads for each of the refined bins obtained from the contigs (if **mapping_fastp** was done on the assembly used to bin).



# Profiling

* [**midas**](https://github.com/snayfach/MIDAS) is an integrated pipeline that leverages >30,000 reference genomes to estimate bacterial species abundance and strain-level genomic variation, including gene content and SNPs, from shotgun metagenomes ([paper](https://doi.org/10.1101/gr.201863.115))
* [**midas2**](https://github.com/czbiohub/MIDAS2) integrated pipeline for profiling strain-level genomic variations in shotgun metagenomic data (same workflow as MIDAS but uses larger MIDAS Reference Databases (MIDASDBs), faster and more scalable ([paper](https://doi.org/10.1093/bioinformatics/btac713))
* [**kraken2**](https://github.com/DerrickWood/kraken2) is a taxonomic sequence classifier that assigns taxonomic labels to DNA sequences ([paper](https://doi.org/10.1186/s13059-019-1891-0))
* [**bracken**](https://github.com/jenniferlu717/Bracken) is a highly accurate statistical method that computes the abundance of species in DNA sequences from a metagenomics sample ([paper](https://doi.org/10.7717/peerj-cs.104))
* :construction: [**humann**](https://huttenhower.sph.harvard.edu/humann/) Abundance profiling of microbial taxa and metabolic pathways. ([paper](https://elifesciences.org/articles/65088))
* [**shogun**](https://github.com/knights-lab/SHOGUN) is a modular, accurate and scalable framework for microbiome quantification ([paper](https://doi.org/10.1093/bioinformatics/btaa277))
* :cyclone: [**woltka**](https://github.com/qiyunzhu/woltka) is a versatile program for determining the structure and functional capacity of microbiomes ([paper](https://doi.org/10.1128/msystems.00167-22))
* :construction: [**metaxa2**](https://microbiology.se/software/metaxa2/) improves the identification and taxonomic classification of small and large subunit rRNA in metagenomic data ([paper](https://doi.org/10.1111/1755-0998.12399))
* :construction: [**phylophlan**](https://huttenhower.sph.harvard.edu/phylophlan/) is an integrated pipeline for large-scale phylogenetic profiling of genomes and metagenomes ([paper](https://www.nature.com/articles/s41467-020-16366-7))
* :construction: [**phyloflash**](http://hrgv.github.io/phyloFlash/) Reconstruct the SSU rRNAs and explore phylogenetic composition of an illumina (meta)genomic dataset. ([paper](https://journals.asm.org/doi/10.1128/mSystems.00920-20))
* :construction: [**mocat2**](https://mocat.embl.de/) Taxonomic and functional abundance profiling, reads assembler and gene prediction. ([paper](https://academic.oup.com/bioinformatics/article/32/16/2520/1743334))
* :construction: [**motus**](https://github.com/motu-tool/mOTUs) estimates relative taxonomic abundance of known and currently unknown microbial community members using metagenomic shotgun sequencing data ([paper](https://doi.org/10.1038/s41467-019-08844-4))
* :construction: [**ngless**](https://github.com/ngless-toolkit/ngless) is a domain-specific language for next-generation sequencing data processing ([paper](https://doi.org/10.1186/s40168-019-0684-8))
* :construction: [**ngmetaprofiler**](https://github.com/ngless-toolkit/ng-meta-profiler) is a profiler for metagenomics based on NGLess ([paper](https://doi.org/10.1186/s40168-019-0684-8))
* :construction: [**kaiju**](https://github.com/bioinformatics-centre/kaiju) is a fast and sensitive taxonomic classifier for metagenomics ([paper](https://doi.org/10.1038/ncomms11257))
* :construction: [**metaphlan4**](https://huttenhower.sph.harvard.edu/metaphlan/) profiles the composition of microbial communities (Bacteria, Archaea and Eukaryotes) from metagenomic shotgun sequencing data (i.e. not 16S) with species-level ([paper](https://doi.org/10.1038/s41587-023-01688-w))
* :construction: [**closedref**](http://qiime.org/scripts/pick_closed_reference_otus.html) picks OTUs using a closed reference and constructs an OTU table ([paper](https://doi.org/10.1038/nmeth.f.303))

# Pooling

* [**pooling**](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pooling.md): please read about the [pooling mechanism](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/tutorials/code/core/commands.md#pooling)

# Assembling

* [**spades**](https://github.com/ablab/spades) is an assembly toolkit containing various assembly pipelines ([paper](https://doi.org/10.1002/cpbi.102))
  - [**spades_metaviral**](https://github.com/ablab/spades/tree/metaviral_publication) allows assembly of viruses from metagenomic data ([paper](https://doi.org/10.1093/bioinformatics/btaa490))
  - [**spades_plasmid**](http://spades.bioinf.spbau.ru/plasmidSPAdes/) allows assembling plasmids from whole genome sequencing data ([paper](https://doi.org/10.1093/bioinformatics/btw493))
  - [**spades_bio**](https://cab.spbu.ru/software/biosyntheticspades/) allows reconstructing biosynthetic gene clusters from assembly graph ([paper](http://www.genome.org/cgi/doi/10.1101/gr.243477.118.))
* :cyclone: [**quast**](http://cab.spbu.ru/software/quast/) evaluates genome/metagenome assemblies by computing various metrics ([paper](https://doi.org/10.1093/bioinformatics/btt086))
* [**plass**](https://github.com/soedinglab/plass) assembles short read sequencing data on a protein level ([paper](https://doi.org/10.1038/s41592-019-0437-4))
* [**flye**](https://github.com/fenderglass/Flye) is a de novo assembler for single-molecule sequencing reads, such as those produced by PacBio and Oxford Nanopore Technologies ([paper](https://doi.org/10.1038/s41592-020-00971-x))
* [**canu**](https://github.com/marbl/canu) is a fork of the Celera Assembler designed for high-noise single-molecule sequencing (such as the PacBio RSII or Oxford Nanopore MinION) ([paper](https://doi.org/10.1101/gr.215087.116))
* [**necat**](https://github.com/xiaochuanle/necat) is an error correction and de-novo assembly tool for Nanopore long noisy reads ([paper](https://doi.org/10.1038/s41467-020-20236-7))
* [**megahit**](https://github.com/voutcn/megahit) is an ultra-fast and memory-efficient NGS assembler ([paper](https://doi.org/10.1093/bioinformatics/btv033))
* [**unicycler**](https://github.com/rrwick/Unicycler) is a hybrid assembly pipeline for bacterial genomes ([paper](https://doi.org/10.1371/journal.pcbi.1005595))
* [**metamic**](https://github.com/ZhaoXM-Lab/metaMIC) identifies and corrects misassemblies of (meta)genomic assemblies ([paper](https://doi.org/10.1186/s13059-022-02810-y))
* :construction: [**tricycler**](https://github.com/rrwick/Trycycler) generates consensus long-read assemblies for bacterial genomes ([paper](https://doi.org/10.1186/s13059-021-02483-z))

# Binning

* [**metawrap**](https://github.com/bxlab/metaWRAP) Flexible pipeline for genome-resolved metagenomic data analysis. ([paper](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0541-1))
  - [**metawrap_binning**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Initial bin extraction with MaxBin2, metaBAT2, and/or CONCOCT
  - [**metawrap_refine**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Consolidate of multiple binning predicitons into a superior bin set
  - [**metawrap_reassemble**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Reassemble bins to improve completion and N50, and reduce contamination
  - [**metawrap_blobology**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Visualize the community and extracted bins with blobplots
  - [**metawrap_quantify**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Estimate bin abundance across samples
  - [**metawrap_classify**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Conservative but accurate taxonomy prediction for bins
  - [**metawrap_annotate**](https://github.com/bxlab/metaWRAP/blob/master/Module_descriptions.md) Functionally annotate genes in a set of bins
* [**binspreader**](https://github.com/ablab/spades/releases/tag/binspreader-recombseq) refine metagenome-assembled genomes (MAGs) obtained from existing tools ([paper](https://doi.org/10.1016/j.isci.2022.104770))
* [**yamb**](https://github.com/laxeye/YAMB) Yet Another Metagenome Binner - semi-automatic pipeline for metagenomic contigs binning. ([paper](https://www.biorxiv.org/content/10.1101/521286v1))
* :construction: [**groopm**](https://github.com/Ecogenomics/GroopM) Metagenomic binning suite. ([paper](https://peerj.com/articles/603/))
* :construction: [**vamb**](https://github.com/RasmussenLab/) Variational autoencoder for metagenomic binning. ([paper](https://www.nature.com/articles/s41587-020-00777-4))
* :construction: [**mycc**](https://sourceforge.net/projects/sb2nhri/files/MyCC/) combines genomic signatures, marker genes and optional contig coverages within one or multiple samples ([paper](https://doi.org/10.1038/srep24175))
* :construction: [**semibin**](https://github.com/BigDataBiology/SemiBin) for binning with deep learning, handles both short and long reads ([paper](https://github.com/BigDataBiology/SemiBin))
* :construction: [**metabinner**](https://github.com/ziyewang/MetaBinner) ensemble method to recover individual genomes from complex microbial communities ([paper](https://doi.org/10.1186/s13059-022-02832-6))

# Annotation

### Protein prediction

* [**prodigal**](https://github.com/hyattpd/Prodigal) is a fast, reliable protein-coding gene prediction for prokaryotic genomes ([paper](https://doi.org/10.1186/1471-2105-11-119))

### Protein annotation

* The following two *search_* analyses were developed for `metagenomix` specifically:
  * :construction: [**search_diamond**](https://github.com/FranckLejzerowicz/metagenomix/blob/fe55f40528488696008cbf5c564184cbf679f2bf/metagenomix/tools/annotation.py#L690) uses [diamond](https://github.com/bbuchfink/diamond) to align predicted protein data to custom, DIAMOND-formatted databases ([paper](https://doi.org/10.1038/s41592-021-01101-x)) ([more info](link))
  * :construction: [**search_hmmer**](https://github.com/FranckLejzerowicz/metagenomix/blob/fe55f40528488696008cbf5c564184cbf679f2bf/metagenomix/tools/annotation.py#L736) uses [hmmsearch](http://hmmer.org/documentation.html) to detect proteins domain using custom, hmm profile databases ([paper](https://doi.org/10.1371/journal.pcbi.1002195)) ([more info](link))
* [**eggnogmapper**](https://github.com/eggnogdb/eggnog-mapper) uses precomputed orthologous groups and phylogenies from the eggNOG database (http://eggnog5.embl.de) to transfer functional information from fine-grained orthologs only ([paper](https://doi.org/10.1093/molbev/msab293))
* :construction: [**rundbcan**](https://github.com/linnabrown/run_dbcan) Search for CAZymes ([paper](https://doi.org/10.1093/nar/gkx894))
* :construction: [**metaclade2**](http://gitlab.lcqb.upmc.fr/vicedomini/metaclade2) Multi-source domain annotation. ([paper](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-018-0532-2))
* :construction: [**grasp2**](https://sourceforge.net/projects/grasp2/) is a gene-centric homolog search tool ([paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-019-2818-1))
* :construction: [**graspx**](https://sourceforge.net/projects/graspx/) is a guided reference-based assembler of short peptides ([paper](https://doi.org/10.1186/s12859-016-1119-1))
* :construction: [**signalp**](https://services.healthtech.dtu.dk/service.php?SignalP-6.0) predicts the presence of signal peptides and location of their cleavage sites in proteins ([paper](https://link.springer.com/article/10.1007/s10930-019-09838-3))
* :construction: [**itasser**](https://zhanggroup.org/I-TASSER/) predicts protein structure annotates function based on protein structure ([paper](https://www.nature.com/articles/nmeth.3213))
* :construction: :cyclone: [**metamarker**](https://bitbucket.org/mkoohim/metamarker) is a *de novo* pipeline to discover novel metagenomic biomarkers. ([paper](https://doi.org/10.1093/bioinformatics/btz123))
* :construction: [**srst2**](https://github.com/katholt/srst2) reports the presence of Sequence Types and/or reference genes ([paper](https://doi.org/10.1186/s13073-014-0090-6))

### rRNA

* [**barrnap**](https://github.com/tseemann/barrnap) predicts the location of ribosomal RNA genes in genomes (no paper)

### Repeats

* [**trf**](https://github.com/Benson-Genomics-Lab/TRF) analyzes DNA sequences to find tandem repeats ([paper](https://doi.org/10.1093/nar/27.2.573))
* [**kmerssr**](https://github.com/ridgelab/Kmer-SSR) finds Simple Sequence Repeats (SSRs) in a sequence (presumably of DNA or RNA) ([paper](https://doi.org/10.1093/bioinformatics/btx538))
* [**divissr**](https://github.com/avvaruakshay/divissr) is a DNA tandem repeat identification tool ([paper](https://doi.org/10.1101/2021.10.05.462997))

### Circularity

* [**ccfind**](https://github.com/yosuken/ccfind) detect circular complete genomes with clues of terminal redundancy, originally designed for identification of complete virus genomes from metagenome assembly ([paper](https://doi.org/10.1128/mSphere.00359-16))
* [**circlator**](https://github.com/sanger-pathogens/circlator) circularizes genome assemblies ([paper](https://doi.org/10.1186/s13059-015-0849-0))
* :construction: [**circlemap**](https://github.com/iprada/Circle-Map) is a method for circular DNA detection based on probabilistic mapping of ultrashort reads ([paper](https://doi.org/10.1186/s12859-019-3160-3))

### Eukaryotic sequences

* [**tiara**](https://github.com/ibe-uw/tiara) is based on deep learning to identify eukaryotic sequences in the metagenomic data ([paper](https://doi.org/10.1093/bioinformatics/btab672))

### Genomes

* [**prokka**](https://github.com/tseemann/prokka) performs rapid prokaryotic genome annotation ([paper](https://doi.org/10.1093/bioinformatics/btu153))

### Antibiotic-resistance genes

* :cyclone: [**antismash**](https://github.com/antismash) allows the rapid genome-wide identification, annotation and analysis of secondary metabolite biosynthesis gene clusters in bacterial and fungal genomes ([paper](https://doi.org/10.1093/nar/gkab335))
* [**staramr**](https://github.com/phac-nml/staramr) scans genome contigs against the ResFinder, PlasmidFinder, and PointFinder databases ([paper](https://doi.org/10.3390/microorganisms10020292))
* [**deeparg**](https://bitbucket.org/gusphdproj/deeparg-ss/src/master/) predicts ARGs from metagenomes using deep learning ([paper](https://doi.org/10.1186/s40168-018-0401-z))
  - [deeparg_predict](https://bitbucket.org/gusphdproj/deeparg-ss/src/master/) `deeparg predict` module only
  - [deeparg_short](https://bitbucket.org/gusphdproj/deeparg-ss/src/master/) `deeparg short_reads_pipeline` module only
* [**metamarc**](https://github.com/lakinsm/meta-marc) is a set of profile Hidden Markov Models developed for the purpose of screening and profiling resistance genes in DNA-based metagenomic data ([paper](https://doi.org/10.1038/s42003-019-0545-9))
* [**karga**](https://github.com/DataIntellSystLab/KARGA) is a k-mer-based antibiotic gene resistance analyzer, a multi-platform Java toolkit for identifying ARGs from metagenomic short read data ([paper](https://ieeexplore.ieee.org/document/9508479))
* [**kargva**](https://github.com/DataIntellSystLab/KARGVA) identifies antibiotic resistance from sequencing data conferred by point mutations in bacterial genes ([paper](https://ieeexplore.ieee.org/document/9508479))
* [**abritamr**](https://github.com/MDU-PHL/abritamr) runs AMRfinderPlus and collates results into functional classes ([paper](https://doi.org/10.1038/s41467-022-35713-4))
* :construction: [**amrfinderplus**](https://github.com/ncbi/amr/wiki) Identify acquired ARGs in bacterial protein and/or assembled nucleotide sequences as well as known resistance-associated point mutations for several taxa. ([paper](https://doi.org/10.1038%2Fs41598-021-91456-0))
* [**abricate**](https://github.com/tseemann/abricate) allows for mass screening of contigs for antimicrobial resistance or virulence genes (no paper yet)
* [**hamronization**](https://github.com/pha4ge/hAMRonization/tree/master) parses multiple antimicrobial resistance analysis reports into a common data structure (no paper)
* [**metacompare**](https://github.com/minoh0201/MetaCompare) estimate potential for ARGs to be disseminated into human pathogens from a given environmental sample using resistome risk prioritization ([paper](https://doi.org/10.1093/femsec/fiy079))
* :construction: [**resfinder**](https://bitbucket.org/genomicepidemiology/resfinder/src/master/) identifies acquired antimicrobial resistance genes in total or partial sequenced isolates of bacteria ([paper](https://doi.org/10.1093/jac/dkaa345))
* :construction: [**amrplusplus2**](https://github.com/meglab-metagenomics/amrplusplus_v2) is an easy to use app that identifies and characterizes resistance genes within sequence data ([paper](https://doi.org/10.1093/nar/gkw1009))
* :construction: [**argsoap**](https://github.com/biofuture/Ublastx_stageone) annotates and classify antibiotic resistance gene-like sequences from metagenomic data ([paper](https://doi.org/10.1093/bioinformatics/bty053))
* :construction: [**ariba**](https://github.com/sanger-pathogens/ariba) identifies antibiotic resistance genes by running local assemblies ([paper](https://doi.org/10.1099%2Fmgen.0.000131))

### Integrons

* :construction: [**integronfinder**](https://github.com/gem-pasteur/Integron_Finder) finds integrons in DNA sequences ([paper](https://doi.org/10.1093/nar/gkw319))

### Macromolecular systems and pathways

* [**macsyfinder**](https://github.com/gem-pasteur/macsyfinder) detects macromolecular systems in protein datasets using systems modelling and similarity search ([paper](https://doi.org/10.1371/journal.pone.0110726))
* :cyclone: [**diting**](https://github.com/xuechunxu/DiTing) infers and compares biogeochemical pathways in metagenomic data ([paper](https://doi.org/10.3389/fmicb.2021.698286))
* :construction: [**tmhmm**](https://services.healthtech.dtu.dk/service.php?TMHMM-2.0) Prediction of transmembrane helices in proteins. ([paper](https://www.sciencedirect.com/science/article/abs/pii/S0022283600943158?via%3Dihub))
* :construction: [**ioncom**](https://zhanggroup.org/IonCom/) Ligand-specific method for small ligand (including metal and acid radical ions) binding site prediction. ([paper](https://academic.oup.com/bioinformatics/article/32/21/3260/2415108?login=true))
* :construction: [**deeptmhmm**](https://dtu.biolib.com/DeepTMHMM) is a deep learning model for transmembrane topology prediction and classification ([paper](https://doi.org/10.1101/2022.04.08.487609))
* :construction: [**keggcharter**](https://github.com/iquasere/KEGGCharter) represents genomic potential and transcriptomic expression into KEGG pathways ([paper](https://doi.org/10.1016/j.csbj.2022.03.042))

### Plasmids

* [**plasforest**](https://github.com/leaemiliepradier/PlasForest) is a random forest classifier of contigs to identify contigs of plasmid origin in contig and scaffold genomes ([paper](https://doi.org/10.1186/s12859-021-04270-w))
* [**mobsuite**](https://github.com/phac-nml/mob-suite) allows for clustering, reconstruction and typing of plasmids from draft assemblies ([paper](https://doi.org/10.1099/mgen.0.000206))
* [**plasmidfinder**](https://bitbucket.org/genomicepidemiology/plasmidfinder/src/master/) identifies and types plasmid replicons in whole-genome sequencing data ([paper](https://doi.org/10.1007/978-1-4939-9877-7_20))
* [**platon**](https://github.com/oschwengers/platon) Identifies and characterizes bacterial plasmid-borne contigs from short-read draft assemblies ([paper](https://doi.org/10.1099/mgen.0.000398))
* [**genomad**](https://github.com/apcamargo/genomad) identifies mobile genetic elements ([paper](https://doi.org/10.1038/s41587-023-01953-y))
* :construction: [**plasclass**](https://github.com/Shamir-Lab/PlasClass) classifies sequences of plasmid or chromosomal origin ([paper](https://doi.org/10.1371/journal.pcbi.1007781))
* :construction: [**oritfinder**](https://doi.org/10.1093/nar/gky352) identifies origin of transfers in DNA sequences of bacterial mobile genetic elements ([paper](http://bioinfo-mml.sjtu.edu.cn/oriTfinder))
* :construction: [**deeplasmid**](https://github.com/wandreopoulos/deeplasmid) Separates plasmids from chromosomal sequences (ML). ([paper](https://academic.oup.com/nar/advance-article/doi/10.1093/nar/gkab1115/6454267))
* :construction: [**rfplasmid**](https://github.com/aldertzomer/RFPlasmid) predicts plasmid contigs from assemblies ([paper](https://doi.org/10.1099/mgen.0.000683))
* :construction: [**plasflow**](https://github.com/smaegol/PlasFlow) predicts plasmid sequences in metagenomic assemblies ([paper](https://doi.org/10.1093/nar/gkx1321))
* :construction: [**pprmeta**](https://github.com/zhenchengfang/PPR-Meta) identifies phages and plasmids from metagenomic fragments using deep learning ([paper](https://doi.org/10.1093/gigascience/giz066))




### Viruses

* [**viralverify**](https://github.com/ablab/viralVerify) classifies contigs (output of metaviralSPAdes or other assemblers) as viral, non-viral or uncertain, based on gene content ([paper](https://doi.org/10.1093/bioinformatics/btaa490))
* :construction: [**coconet**](https://github.com/Puumanamana/CoCoNet) is a binning method for viral metagenomes ([paper](https://doi.org/10.1093/bioinformatics/btab213))
* :construction: [**threecac**](https://github.com/Shamir-Lab/3CAC) ("3CAC") is a three-class classifier designed to classify contigs in mixed metagenome assemblies as phages, plasmids, chromosomes, or uncertain ([paper](https://doi.org/10.1101/2021.11.05.467408))
* :construction: [**deepvirfinder**](https://github.com/jessieren/DeepVirFinder) Identifying viruses from metagenomic data by (deep learning). ([paper](https://link.springer.com/article/10.1007/s40484-019-0187-4))
* :construction: [**wish**](https://github.com/soedinglab/WIsH) predicts prokaryotic hosts from metagenomic phage contigs ([paper](https://academic.oup.com/bioinformatics/article/33/19/3113/3964377))
* :construction: [**virstrain**](https://github.com/liaoherui/VirStrain) identifies RNA virus at the strain-level based on short reads ([paper](https://www.biorxiv.org/content/10.1101/2020.12.21.423722v2.abstract))

# Genome operation

* :cyclone: [**drep**](https://github.com/MrOlm/drep) dereplicates the binned genomes to obtain MAGs across samples ([paper](https://doi.org/10.1038/ismej.2017.126))
* :construction: [**skani**](https://github.com/bluenote-1577/skani) computes fast, robust ANI and aligned fraction for metagenomic genomes and contigs ([paper](https://doi.org/10.1101/2023.01.18.524587))

# Genome quality check and annotation


* [**checkm**](https://github.com/Ecogenomics/CheckM) provides a set of tools for assessing the quality of genomes recovered from isolates, single cells, or metagenomes ([paper](https://doi.org/10.1101/gr.186072.114))
  - [**checkm_tetra**](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#tetra) calculates tetranucleotide signature of sequences
  - [**checkm_tree**](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#tree) places bins in the reference genome tree
  - [**checkm_treeqa**](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#tree_qa) assesses phylogenetic markers found in each bin
  - [**checkm_lineageset**](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#lineage_set) infers lineage-specific marker sets for each bin
  - [**checkm_analyze**](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#analyze) identifies marker genes in bins
  - [**checkm_qa**](https://github.com/Ecogenomics/CheckM/wiki/Genome-Quality-Commands#qa) assesses bins for contamination and completeness
  - [**checkm_coverage**](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#coverage) produces coverage profiles for all sequences within a set of genome bins
  - [**checkm_unbinned**](https://github.com/Ecogenomics/CheckM/wiki/Utility-Commands#unbinned) is useful to determine which sequences for an assembly were not binned
* [**checkm2**](https://github.com/chklovski/CheckM2) assesses the quality of metagenome-derived genome bins using machine learning ([paper](https://doi.org/10.1101/2022.07.11.499243))
* :construction: [**gtdbtk**](https://ecogenomics.github.io/GTDBTk/index.html) allows for the taxonomic classification of bacterial and archaeal genomes based on [GTDB](https://gtdb.ecogenomic.org/). ([paper](https://academic.oup.com/bioinformatics/article/36/6/1925/5626182))
* :construction: [**busco**](https://gitlab.com/ezlab/busco/-/releases#5.4.6) assesses genome assembly and annotation completeness with Benchmarking Universal Single-Copy Orthologs ([paper](https://doi.org/10.1002/cpz1.323))
* :construction: [**pirate**](https://github.com/SionBayliss/PIRATE) identifies and classifies orthologous gene families in bacterial pangenomes over a wide range of sequence similarity thresholds ([paper](https://doi.org/10.1093/gigascience/giz119))

# Strain-level analysis

* [**lorikeet**](https://github.com/rhysnewell/Lorikeet) is a within-species variant analysis pipeline for metagenomic communities that utilizes both long and short reads (no paper yet)
  - [**lorikeet_call**](https://rhysnewell.github.io/Lorikeet/usage/variant_calling) for reassembly-based variant calling only
  - [**lorikeet_consensus**](https://rhysnewell.github.io/Lorikeet/usage) for genomes consensus only
  - [**lorikeet_genotype**](https://rhysnewell.github.io/Lorikeet/usage/genotyping) for genotyping and abundance only
* :cyclone: [**strainphlan**](https://github.com/biobakery/MetaPhlAn/wiki/StrainPhlAn-3) tracks individual strains across a large set of samples ([paper](https://doi.org/10.7554/eLife.65088))
* :construction: [**instrain**](https://github.com/MrOlm/inStrain) allows for stain-level analyses for co-occurring genome populations ([paper](https://www.nature.com/articles/s41587-020-00797-0))
* :construction: [**panphlan**](https://github.com/segatalab/panphlan) is a strain-level profiler for gene composition of individual strains ([paper](https://elifesciences.org/articles/65088))
* :construction: [**strainsifter**](https://github.com/bhattlab/StrainSifter) detects a bacterial strain in one or more metagenome(s) ([paper](https://www.nature.com/articles/s41591-018-0202-8?sf200127381=1))
* :construction: [**strainpro**](https://github.com/hsinnan75/StrainPro#download) allows for strain-level profiling ([paper](https://www.biorxiv.org/content/10.1101/807149v1.article-metrics))

# Pipeline suites

* :construction: [**squeezemeta**](https://github.com/jtamames/SqueezeMeta) is a complete metagenomic analysis pipeline ([paper](https://www.frontiersin.org/articles/10.3389/fmicb.2018.03349/full))
* :construction: [**anvio**](https://anvio.org/) integrates multi-omics at scale ([paper1](https://peerj.com/articles/1319/?testing), [paper2](https://www.nature.com/articles/s41564-020-00834-3))

# Visualisation

* :construction: [**graphlan**](https://github.com/biobakery/graphlan) High-quality circular representations of taxonomic and phylogenetic trees.
* :construction: [**mummer2circos**](https://github.com/metagenlab/mummer2circos) Circular bacterial genome plots based on BLAST or NUCMER/PROMER alignments.
