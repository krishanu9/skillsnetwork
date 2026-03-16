# CLAUDE.md — AI Assistant Guide for skillsnetwork

## Repository Overview

This is the **Advanced Data Science with IBM** course materials repository, supporting the Coursera specialization:
https://www.coursera.org/launch/advanced-applied-data-science-ibm

It is an **educational content repository** — not a traditional software application. The primary artifacts are Jupyter notebooks, PDFs, data files, and assignment submissions. There is no build system, test suite, or deployable application.

---

## Repository Structure

```
skillsnetwork/
├── coursera_ai/          # Artificial Intelligence / Deep Learning (weeks 1–4)
│   ├── week1/            # Neural network fundamentals (PDFs)
│   ├── week2/            # Frameworks: Keras, TensorFlow, PyTorch, SystemML
│   ├── week3/            # YOLO, Word2Vec, LSTM, Autoencoders
│   ├── week4/            # Model deployment and advanced applications
│   ├── AssignmentKeras.ipynb
│   ├── AssignmentSystemML.ipynb
│   ├── AssignmentAnomalyDetection.ipynb
│   └── AssignmentWarmup.ipynb
├── coursera_bd/          # Big Data (Apache Spark, distributed computing)
│   ├── week1–4/          # Weekly exercises
│   └── a6_w*.ipynb       # Graded assignments
├── coursera_ml/          # Machine Learning (Scikit-learn, SparkML)
│   ├── PCA/              # Principal Component Analysis
│   ├── fourier_transform/
│   ├── naive_bayes/
│   ├── wavelets/
│   └── Assignment*.ipynb
├── coursera_ds/          # Data Science (modules, exercises, IBM Cloud flows)
├── coursera_capstone/    # Capstone project guidelines (IBM Garage Method PDFs)
├── edx_tf/               # edX TensorFlow course materials
├── gpu/                  # GPU-enabled notebook exercises
│   ├── final_assignment.ipynb
│   └── nn_scaling.ipynb
├── tools/                # GitHub workflow documentation (PDFs + exercise)
├── images/               # Documentation screenshots
├── rklib.py              # Coursera assignment submission utility
├── hmp.parquet           # Human Motion Primitives dataset
├── hmp.csv.zip / hmp.json.zip  # HMP dataset in CSV/JSON format
├── keras-model.zip       # Pre-trained Keras model artifact
├── tf-model.zip          # Pre-trained TensorFlow model artifact
├── spark-sql-cloudant_2.11-2.3.0-SNAPSHOT.jar  # IBM Cloudant Spark connector
├── systemml-1.3.0-SNAPSHOT-python.tar.gz       # SystemML Python package
├── applied_ai_challenge.ipynb
├── assignment1.2.ipynb
├── spark_setup_anaconda.ipynb
└── README.md
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Deep Learning | TensorFlow 2.x, Keras, PyTorch, SystemML |
| Machine Learning | Scikit-learn, SparkML |
| Big Data | Apache Spark (PySpark), IBM Cloudant |
| Data Processing | Pandas, NumPy, SciPy |
| Visualization | Matplotlib, Seaborn |
| Cloud Platform | IBM Watson Studio, IBM Cloud Object Storage (COS), IBM Watson ML |
| Submission | `rklib.py` → Coursera Grading API |

---

## Notebook Naming Conventions

| Pattern | Meaning |
|---|---|
| `a{course}_m{module}_s{section}_v{version}.ipynb` | Versioned course exercise |
| `a{course}_w{week}_ex{exercise}.ipynb` | Weekly exercise |
| `Assignment*.ipynb` | Graded Coursera assignment |
| `*_solution.ipynb` | Instructor solution notebook |
| `a6_w*.ipynb` | Big Data (coursera_bd) graded assignments |

Where course codes are:
- `a1` / `a2` — Machine Learning / Data Science tracks
- `a6` — Big Data track

---

## Assignment Submission Workflow

Assignments are submitted programmatically to Coursera using `rklib.py`.

### Single-part submission
```python
from rklib import submit
submit(submitterEmail, secret, key, submission_part, all_parts, data)
```

### Multi-part submission
```python
from rklib import submitAll
submitAll(submitterEmail, secret, key, {"partId": "output_string", ...})
```

### Zipping files for submission
```python
from rklib import zipit
zipit('output.zip', './path/to/folder')
```

Submissions POST to: `https://www.coursera.org/api/onDemandProgrammingScriptSubmissions.v1`

