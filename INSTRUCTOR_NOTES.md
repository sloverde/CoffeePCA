# Instructor notes: Coffee & PCA

## Before the event
- The repo is public, so the Open in Colab link works for everyone without a GitHub account.
- Zoom: Monday, Feb 8, 2027, 3:00 PM Eastern, meeting ID 829 1073 6513 (link, passcode and QR code are on the flyer).
- Run the notebook once in Colab yourself the morning of the event (Runtime → Run all) to warm up the RDKit install.
- Put a short link or QR code to the notebook on the screen (or in the Zoom chat) and on the flyer.
- In person: teams of 3 to 4, at least one laptop per team. On Zoom: use breakout rooms of 3 to 4 for the challenge, and have each team post its guess in the chat.

## Run of show (about 60 minutes, suggested start 3:00 PM)

| Time | What | Notes |
|---|---|---|
| 0:00 | Welcome from the Chemistry Club officers | Who we are, what's coming up |
| 0:05 | Part 0, setup | Everyone opens Colab and runs the setup cell |
| 0:08 | Part 1, coffee-menu PCA | Ask "where would your usual order land?" and have one team add a drink |
| 0:18 | Part 2, chemical space | Point out Taxol far to the right (largest molecule) and metformin alone at the bottom (tiny and very polar) |
| 0:30 | Part 3, caffeine twin challenge 🏆 | Teams commit to a guess (on paper or in the Zoom chat) **before** running the reveal. Winners get bragging rights |
| 0:40 | Part 4, guess the drug | Run it 3 or 4 times as a quick-fire round |
| 0:48 | Part 5, add your own molecule | Vanillin, cinnamaldehyde, chlorogenic acid, menthol |
| 0:55 | CHM 230 pitch and Q&A | Course page link is in the last cell |

## Answers

**Caffeine's closest twin (Part 3)**, by Morgan fingerprint Tanimoto similarity (radius 2, 2048 bits):

| Rank | Molecule | Fingerprint similarity | PCA map distance |
|---|---|---|---|
| 1 | **theobromine** (chocolate) | 0.53 | 0.18 |
| 2 | theophylline (tea) | 0.46 | 0.18 |
| 3 | nicotine | 0.12 | 0.74 |

- Theobromine and theophylline are isomers (both C7H8N4O2, caffeine minus one methyl group). Their 10 descriptors are identical, so they sit **exactly on top of each other** on the PCA map. Only the fingerprint can tell them apart. This is a great teaching moment about what different representations "see".
- Dopamine (0.57) is actually closer than nicotine on the PCA map, though its fingerprint similarity is low. That shows that PCA on simple descriptors captures size and polarity, not shared substructures.

**PCA map (Part 2):** PC1 explains about 55% of the variance and is mostly molecular size (weight, heavy atoms, rings, H-bond acceptors). PC2 explains about 20% and separates greasy molecules (high logP, few H-bond donors: sertraline, fluoxetine, loratadine) from polar ones (metformin, amoxicillin).

**Discussion question answers**
- Mocha and Hot chocolate are neighbors because they share steamed milk, chocolate and whipped cream (the only difference is the espresso). Iced latte and Cold brew group together as the cold drinks, and Espresso, Americano and Macchiato cluster as the simple espresso drinks.
- Caffeine's twins come from chocolate (theobromine) and tea (theophylline). Similar shapes can bind similar receptors (adenosine receptors), which is why all three are mild stimulants.

## Troubleshooting
- **`ModuleNotFoundError: rdkit`**: re-run the setup cell (Part 0).
- **Typo in a guess**: names must match the table, such as `theobromine` or `penicillin G`.
- **Bad SMILES in Part 5**: copy the *SMILES* (canonical or isomeric) field from PubChem, not the InChI.
- **Plot labels overlap**: use the interactive plotly map and zoom in.
