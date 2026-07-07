# LEARNING_PYTORCH

My first hands-on project with neural networks in PyTorch — built two classifiers from scratch to learn the fundamentals of building, training, and evaluating models with `nn.Module`.

## What's Inside

- **`iris_neural_network.ipynb`** — Multi-class classification on the classic Iris dataset (3 species)
- **`diabetes.ipynb`** — Binary classification (OOP-based pipeline) on the Pima Indians Diabetes dataset

## Approach

Both notebooks use a simple feedforward `NeuralNetwork` class (`nn.Module`) with 3 linear layers and ReLU activations, trained for 100 epochs using the Adam optimizer.

| | Iris | Diabetes |
|---|---|---|
| Problem type | Multi-class (3 classes) | Binary |
| Loss function | `CrossEntropyLoss` | `BCEWithLogitsLoss` |
| Architecture | 4 → 5 → 5 → 3 | 8 → 5 → 5 → 1 |
| Structure | Functional | OOP (`Diabetes` class) |
| Accuracy | 100% | 82.47% |

## Results

- **Diabetes:** 82.47% accuracy — reproducible, using `random_state=42` on the train/test split and `torch.manual_seed(42)`.
- **Iris:** 100% accuracy — note: this run didn't fix `random_state` on the split, so results may vary slightly between runs. A good next iteration would be to lock this down for full reproducibility.

## What I Learned

- `torch.argmax()` is used for multi-class problems to pick out the biggest logit value, since it's most likely to be the correct predicted class.
- `(predictions >= 0.5).float()` is used for binary classification problems instead, since binary outputs are framed as a 0–1 decision rather than picking from multiple classes.
- `torch.manual_seed(42)` is the neural network equivalent of `random_state=42` in traditional ML — it makes weight initialization and training reproducible, and should be called right after your imports.
- Loss functions come paired with an activation function working under the hood: `BCEWithLogitsLoss` uses **sigmoid** internally (for binary classification), while `CrossEntropyLoss` uses **softmax** internally (for multi-class classification).

## Setup

```bash
pip install torch pandas scikit-learn
```

## Run

Open either notebook in Jupyter and run all cells top to bottom.# LEARNING_PYTORCH

My first hands-on project with neural networks in PyTorch — built two classifiers from scratch to learn the fundamentals of building, training, and evaluating models with `nn.Module`.

## What's Inside

- **`iris_neural_network.ipynb`** — Multi-class classification on the classic Iris dataset (3 species)
- **`diabetes.ipynb`** — Binary classification (OOP-based pipeline) on the Pima Indians Diabetes dataset

## Approach

Both notebooks use a simple feedforward `NeuralNetwork` class (`nn.Module`) with 3 linear layers and ReLU activations, trained for 100 epochs using the Adam optimizer.

| | Iris | Diabetes |
|---|---|---|
| Problem type | Multi-class (3 classes) | Binary |
| Loss function | `CrossEntropyLoss` | `BCEWithLogitsLoss` |
| Architecture | 4 → 5 → 5 → 3 | 8 → 5 → 5 → 1 |
| Structure | Functional | OOP (`Diabetes` class) |
| Accuracy | 100% | 82.47% |

## Results

- **Diabetes:** 82.47% accuracy — reproducible, using `random_state=42` on the train/test split and `torch.manual_seed(42)`.
- **Iris:** 100% accuracy — note: this run didn't fix `random_state` on the split, so results may vary slightly between runs. A good next iteration would be to lock this down for full reproducibility.

## What I Learned

- `torch.argmax()` is used for multi-class problems to pick out the biggest logit value, since it's most likely to be the correct predicted class.
- `(predictions >= 0.5).float()` is used for binary classification problems instead, since binary outputs are framed as a 0–1 decision rather than picking from multiple classes.
- `torch.manual_seed(42)` is the neural network equivalent of `random_state=42` in traditional ML — it makes weight initialization and training reproducible, and should be called right after your imports.
- Loss functions come paired with an activation function working under the hood: `BCEWithLogitsLoss` uses **sigmoid** internally (for binary classification), while `CrossEntropyLoss` uses **softmax** internally (for multi-class classification).

## Setup

```bash
pip install torch pandas scikit-learn
```

## Run

Open either notebook in Jupyter and run all cells top to bottom.
