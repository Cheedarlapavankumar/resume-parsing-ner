# Resume_parsing_OCR_model

Experimental workspace for **resume parsing** and **named entity recognition (NER)**, with an eventual focus on OCR and layout-aware models.

## Project structure

- `notebooks/`
  - `01_environment_setup.ipynb` – Google Colab–ready environment setup for NER fine-tuning (GPU check, core library installs).
  - `02_dataset_exploration.ipynb` – Exploration of the Kaggle resume NER dataset (`yashpwrr/resume-ner-training-dataset`), including label statistics and basic data quality checks.
- `data/`
  - `README.md` – Explains dataset source and why raw data files are not tracked in git.
- `.gitignore` – Excludes local data dumps and artifacts (e.g., `data/`, `*.zip`, `*.csv`, `*.json`, `*.jsonl`, `*.parquet`, `.kaggle/`).
- `requirements.txt` – Python dependencies for local development / non-Colab environments.

## Usage

1. Create and activate a virtual environment (optional but recommended).
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebooks with Jupyter or VS Code / Cursor to:
   - Prepare the environment for NER fine-tuning (`01_environment_setup.ipynb`).
   - Explore and validate the text-only resume NER dataset (`02_dataset_exploration.ipynb`).

## Notes

- The repository **does not** include any raw resume data; you are expected to download datasets (e.g., from Kaggle) in your own environment.
- Future phases can extend this workspace with OCR pipelines and layout-aware models (e.g., LayoutLM) on top of the current text-only NER exploration.

