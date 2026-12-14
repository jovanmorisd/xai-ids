# XAI-IDS: Explainable Network Intrusion Detection

Explainable intrusion detection on CIC-IDS2018 using SHAP-grounded LLM explanations and automated alert triage.

An XGBoost classifier flags the attack. SHAP picks out the features behind each decision. A small local LLM (Phi-3-mini) turns those features into a plain-English explanation and gives the alert an urgency score, so an analyst sees what happened and why.

Paper: [paper/XAI-IDS_paper.pdf](paper/XAI-IDS_paper.pdf)

## Pipeline

```
network flow -> XGBoost classifier -> SHAP TreeExplainer (top-3 features)
             -> Phi-3-mini-4k-instruct (4-bit NF4) -> explanation + urgency score (1-5)
```

- **Classifier:** XGBoost, 300 estimators, max depth 8, learning rate 0.1
- **Explainer:** SHAP TreeExplainer; the top 3 features per prediction are passed to the LLM
- **LLM:** `microsoft/phi-3-mini-4k-instruct`, quantized to 4-bit with bitsandbytes
- **Data:** CIC-IDS2018, 6 classes (Benign, Botnet, Brute Force, DDoS, DoS, Web Attacks), 53,149 training and 22,779 test samples
- **Hardware:** RTX 4060 laptop GPU

## Results

| Metric | Value |
|---|---|
| Accuracy | 90.04% |
| Macro F1 | 0.909 |
| Explanation faithfulness (mentions the top SHAP features) | 0.853 |
| LLM-as-Judge composite score | 4.28 / 5 |
| Ablation: faithfulness with SHAP vs without | 0.800 vs 0.167 (+0.633) |
| Urgency vs model confidence correlation | r = 0.421 |

For comparison, using the LLM alone as the classifier gave only 23.8% accuracy. That is why the LLM explains decisions here rather than making them.

## Notebooks

The final version is `notebooks/17_XAI_Explainer_FINAL_CODE.ipynb`. The rest show how the project got there.

| Notebook | What it does |
|---|---|
| 01_preprocessing | Cleans the dataset and builds the train/test splits |
| 02_embedding_and_retrieval | Early embedding and retrieval experiments |
| 03_llm_experiments, 03_llm_experiments2 | First tries at using an LLM as the classifier |
| 05 to 10 (cicids2018_*) | XGBoost experiments and tuning on CIC-IDS2018 |
| 11_cicids2018_phi3 | Adds Phi-3 explanations |
| 13_phi3_feature_comparison | Compares the features given to the LLM |
| 15, 16 (novel_hybrid_approach, xai_llm_explainer) | Hybrid classifier and explainer drafts |
| 17_XAI_Explainer_FINAL_CODE | Final pipeline: classifier, SHAP, explanations, triage, evaluation |

## Running

1. Download CIC-IDS2018 and run `01_preprocessing.ipynb` to create `train_index.csv` and `test_inference.csv`. The dataset is not in this repo, and the data paths in the notebooks point to the original machine, so change them first.
2. Install the dependencies:
   ```
   pip install pandas numpy scikit-learn xgboost shap matplotlib seaborn scipy tqdm torch transformers accelerate bitsandbytes
   ```
3. Run `17_XAI_Explainer_FINAL_CODE.ipynb`. The 4-bit Phi-3 model needs a CUDA GPU.

## Team

- Jovan Moris D
- Shri Harie Vignesh R D
- Ravulapally Goutham
