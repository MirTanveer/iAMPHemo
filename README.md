# iAMPHemo

iAMPHemo is a stacked deep learning model for predicting whether a peptide is hemolytic.

### Model Overview

iAMPHemo predicts the hemolytic potential of a peptide (HP, hemolytic; non-HP, non-hemolytic) from its amino acid sequence. It is a two-stage stacked ensemble. In the first stage, six deep learning modules (BiLSTM, CNN, and Transformer classifiers, each built on either ProtT5-XL or ESM2 per-residue protein language model embeddings) each produce a hemolytic probability for the input peptide. In the second stage, these six probabilities form a six-dimensional feature vector that is passed to a CatBoost meta-classifier, which outputs the final hemolytic probability. The meta-classifier was trained on the combined S1, S2, and S3 training sets.

### Model Architecture

<figure align="center">
  <img src="Static/iAMPHemo_architecture.png"
       alt="Model Architecture"
       title="Model Architecture"
       width="60%">
  <figcaption>
    <strong>Figure 1.</strong> Overview of the iAMPHemo architecture. An input peptide is converted into per-residue embeddings by two protein language models (ProtT5-XL and ESM2). Each embedding feeds three classifiers (BiLSTM, CNN, and Transformer), giving six base-model hemolytic probabilities, which a CatBoost meta-classifier combines into the final prediction.
  </figcaption>
</figure>

### Prediction Score Distribution on the S2 Test Set

<figure align="center">
  <img src="Static/KDE_S2_test.png"
       alt="KDE on the S2 test set"
       title="KDE on the S2 test set"
       width="60%">
  <figcaption>
    <strong>Figure 2.</strong> Kernel density estimate (KDE) of the predicted hemolytic probabilities on the S2 test set. The curves show the score distributions for hemolytic (HP) and non-hemolytic (non-HP) peptides; separation between them indicates how well the model discriminates between the classes.
  </figcaption>
</figure>

### Model Interpretation by In Silico Mutagenesis

Each residue was replaced in turn by each of the other 19 amino acids, and every mutant was re-embedded and scored through all six modules and the CatBoost classifier. Substitutions identical to the original residue were excluded. Across both termini, substitutions with D, E, or P caused the largest drops in predicted hemolytic probability, while hydrophobic substitutions, notably L, W, F, and M, raised it slightly, with the strongest gains near the N-terminus.

<figure align="center">
  <img src="Static/ism_catboost_stack_large.png"
       alt="In silico mutagenesis heatmaps"
       title="In silico mutagenesis"
       width="95%">
  <figcaption>
    <strong>Figure 3.</strong> In silico mutagenesis (ISM) of the stacked model. Heatmaps show the mean change in predicted hemolytic probability, ΔP = P(mutant) − P(original), when each amino acid (rows, grouped as Charged, Polar, Hydrophobic, and Other) is introduced at each of the first 15 N-terminal (A) and last 15 C-terminal (B) positions, averaged over the 344 peptides of the S2 test set with at least 15 residues (200 HP and 144 non-HP). On the C-terminal axis, position 1 is the final residue. Red indicates a higher and blue a lower predicted hemolytic probability; both panels share the colour scale on the right.
  </figcaption>
</figure>

> **Note:** ISM describes what the model has learned and is not experimental evidence. Substitutions suggested by the maps are hypotheses for laboratory testing.
