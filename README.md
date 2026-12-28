# Computer vision & machine learning

I’m looking for AI and computer vision roles. My projects explore how to evaluate image edits, diagnose shortcuts in classifiers and train policies in simulation. I use Python and NumPy for experiments and C# for simulation.

## Selected experiments

### [Edit Strength](https://github.com/Sunknight0328/edit-strength) · Image editing evaluation

Which images benefit from a weaker edit? On **750 measurements from 75 images**, a risk-based rule reduced semantic violations from 3.60% to 0.67% against a matched random baseline. Background error increased slightly, so the rule missed its joint target. The [evaluation code](https://github.com/Sunknight0328/edit-strength/blob/main/holdout_eval.py) uses paired bootstrap intervals and runs on a CPU.

### [Vision Shortcuts](https://github.com/Sunknight0328/vision-shortcuts) · Distribution shift

A synthetic test changes the background while keeping each object and its pixel noise fixed. Training on all three backgrounds reduced the share of objects whose prediction changed from 100% to 1.5% across five seeds.

[![Shape classification on the same objects with different backgrounds](https://raw.githubusercontent.com/Sunknight0328/vision-shortcuts/main/report.png)](https://github.com/Sunknight0328/vision-shortcuts)

### [Arena Lab](https://github.com/Sunknight0328/arena-lab) · Imitation learning

A C# simulator generates demonstrations for a NumPy policy. In one run, searching the final layer increased wins from **365 to 422** on the same 600 held-out matches against scripted opponents. The [runner](https://github.com/Sunknight0328/arena-lab/blob/main/run.py) checks seed pairs, starting sides and outcomes.

## Reproduce the vision experiment

With Python 3.10+ and NumPy installed, run the following commands on a CPU. The script generates its own images and reports accuracy and prediction changes over five seeds.

```sh
git clone https://github.com/Sunknight0328/vision-shortcuts.git
cd vision-shortcuts
python experiment.py
```

[Inspect the generator and model](https://github.com/Sunknight0328/vision-shortcuts/blob/main/experiment.py) · [Compare the saved runs](https://github.com/Sunknight0328/vision-shortcuts/blob/main/results.json)

## Engineering projects

| Project | What to explore |
| --- | --- |
| [FreshGuard](https://github.com/Sunknight0328/FreshGuard_v22) · [Kotlin version](https://github.com/Sunknight0328/Final-project_FreshGuard) | Compare a React and Capacitor workflow with local Android storage in Room. |
| [Receipt Pantry](https://github.com/Sunknight0328/receipt-mobile) · [FreshMaster](https://github.com/Sunknight0328/freshmaster) | Review receipt totals in integer pence and track separate grocery batches. |
| [Paper Trading Lab](https://github.com/Sunknight0328/paper-trading-lab) | Follow a synthetic order through settlement checks and ledger reconciliation. |
| [Energy Systems Lab](https://github.com/Sunknight0328/energy-systems-lab) | Simulate a heat pump cycle and detect unit errors in a process inventory. |

The project READMEs include reproduction steps, limitations and notes on AI-assisted development.
