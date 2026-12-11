# LLM Software Metric Stability

Research code for studying software metric stability under behavior-preserving LLM-based code rewriting.

## Notebooks

| Notebook | Purpose |
|---|---|
| 01_APPS_Baseline_Preparation | Validate baseline programs, calculate metrics and export tests |
| 02_Qwen_Rewriting_and_Metric_Analysis | Qwen generation, validation, metrics, RQ1–RQ3 and supplementary analyses |
| 03_DeepSeek_Rewriting_and_Metric_Analysis | DeepSeek generation, validation, metrics and RQ1–RQ3 |
| 04_AST_Structural_Diversity | Compute structural similarity for validated Qwen rewrites |
| 05_AST_Threshold_Sensitivity | Analyze existing AST similarity records |
| 06_APPS_Dataset_Descriptive_Analysis | Supplementary APPS dataset analysis |

## Running the notebooks

Use Google Colab with a GPU for model generation. Run notebook 01 before 02 and 03; run 04 and 05 after the relevant Qwen artifacts are available. Notebook 05 requires `AST_structural_similarity_2500.csv`, which is not included here. Notebook 06 is supplementary. Review all configured Google Drive paths and install dependencies using the notebook cells. Some supplementary cells inspect pre-existing CSVs rather than producing them.

Dependencies used include datasets, pandas, numpy, matplotlib, scipy, transformers, accelerate, bitsandbytes, radon, cognitive-complexity and PyTorch. Exact environment versions are not established by this archive.

## Scope and availability

This archive contains research notebooks only, not the generated datasets, checkpoints, result CSVs or a complete cross-model replication package. Outputs were cleared. The original executable code is retained; documentation and filenames were improved. End-to-end execution has not been verified. Passing supplied tests is not a proof of semantic equivalence.

## Safety

Generated Python programs are untrusted. Execute them in an isolated environment with no credentials, sensitive files or unnecessary network access. Do not rely on a subprocess timeout as a security boundary.

## Resources

- APPS: https://github.com/hendrycks/apps
- Qwen: https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct
- DeepSeek: https://huggingface.co/deepseek-ai/deepseek-coder-6.7b-instruct
