# Classical Digital Image Processing for Fiber Orientation Tensor Estimation from Synthetic Micrographs

## 1. Project Description

This project investigates the use of classical digital image-processing techniques to estimate fiber orientation tensors from synthetic micrographs.

The image-processing workflow uses techniques such as thresholding, morphological operations, connected-component analysis, ellipse fitting, image moments, and structure-tensor estimation.

The project evaluates the accuracy of different estimation methods and investigates how image degradation and targeted preprocessing affect the estimated fiber orientation tensors.

## 2. Research Objectives

The project addresses three research questions:

- **RQ1 – Clean-image accuracy:** How accurately can different classical image-processing methods estimate fiber orientation tensors from clean synthetic micrographs?
- **RQ2 – Image degradation:** How do different types and levels of image degradation affect tensor estimation accuracy?
- **RQ3 – Preprocessing and error analysis:** Where does estimation error occur in the processing pipeline, and can targeted preprocessing recover accuracy?

## 3. Dataset

The project uses a synthetic fiber micrograph dataset containing approximately 55,092 image and corresponding CSV pairs.

The dataset provides per-fiber information and stored ground-truth orientation tensor components. The CSV files contain information used by the pipeline, including fiber geometry and orientation measurements.

The original dataset is not included in this repository because of its size.

### Dataset access and preparation

1. Obtain the dataset from the source or location provided with the project.
2. Place the image files and their corresponding CSV files in the expected dataset directories.
3. Ensure that each image has its corresponding CSV file.
4. Check that the CSV files contain the required per-fiber information.

The ground-truth checking script expects columns including `phi`, `beta_deg`, `ellipse_area`, `intersection_area`, `a`, and `b`.

## 4. Repository Structure

```text
Fiber-Orientation-Tensor-Estimation-/
│
├── src/
│   ├── fiber_pipeline.py
│   ├── check_gt.py
│   └── make_plots.py
│
├── Fiber dataBase/
│   └── images_try/          # Local dataset; not committed
│
├── outputs_images_try_full/ # Generated full-run summaries; local
│
├── README.md
├── requirements.txt
└── .gitignore
```

The repository may contain additional supporting folders or files. The dataset and generated outputs shown above are examples of local project folders and are not necessarily committed to GitHub.

## 5. Software Requirements

- Python 3
- NumPy
- Pandas
- OpenCV
- Matplotlib

Install the required packages using:

```bash
pip install -r requirements.txt
```

## 6. Environment Setup

Clone the repository:

```bash
git clone https://github.com/sotycharlie/Fiber-Orientation-Tensor-Estimation.git
```

Move into the project directory:

```bash
cd Fiber-Orientation-Tensor-Estimation-
```

Create a virtual environment:

```bash
python -m venv fiber_env
```

Activate it on Windows PowerShell:

```powershell
.\fiber_env\Scripts\Activate.ps1
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

## 7. Running the Project

The project contains three main scripts.

### Step 1: Run the image-processing pipeline

The main processing script is:

```bash
python src/fiber_pipeline.py
```

Before running, check the script's supported arguments and dataset path settings. If command-line arguments are required, use the options shown by the script.

### Step 2: Check the ground-truth tensor convention

The ground-truth checking script compares calculated orientation tensor values with the stored tensor components.

Example:

```powershell
python src/check_gt.py --data-dir "Fiber dataBase\images_try" --n 300
```

The `--n` argument specifies the number of CSV files to check. Increase it to check the full dataset when appropriate.

### Step 3: Generate the report figures

To generate plots from the full-dataset summary files:

```bash
python src/make_plots.py outputs_images_try_full
```

The script reads the summary CSV files from the specified results folder and saves the figures in its `plots` subfolder.

## 8. Inputs and Outputs

### Inputs

- Synthetic fiber micrographs.
- Corresponding per-fiber CSV files.
- Stored ground-truth orientation tensor components.

### Outputs

The pipeline produces summary results for the research questions, including:

- `summary_RQ1_clean.csv`
- `summary_RQ2_degradation.csv`
- `summary_RQ2_degradation_3comp.csv`
- `summary_RQ3_stages.csv`
- `summary_RQ3_recovery.csv`

The plotting script generates four figures:

- `fig1_RQ1_clean_accuracy.png`
- `fig2_RQ2_degradation_curves.png`
- `fig3_RQ3_stage_analysis.png`
- `fig4_RQ3_preprocessing_recovery.png`

These figures summarize estimator accuracy, degradation effects, processing-stage errors, and preprocessing recovery.

## 9. Limitations and Considerations

- The project uses synthetic micrographs; results may not transfer directly to real microscopy images.
- Image degradation and preprocessing settings influence estimation accuracy.
- Targeted preprocessing does not necessarily improve every degradation condition.
- The ground-truth tensor convention and coordinate-axis mapping must be interpreted consistently.
- The complete dataset is not stored in this repository. Users must obtain and prepare the dataset before reproducing the full experiment.
- Results may vary if different dataset versions, parameters, or software dependencies are used.

## 10. Citation
Dataset: C. García-Gascón, J. Bas-Bolufer, P. Castelló-Pedrero and J. A. García-Manrique,
"Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation
Estimation", *Scientific Data* 13, 1166 (2026), doi:10.1038/s41597-026-07439-1; data at Zenodo,
doi:10.5281/zenodo.17856003 (CC BY 4.0).

## 11. Author and Acknowledgements

**Author:** Sotonye Evelyn Charles  
**Institution:** University of Winnipeg  
**Course:** Digital Image Processing

This project was completed as part of the Digital Image Processing course project.

