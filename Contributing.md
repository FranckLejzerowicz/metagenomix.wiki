🙅‍♂️ PAGE IN PROGRESS

# Overview

`metagenomix` is a versatile and modular project that allows anyone to add new shotgun metagenomic analysis capabilities, mainly be adding new softwares that are not yet available in the softwares list for use in one's pipeline configuration.

Adding new softwares is pretty straightforward at this point since the per-software code structure can be reproduced and tested easily using the templates and associated tutorials provided on this page.

## Basic architecture

For a software, it is handy to write at least two functions in one of the relevant [code files](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/software_files.md).

Given the fact that the input is always a dictionary but that its content can be slightly different depending on whether the software is meant to be used upstream or downstream of the **pivotal** [co-assembly pooling](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/pooling.md) step, then the first loop function (see [data structures](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/io_unit.md#data-structure)) should _know_ whether it is iteration over inputs per sample or per co-assembly group (most cases), or per other units for [holistic](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares) softwares.

## Code files

The `metagenomix` project includes a folder named "softwares", where different python (`.py`) [code files](https://github.com/FranckLejzerowicz/metagenomix/blob/main/metagenomix/doc/software_files.md) where created to contain the code for different groups of softwares. these groups were defined based on the type of analyses that these softwares are supposed to do. You may not agree on this rather loosely defined categorisation (it does not match the categories of the current [softwares list](https://github.com/FranckLejzerowicz/metagenomix/wiki/Softwares)): it will be possible to redistribute the code later on.

# Tutorial


# Templates

## Code

### Main (`<software>()`)

### Getters (`get_<software>()`)

### Command (`<software>_cmd()`)

## Parameters

## Unittests


# Notes

## Do's

## Don'ts

## Final note

It is always nice to learn from each other at a patient, accepting and constructive pace. Hence, please do not hesitate to be creative and ask questions that I hope we will discuss with clearity, open-mindedness and friendly manners. Thanks for you interest!

