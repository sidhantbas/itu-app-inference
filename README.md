# Which app is this? Classifying encrypted traffic from flow statistics

**Top 5 in the ITU AI for Good AI/ML Challenge, "Application Inference from Packet Flows" (2026).**

Given only the statistics of an encrypted mobile network flow (packet sizes, counts, timing), tell which of six apps
produced it: Facebook, Google, Instagram, Mozilla, X or YouTube. No payloads, no domain names, no IP addresses: the
challenge forbids recovering any identifier, so the signal has to come from the shape of the traffic alone.

This repository is the public write-up of our team's work: the problem, the method, the results and what we learned.
The code, experiment logs and challenge data stay in our private working repository, because the challenge data is
released for the challenge only.

| | |
|---|---|
| 🏁 Result | **90.85 / 100** on the Final Test Phase leaderboard, **top 5** |
| 📈 From baseline | 83.56 (first upload) → 90.85; cross-validated macro F1 0.733 → 0.857 (Task 1), 0.676 → 0.754 (Task 2) |
| 🧪 Method | 165 pre-registered experiments, each judged on 50 paired cross-validation folds before it could reach a submission |
| 🔒 Rules kept | No identifier recovery, no outside data or pretrained models, Task 2 never sees full-flow features, everything run locally |

## The challenge

Two tasks share the same 411 labelled flows from one phone (247 train, 83 validation, 81 test).

| Task | The model sees | Score |
|---|---|---|
| Task 1, static | Statistics of the **whole flow** (17 columns) | 50 × macro F1 |
| Task 2, real time | Statistics of the **first 5 packets only** | 50 × macro F1 |

Macro F1 weighs every app equally, so the rare classes decide the score: Facebook has only 13 labelled flows, and it
shares Meta's network fingerprint with Instagram.

## How we worked

Every idea followed the same path, from a written protocol to a decision. A change reached the submission only if it
won on paired folds and held up again on fresh random seeds.

```mermaid
flowchart LR
  P["📝 Protocol<br/>written and committed<br/>before the run"]:::entry --> R["⚙️ Runner<br/>one script per experiment"]:::process
  R --> C["🔁 Cross-validation<br/>5 folds × 10 repeats,<br/>paired with the champion"]:::process
  C --> L["🗄️ Run log<br/>manifest, file hashes,<br/>per-class report"]:::storage
  L --> V{"⚖️ Better on<br/>≥ 70 % of folds and<br/>on fresh seeds?"}:::decision
  V -->|"yes"| A["✅ Production model<br/>and submission file"]:::output
  V -->|"no"| X["❌ Logged as rejected<br/>or inconclusive"]:::warning
  classDef entry    fill:#1e1b4b,color:#c7d2fe,stroke:#4338ca,stroke-width:2px
  classDef process  fill:#0c4a6e,color:#bae6fd,stroke:#0284c7
  classDef decision fill:#431407,color:#fed7aa,stroke:#ea580c
  classDef storage  fill:#14532d,color:#bbf7d0,stroke:#16a34a
  classDef output   fill:#064e3b,color:#6ee7b7,stroke:#10b981
  classDef warning  fill:#7f1d1d,color:#fca5a5,stroke:#ef4444
```

The leaderboard was recorded as information only and never used to pick models: with 81 test flows, one Facebook
flow moves the score by about a point, so tuning to it would have been tuning to noise.

## The model

A soft-voting ensemble (Random Forest, Extra Trees, LightGBM) as the base, with small specialists that re-decide the
calls the base model gets wrong most often.

