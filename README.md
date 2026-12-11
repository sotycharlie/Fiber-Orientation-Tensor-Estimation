# Classical Digital Image Processing for Fiber Orientation Tensor Estimation from Synthetic Micrographs

## 1. Project overview

This project evaluates classical digital image-processing methods for estimating fiber orientation tensors from synthetic fiber micrographs. It compares segmentation-based estimators with an image-level structure-tensor estimator and studies how image degradation and targeted preprocessing affect estimation accuracy.

The workflow uses Otsu thresholding, morphological opening, connected-component analysis, contour-based ellipse fitting, image moments, and a structure-tensor estimator.

## 2. Research questions

- **RQ1 – Clean-image accuracy:** How accurately do classical estimators recover fiber orientation tensors from clean synthetic micrographs?
- **RQ2 – Image degradation:** How do Gaussian noise, speckle noise, motion blur, illumination gradients, and mask erosion/dilation affect estimation accuracy?
- **RQ3 – Processing stages and recovery:** Where does estimation error arise in the processing pipeline, and can targeted preprocessing reduce it?

## 3. Repository structure

```text
Fiber-Orientation-Tensor-Estimation/
├── src/
│   ├── fiber_pipeline.py       # Main experiment and summary generation
│   ├── check_gt.py             # Checks the dataset's ground-truth tensor convention
│   └── make_plots.py           # Generates the four research figures
├── outputs/
│   ├── TEST_RESULTS.csv
│   ├── summary_RQ1_clean.csv
│   ├── summary_RQ2_degradation.csv
│   ├── summary_RQ2_degradation_3comp.csv
│   ├── summary_RQ3_stages.csv
│   ├── summary_RQ3_recovery.csv
│   └── plots/
│       ├── fig1_RQ1_clean_accuracy.png
│       ├── fig2_RQ2_degradation_curves.png
│       ├── fig3_RQ3_stage_analysis.png
│       └── fig4_RQ3_preprocessing_recovery.png
├── requirements.txt
├── .gitignore
└── README.md
```

The dataset directory is stored locally and excluded from Git because of its size. The commands below use `Data/sample/` as the local dataset path. The `outputs/` directory contains the committed test results, summary tables, and figures. Running the pipeline creates or updates result files there.

## 4. Dataset

