# Inappropriate Advertising Content Detection

This semester project benchmarks text and image classifiers for content moderation. It uses public datasets of comments and images to study how different models detect violent and sexual content.

## Experiments

| Input | Baselines | Zero-shot comparison |
| --- | --- | --- |
| Text | TF-IDF with LinearSVC, logistic regression, and random forest in scikit-learn | Gemini 3.5 Flash-Lite via the Gemini API |
| Images | ResNet-18 and MobileNet V3 Large in PyTorch and torchvision | Gemini 3.5 Flash-Lite via the Gemini API |

The completed Gemini pilots compare the models on the same 60 held-out examples per content category. The [experiment report](results/vyskumny_zaznam_porovnanie_cnn_baseline_a_vlm.md) summarizes accuracy, precision, recall, F1, runtime, and limitations. The [text results](results/text_baseline_vs_gemini-3.5-flash-lite.csv) and [image results](results/image_baseline_vs_gemini-3.5-flash-lite.csv) are available as CSVs.

## Run the notebooks

1. Open the notebooks in Jupyter or Google Colab and install the Python dependencies with `python -m pip install -r requirements`.
2. Provide `train.csv` for text and the `data_violence/` and `data_sexual/` folders for images in the notebook's working directory. Datasets and trained model files are kept outside Git.
3. Run the [text baseline](notebooks/lm_text_analysis.ipynb) or [image baseline](notebooks/lm_picture_analysis.ipynb) to train and save the classifiers.
4. Install `google-genai` and `Pillow`, set `GEMINI_API_KEY` in Colab Secrets or the environment, and run the [text pilot](notebooks/llm_text_analysis.ipynb) or [image pilot](notebooks/vlm_picture_analysis.ipynb).

The [semester project report](index.md) describes the planned next phase, which focuses on misleading ads, dark patterns, and model error analysis.
