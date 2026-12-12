# Publication guide and genome quality summary

The repository accompanies the manuscript on Serbian *Xanthomonas euvesicatoria* pv. *euvesicatoria* strains from pepper. The [preprint DOI](https://doi.org/10.1099/acmi.0.001138.v1) and [Zenodo DOI](https://doi.org/10.5281/zenodo.18230246) are recorded in the existing README; latest publication status has not been independently verified.

## Genome resources

| Strain | Assembly | BioSample | WGS master |
| --- | --- | --- | --- |
| X13 | GCA_030345975.2 | SAMN35794986 | JAUALM000000000 |
| X22 | GCA_030345985.2 | SAMN35794987 | JAUALL000000000 |
| X31 | GCA_030345955.2 | SAMN35794988 | JAUALK000000000 |

Source: [assembly methods](01-genome-de-novo-assembly/README.md), BioProject [PRJNA985260](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA985260).

## Archived genome quality

| Metric | X13 | X22 | X31 |
| --- | ---: | ---: | ---: |
| Total length (all contigs), bp | 5279639 | 5099034 | 5095014 |
| All contigs | 98 | 76 | 76 |
| QUAST included contigs | 98 | 76 | 75 |
| QUAST included length, bp | 5279639 | 5099034 | 5094518 |
| N50, bp | 174751 | 294195 | 244298 |
| GC (%) | 64.57 | 64.70 | 64.70 |
| CheckM completeness (%) | 99.94 | 99.94 | 99.94 |
| CheckM contamination (%) | 0.03 | 0.03 | 0.03 |

![Archived N50 comparison](docs/figures/assembly-n50.svg)

Sources: [QUAST report](02-quast/quast_results/results_2025_09_22_20_15_44/report.tsv) and [CheckM QA format 1](03-checkm/checkm_qa.1.txt). The two QUAST length/count definitions are retained explicitly. Marker-based completeness is not proof of complete replicons or accuracy in repeats.

## Software provenance

| Software | Archived environment version | Reference |
| --- | --- | --- |
| Unicycler | 0.5.1 | [Wick et al. (2017)](https://doi.org/10.1371/journal.pcbi.1005595) |
| QUAST | 5.3.0 | [Gurevich et al. (2013)](https://doi.org/10.1093/bioinformatics/btt086) |
| CheckM | 1.2.4 | [Parks et al. (2015)](https://doi.org/10.1101/gr.186072.114) |
| FastANI | 1.34 | [Jain et al. (2018)](https://doi.org/10.1038/s41467-018-07641-9) |

Versions are from retained package inventories, not independent execution tests.

## Evidence guide

The [main README](README.md) links historical phylogenomic trees, ANI results, assembly methods and other manuscript-associated records. Preserve the distinctions between historical analyses and later database records. This guide does not validate individual comparative annotations or biological phenotypes.
