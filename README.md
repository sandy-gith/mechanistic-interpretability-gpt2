# Understanding Mechanistic Interpretability of GPT-2 Small

### A Hands-on Learning Project: Attention Analysis, Induction Heads and Activation Patching

## About This Project

This repository documents my learning journey into mechanistic interpretability of Transformer-based language models.

The goal is to understand how small language models process information internally, how attention mechanisms operate, and how internal representations influence next-token predictions.

Rather than treating a language model as a black box, this project explores its internal computations through practical experiments using GPT-2 Small, PyTorch and TransformerLens.

The project combines theoretical learning, mathematical understanding, hands-on implementation and experimental observation.

## Learning Objectives

Through this project, I aim to develop a practical understanding of:

- Transformer architecture and self-attention mechanisms.
- Token embeddings and positional representations.
- Attention heads and their computational behaviour.
- Residual streams and internal activations.
- Induction heads and in-context pattern retrieval.
- Logits, probability distributions and next-token prediction.
- Attention-head ablation and causal interventions.
- Activation patching and internal information flow.
- Experimental controls and reproducibility.

## What I Am Exploring

### 1. Transformer Architecture

Understand the architecture of GPT-2 Small, including its embedding layer, Transformer blocks, attention heads, MLP layers and residual connections.

### 2. Attention Analysis

Inspect attention patterns and visualize how different attention heads distribute attention across input tokens.

### 3. Induction Heads

Explore how attention heads may recognize repeated sequences and retrieve previously observed token continuations.

### 4. Attention-Head Ablation

Experiment with disabling selected attention-head outputs and observe how model predictions change.

### 5. Activation Patching

Learn how internal activations can be replaced between different forward passes to investigate the computational mechanisms responsible for model behaviour.

### 6. Experimental Analysis

Compare baseline and intervened model predictions using quantitative metrics and visualizations.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming and experimentation |
| PyTorch | Deep learning and tensor operations |
| TransformerLens | Transformer interpretability |
| GPT-2 Small | Pretrained language model |
| NumPy | Numerical computations |
| Pandas | Experimental data analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive experimentation |
| Git and GitHub | Version control and documentation |

## Project Structure

```text
mechanistic-interpretability-gpt2/
│
├── notebooks/
│   ├── 01_model_exploration.ipynb
│   ├── 02_attention_analysis.ipynb
│   ├── 03_ablation_experiments.ipynb
│   ├── 04_activation_patching.ipynb
│   └── 05_results_and_analysis.ipynb
│
├── src/
│   ├── model.py
│   ├── tokenization.py
│   ├── dataset.py
│   ├── attention_analysis.py
│   ├── interventions.py
│   └── metrics.py
│
├── data/
│   ├── prompts.json
│   └── README.md
│
├── experiments/
│   ├── run_baseline.py
│   ├── run_attention_scan.py
│   ├── run_ablation.py
│   └── run_patching.py
│
├── results/
│   ├── baseline/
│   ├── attention/
│   ├── ablation/
│   ├── patching/
│   └── figures/
│
├── report/
│   ├── methodology.md
│   └── limitations.md
│
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

## Learning Roadmap

| Phase | Topic | Status |
|---|---|---|
| 1 | GPT-2 architecture and baseline prediction | In progress |
| 2 | Attention mechanisms and attention visualization | Planned |
| 3 | Induction-head identification | Planned |
| 4 | Attention-head ablation | Planned |
| 5 | Activation patching | Planned |
| 6 | Results analysis and documentation | Planned |

## Learning Approach

Each notebook will contain:

1. Conceptual explanation of the topic.
2. Relevant mathematical foundations.
3. Step-by-step Python implementation.
4. Visualization of internal model behaviour.
5. Experimental observations.
6. Interpretation of results.
7. Limitations and further questions.

The objective is not simply to execute existing code, but to understand what each operation does, why it is performed and what can be inferred from its results.

## Reproducibility

Experiments will document:

- Model configuration.
- Software dependencies.
- Input sequences.
- Random seeds.
- Experimental parameters.
- Evaluation metrics.

The notebooks and supporting scripts will be organized so that experiments can be independently executed and their outputs examined.

## Learning Resources

- [TransformerLens Documentation](https://transformerlensorg.github.io/TransformerLens/)
- [GPT-2 Paper](https://openai.com/index/better-language-models/)
- [Neel Nanda's Mechanistic Interpretability Resources](https://www.neelnanda.io/)
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)

## Project Status

This is an ongoing personal learning project.

The repository will evolve as I explore Transformer internals, implement interpretability techniques and develop a deeper understanding of how language models process information.

**Learning by implementing, experimenting and understanding.**