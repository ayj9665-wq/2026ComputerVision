# Assignment 06 : Brain Tumor MRI Classification with a 14-Layer CNN

A 14-layer CNN (12 conv + 2 fully connected layers) that classifies brain MRI images into 4 classes : glioma, meningioma, no tumor and pituitary tumor.
Preprocessing, augmentation, architecture and training settings follow the assignment specification.

- Split : Training folder → train 85% / validation 15% (stratified). Testing folder → test set, used once for the official result (sections 08 and 09 evaluate additional experiments on it afterwards)
- Preprocessing : 3 channels, resize to 128 × 128, scale to [0, 1], normalize with the train mean / std
- Augmentation (train only) : rotation ±15°, horizontal flip, zoom 0.9 ~ 1.1, translation 10%, shear 10°, brightness ±15%, contrast ±15%
- Model : 4 blocks of 3 × (Conv 3×3 → BN → ReLU) + Max Pool 2×2, then Dropout → FC 256 + BN + ReLU → Dropout → FC 4 + Softmax (6,155,076 parameters)
- Training : categorical cross-entropy, Adam (lr 0.001), batch 32, at most 20 epochs, lr × 0.1 after 3 epochs without a val loss improvement, early stopping after 5, checkpoint with the best val accuracy, seed 42

## Files

| Path | Content |
|---|---|
| `CV_Assignment_06.ipynb` | Notebook, with all outputs saved |

Running the notebook also writes three checkpoints (about 25 MB each, not in the repository) : `best_model.pt` (official model), `best_model_experiment.pt` (section 08) and `best_model_bn.pt` (section 09).
The weights of every official epoch are saved to a temporary folder outside the repository for section 09.

Sections 01 ~ 06 use the headings of the assignment.

| Section | Content |
|---|---|
| 00 | Setup : imports, settings |
| 01 | Learning objectives, with the section where each one is covered |
| 02 | Dataset preparation : 02_1 explore the data, 02_2 split the data, 02_3 preprocess every image |
| 03 | Data augmentation |
| 04 | Model architecture (14 layers) : role of each layer, model, output shapes and parameters |
| 05 | Training settings : loss, optimizer, training loop |
| 06 | Evaluation (official result) : 06_1 test accuracy, 06_2 precision / recall / F1, 06_3 confusion matrix, 06_4 training and validation curves, 06_5 misclassified test images |
| 07 | Why the test accuracy is lower than the validation accuracy (analysis only, nothing changed) |
| 08 | Additional experiment after the final evaluation : padded resize, per-image normalization (not part of the official result) |
| 09 | Why the validation curve jumps (batch normalization statistics), and a fix tested as an additional experiment |
| 10 | Conclusion |

## Dataset

The dataset is provided by the instructor (`archive`) and is not copied into this folder.
It contains the same files as *Brain Tumor Classification (MRI)* on Kaggle (Sartaj Bhuvaji et al.) :
https://www.kaggle.com/datasets/sartajbhuvaji/brain-tumor-classification-mri

| Class | Training | Testing |
|---|---|---|
| glioma_tumor | 826 | 100 |
| meningioma_tumor | 822 | 115 |
| no_tumor | 395 | 105 |
| pituitary_tumor | 827 | 74 |
| total | 2870 | 394 |

The dataset is not balanced : no_tumor has about half as many Training images as each of the other classes.
After the 85 / 15 split : train 2439, validation 431, test 394.

## Run

```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn pillow jupyter
cd Assignment06
jupyter notebook CV_Assignment_06.ipynb
```

The notebook reads `../../archive`, the `archive` folder next to the repository folder (`~/Downloads/archive`).
If the dataset is somewhere else, change `DATA_DIR` in section 00_2.
The device is chosen automatically : Apple GPU (MPS), then CUDA, then CPU.
On an Apple M1 (MPS) most epochs take about 40 ~ 50 s; the whole notebook (three trainings of 20 epochs) took about 48 min in the saved run.
The saved outputs were produced with Python 3.9.6 and PyTorch 2.8.0 (MPS).

## Results

| Training | Value |
|---|---|
| Epochs | 20 (early stopping not triggered) |
| Learning rate | 0.001, reduced to 0.0001 from epoch 14 |
| Checkpoint | epoch 17, val accuracy 0.9443 |
| **Test accuracy** | **0.6777** (267 / 394) |

