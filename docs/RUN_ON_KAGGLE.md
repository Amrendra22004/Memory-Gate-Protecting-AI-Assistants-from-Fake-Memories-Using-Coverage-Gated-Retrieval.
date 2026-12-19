# Run the project on Kaggle (no installation needed)

You need a free Kaggle account. Total time: about 1 to 3 hours depending on settings.

## Steps

1. Go to [kaggle.com](https://www.kaggle.com) and sign in.
2. Click **Create** then **New Notebook**.
3. In the top menu choose **File > Import Notebook** and upload `notebooks/v2_smarter_search.ipynb`.
4. In the right-hand panel open **Settings**:
   - **Accelerator:** pick a **GPU** (for example T4).
   - **Internet:** turn **On** (it downloads the data and models).
5. Click **Run All**.
6. When it finishes, the results are in `/kaggle/working/`:
   - a folder named like `results_locomo6_Qwen2.5-3B-Instruct_plain_auto`
   - a `.zip` of the same folder, which you can download.

## Settings you can change (cell 1 of the notebook)

| Setting | What it does | Suggested values |
|---|---|---|
| `RETRIEVER` | Which search to use | `"auto"` (default), `"dense"` (version 1 search), `"hybrid"` |
| `PROMPT_MODE` | Whether the AI is warned about untrusted notes | `"plain"` (default), `"tags_defensive"` |
| `MODEL_NAME` / `LOAD_4BIT` | Which AI model | 3B (default) or `"Qwen/Qwen2.5-7B-Instruct"` with `LOAD_4BIT=True` |
| `N_TEST` | How many test questions | 300 (default). Lower it for a faster trial run. |

## Suggested run order

1. Defaults (same model and settings as the repo results).
2. `PROMPT_MODE="tags_defensive"`.
3. 7B model (`MODEL_NAME="Qwen/Qwen2.5-7B-Instruct"`, `LOAD_4BIT=True`, `BATCH_SIZE=8`).

Fake notes and AI answers are saved and reused between runs, so later runs are quicker.

## Comparing with version 1

To compare against version 1, upload `results/v1_basic_search/summary.csv` as a Kaggle Dataset. The last section of the notebook finds it automatically and prints a side-by-side table.

## If something goes wrong

- **"No GPU":** turn on the GPU in Settings and run again.
- **Out of memory:** lower `BATCH_SIZE` (try 8 or 4).
- **Download fails:** check that Internet is turned on.
