# Minos commands

## 1. Quick run (completes in under 3 minutes):

## Commands

## Minos configure command:

```console
minos configure -f --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg -o My_Minos_run \
    --external-metrics External_metrics/external_metrics_workshop.txt --external Config_mikado/external.yaml \
    --genus-identifier ARATH3702 --annotation-version EIv1.0 --use-tpm-for-picking --use-diamond \
    Input_list/list_A_models.txt Config_mikado/scoring_template_v1.7.yaml \
    Inputs/Reference/Athaliana_447_TAIR10_Chr3_clean.fa > minos.configure.My_minos_run.log 2>&1
```


## Minos run command:
```console
minos run --no_drmaa --scheduler NONE --mikado-container /ei/software/cb/mikado/2.2.0/x86_64/mikado-2.2.0.simg \
    -o My_Minos_run > minos.run.My_minos_run.log 2>&1
```


## 2. Slow run (completes in under 14 minutes):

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