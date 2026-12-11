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

This project uses a synthetic fiber micrograph dataset containing approximately 55,092 images and their corresponding CSV annotation files.

The dataset provides per-fiber geometric information and stored ground-truth orientation tensor components.

**The original dataset is not included in this GitHub repository because of its size. Users must download it separately before running the complete experiment.**

### 3.1 Dataset Download

The dataset is publicly available through Zenodo:

**Dataset:** [Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation](https://doi.org/10.5281/zenodo.17856003)

To obtain the dataset:

1. Open the [Zenodo dataset page](https://doi.org/10.5281/zenodo.17856003).
2. Download the dataset files provided on the page.
3. Extract the downloaded archive to a location on your computer.
4. Locate the folder containing the synthetic micrographs and their corresponding CSV annotation files.

### 3.2 Connecting the Dataset to the Project

After downloading and extracting the dataset, copy or move the required image and CSV files into the project's expected dataset directory.

The expected directory structure is:

```text
Fiber-Orientation-Tensor-Estimation/
│
├── Fiber dataBase/
│   └── images_try/
│       ├── image_001.png
│       ├── image_001.csv
│       ├── image_002.png
│       ├── image_002.csv
│       └── ...
│
├── src/
├── README.md
└── requirements.txt
```

The filenames above are illustrative. Preserve the actual filenames and image-to-CSV pairing supplied by the dataset.

### Example: Connecting the Dataset on Windows

For example, suppose the project has been cloned into:

```text
C:\Users\YourName\Downloads\Fiber-Orientation-Tensor-Estimation
```

After downloading and extracting the dataset, suppose its files are located in:

```text
C:\Users\YourName\Downloads\FiberDataset
```

Copy the dataset files into:

```text
C:\Users\YourName\Downloads\Fiber-Orientation-Tensor-Estimation\Fiber dataBase\images_try
```

If the `Fiber dataBase` and `images_try` folders do not exist, create them.

You can also create the folders using PowerShell from the project root:

```powershell
New-Item -ItemType Directory -Force -Path "Fiber dataBase\images_try"
```

Then copy the extracted image and CSV files into `images_try`.

**Important dataset preparation notes:**

- Keep each image paired with its corresponding CSV annotation file.
- Preserve the original filenames unless the corresponding references in the scripts are also updated.
- Ensure the dataset is placed in the directory expected by the processing script.
- Do not upload the complete dataset to this GitHub repository.
- The ground-truth checking script expects CSV columns including `phi`, `beta_deg`, `ellipse_area`, `intersection_area`, `a`, and `b`.

## 4. Repository Structure

The repository contains the source code, documentation and dependency list.

```text
Fiber-Orientation-Tensor-Estimation/
│
├── src/
│   ├── fiber_pipeline.py
│   ├── check_gt.py
│   └── make_plots.py
│
├── Fiber dataBase/
│   └── images_try/              
│
├── outputs_images_try_full/    
│   └── plots/
│
├── README.md
├── requirements.txt
└── .gitignore
```

The dataset and generated output folders are local project folders. They are not included in the GitHub repository by default.

## 5. Software Requirements

The project requires:

- Python 3
- NumPy
- Pandas
- OpenCV
- Matplotlib

Install the required Python packages using:

```bash
pip install -r requirements.txt
```

## 6. Environment Setup

### Step 1: Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/sotycharlie/Fiber-Orientation-Tensor-Estimation.git
```

Move into the project directory:

```bash
cd Fiber-Orientation-Tensor-Estimation
```

### Step 2: Create a Virtual Environment

```bash
python -m venv fiber_env
```

### Step 3: Activate the Environment

For Windows PowerShell:

```powershell
.\fiber_env\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source fiber_env/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Download and Connect the Dataset

Follow the instructions in Section 3. Download the dataset from Zenodo and place the extracted image and CSV files in:

```text
Fiber dataBase/images_try/
```

Once the dataset is in the correct location, the project is ready for processing.

## 7. Running the Project

The project contains three main Python scripts.

### Step 1: Run the Image-Processing Pipeline

The main processing script is:

```bash
python src/fiber_pipeline.py
```

This script performs the image-processing and fiber orientation tensor estimation workflow.

The dataset must be downloaded and placed in the expected location before running the pipeline.

If your local script uses additional command-line arguments or a different dataset path, follow the options and settings defined in `fiber_pipeline.py`.

### Step 2: Check the Ground-Truth Tensor Convention

The ground-truth checking script compares calculated orientation tensor values with the stored tensor components.

Example:

```powershell
python src/check_gt.py --data-dir "Fiber dataBase\images_try" --n 300
```

The `--n` argument specifies the number of CSV files to check.

To check the full dataset:

```powershell
python src/check_gt.py --data-dir "Fiber dataBase\images_try" --n 55092
```

### Step 3: Generate the Report Figures

After the processing pipeline has generated the summary CSV files, generate the figures using:

```bash
python src/make_plots.py outputs_images_try_full
```

The plotting script reads the summary CSV files from the specified results directory and saves the generated figures in its `plots` subfolder.

## 8. Inputs and Outputs

### Inputs

- Synthetic fiber micrographs.
- Corresponding per-fiber CSV annotation files.
- Stored ground-truth orientation tensor components.

### Summary Outputs

The pipeline produces summary results for the research questions, including:

- `summary_RQ1_clean.csv`
- `summary_RQ2_degradation.csv`
- `summary_RQ2_degradation_3comp.csv`
- `summary_RQ3_stages.csv`
- `summary_RQ3_recovery.csv`

### Generated Figures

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

Dataset:

C. García-Gascón, J. Bas-Bolufer, P. Castelló-Pedrero and J. A. García-Manrique, "Intelligent Manufacturing: A Fully Annotated Synthetic Dataset for Fiber Orientation Estimation", *Scientific Data* 13, 1166 (2026).

https://doi.org/10.1038/s41597-026-07439-1

Dataset repository: https://doi.org/10.5281/zenodo.17856003

License: CC BY 4.0.

## 11. Author and Acknowledgements

**Author:** Sotonye Evelyn Charles  
**Institution:** University of Winnipeg  
**Course:** Digital Image Processing

This project was completed as part of the Digital Image Processing course project.