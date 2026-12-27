# NeuroLens

Pathway's [Dragon Hatchling (BDH)](https://github.com/pathwaycom/bdh) is a language model architecture that claims sparse, modular, brain-like activity. NeuroLens is a set of tools for checking that: open up a small BDH model, turn its activity into a graph, measure how sparse and modular it is, and see whether that goes along with forgetting less and reasoning over longer text.

## Status: work in progress

**There are no measured results here yet.** The files in `results/` are sample values that let us build the dashboard. They are not measurements, even where a file or the dashboard says "MEASURED", and nothing should be concluded from them.

| Part | State |
| --- | --- |
| Structural metrics: sparsity, modularity, degree distribution, power-law fit | Written, with tests for the power-law fit |
| Graph extraction from activations and weights | Written |
| Continual learning and long-context experiments | Written, no results published |
| Model loaders for BDH and the Transformer baseline (`src/models/`) | Missing from the repo, so the experiments and the tests cannot start from a fresh clone |
| Dashboard (React) and results API (Express) | Work, with the sample data |

## How it is meant to work

```text
small BDH model and a Transformer of similar size
        |
        v
record activations -> build an interaction graph -> structural metrics
        |
        +--> learn task A, then task B: how much of A is forgotten?
        +--> long-context tasks: how does accuracy fall with length?
        |
        v
dashboard: structure on one side, behaviour on the other
```

## What we will and will not claim

- The model is small. Whatever we find may not hold at a larger scale.
- What counts as a node and an edge is a choice, written down in [graph_definition.md](DOCUMENTATION/graph_definition.md).
- With a few seeds we can show that structure and behaviour go together, not that one causes the other.
- Every result will come with a randomised control graph and a Transformer baseline.

## Run what works today

The dashboard with sample data:

```bash
cd frontend/server && npm install && npm start      # results API on :3001
cd frontend/client && npm install && npm run dev    # dashboard on :5173
```

## Next steps

1. Commit the model loaders. The `models/` rule in `.gitignore` currently hides `src/models/`.
2. Add `bdh` as a proper git submodule.
3. Train the small models and run both experiments on at least three seeds.
4. Replace everything in `results/` and put the real tables here.

## Team

[Abhinav Garg](https://github.com/abhnvgrg) and [Aditya Dwivedi](https://github.com/aditya123000). More detail in [TECHNICAL_DOCS.md](TECHNICAL_DOCS.md).
