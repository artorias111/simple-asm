# simple-asm

A pipeline to assemble, filter, and scaffold genomes with HiFi + Hi-C reads. 

## Usage
The parameters you need to fill in are in a custom config file. The template for the config file is `config_template`. Here's the easiest way to assemble a genome with `simple-asm`.  

Note: `nextflow.config` holds hardcoded paths to the tools and databases on the Polar2020 cluster. To run elsewhere, point these paths to your own installs.

1. Copy, fill and modify `config_template`. Fill in the paths and id with single quotes. Get the taxid from ncbi (https://www.ncbi.nlm.nih.gov/datasets/taxonomy/tree/). Integers need not be filled in with quotes. 
2. run with Nextflow, passing your config file with `-c config_template`.  

`nextflow run artorias111/simple-asm -c config_template`


#### run only quast and busco for assembly directories
You can use an existing assembly and run assembly metrics on them with the mode `qbu`, passed as a flag during run time. This doesn't need you to copy any config files or templates. you still need to provide an ID. Here's how you'd run the `qbu` mode: 

```shell
nextflow run artorias111/simple-asm --mode qbu --outdir . --genome /path/to/assembly.fa --id asm-id
```

#### Results
Results are in the `work` directory, but you also have access to the symlinks of the actual files organized in the `results` directory, so you're not lost in the sea of hex-coded directories in `work`. 


Note: the scaffolding step never fails the run. If YaHS fails, it writes empty output files and the pipeline continues. Check `results/yahs` before using the output.

#### Tools used in the pipeline
Versions are those used in the Polar2020 environments.
- hifiasm v0.25 (https://github.com/chhylp123/hifiasm)
- NCBI FCS-GX and FCS-adaptor v0.5.5 (https://github.com/ncbi/fcs)
- bwa-mem2 v2.2.1 (https://github.com/bwa-mem2/bwa-mem2)
- samblaster v0.1.26 (https://github.com/GregoryFaust/samblaster)
- SAMtools (https://github.com/samtools/samtools)
- YaHS v1.2.2 (https://github.com/c-zhou/yahs)
- Juicer tools v2.20.00 (https://github.com/aidenlab/juicer)
- QUAST v5.3.0 (https://github.com/ablab/quast)
- BUSCO v5.8.3 (https://gitlab.com/ezlab/busco)

#### License
MIT, see `LICENSE`.
