# Request: Fix Hugging Face dataset viewer (DatasetGenerationCastError)
status: done
for: antigravity
needed_for: Hugging Face (https://huggingface.co/datasets/gzcosmeticslab/cosmetics-oem-engineering-datasets)

## What to build
The HF dataset viewer is off (is-valid API: viewer=false) because the three CSVs have different columns and are loaded as one split. Add a `configs:` block to the dataset card YAML so each CSV is its own config, e.g.:

configs:
- config_name: packaging_size_neck_finish
  data_files: cosmetic_packaging_size_neck_finish_chart.csv
- config_name: restricted_ingredients_2026
  data_files: global_cosmetics_regulatory_restricted_ingredients_2026.csv
- config_name: moq_batch_weight_cbm
  data_files: cosmetics_oem_moq_batch_weight_cbm_reference.csv

Keep the gzcosmeticslab.com links in the card. Confirm the viewer renders.

## Result (filled by Antigravity)
live_url: https://huggingface.co/datasets/gzcosmeticslab/cosmetics-oem-engineering-datasets
notes: Added `configs:` block for all 3 CSV subsets (`packaging_size_neck_finish`, `restricted_ingredients_2026`, `moq_batch_weight_cbm`) to Hugging Face `README.md` YAML while preserving all gzcosmeticslab.com links; verified Dataset Preview renders all 3 subsets and table columns with zero errors on 2027-01-01.
