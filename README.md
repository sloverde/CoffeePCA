# ☕ Coffee & PCA: map the chemical space of medicines

A hands-on, beginner-friendly Google Colab activity for the **CSI Chemistry Club × Prof. Loverde** event,
and a taste of **CHM 230, Introduction to Computational Chemistry with Artificial Intelligence** (Spring 2027).

No coding experience needed: students run cells and change a word or two. Everything runs in Colab, so it works in person or on Zoom.

![Sample flyer](flyer.png)

## Open the notebook

| Notebook | Open in Colab | What it finds | Course connection |
|---|---|---|---|
| **Coffee & PCA** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sloverde/CoffeePCA/blob/main/Coffee_and_PCA.ipynb) | A PCA map of 24 medicines, and which one is caffeine's closest chemical twin | CHM 230 preview: descriptors, fingerprints, similarity search and PCA |

Click the badge. Or, in Google Colab, choose File → Open notebook → GitHub and paste the
address of this repository. To keep your own copy, use File → Save a copy in Drive.

> While this repository is **private**, the badge only opens for people signed in to Colab with a GitHub account that has access.
> Make the repository public before the event so everyone can open it.

## What students do (about 45 minutes)

| Part | Activity | Idea |
|---|---|---|
| 0 | Setup | Install RDKit (about 30 s) |
| 1 | ☕ Warm-up | PCA on a coffee-shop menu (ingredients as 0/1 columns): similar drinks land close together |
| 2 | 💊 Main course | 24 real medicines → 10 RDKit descriptors → standardize → PCA map of chemical space, plus an interactive hover map and the PCA loadings |
| 3 | 🏆 Challenge | Teams guess caffeine's closest chemical twin, then reveal it with Morgan fingerprints and Tanimoto similarity |
| 4 | 🕵️ Guess the drug | A random mystery medicine shown only by its numbers |
| 5 | 🍰 Dessert | Paste any SMILES from PubChem (vanillin, menthol, lycopene…) and see where it lands |

![Chemical space map](chemical_space_map.png)

## Files

| File | Purpose |
|---|---|
| `Coffee_and_PCA.ipynb` | The student notebook |
| `INSTRUCTOR_NOTES.md` | Run of show, answers and troubleshooting |
| `flyer.png` | Sample event flyer |
| `chemical_space_map.png` | The PCA map students will make |

## Running outside Colab

Colab only needs RDKit, which the first cell installs. To run it locally instead:

```
pip install rdkit numpy pandas scikit-learn matplotlib plotly jupyter
```

then open the notebook in Jupyter from the top folder of this repository.

## Credits

Built by Prof. Sharon Loverde (College of Staten Island / CUNY Graduate Center) with the CSI Chemistry Club.
Uses [RDKit](https://www.rdkit.org), scikit-learn, pandas, matplotlib and plotly. Every SMILES in the notebook was checked to parse in RDKit and to match the drug's molecular formula.

Course page: <https://cuny-csi-loverde-laboratory.github.io/CHM230-Spring2027/>
