Creating a pipeline relies on multiple configurations files:

### Mandatory

* [metadata](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/metadata.md): sample metadata file with the sample name as first column
  - [format](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/metadata.md#format)
  - [content](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/metadata.md#content)
  - [augmentation](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/metadata.md#augmentation)
* [pipeline](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pipeline.md): defined the sequence of softwares to run and in which order
* [databases](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/databases.md): paths to the database names that may be used by the pipeline softwares

### Optional

* [parameters](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/parameters.md): user-defined parameters for the software and their resource needs (for HPC jobs)
* [modules](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/modules.md): names of the modules to load (`module load <name>`) for the pipeline softwares
* [co-assembly](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/co-assembly.md): groups of metadata variable factors defining samples to assemble together
* [strains](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/strains.md): lists of species names for which to run strain-level analyses