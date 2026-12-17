# MorphoSSL — R4 Research Track

**Tanusha Roy and Tanya Rai**

## Project Status

MorphoSSL contains an experimentally completed **synthetic microscopy pilot** and a completed **real PathMNIST image-classification extension**.

The project investigates whether masked latent prediction can help a neural encoder learn morphology-related representations with limited labeled data.

**Important limitations:** The synthetic microscopy images are computer-generated shapes and textures, not human tissue. PathMNIST provides real histopathology image patches, but the experiment is a limited classification evaluation, not clinical validation. No real-image segmentation experiment has been performed. This project is educational and is not a medical diagnostic tool.

## Research Question and Approach

Can a neural encoder learn label-efficient morphology features by predicting the latent representation of a withheld spatial region?

The proposed method masks the central 3×3 region of a 7×7 RGB neighborhood. A 196→64→32 encoder and a 32→12 predictor are trained to predict fixed PCA targets fitted on unlabeled training pixels.

An identically initialized frozen random encoder is used as the baseline. Both approaches use a 70-dimensional mean/std pooled feature classification head and a 35-dimensional pixel segmentation head in the synthetic experiment.

For downstream evaluation, class-balanced labeled subsets are used at different label budgets. The subsets are independently sampled and are not necessarily nested across budgets.

The method is inspired by predictive representation learning but implements static spatial prediction only. It does not implement a full world model with temporal or environmental dynamics.

## Repository Contents

- `model.py` — Synthetic data generation, patch extraction, masking, explicit neural backpropagation and PCA-target pretraining.
- `train.py` — Three-seed paired synthetic evaluation using 1%, 5%, 15% and 100% labeled budgets.
- `figures.py` — Generates summary CSV files, charts and synthetic result arrays.
- `pathmnist_experiment.py` — Real PathMNIST classification experiment.
- `results/` — Synthetic checkpoints, downstream heads, raw JSON results, training logs, generated dataset and plots.
- `results/pathmnist_real/` — Real PathMNIST experiment results for seeds 11, 22 and 33.
- `app.py` and `static/index.html` — Educational web demo comparing both encoders on held-out synthetic tiles.
- `test_app.py` — HTTP API smoke tests.
- `Dockerfile` — Container deployment configuration.
- `VIVA_GUIDE.md` — Project review and submission checklist.

## Running the Local Demo

Extract the project and open the inner `MorphoSSL` folder in VS Code.

Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the application:

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

Open:

`http://127.0.0.1:8000`

Choose a tile ID from 0 to 179 and select either the random or SSL encoder. The demo displays predicted morphology, the ground-truth mask, the predicted mask and their overlay.

The demo uses seed 11's 5%-label downstream heads. It operates on synthetic data and does not support patient data uploads.

From a second terminal, run:

```bash
python test_app.py http://127.0.0.1:8000
```

Local API smoke tests were completed for the homepage, both encoder choices, valid and invalid requests, mask parity, PNG output sizes and Dice recomputation. Public hosting and browser rendering on a deployed service still require verification.

## Reproducing the Synthetic Experiment

For CPU efficiency, set the OpenBLAS thread limit.

Windows PowerShell:

```powershell
$env:OPENBLAS_NUM_THREADS="1"
```

macOS/Linux:

```bash
export OPENBLAS_NUM_THREADS=1
```

Run the three seeds:

```bash
python train.py --seed 11
python train.py --seed 22
python train.py --seed 33
python figures.py
```

These commands regenerate the synthetic results and overwrite the included outputs. Preserve the existing results before rerunning if you need to compare reproducibility.

The synthetic dataset contains 600 training tiles and 180 independently generated test tiles. The generated dataset includes RGB images, binary masks and class IDs.

## Synthetic Pilot Results

The following values are the reported three-seed mean classification accuracies:

| Labeled data | Random encoder | SSL encoder |
|---|---:|---:|
| 1% | 36.11% | 37.04% |
| 5% | 51.48% | 54.44% |
| 15% | 60.37% | 62.96% |
| 100% | 74.44% | 75.93% |

At the 5% label budget, segmentation Dice was 97.77% for the baseline and 97.76% for SSL.

Held-out latent prediction MSE:

- Random encoder: 1.959
- Zero predictor: 1.053
- Trained SSL predictor: 0.602

The latent prediction objective improved over the random and zero-predictor references. However, synthetic segmentation results were already near ceiling because the generated images contained strong color cues. No practically meaningful SSL segmentation improvement was observed.

These results apply only to the synthetic pilot.

## Real PathMNIST Classification Experiment

