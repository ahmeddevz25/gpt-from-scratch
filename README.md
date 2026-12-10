# GPT from Scratch (Andrej Karpathy Video Implementation)

Implementation of Andrej Karpathy's video **"Let's build GPT: from scratch, in code, spelled out."** (`https://youtu.be/kCc8FmEb1nY`).

## Files

- `input.txt` — Tiny Shakespeare dataset (~1.1 MB) used for training.
- `bigram.py` — Baseline Bigram Language Model (Part 1 of the video).
- `gpt.py` — Full Decoder-only Transformer / GPT model with Multi-Head Self-Attention, Feed-Forward layers, Residual Connections, LayerNorm, and Dropout (Part 2 of the video).

## How to Run

Activate the virtual environment and run either script:

```powershell
.\.venv\Scripts\Activate.ps1
python bigram.py
python gpt.py
```

### Note for CPU Training

`gpt.py` uses the exact hyperparameters from the video (~10.79M parameters, designed for GPU). On a CPU-only machine, `bigram.py` finishes in a few seconds, while full `gpt.py` takes a long time unless you lower the hyperparameters at the top of `gpt.py` (see the comment at lines 6–8 of `gpt.py`).
