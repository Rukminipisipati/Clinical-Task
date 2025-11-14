#Blinded Clinical Trial Simulation – Summary
--------------------------------------------
# 1. Dataset
-------------
I used the Mayo Clinic Primary Biliary Cirrhosis (PBC) dataset with cirrhosis.csv
It includes real patient clinical measurements and survival outcomes, making it suitable for realistic simulation of clinical trials.

#2. Steps followed 
-----------------
blinded_simulation.ipynb

Step 1 Prepared the Dataset
----------------------------
a.Removed patient ID, Status, N_Days, and Drug columns.
b.Encoded categorical variables.
c.Imputed missing values.
d.Standardized numeric variables.
e.Built everything inside a scikit-learn pipeline to avoid leakage.

Step 2 Built a Baseline Risk Model
---------------------------------
a. I trained an MLP(Multi-Layer Perceptron) neural network to estimate each patient’s natural probability of death without treatment.
b. This is the baseline risk.
c. The Drug column was removed, so the model stays completely blinded to treatment.
d. Model performance: AUC = 0.850 on a locked-away test set.

Step 3 Built a Blinded Trial Simulator
----------------------------------------
I wrote a simulation function that:
a. Randomly assigns patients to Arm 0 or Arm 1 instead of Placebo/control, treatment/Drug respectively.
b. Predicts their baseline risk from the model.
c. Applies a hidden treatment effect only inside the simulator.
d. Simulates survival/death using probabilistic sampling.
e. Returns:
    Arm (0/1 only — treatment identity hidden)
    baseline risk from the model
    simulated risk - treatment-adjusted probability of death.
    simulated event - randomly simulated death (1) or survival (0) based on simulated risk.
f. No treatment labels are ever shown.

Multi-Trial Simulation
----------------------
a. I ran 200 simulated trials, each with 200 patients.
b. Result patterns look realistic:
c. Arm 0 event rate ≈ 0.382
d. Arm 1 event rate ≈ 0.372
e. Effect varies slightly across trials.
f. Looks and behaves like a real randomized controlled trial.
This demonstrates the simulator is not deterministic and behaves realistically.

Why This Algorithm Is “Cheat-Secure”?
------------------------------------
# Treatment identity is blinded
    The output includes only Arm 0 and Arm 1 — not “treatment” or “placebo”.
# The true treatment effect is hidden
    The hazard ratio (0.7) is applied internally and never exposed.
# The model never sees the Drug column
    It cannot learn or infer treatment information.
# Outcomes are randomized
    Event simulation uses probabilistic sampling, so no one can reverse-engineer the effect.
# Each trial is different
  Random patient sampling and random trial seeds prevent pattern exploitation.
# Together, these steps ensure the simulation is fully blinded, unbiased, and cheat secure.

