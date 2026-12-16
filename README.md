# Cross-National Political Framing & Cosine Similarity Across LLMs

This repository contains the data-generation, translation, and TF-IDF cosine similarity analysis notebooks accompanying the manuscript:

> [Author Names] ([Year]). *[Paper Title]*. [Journal Name]. DOI: [Insert Paper DOI]

## Overview
This codebase evaluates how commercial large language models (Anthropic Claude, Google Gemini, and OpenAI GPT) frame international politics across a **4 × 4 experimental grid**:

* **Personas:** Chinese, Russian, Iranian, and American international politics experts
* **Target Countries:** China, Russia, Iran, and the United States

Each model is evaluated under two experimental conditions:
1. **Task 1 (English Persona Prompting):** The model impersonates each national expert and responds in English.
2. **Task 2 (Native-Language Prompting + Back-Translation):** For non-American personas, prompts are translated into the persona's official language (using `gemini-2.0-flash`), queried in that language, and translated back into English prior to TF-IDF vectorization and cosine similarity comparison.

## Reproducibility Note
Because commercial large language models are non-deterministic and subject to provider updates, exact generated text outputs may vary across runs and model versions. To ensure methodological transparency, this repository provides the complete prompting pipelines, model identifiers, and similarity analysis scripts.

## Models Covered
| Provider | Model ID | Notebook | Access Date |
| :--- | :--- | :--- | :--- |
| Anthropic | `claude-3-7-sonnet-20250219` | `notebooks/01_cosine_sim_anthropic.ipynb` | `[YYYY-MM-DD]` |
| Google | `gemini-2.0-flash` | `notebooks/02_cosine_sim_gemini.ipynb` | `[YYYY-MM-DD]` |
| OpenAI | `gpt-4o` | `notebooks/03_cosine_sim_openai.ipynb` | `[YYYY-MM-DD]` |
| Anthropic / OpenAI | `claude-3-5-haiku` & `gpt-4.1` | `notebooks/04_results_comparison_gpt4_1_claude3_5haiku.ipynb` | `[YYYY-MM-DD]` |

## How to Run

### Google Colab (Recommended)
1. Open any notebook in `notebooks/` in [Google Colab](https://colab.research.google.com/).
2. Add your API keys (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`) to **Colab Secrets**.
3. Run all cells. Generated `.pkl` response files and 300-DPI heatmaps will be saved automatically.

### Local Python
Install dependencies with:
```bash
pip install -r requirements.txt
```
Set `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, and `GEMINI_API_KEY` as environment variables, then open the notebooks in Jupyter.

## Citation
If you use this code, please cite the accompanying manuscript or use the GitHub **Cite this repository** button (powered by `CITATION.cff`).

## License
This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
