# lakehouse-sismico-aovivo
Pipeline medalhão de terremotos no Databricks

## Estrutura

```
databricks.yml            # definição do bundle e dos targets (dev / prod)
resources/sismos_job.yml  # job: bronze (usgs, emsc) → silver → gold
src/                      # notebooks
```

## Deploy com Databricks Asset Bundles

```bash
databricks auth login --profile dev      # uma vez (ou quando o token expirar)
databricks bundle validate -p dev
databricks bundle deploy   -p dev        # target dev (padrão)
databricks bundle run pipeline_sismico -p dev --params ano=2025

databricks bundle deploy -t prod -p dev  # target prod
```
