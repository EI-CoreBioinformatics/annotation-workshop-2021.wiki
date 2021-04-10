# Minos commands

## A) Quick Minos run without BUSCO

## Commands

## 1. Minos configure command:

```console
minos configure -f --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg -o My_Minos_run \
    --external-metrics External_metrics/external_metrics_workshop.txt --external Config_mikado/external.yaml \
    --genus-identifier ARATH3702 --annotation-version EIv1.0 --use-tpm-for-picking --use-diamond \
    Input_list/list_A_models.txt Config_mikado/scoring_template_v1.7.yaml \
    Inputs/Reference/Athaliana_447_TAIR10_Chr3_clean.fa > minos.configure.My_minos_run.log 2>&1
```


## 2. Minos run command (completes in under 3 minutes):
```console
minos run --no_drmaa --scheduler NONE --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg \
    -o My_Minos_run > minos.run.My_minos_run.log 2>&1 &
```
## 3. Track progress of the Minos job
```console
tail -f minos.run.My_minos_run.log |grep "^rule\|done"
```
NOTE Control+C to exit

## 4. Review output files
```console
cd My_Minos_run/results
ls -ltr
```
- *release.gff3 = GFF3 file of selected genes
- *release.gff3.biotype_conf.summary = summary of gene and transcripts counts for each biotype/confidence classification
- *release.gff3.mikado_stats.txt.summary = summary gene model stats
- *release.collapsed_metrics.summary.tsv = summary of the overall evidence support for gene models in the gene set
- *release.gff3.final_table.tsv = Basic information for each gene model
- *release.gff3.cds.fasta, *release.gff3.cdna.fasta, *release.gff3.pep.fasta = fasta files for CDS, cDNA and proteins
- *release.metrics_oddities.tsv = summary of number of models with selected (odd) characteristics
- *release.busco_final_table.tsv = busco results for input gene sets and the final selected models



## B) Slow run (completes in under 14 minutes):

## Commands with BUSCO

## Minos configure command:

```console
minos configure -f --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg --busco-level p \
    --busco-lineage /home/train/data/brassicales_odb10 --busco-genome-run Inputs/Busco -o My_Minos_run_with_busco \
    --external-metrics External_metrics/external_metrics_workshop.txt --external Config_mikado/external.yaml \
    --genus-identifier ARATH3702 --annotation-version EIv1.0 --use-tpm-for-picking --use-diamond \
    Input_list/list_ALL_models.txt Config_mikado/scoring_template_v1.7.yaml \
    Inputs/Reference/Athaliana_447_TAIR10_Chr3_clean.fa > minos.configure.My_Minos_run_with_busco.log 2>&1
```


## Minos run command:
```console
minos run --no_drmaa --scheduler NONE --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg \
    -o My_Minos_run_with_busco > minos.run.My_Minos_run_with_busco.log 2>&1
```

