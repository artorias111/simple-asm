# simple-asm

A pipeline to assemble, filter, and scaffold genomes with PacBio HiFi + Hi-C reads.

The default assembly pipeline for 4 researchers in two labs. An assembly takes about 2 days, down from about a week of running scripts by hand.

- Takes raw HiFi and Hi-C reads, gives you a scaffolded genome assembly and a Hi-C contact map.
- Removes adapters and contaminants before scaffolding.
- Runs QUAST and BUSCO after every step, so you can see what each step did to your assembly.
- Already have an assembly? Run [only the metrics](#only-quast-and-busco).

## Workflow

```mermaid
flowchart TB
    hifi[/HiFi reads/] --> hifiasm
    hic[/Hi-C reads/] --> hifiasm
    hifiasm["<b>Assemble</b><br/>hifiasm"] --> fcs["<b>Clean</b><br/>FCS-GX, FCS-adaptor"]
    fcs --> yahs["<b>Scaffold</b><br/>bwa-mem2, YaHS"]
    hic --> yahs
    yahs --> asm[/scaffolded assembly/]
    yahs --> map[/Hi-C contact map/]
    hifiasm -.-> qc["<b>QC</b><br/>QUAST, BUSCO"]
    fcs -.-> qc
    yahs -.-> qc
```

## Quick start

1. Copy `config_template` and fill it in. Paths and the id need single quotes, integers don't.

```groovy
params {
  hifi_reads = '/path/to/hifi_dir'   // directory with your .gz HiFi reads
  hic1 = '/path/to/hic_R1.fastq.gz'
  hic2 = '/path/to/hic_R2.fastq.gz'

  id = 'my_fish'
  taxid = 8030                       // from https://www.ncbi.nlm.nih.gov/datasets/taxonomy/tree/
  nthreads = 18
}
```

2. Run it with Nextflow.

```shell
nextflow run artorias111/simple-asm -c config_template
```

`nextflow.config` holds hardcoded paths to the tools and databases on our lab's cluster. To run elsewhere, point these paths to your own installs. The BUSCO lineage is set to `actinopterygii_odb12` (ray-finned fishes), so change that too if you don't work on fish.

## Outputs

Everything is in `results/`, as symlinks to the actual files, so you're not lost in the sea of hex-coded directories in `work/`.

| Directory | Contents |
|---|---|
| `hifiasm/` | primary assembly, log |
| `fcs/` | assembly without adapters and contaminants |
| `yahs/` | final scaffolds, and `.hic` + `.assembly` files for manual curation in Juicebox |
| `quast/` | contiguity (N50 and friends), after each step |
| `busco/` | gene completeness, after each step |

The scaffolding step never fails the run. If YaHS fails, it writes empty output files and the pipeline continues. Check `results/yahs` before using the output.

## Only QUAST and BUSCO

Use the `qbu` mode to get assembly metrics on an existing assembly. No config file needed, but you still have to give it an ID.

```shell
nextflow run artorias111/simple-asm --mode qbu --outdir . --genome /path/to/assembly.fa --id asm-id
```

## Tools

| Tool | Version | Does |
|---|---|---|
| [hifiasm](https://github.com/chhylp123/hifiasm) | 0.25 | assembly |
| [NCBI FCS](https://github.com/ncbi/fcs) | 0.5.5 | adapter and contaminant removal |
| [bwa-mem2](https://github.com/bwa-mem2/bwa-mem2) | 2.2.1 | Hi-C read mapping |
| [samblaster](https://github.com/GregoryFaust/samblaster) | 0.1.26 | marks duplicates |
| [SAMtools](https://github.com/samtools/samtools) | | BAM filtering |
| [YaHS](https://github.com/c-zhou/yahs) | 1.2.2 | scaffolding |
| [Juicer tools](https://github.com/aidenlab/juicer) | 2.20.00 | contact map |
| [QUAST](https://github.com/ablab/quast) | 5.3.0 | contiguity |
| [BUSCO](https://gitlab.com/ezlab/busco) | 5.8.3 | completeness |

## License

MIT, see `LICENSE`.