This project uses the synthetic fiber micrograph dataset **[Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation](https://doi.org/10.5281/zenodo.17856003)**.

Dataset article: C. García-Gascón, J. Bas-Bolufer, P. Castelló-Pedrero, and J. A. García-Manrique, “Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation,” *Scientific Data* 13, 1166 (2026). [https://doi.org/10.1038/s41597-026-07439-1](https://doi.org/10.1038/s41597-026-07439-1).

The dataset record identifies the dataset licence and provides the downloadable files. Consult the record for the current files and licence conditions before reuse. The full dataset is not included in this GitHub repository.

### Download and prepare the data

1. Download the dataset from the [Zenodo record](https://doi.org/10.5281/zenodo.17856003).
2. Extract the archive.
3. Locate the directory containing the micrograph images and their annotation CSV files.
4. Place the paired files in the local folder `Data/sample/` at the repository root.

The pipeline expects matching JPG and CSV filenames, for example:

```text
Data/
└── sample/
    ├── image_001.jpg
    ├── image_001.csv
    ├── image_002.jpg
    ├── image_002.csv
    └── ...
```

Each image must have a corresponding CSV with the same filename stem. The annotation CSV must include the ground-truth columns `a_xx`, `a_yy`, and `a_zz`. The validation script also uses per-fiber columns including `beta_deg`, `phi`, `intersection_area`, `ellipse_area`, `a`, and, for one weighting comparison, `b`.

The folder name contains a space, so keep it quoted in command-line arguments.

## 5. Software requirements

- Python 3
- NumPy
- pandas
- OpenCV (installed as `opencv-python`)
- Matplotlib

The package dependencies are listed in `requirements.txt`.

## 6. Installation

Run these commands from the repository root.

### 6.1 Clone the repository

```bash
git clone https://github.com/sotycharlie/Fiber-Orientation-Tensor-Estimation.git
cd Fiber-Orientation-Tensor-Estimation
```

### 6.2 Create and activate a virtual environment

**Windows PowerShell**

```powershell
python -m venv fiber_env
.\fiber_env\Scripts\Activate.ps1
```

**macOS or Linux**

```bash
python3 -m venv fiber_env
source fiber_env/bin/activate
```

### 6.3 Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 6.4 Download and place the dataset

Follow the instructions in the Dataset section. Confirm that the JPG/CSV pairs are in:

```text
Data/sample/
```

## 7. Running the project

Run commands from the repository root. The examples below use the dataset location described above and write results to `outputs/`.

### 7.1 Run a quick test

The test mode selects up to 10 matching image/CSV pairs.

```bash
python src/fiber_pipeline.py --test --data-dir "Fiber dataBase/images_try" --out outputs
```

This creates `outputs/TEST_RESULTS.csv` and the summary CSV files.

### 7.2 Run an experiment on a selected number of images

For example, to process up to 5,000 pairs:

```bash
python src/fiber_pipeline.py --run --n 5000 --data-dir "Fiber dataBase/images_try" --out outputs
```

To request up to 55,092 pairs:

```bash
python src/fiber_pipeline.py --run --n 55092 --data-dir "Fiber dataBase/images_try" --out outputs
```

The pipeline processes no more than the number of matching pairs available. It uses a fixed random seed (42) to select the subset. A full run can take considerably longer than the quick test.

The pipeline writes a results file named according to the run:

- `TEST_RESULTS.csv` for `--test`
- `SUBSET_RESULTS.csv` when the requested run size is smaller than the number of available pairs
- `FULL_DATASET_RESULTS.csv` when the selected run includes all available pairs

By default, an existing results file with the same name is replaced. Use `--resume` to skip image filenames already recorded in that results file and continue an interrupted run.

### 7.3 Check the ground-truth tensor convention

This script samples up to the requested number of annotation CSV files (300 by default) and compares candidate tensor conventions and weighting approaches.

```bash
python src/check_gt.py --data-dir "Fiber dataBase/images_try" --n 300
```

To check up to 55,092 annotation files:

```bash
python src/check_gt.py --data-dir "Fiber dataBase/images_try" --n 55092
```

The comparison and visibility statistics are printed in the terminal.

### 7.4 Generate the figures

After the pipeline has generated the summary CSV files, run:

```bash
python src/make_plots.py outputs
```

The four PNG figures are saved in `outputs/plots/`. The plotting script expects the summary files generated by the pipeline to be present in the specified results directory.

## 8. Command-line options

### `fiber_pipeline.py`

| Option | Purpose |
|---|---|
| `--test` | Run the quick test on up to 10 image/CSV pairs. |
| `--run` | Run an experiment using the number of pairs specified by `--n`. |
| `--n` | Number of pairs to process in run mode (default: 5,000). |
| `--data-dir` | Directory containing paired JPG and CSV files (default: `Data/sample`). |
| `--out` | Output directory (default: `outputs/`). |
| `--workers` | Number of worker processes (default: determined from available CPU resources). |
| `--resume` | Skip filenames already present in the selected results CSV. |

The `--test` and `--run` modes are mutually exclusive. Supply one of them for a processing run.

### `check_gt.py`

| Option | Purpose |
|---|---|
| `--data-dir` | Directory containing annotation CSV files (default: `Data/sample`). |
| `--n` | Maximum number of CSV files to sample (default: 300). |

### `make_plots.py`

Pass the results directory as the first positional argument. If omitted, the script uses `outputs/`.

```bash
python src/make_plots.py outputs
```

## 9. Inputs and outputs

### Inputs

- Grayscale-readable JPG micrographs.
- A matching annotation CSV for each image.
- Ground-truth tensor components `a_xx`, `a_yy`, and `a_zz` in each annotation CSV.

### Per-image results

The main results CSV records the image filename, degradation condition, processing variant, estimator, fiber detection and matching metrics, ground-truth and predicted tensor components, and tensor errors. Images that fail during processing are recorded with an error condition and an error message.

### Summary CSV files

The pipeline generates the following summary tables in the output directory:

- `summary_RQ1_clean.csv` – estimator accuracy on clean images.
- `summary_RQ2_degradation.csv` – mean in-plane tensor error across degradation conditions.
- `summary_RQ2_degradation_3comp.csv` – mean three-component tensor error across degradation conditions.
- `summary_RQ3_stages.csv` – segmentation, detection, matching, angle, and final tensor metrics by condition.
- `summary_RQ3_recovery.csv` – baseline versus targeted-preprocessing results and recovery metrics.

### Figures

The plotting script generates:

- `fig1_RQ1_clean_accuracy.png` – clean-image estimator accuracy.
- `fig2_RQ2_degradation_curves.png` – three-component tensor error across degradation levels.
- `fig3_RQ3_stage_analysis.png` – segmentation similarity and final tensor error by condition.
- `fig4_RQ3_preprocessing_recovery.png` – baseline and preprocessing comparison.

## 10. Method and interpretation notes

- The 2D moments and ellipse estimators use detected fiber orientations to estimate in-plane tensor components.
- The 3D variants use the fitted component aspect ratio as an estimate of out-of-plane tilt.
- The structure-tensor estimator operates on image gradients and provides an image-level estimate; it does not perform instance-level fiber segmentation.
- The stored dataset convention is interpreted as `a_xx` = out-of-plane share, with `a_yy` and `a_zz` representing the two in-plane components. The `check_gt.py` script documents the comparison used to investigate this convention.
- The erosion/dilation preprocessing experiment applies the inverse of the known artificial morphological operation. It is an oracle-style upper bound because the exact mask alteration is known; it should not be interpreted as a correction available when the real alteration is unknown.
- Results depend on the dataset version, available image/CSV pairs, parameters, and software environment. Synthetic-image performance may not transfer directly to real microscopy images.

## 11. Author and acknowledgements

**Author:** Sotonye Evelyn Charles  
**Institution:** University of Winnipeg  
**Course:** Digital Image Processing

The synthetic dataset is credited to C. García-Gascón, J. Bas-Bolufer, P. Castelló-Pedrero, and J. A. García-Manrique. Please consult the dataset record and article for the full citation and reuse conditions.