---

## IBM Cloud Integration Patterns

Notebooks that connect to IBM services follow these patterns:

### IBM Cloud Object Storage
```python
import ibm_boto3
from ibm_botocore.client import Config
cos = ibm_boto3.client('s3', ibm_api_key_id=..., ibm_service_instance_id=..., config=Config(signature_version='oauth'), endpoint_url=...)
```

### IBM Watson Machine Learning
WML credentials are typically injected as a Python dict:
```python
wml_credentials = {"url": "...", "apikey": "...", "instance_id": "..."}
```

### IBM Watson Studio
Notebooks run in Watson Studio may inject credentials and data automatically via the Studio UI "Insert to code" feature.

---

## Data Science Methodology

The capstone and advanced courses follow the **IBM Lightweight Cloud Garage Method**:

1. **Data Cleansing** — Handle missing values, outliers, normalization
2. **Feature Engineering** — Transform raw data into model-ready features
3. **Model Definition** — Architecture selection, hyperparameter setup
4. **Model Training** — Fit the model, track metrics
5. **Model Evaluation** — Accuracy, F1, confusion matrix, cross-validation
6. **Model Deployment** — Deploy to Watson ML, score via REST API

---

## Key Datasets

| File | Description |
|---|---|
| `hmp.parquet` | Human Motion Primitives — accelerometer data for activity recognition |
| `hmp.csv.zip` | Same dataset in CSV format |
| `hmp.json.zip` | Same dataset in JSON format |
| `a2.parquet` | ML course dataset (module 2) |
| `a2_m4.parquet.zip` | ML course dataset (module 4) |

The HMP dataset is central to multiple assignments across `coursera_ai` and `coursera_ml`. It contains labeled accelerometer readings used for classification and anomaly detection tasks.

---

## Working with Notebooks

### Jupyter conventions in this repo
- Cells are meant to be run top-to-bottom; state is not isolated between cells
- `!pip install` commands inside cells install dependencies at runtime
- Many notebooks assume an IBM Watson Studio or Anaconda environment
- GPU notebooks (`/gpu/`) require a CUDA-enabled runtime

### Running locally
There is no `requirements.txt`. Required packages must be inferred from notebook imports or installed as needed. Common installs found in notebooks:

```bash
pip install tensorflow keras torch scikit-learn pandas numpy scipy matplotlib seaborn pyspark ibm-watson-machine-learning ibm_boto3
```

For SystemML:
```bash
pip install systemml-1.3.0-SNAPSHOT-python.tar.gz
```

---

## Git Conventions

- **Branch**: Feature/fix branches use `claude/<description>-<id>` pattern
- **No CI/CD**: No GitHub Actions, Jenkins, or similar pipeline files
- **Commit style**: Descriptive messages, no enforced conventional-commits format
- **`.gitignore`**: Minimal — only `.DS_Store` is excluded

When contributing:
1. Work on a dedicated branch (never commit directly to `master`)
2. Use descriptive commit messages explaining what changed and why
3. Do not commit credentials, API keys, or `.env` files

---

## What This Repo Is NOT

- Not a deployable web application
- Not a Python package (no `setup.py` or `pyproject.toml`)
- Not a tested codebase (no pytest, unittest, or CI test runner)
- Not containerized (no Dockerfile or docker-compose)

---

## Guidance for AI Assistants

- **Primary task type**: Explain, debug, or improve Jupyter notebook code cells
- **Avoid**: Suggesting to add unit tests, CI pipelines, or package structure — this is course content, not production software
- **Be careful with credentials**: Notebooks may contain IBM Cloud API keys or Coursera secrets in variables — never log, echo, or expose these
- **Dataset context**: The HMP dataset is the core dataset; many assignment solutions revolve around loading and classifying it
- **Submission code**: Do not modify `rklib.py` submission logic — it is tightly coupled to the Coursera grading API contract
- **Notebook outputs**: Treat cell outputs as transient; the source cells are the canonical artifact
- **Framework versions**: TensorFlow 2.x API is used (not TF 1.x); Keras is used as `tensorflow.keras`, not standalone Keras