```mermaid
flowchart TB
  f1["📥 Task 1 flow<br/>whole-flow statistics"]:::entry
  f2["📥 Task 2 flow<br/>first 5 packets"]:::entry
  subgraph t1["Task 1"]
    whole["Whole-run expert<br/>soft vote, 17 + 17 columns"]:::process
    open["Opening expert<br/>first-5 sizes, no timing"]:::process
    gate{"Meta gate<br/>Meta or not?"}:::decision
    ver["Pair verifiers<br/>Instagram vs Google,<br/>X vs Google"]:::process
    rescue["Cross-task Meta rescue"]:::highlight
  end
  subgraph t2["Task 2"]
    base2["Balanced soft vote<br/>12 size columns, no timing"]:::process
    fi{"Facebook or<br/>Instagram?"}:::decision
    spec["Meta specialist<br/>trained on the pair only"]:::process
  end
  out["🏷️ App label"]:::output
  f1 --> whole --> gate
  f1 --> open --> gate
  gate --> ver --> rescue --> out
  f2 --> base2 --> fi
  fi -->|"yes"| spec --> out
  fi -->|"no"| out
  classDef entry     fill:#1e1b4b,color:#c7d2fe,stroke:#4338ca,stroke-width:2px
  classDef process   fill:#0c4a6e,color:#bae6fd,stroke:#0284c7
  classDef decision  fill:#431407,color:#fed7aa,stroke:#ea580c
  classDef output    fill:#064e3b,color:#6ee7b7,stroke:#10b981
  classDef highlight fill:#4a044e,color:#f0abfc,stroke:#c026d3
```

| Piece | What it fixed | Evidence |
|---|---|---|
| Drop timing in Task 2 | Timing of the first 5 packets is mostly noise | +0.051 macro F1, 40 of 50 folds |
| Meta specialist (Task 2) | Facebook vs Instagram confusion | +0.018, passed on three seeds |
| Whole-flow + first-5 blend (Task 1) | Adds the opening's packet sizes to the whole flow | +0.036, passed on five seeds |
| Meta gate and pair verifiers (Task 1) | Meta flows called Google or Mozilla; Instagram and X calls that were really Google | +0.005 to +0.014 per step, five fresh seeds each |
| Cross-task Meta rescue (Task 1) | When the first-5 model says Instagram and the whole-flow model says non-Meta, the whole-flow model was wrong 137 of 138 times | positive on all 10 fresh fold sets |

## Results

| Upload | Model | Task 1 F1 | Task 2 F1 | Total |
|---|---|---|---|---|
| 1 | Soft-vote baseline | 0.766 | 0.905 | 83.56 |
| 2 | Whole-flow + first-5 blend | 0.787 | 0.905 | 84.62 |
| 3 | + Meta gate | 0.850 | 0.905 | 87.77 |
| 6 | + Pair verifiers | 0.857 | 0.905 | 88.11 |
| 10 | + Cross-task rescue, Instagram count rule | **0.912** | **0.905** | **90.85** |

## What we learned

The analysis behind the last points mattered as much as the model.

- **The remaining error is data-limited.** The learning curve is still rising at the full training size, label noise
  costs almost nothing, and extra features, self-training and constraints all tie. More flows would help more than a
  bigger model.

  ![Learning curves: validation score still rising with more training rows](docs/img/phase1_learning_curve.png)

- **The app signal is mostly an opening fingerprint.** Exact packet sizes at the start of a flow identify the app;
  Facebook and Instagram share Meta's fingerprint, which puts a floor of about 24 % error on telling them apart from
  the first 5 packets.

  ![Permutation importance per task](docs/img/phase4_permutation_importance.png)

- **Reproducing the leaders did not beat our model.** We rebuilt four top teams' published recipes on our folds; each
  was worse than ours on all five never-used seeds, so the gap to the top was not a published trick we had missed.
- **Our own captures did not transfer.** Flows we recorded on our own phones carried a different fingerprint from the
  challenge's capture setup, so they were measured and then left out.

## My part

I worked in a two-person team (the entry was registered by my teammate). I built the evaluation harness and the
paired-comparison rule, ran most of the 165 experiments, built the Task 1 specialists (Meta gate, pair verifiers,
cross-task rescue), reproduced the leaders' methods, wrote the data-limited analysis, and prepared the submission
files and handovers.

Built with Python, scikit-learn, LightGBM, pandas and matplotlib, run entirely on a laptop.

— Sidhant Bastola ([@sidhantbas](https://github.com/sidhantbas))
