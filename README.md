# System for Detecting Neurological Disorders

A design for a system that combines brain scans and brain-wave signals in one model to help detect disorders such as Alzheimer's disease.

| Application no. | Filed | Published | Status |
|---|---|---|---|
| 202641105609 | 2 September 2026 | 11 September 2026 (Journal 37/2026) | Published, not yet granted |

## The problem

Disorders such as Alzheimer's are often found late, after symptoms are clear. Two kinds of evidence are usually read separately: **MRI scans** show the brain's shape in detail but as a still picture, and **EEG** shows electrical activity as it changes but says little about where. Reading each alone can miss a link between them.

## The idea

Clean both signals, find patterns in each, and let one model compare them directly, so that a change in the scan and a change in the brain waves can support each other.

```mermaid
flowchart TD
    A["EEG<br/>activity over time"] --> B["Remove noise<br/>eye blinks, muscle movement, power lines"]
    B --> C["Cut into short time windows"]
    C --> D["LSTM<br/>patterns over time"]
    E["MRI or fMRI<br/>structure and location"] --> F["Align to a standard brain map"]
    F --> G["CNN<br/>unusual regions"]
    D --> H["Cross-modal attention<br/>links brain-wave patterns to brain regions"]
    G --> H
    H --> I["Output<br/>class, risk score, highlighted regions"]
    I --> J["Explanation<br/>SHAP, Grad-CAM"]
    H -. "optional" .-> K["Virtual twin<br/>simulate how it may progress"]
```

### How the two signals meet

```mermaid
flowchart LR
    subgraph EEG["EEG: when"]
        T1["window 1"]
        T2["window 2<br/>slow waves"]
        T3["window 3"]
    end
    subgraph MRI["MRI: where"]
        R1["region A"]
        R2["region B<br/>shrinkage"]
        R3["region C"]
    end
    T2 -- "high weight" --> R2
    T2 -. "low weight" .-> R1
    T2 -. "low weight" .-> R3
    R2 --> F["Combined evidence<br/>slow waves and shrinkage together"]
    T2 --> F
```

The windows and regions here are only an illustration.

## The theory behind it

**What EEG tells us.** EEG is a mix of rhythms, grouped by speed: delta (below about 4 Hz), theta (4 to 8), alpha (8 to 13), beta (13 to 30) and gamma (above 30). In Alzheimer's disease, activity tends to shift towards the slower rhythms. The strength of each band, called *band power*, is a common feature.

**Removing noise.** Electrodes record brain activity mixed with blinks and muscle movement. *Independent component analysis* treats the recording as $x = A s$, where $s$ holds separate hidden sources and $A$ mixes them. It estimates the sources, drops those that look like blinks, and rebuilds the signal.

**Aligning scans.** Each scan is moved, scaled and warped to a standard brain map such as MNI space, so one position means the same region in every patient.

**A model for each signal.** A *CNN* slides small filters over the scan to find local shapes such as shrinkage. An *LSTM* reads the EEG windows in order and uses gates to choose what to remember and what to forget.

**Cross-modal attention.**

$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d}}\right) V$$

In ordinary self-attention, $Q$, $K$ and $V$ all come from the same data. Here the question $Q$ can come from the EEG, while $K$ and $V$ come from the scan. Each EEG window scores every brain region, softmax turns the scores into weights that add up to 1, and the regions are combined using those weights. It can also run the other way, from scan to EEG.

**Why not just join the features?** Joining gives the classifier one long list and leaves it to find the links. Attention compares each window with each region directly, and its weights can be looked at afterwards. Those weights are a clue, not proof of the reason for a result.

**Explaining the result.** *Grad-CAM* highlights the parts of the scan that raised the score. *SHAP* gives each feature its share of the result.

## Why each part is there

| Part | Why it is needed |
|---|---|
| **Noise filtering** | A blink is much stronger than the brain signal, so it must be removed first (independent component analysis, wavelets, filters). |
| **Alignment to a standard map** | Every head is a different size and angle. After alignment, the same position means the same region in every patient. |
| **CNN for scans, LSTM for EEG** | A CNN finds shapes in images; an LSTM follows patterns through time. |
| **Cross-modal attention** | Lets a pattern in time and a region of the brain support each other, instead of being judged apart. |
| **Explanations** | A doctor needs to see which region or time window led to the result, not only a score. |

## What is claimed

The main claim covers the full chain: collect patient parameters, scans and EEG → filter → align → cut into windows → extract features → find structural anomalies and link both data types with cross-modal attention → output a class, a risk score or highlighted regions. Dependent claims add the CNN and LSTM, dimensionality reduction, five output categories from cognitively normal to Alzheimer's disease, biomarker staging, and a "twin brain" that simulates progression.

## Limits

- The specification describes a design. Figures in it, such as accuracy of 90% or more, are **target ranges, not measured results**.
- Patients with both EEG and MRI, properly labelled, are scarce, so training data would be the hardest part.
- It has not been clinically tested. Any such tool would need clinical trials and approval, and would support a doctor, not replace one.
- The simulation of disease progression is the most speculative part.

## About this repo

This is a plain-language explanation of a published patent application, with diagrams drawn for this page. It holds no implementation, test results or patent documents. I am one of four named inventors; the applicant is Vellore Institute of Technology, Chennai. The official text can be looked up by application number on the [Indian patent search](https://iprsearch.ipindia.gov.in/PublicSearch/).

[LinkedIn](https://linkedin.com/in/harisamhita) · hari.samhita18@gmail.com
