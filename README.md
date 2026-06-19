# bci-research
Research project simulating brain-computer interfaces — EEG classification, neuron modeling, and a BCI safety validator
[README-2.md](https://github.com/user-attachments/files/29138408/README-2.md)
[Uploading README.md…]()
# Brain-Computer Interface (BCI) Research Project

### Toward simulating neural connections and artificial sensory experiences

**Started:** June 2026
**Level:** High School
**Status:** Active preliminary research

---

## Vision

This project explores the foundations of an implantable electronic chip capable of:

- Reading the brain's electrical signals in real time
- Simulating artificial neural connections
- Generating sensory perceptions without a real physical stimulus
- Creating an immersive alternative environment perceived directly by the brain

Inspired by the work of **Neuralink**, the **Blue Brain Project (EPFL)**, and research in sensory neurostimulation.

---

## Original Hypothesis

> For each sensation, there exists a minimal subset of neurons whose activation is enough to generate a recognizable perception. Synaptic architecture plays a more critical role than the number of neurons stimulated. A critical synaptic density threshold exists below which any stimulation becomes unpredictable and dangerous.

**Scientific foundations:**
- Sparse coding (Olshausen & Field, 2004)
- Concept neurons (Quiroga et al., 2005)
- Minimal cortical stimulation

---

## Key Results

### Experiment 1 — Visualizing real brain waves

![Brain waves](resultats/exp1_ondes_cerebrales.png)

**MNE Sample** dataset — Decomposition into Theta, Alpha, Beta, and Gamma bands.

> **Original observation:** The Beta and Gamma bands show no peak during a sound stimulus because their baseline activity is already chaotic — a direct analogy to the signal-to-noise ratio in electronics. Theta and Alpha bands are therefore the best candidates for detecting discrete sensory events.

---

### Experiment 2 — Classifying mental states with a neural network

![Classification](resultats/exp2_classification.png)

**PhysioNet EEGBCI** dataset — Left vs right hand motor imagery.

- **Result:** 73.3% ± 8.9% accuracy (5-fold cross-validation)
- **Method:** CSP (6 components) + MLP (128→64 neurons, ReLU)

---

### Experiment 3 — Simulating a biological neuron

![Biological neuron](resultats/exp3_neurone_biologique.png)

**Leaky Integrate-and-Fire (LIF)** model — Real biological parameters:

| Parameter | Value |
|---|---|
| Resting potential | -70 mV |
| Activation threshold | -50 mV |
| Reset potential | -80 mV |
| Time constant | 10 ms |

---

### Experiment 4 — Simulating a 100-neuron network

![100-neuron network](resultats/exp4_reseau_100_neurones.png)

80 excitatory neurons + 20 inhibitory neurons, 10% synaptic density, 5ms refractory period.

> **Critical lesson:** Without a refractory period, the network runs away to 10,000 Hz (digital epilepsy). The excitation/inhibition balance is a non-negotiable biological constraint for any stimulation chip.

---

### Experiment 5 — Full loop: EEG → AI → Neural simulation

![Full loop](resultats/exp5_boucle_complete.png)

First proof of concept of a simulated bidirectional BCI chip.

```
Real EEG signal (PhysioNet)
        ↓
CSP + MLP — intent detection (100% on the test trial)
        ↓
Brief stimulus (20ms, 80Hz)
        ↓
Network of 100 biological neurons
        ↓
Neural propagation (~85 Hz, natural return to rest)
```

> **Key observation:** A brief (20ms) and strong (80Hz) stimulus generates a more realistic neural response than a long, weak one. Consistent with medical neurostimulation data.

---

### Experiment 6 — Minimal Neural Signature

![Minimal signature](resultats/signature_minimale_resultats.png)

**Research question:** What is the minimal number of neurons that must be stimulated to generate a recognizable, reproducible activity pattern?

**Protocol:**
- 12 values of X tested (1 to 100 neurons)
- 20 repetitions per value
- Two conditions: fixed synapses vs. no synapses (control)
- Recognition score = average correlation between patterns

**Results:**

| Condition | Score X=1 | Score X=100 | Conclusion |
|---|---|---|---|
| With synapses | ~1.0 | ~0.85 | Stable, slight decrease |
| Without synapses | ~0.8 | ~0.0 | Progressive collapse |

> **Conclusion:** Synaptic connections are critical for pattern stability. Stimulation precision matters more than the number of neurons activated.

---

### Experiment 7 — Synaptic Safety Threshold

![Stimulation safety](resultats/securite_stimulation.png)

**Research question:** Below what synaptic density does stimulation become dangerous?

**Protocol:**
- 8 densities tested (0.001 to 0.30)
- 5 stimulus intensities tested (10 to 120 Hz)
- 10 repetitions per condition
- Classification: NORMAL / SILENT / EPILEPTIC

**Main result:**

> **Critical threshold identified: p = 0.005.** Below this synaptic density, any stimulation produces unstable states (silent or epileptic), regardless of its intensity.

**Direct implication for BCI chips:** An implanted chip must guarantee a connection density > 0.5% for any stimulation to be safe and predictable.

---

## Tool — BCI Safety Validator

![BCI Safety Validator](resultats/rapport_securite_bci.png)

Open-source tool allowing a researcher to validate the safety of a BCI stimulation protocol before any real trial.

**Inputs:**
- Synaptic density of the target network
- Stimulus intensity and duration
- Number of targeted neurons
- Refractory period

**Outputs:**
- Risk score 0–100
- Verdict: LOW / MODERATE / HIGH
- Distribution of states over N repetitions
- Automatic recommendations
- Exportable visual report

---

## Installation

```bash
git clone https://github.com/SergeLim/bci-research
cd bci-research
pip install mne numpy scikit-learn matplotlib brian2 scipy
```

## Project Structure

```
bci-research/
├── README.md
├── recherche_BCI_documentation.md
├── rapport_pistes_publication.md
├── resultats/
│   ├── exp1_ondes_cerebrales.png
│   ├── exp2_classification.png
│   ├── exp3_neurone_biologique.png
│   ├── exp4_reseau_100_neurones.png
│   ├── exp5_boucle_complete.png
│   ├── signature_minimale_resultats.png
│   ├── securite_stimulation.png
│   └── rapport_securite_bci.png
└── code/
    ├── eeg_simulation.py
    ├── reseau_neuronal.py
    ├── neurone_simulation.py
    ├── reseau_neuronal_biologique.py
    ├── boucle_eeg_neurones.py
    ├── signature_minimale.py
    ├── securite_stimulation.py
    └── bci_safety_validator.py
```

---

## Roadmap

**Phase 1 — Simulation (Completed)**
- [x] Visualizing real brain waves
- [x] Binary mental state classification (73.3%)
- [x] Biological neuron simulation (LIF)
- [x] 100-neuron network simulation
- [x] Full loop EEG → AI → Neurons
- [x] Minimal neural signature experiment
- [x] Mapping of safety thresholds
- [x] BCI Safety Validator (open-source tool)

**Phase 2 — EEG + fMRI Fusion**
- [ ] Human Connectome Project dataset
- [ ] AI mapping EEG → fMRI regions
- [ ] Predicting neural location without surgery
- [ ] Stimulation simulation guided by neural map

**Phase 3 — Personal Data**
- [ ] EEG headset (OpenBCI or Muse 2)
- [ ] Recording personal brain waves
- [ ] Personalized model trained on own data
- [ ] Controlling a physical object by thought

**Phase 4 — Publication**
- [ ] Writing a formal research note
- [ ] bioRxiv preprint submission
- [ ] Submission to science competitions (Intel ISEF, Faites de la Science)

---

## Explanation for someone with no background

<details>
<summary><b>Experiment 1 — Brain waves</b></summary>
<br>
The brain constantly produces invisible electrical signals. We hooked up a program to a database of real human brains recorded in a lab, and looked at these signals the way you'd look at waves on an oscilloscope. We found that some waves react to sound and others don't.
</details>

<details>
<summary><b>Experiment 2 — Reading minds</b></summary>
<br>
We took those same brain signals and trained a program to guess whether a person was imagining moving their left or right hand, just by reading their brain. The program guesses correctly 73% of the time, versus 50% by chance.
</details>

<details>
<summary><b>Experiment 3 — A neuron inside a computer</b></summary>
<br>
We mathematically reproduced the electrical behavior of a real human neuron. When you send it current, it activates exactly like a real neuron, with the same voltages, the same delays, the same behavior.
</details>

<details>
<summary><b>Experiment 4 — A mini artificial brain</b></summary>
<br>
We connected 100 artificial neurons together like in a real brain, with some neurons that speed up the signal and others that slow it down. We found that without a braking mechanism, the system runs away like a digital epileptic seizure.
</details>

<details>
<summary><b>Experiment 5 — The full loop</b></summary>
<br>
We connected the reading of a real brain to the simulation. The program reads a human brain signal, understands the intent, and sends the right electrical signal to the simulated neuron network. This is the exact principle behind a Neuralink chip, fully simulated in Python.
</details>

<details>
<summary><b>Experiment 6 — The minimum needed to create a sensation</b></summary>
<br>
We looked into how many neurons a chip needs to activate, at minimum, for the brain to recognize something. Surprising result: what matters isn't the number of neurons but the quality of their connections. With good connections, even a single neuron can be enough.
</details>

<details>
<summary><b>Experiment 7 — The danger zone</b></summary>
<br>
We precisely mapped out the threshold beyond which stimulation becomes dangerous. Below a certain connection density (0.5%), any stimulation produces either nothing or a seizure. It's like finding the minimum safe dose of a drug, but for a brain chip.
</details>

<details>
<summary><b>BCI Safety Validator</b></summary>
<br>
A tool we built so that any researcher can virtually test the safety of their stimulation protocol before any real trial. It gives a risk score and automatic recommendations.
</details>

---

## References

- Pfurtscheller & Neuper (2001) — Motor imagery and direct brain-computer communication
- Lotte et al. (2018) — A review of classification algorithms for EEG-based BCI
- Quiroga et al. (2005) — Invariant visual representation by single neurons in the human brain
- Olshausen & Field (2004) — Sparse coding of sensory inputs
- Otarbay & Kyzyrkanov (2026) — Transfer learning for subject-independent motor imagery EEG classification
- Donoso (2025) — Neural networks and foundation models: two strategies for EEG-to-fMRI prediction

---

## Note

This project is a personal, self-taught preliminary research effort. The experiments are fully reproducible — all the code is open source and the datasets used are public (MNE Sample, PhysioNet EEGBCI).

---

*Personal research project — 2026*
