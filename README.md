# Agentic AV Safety Decision Support with Uncertainty Quantification

Reproducible implementation of an uncertainty-aware, agent-based decision-support pipeline for autonomous-vehicle safety, evaluated on a public synthetic benchmark.

## What the notebook does

`AutonomousDriving_Safety_Revision.ipynb` runs the complete analysis end to end:

1. **Dataset audit** – recovers the deterministic rule that generates the behaviour labels (Follow, Lane Change, Overtake, Stop, Yield) from five of the eighteen variables.
2. **Behaviour prediction** – stratified 60/20/20 split (seed 42), ten candidate classifiers compared on the validation set, Random Forest retained, single evaluation on the test set.
3. **Uncertainty and calibration** – normalised entropy of the forest votes, validation against the distance to the rule boundaries, out-of-fold error detection, Expected Calibration Error and isotonic recalibration.
4. **Explanations** – LIME audit against the known labelling rule.
5. **Counterfactuals** – DiCE under three intervention sets (unconstrained, controllable variables only, kinematically consistent braking).
6. **Agents** – Environment Monitoring, Safety Decision and Recommendation agents exchanging logged messages; kinematic risk rules (time to collision, stopping distance, sight distance) and an action ladder with risk re-evaluation.
7. **Closed-loop kinematic evaluation** – longitudinal simulation (1,000 test records × 20 seeds) comparing prediction-only, sequential, agentic and reference policies.

All tables and figures are written to the working directory, together with `results.json`.

## Data

The dataset is not redistributed here. Download `autonomous_driving_expanded_dataset.csv` from its original source:

<https://www.kaggle.com/datasets/ziya07/entrepreneurial-ability-assessment-dataset> ("Autonomous Driving Sensor-Kinematics Dataset")

and place it at `MyDrive/Datasets/AutonomousDriving/autonomous_driving_expanded_dataset.csv` (Google Colab), or edit the path in the first code cell.

## Running

Open the notebook in Google Colab and run all cells. The first cell pins `scikit-learn==1.9.1`; if another version is installed it installs the pinned one and restarts the runtime once, after which the cells are run again. Reported numbers depend on the scikit-learn version, so the pin should be kept. `requirements.txt` lists the packages for a local run.

## Citation

See `CITATION.cff`.

## License

MIT (see `LICENSE`).
