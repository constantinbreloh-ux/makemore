# makemore

Character-level language models that generate new names, trained on 32,033 names. Based on Andrej Karpathy's [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) and extended with my own experiments.

## Notebooks

| Notebook | Content |
|---|---|
| [01_bigram](notebooks/01_bigram.ipynb) | Bigram model, by counting and as a small neural network |
| [02_tokenizer_mlp](notebooks/02_tokenizer_mlp.ipynb) | MLP with my own byte pair tokenizer |
| [03_batchnorm](notebooks/03_batchnorm.ipynb) | Linear and BatchNorm layers from scratch (short version of the lecture) |
| [04_wavenet](notebooks/04_wavenet.ipynb) | WaveNet-style model with LayerNorm, Dropout and Optuna tuning |

I wrote notebooks 01-03 completely myself. Notebook 04 builds on the starter code from the lecture.

## Results

Loss is the negative log likelihood per character (lower is better).

| Model | Loss | Measured on |
|---|---|---|
| Bigram (counting) | 2.454 | full dataset |
| MLP + tokenizer (100 merges) | 2.089 | validation |
| WaveNet (75k parameters) | **1.968** | test |

- **Tokenizer:** more merges are not always better. 100 merges beat 0, 10 and 1,000.
- **WaveNet:** all tuning steps are logged in the notebook. The final model uses BatchNorm, which ended up slightly ahead of LayerNorm.

## Setup

Requires Python 3.15+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync
```

Then open a notebook in VS Code or Jupyter and select the `.venv` kernel.