| Test | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| glioma | 0.9000 | 0.2700 | 0.4154 | 100 |
| meningioma | 0.5930 | 0.8870 | 0.7108 | 115 |
| no tumor | 0.6901 | 0.9333 | 0.7935 | 105 |
| pituitary | 0.8000 | 0.5405 | 0.6452 | 74 |
| **macro avg** | **0.7458** | **0.6577** | **0.6412** | 394 |

No tumor and meningioma are found well. Glioma is often missed (recall 0.27) and is mostly predicted as meningioma or no tumor.

### Why test accuracy (0.68) is lower than validation accuracy (0.94) : section 07

| Share of 512 × 512 images | glioma | meningioma | no tumor | pituitary |
|---|---|---|---|---|
| Training | 100% | 83% | 1% | 97% |
| Testing | 18% | 0% | 0% | 19% |

| Group | Images | Accuracy (official model) |
|---|---|---|
| Validation, no copy in train | 393 | 0.939 |
| Test, copy of a Training image | 259 | 0.873 |
| Test, no copy in Training (new sources) | 135 | 0.304 |

- In Training the class is linked to the image source : every glioma image is 512 × 512, almost no no-tumor image is. The validation set comes from the same folder and shares this link, so a shortcut on the source look also works there.
- Testing comes mostly from other sources. 66% of the test images are copies of Training images (88 identical files); on the 135 new images the accuracy is only 0.30 (glioma 9 / 80).
- So the gap comes from the data, not from the implementation or from overfitting. The test accuracy of 0.68 is itself raised by the copies.

### Additional experiment : section 08

Done after the final evaluation, so its test result is not an unbiased estimate and the official result stays the one above.
Changes, all within the specification : aspect-preserving resize (pad to square), per-image normalization, Gaussian noise instead of brightness / contrast. Model and training settings unchanged.

| | Official | Experiment |
|---|---|---|
| Val accuracy (checkpoint) | 0.9443 (epoch 17) | 0.8631 (epoch 19) |
| Test accuracy | **0.6777** | 0.5406 |
| Test accuracy, new sources only | 0.304 | 0.333 |
| Test macro F1 | **0.6412** | 0.5178 |

The experiment did not help. The val loss jumped early, the lr was reduced already after epoch 4, and the model learned less (train accuracy 0.86).
On new-source images it is only 4 images better. The Training folder has no glioma image from another source, so preprocessing alone cannot fix the problem.

### Why the validation curve jumps : section 09

While the lr is 0.001 the validation loss jumps (2.05 at epoch 6) although the train loss falls smoothly.
The weights of every official epoch were evaluated again with the batch normalization statistics recomputed on the train images :

| Epoch | Val loss, running BN statistics (official) | Val loss, recomputed BN statistics (same weights) |
|---|---|---|
| 2 | 1.5696 | 0.6999 |
| 6 | 2.0452 | 0.3812 |
| 7 | 0.9315 | 0.3348 |
| 11 | 0.6882 | 0.2318 |

- The weights did not get worse : the running averages of BN lagged behind weights that change fast at lr 0.001. At epoch 6 they made the model predict no tumor for 305 of 431 val images (59 are no tumor).
- Fix (not in the specification) : recompute the BN statistics on the train images before every validation (no gradient, weights unchanged). Everything else is as specified.

| | Official | BN recomputed (additional experiment) |
|---|---|---|
| Mean change of val loss between epochs | 0.3609 | **0.0480** |
| Highest val loss after epoch 1 | 2.0452 | **0.6999** |
| lr reductions | 1 (after epoch 13) | 0 |
| Val accuracy (checkpoint, epoch 17) | 0.9443 | 0.9513 |
| Test accuracy | 0.6777 | 0.7081 |
| Test accuracy, new sources only | 0.304 | 0.319 |
| Test macro F1 | 0.6412 | 0.6621 |

The validation curve becomes smooth. The test gain comes mostly from images that are copies of Training images; on new-source images it hardly changes, and glioma recall falls (0.20 vs 0.27).
Like section 08, this experiment was made after the test set had been used, so the official result stays 0.6777.

### Reproducibility

Seeds are fixed. Running the notebook several times on the same Mac gave identical numbers, but MPS / CUDA results can differ slightly on other hardware or PyTorch versions.