A real-image classification extension was executed using the PathMNIST dataset from MedMNIST.

**Experiment configuration:**

- Dataset: PathMNIST, 28×28 RGB histopathology image patches.
- Unlabeled pretraining images: 1,200 official training images.
- Test images: 900 official test images, using a balanced subset of up to 100 images per class.
- Training duration: 16 epochs per seed.
- Random seeds: 11, 22 and 33.
- Label budgets: 2, 10, 30 and 100 labels per class.
- Evaluation: Classification accuracy and macro F1-score.
- The original `pathmnist.npz` dataset is kept locally and is not included in the GitHub repository.

The same dataset archive was used across all three runs. Its SHA-256 hash was:

`81823f52dc622e69db2db4c72f8e8e617938dd6864d3c1f23d4e49724a28ea72`

### Mean Results Across Three Seeds

| Labels per class | Random accuracy | SSL accuracy | Random macro F1 | SSL macro F1 |
|---:|---:|---:|---:|---:|
| 2 | 37.04% | 35.52% | 35.81% | 32.03% |
| 10 | 51.59% | 52.59% | 50.19% | 49.87% |
| 30 | 55.93% | 62.00% | 55.36% | 59.66% |
| 100 | 65.07% | 64.30% | 63.99% | 61.85% |

### Interpretation

The SSL encoder achieved its strongest mean improvement at 30 labels per class:

- Accuracy improvement: approximately 6.07 percentage points.
- Macro F1 improvement: approximately 4.30 percentage points.

However, the results were not consistently better across all label budgets. The random encoder performed better at 2 and 100 labels per class, while SSL showed a modest accuracy improvement at 10 labels per class.

Therefore, these experiments provide preliminary evidence of a possible benefit at a particular label budget, not proof that SSL consistently outperforms the random encoder.

The results are exploratory and are based on three seeds. They should not be interpreted as clinical performance or as evidence of real-image segmentation capability.

### Reproducing the PathMNIST Experiment

Download the PathMNIST archive from the official MedMNIST v2 record:

https://zenodo.org/records/5208230

Place `pathmnist.npz` in the inner project folder. Then run:

```bash
python pathmnist_experiment.py --data pathmnist.npz --seed 11
python pathmnist_experiment.py --data pathmnist.npz --seed 22
python pathmnist_experiment.py --data pathmnist.npz --seed 33
```

The JSON result files are saved in:

`results/pathmnist_real/`

The experiment evaluates classification only. PathMNIST does not provide the pixel-level nucleus annotations needed for the segmentation evaluation used in the synthetic pilot. Real-image segmentation would require a separate appropriately licensed annotated dataset.

## Data, Licensing and Privacy

The synthetic dataset is generated by the included code and contains no patient information.

PathMNIST is distributed under CC BY 4.0. Appropriate attribution is required when using or redistributing the dataset.

Dataset source:

https://zenodo.org/records/5208230

Source paper:

https://doi.org/10.1038/s41597-022-01721-8

The dataset archive is excluded from the Git repository because of its size. No private patient data, API keys or service credentials are included.

Main dependencies include NumPy, SciPy, scikit-learn, Matplotlib, Pillow, FastAPI and Uvicorn. Refer to `requirements.txt` for installation.

## GitHub and Deployment Status

**Public GitHub repository:**

https://github.com/learnhub-stack/MorphoSSL

The project has been committed and successfully pushed to the public `main` branch.

The local FastAPI application and API smoke tests have been tested. Public hosting is still pending. A working public application URL should only be added after deployment and external testing have succeeded.

The application can be deployed using a Python/container hosting platform that supports the project's resource requirements.

Build command:

```bash
pip install -r requirements.txt
```

Start command:

```bash
uvicorn app:app --host 0.0.0.0 --port $PORT
```

The included `Dockerfile` can also be used for container deployment.

After deployment, verify the `/health` endpoint, both encoder choices and the actual browser interface. Then run the API smoke tests against the public URL:

```bash
python test_app.py https://YOUR_PUBLIC_APP_URL
```

Record the public application URL only after successful verification.

## Academic Integrity and Limitations

AI assistance contributed to coding, debugging, experiment execution, figures and research writing. The authors should review and understand all submitted code, experiments and conclusions and accurately document their own contributions according to institutional policy.

All reported numerical results must be attributed to their corresponding experiment. Synthetic results must not be described as real-tissue performance.

The PathMNIST experiment is a limited classification extension and does not establish clinical validity, diagnostic usefulness or real-image segmentation performance. Further experiments, stronger statistical evaluation and an appropriately annotated real segmentation dataset would be needed to extend the work.