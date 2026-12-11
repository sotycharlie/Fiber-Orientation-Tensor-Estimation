# Classical Digital Image Processing for Fiber Orientation Tensor Estimation from Synthetic Micrographs

## 1. Project Overview

This project investigates how classical digital image-processing methods can estimate fiber orientation tensors from synthetic micrographs.

The workflow uses image thresholding, morphological operations, connected-component analysis, ellipse fitting, image moments, and a structure-tensor estimator.

The experiments evaluate estimator accuracy on clean images, measure the effects of image degradation, and investigate whether targeted preprocessing can recover estimation accuracy.

## 2. Research Questions

- **RQ1 – Clean-image accuracy:** How accurately can different classical image-processing methods estimate fiber orientation tensors from clean synthetic micrographs?
- **RQ2 – Image degradation:** How do different types and levels of image degradation affect tensor estimation accuracy?
- **RQ3 – Preprocessing and error analysis:** Where does estimation error occur in the processing pipeline, and can targeted preprocessing recover accuracy?

## 3. Repository Structure

```text
Fiber-Orientation-Tensor-Estimation/
├── src/
│   ├── fiber_pipeline.py
│   ├── check_gt.py
│   └── make_plots.py
├── Fiber dataBase/
│   └── images_try/       # Downloaded dataset; not tracked by Git
├── output/               # Generated experiment results
│   └── plots/            # Generated figures
├── README.md
├── requirements.txt
└── .gitignore
```

The dataset is not included in this repository because of its size. The `output/` directory is generated when the experiment runs.

## 4. Dataset

This project uses a synthetic fiber micrograph dataset containing approximately 55,092 micrographs and their corresponding CSV annotation files. The annotations contain per-fiber measurements and ground-truth orientation tensor components.

