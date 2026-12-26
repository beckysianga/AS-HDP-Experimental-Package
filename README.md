# AS-HDP experimental package

**Federated Learning with Adaptive Sensitivity Hybrid Differential Privacy for Health Internet of Things Systems**

Rebecca Adhiambo Okaka, Evanson Mwangi Karanja and Isaac Nyabisa Oteyo

[Download the experimental package, version 6.3.2 (ZIP, 10.9 MiB)](./AS_HDP_Experimental_Package_v6_3_2.zip?raw=true)

We studied what a federated learning server can learn from individual updates and what a recipient can learn from the shared models. We used public datasets and simulated clients. The package contains the implementation, configurations, random seeds, privacy calculations and recorded results.

## Check the package

1. Download and extract the ZIP. Open the folder named `AS-HDP` that contains `verify_package.py`.
2. Open a terminal in that folder. With Python 3.12, run the command below. It uses only the standard library and works offline.

```sh
python -B verify_package.py
```

On Windows with the Python launcher, run `py -3.12 -B verify_package.py`.

A successful check ends with **AS-HDP package checks passed.**

This command verifies 412 file checksums, checks the evidence paths for 46 tables and seven figures, recalculates the 144 primary paired comparisons and checks 7,500 saved evaluation rows against an archived replay. It also checks the saved coefficients of 420 cancer models against their original digest. It does not download data, train models or rescore the source records.

## Find the evidence

All paths below refer to the extracted `AS-HDP` folder.

| What you want to check | Where to start |
|---|---|
| A specific table or figure | `OUTPUTS.md` and `verification/display_index.csv` |
| Primary results at each privacy ceiling | `verification/ceiling/README.md` |
| Parameter selection, control methods and use of test records | `EVIDENCE.md` |
| Data sources, preprocessing and checksums | `INPUTS.md` |
| Client counts, assignments and sampling | `verification/diagnostics/client_counts.csv` and `verification/check_partitions.py` |
| Saved coefficients for the three additional cancer tasks | `verification/msk/frozen_models.csv` |
| Further checks and full training instructions | `README.md` in the extracted folder |

For checks that need data, keep a clean archive and follow `INPUTS.md` in a separate Linux working copy. The package explains how to reproduce 6,600 client assignments, check the 540 local-pass models and rescore the 420 additional cancer models. Obtain source records from their providers under the applicable terms.

## Scope and versions

The privacy analysis covers one training run and one replacement in a fixed, transformed record slot. The bounds depend on what the observer sees. The simulations do not establish clinical benefit or device performance. Repeated fits and checks of saved predictions add no independent patient observations.

Version 6.3.2 adds saved model coefficients, a display index and further verification tools. The experiments and results are unchanged from [version 6.3.1](https://github.com/beckysianga/AS-HDP-Experimental-Package/tree/0ef3f139a7b4a06a30e1dd53a3d47381dad80d80). See `release/README.md` inside the ZIP for the version history, checksums and limits of the historical evidence.

SHA-256 of `AS_HDP_Experimental_Package_v6_3_2.zip`

    291443337e3630cadee83dbd793490f26cf32dd57e4afbc7019578716810957a
