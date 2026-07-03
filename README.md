# NeuralPhy

Coursework solutions and assignment notebooks, organized by assignment number. Content spans a general algorithmic puzzle exercise and a machine-learning assignment on gradient descent and logistic regression.

## Structure

```
Assignment-0/
├── ASSGN0.ipynb              # Assignment notebook (template, questions only)
└── Solutions/
    ├── part-1/
    │   ├── input.txt
    │   ├── output.txt
    │   └── part-1.py
    └── part-2/
        ├── input.txt
        ├── output.txt
        └── part-2.py

Assignment-1/
├── 240318_ASSGN1.ipynb        # Completed solution notebook
└── ROLLNUMBER_ASSGN1.ipynb    # Assignment template
```

### Assignment-0: Scratchcard Points

A two-part puzzle (in the style of Advent of Code) based on parsing scratchcard lines of the form `Card X: <winning numbers> | <your numbers>`:

- **Part 1** (`part-1.py`) — For each card, counts matches between the winning numbers and your numbers, and scores it as `2^(matches - 1)` points, multiplied by the card number. Prints per-card details and a final summed answer.
- **Part 2** (`part-2.py`) — Simulates a "chain reaction" where each match on a card wins you additional copies of the following N cards, then reports the total number of scratchcards accumulated after processing all 220 cards.

Each part reads from its own local `input.txt` and can be run directly:

```bash
cd Assignment-0/Solutions/part-1 && python part-1.py
cd Assignment-0/Solutions/part-2 && python part-2.py
```

### Assignment-1: Gradient Descent & Logistic Regression

A machine-learning notebook assignment with two questions:

- **Question 1** — Implements gradient descent from scratch for linear regression on data generated via `sklearn.datasets.make_regression`, using the Mean Squared Error cost function. Fills in the update rule, cost tracking, and plots of the cost curve and the fitted line.
- **Question 2** — Extends the approach to logistic regression, using a sigmoid activation and the Binary Cross-Entropy cost function.

`ROLLNUMBER_ASSGN1.ipynb` is the blank template with `[CODE BLOCK]` markers; `240318_ASSGN1.ipynb` is the filled-in solution.

## Requirements

- Python 3
- `numpy`
- `matplotlib`
- `scikit-learn`

Install with:

```bash
pip install numpy matplotlib scikit-learn
```

## Usage

Open the notebooks in Jupyter or Google Colab:

```bash
jupyter notebook Assignment-1/240318_ASSGN1.ipynb
```

The Assignment-0 puzzle scripts are standalone and run from the command line as shown above.
