# Stance Detection in Arabic Tweets on Electric Vehicles

This repository contains the code used to analyze stance toward electric vehicles in Arabic tweets.

| File | Description |
| :---- | :---- |
| `01_arabert_training.ipynb` | Fine-tune and evaluate AraBERTv0.2-Twitter |
| `02_marbert_training.ipynb` | Fine-tune and evaluate MARBERT |
| `03_llm_benchmarks.ipynb` | Evaluate GPT-4o-mini and Gemini 2.5 Flash using zero-shot prompting |
| `04_temporal_thematic_analysis.ipynb` | Analyze tweet volume, stance over time, and topics in favorable and opposing tweets |

## Running the Notebooks

The benchmarks use `data/ev_labeled_dataset_1095.csv` from Dataverse with a hydrated `tweet_text` column and the split IDs in `splits/`. The analysis requires `outputs/ev_final_analytic_dataset_191621.csv.gz`, which is not included in this repository.

## Dataset

The associated [Harvard Dataverse dataset](https://doi.org/10.7910/DVN/2HVS8L) contains tweet identifiers, metadata, and stance annotations for 1,095 of the 191,621 tweets.

Kurdi, M. (2026). [A decade-long dataset of Arabic tweets on electric vehicles with stance annotations](https://doi.org/10.1016/j.dib.2026.113425). *Data in Brief, 69*, 113425\.

&nbsp;