**Dataset:** [Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation](https://doi.org/10.5281/zenodo.17856003)

**Dataset article:** C. García-Gascón, J. Bas-Bolufer, P. Castelló-Pedrero and J. A. García-Manrique, “Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation”, *Scientific Data* 13, 1166 (2026).

[https://doi.org/10.1038/s41597-026-07439-1](https://doi.org/10.1038/s41597-026-07439-1)

The dataset is available under the CC BY 4.0 licence. Consult the Zenodo record for the dataset files and licence details.

### 4.1 Downloading and Preparing the Dataset

1. Open the [Zenodo dataset page](https://doi.org/10.5281/zenodo.17856003).
2. Download and extract the dataset.
3. Locate the folder containing the micrograph images and their corresponding CSV files.
4. Place the files inside the project's `Fiber dataBase/images_try/` directory.

Expected structure:

```text
Fiber-Orientation-Tensor-Estimation/
├── Fiber dataBase/
│   └── images_try/
│       ├── image_001.jpg
│       ├── image_001.csv
│       ├── image_002.jpg
│       ├── image_002.csv
│       └── ...
└── src/
```

The filenames above are illustrative. Preserve the original filenames and ensure each JPG image has a matching CSV file with the same filename stem.

The pipeline searches for matching `.jpg` and `.csv` pairs. It reads the ground-truth tensor components `a_xx`, `a_yy`, and `a_zz` from the annotation CSV files.

The full dataset is not uploaded to GitHub.

## 5. Software Requirements

The project requires:

- Python 3
- NumPy
- pandas
- OpenCV (`opencv-python`)
- Matplotlib

Package requirements and minimum versions are listed in `requirements.txt`.

## 6. Installation and Environment Setup

Run the following commands from the repository's root directory.

### Step 1: Clone the Repository

```bash
git clone https://github.com/sotycharlie/Fiber-Orientation-Tensor-Estimation.git
cd Fiber-Orientation-Tensor-Estimation
```

### Step 2: Create a Virtual Environment

```bash
python -m venv fiber_env
```

### Step 3: Activate the Environment

**Windows PowerShell:**

```powershell
.\fiber_env\Scripts\Activate.ps1
```

**macOS or Linux:**

```bash
source fiber_env/bin/activate
```

### Step 4: Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 5: Download and Prepare the Dataset

Follow the instructions in Section 4. Place the paired JPG and CSV files in:

```text
Fiber dataBase/images_try/
```

## 7. Running the Project

Run the commands from the repository root. The examples use `Fiber dataBase/images_try` as the dataset directory.

### Step 1: Run a Quick Test

The test mode processes up to 10 randomly selected image/CSV pairs.

```bash
python src/fiber_pipeline.py --test --data-dir "Fiber dataBase/images_try" --out output
```

### Step 2: Run the Full Dataset Experiment

To process up to 55,092 image/CSV pairs:

```bash
python src/fiber_pipeline.py --run --n 55092 --data-dir "Fiber dataBase/images_try" --out output
```

The pipeline uses a fixed random seed when selecting images. If fewer than 55,092 matching pairs are available, it processes the available pairs.

### Pipeline Parameters

| Parameter | Description |
|---|---|
| `--test` | Runs a quick test on up to 10 images. |
| `--run` | Runs the experiment using the number of images specified by `--n`. |
| `--n` | Number of image/CSV pairs to process. Default: 5,000. |
| `--data-dir` | Directory containing paired JPG and CSV files. Default: `data/sample`. |
| `--out` | Directory where results are saved. Default: `outputs/`. |
| `--workers` | Number of worker processes. |
| `--resume` | Skips images already present in the results CSV when resuming a run. |

**Output location:** The pipeline saves its results in the directory supplied through `--out`. In the commands above, this is `output/`. If `--out` is omitted, the default is `outputs/`.

### Step 3: Check the Ground-Truth Tensor Convention

The validation script compares calculated orientation tensor values with the stored ground-truth tensor components.

To check 300 CSV files:

```bash
python src/check_gt.py --data-dir "Fiber dataBase/images_try" --n 300
```

To check up to 55,092 CSV files:

```bash
python src/check_gt.py --data-dir "Fiber dataBase/images_try" --n 55092
```

The script prints the comparison and visibility statistics in the terminal.

### Step 4: Generate the Figures

After the pipeline has generated the summary CSV files, run:

```bash
python src/make_plots.py output
```

The plotting script reads the summary CSV files from `output/` and saves the figures in:

```text
output/plots/
```

If you used a different output directory when running the pipeline, provide that directory instead.

## 8. Inputs and Outputs

### Inputs

- Synthetic fiber micrograph images in JPG format.
- Corresponding per-fiber CSV annotation files.
- Ground-truth orientation tensor components.

### Main Results

The pipeline generates a results CSV in the selected output directory. Depending on the run mode and number of available images, the file is named:

- `FULL_DATASET_RESULTS.csv`
- `SUBSET_RESULTS.csv`
- `TEST_RESULTS.csv`

The pipeline also generates summary CSV files:

- `summary_RQ1_clean.csv`
- `summary_RQ2_degradation.csv`
- `summary_RQ2_degradation_3comp.csv`
- `summary_RQ3_stages.csv`
- `summary_RQ3_recovery.csv`

### Generated Figures

The plotting script generates four figures in `output/plots/`:

- `fig1_RQ1_clean_accuracy.png` – clean-image estimator accuracy.
- `fig2_RQ2_degradation_curves.png` – estimator error across degradation conditions.
- `fig3_RQ3_stage_analysis.png` – segmentation and processing-stage analysis.
- `fig4_RQ3_preprocessing_recovery.png` – baseline and targeted preprocessing comparison.

## 9. Limitations and Considerations

- The experiments use synthetic micrographs. Results may not transfer directly to real microscopy images.
- The full experiment requires the separately downloaded dataset.
- The pipeline requires matching JPG and CSV filenames.
- Image degradation and preprocessing settings influence estimation accuracy.
- The erosion/dilation recovery experiment applies the known inverse morphological operation to the artificially altered mask. This represents an oracle-style upper bound because the exact alteration is known.
- The ground-truth tensor convention and coordinate-axis mapping must be interpreted consistently.
- Results may vary with changes in dataset version, input files, parameters, or software dependencies.

## 10. Author and Acknowledgements

**Author:** Sotonye Evelyn Charles  
**Institution:** University of Winnipeg  
**Course:** Digital Image Processing

This project was completed as part of the Digital Image Processing course project. The synthetic dataset is credited to C. García-Gascón and colleagues, as cited above.