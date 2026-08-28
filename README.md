# PAN Fraud Detection

A privacy-aware document-authenticity screening system designed to identify visual tampering in synthetic or fully redacted PAN-style identity-card samples using transfer learning, secure image processing, reproducible evaluation, and visual model explanations.

The project demonstrates computer vision, TensorFlow model development, privacy-conscious data handling, FastAPI inference, asynchronous cloud workflows, experiment tracking, containerization, automated testing, and responsible AI practices.

[![Python](https://img.shields.io/badge/Python-ML%20Pipeline-3776AB?logo=python\&logoColor=white)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Computer%20Vision-FF6F00?logo=tensorflow\&logoColor=white)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Image%20Processing-5C3EE8?logo=opencv\&logoColor=white)](https://opencv.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Inference%20API-009688?logo=fastapi\&logoColor=white)](https://fastapi.tiangolo.com/)
[![MLflow](https://img.shields.io/badge/MLflow-Experiment%20Tracking-0194E2?logo=mlflow\&logoColor=white)](https://mlflow.org/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker\&logoColor=white)](https://www.docker.com/)

> **Current status:** The dataset pipeline, transfer-learning model, inference API, privacy controls, and cloud adapters are being finalized. This README describes the confirmed public scope. Source code, verified setup instructions, model results, tests, and sample outputs will be published only after they are reproducible from this repository.

> **Important disclaimer:** This is an educational computer-vision project. It is not connected to any government authority, does not verify a person’s identity, and must not be used to approve, reject, investigate, or make legal, financial, employment, tax, or compliance decisions.

---

## Overview

Document-tampering demonstrations often rely on very small datasets, unclear train/test separation, real identity documents, and unsupported accuracy claims.

This project is designed as a safer and more reproducible alternative. It will use only synthetic, openly licensed, or completely redacted identity-card-style images to evaluate whether a computer-vision model can identify selected visual manipulation patterns.

The system will compare a small convolutional neural-network baseline with a compact transfer-learning model. It will generate Grad-CAM visual explanations, track experiments through MLflow, expose inference through FastAPI, and support synchronous or asynchronous processing through S3-compatible storage, SQS, Lambda, and DynamoDB adapters.

---

## Problem Statement

A responsible document-authenticity demonstration must address more than model accuracy. It must also handle:

* Personal and government-identifier privacy
* Dataset provenance and licensing
* Train, validation and test separation
* Duplicate and near-duplicate images
* Class imbalance
* Upload validation and file-size restrictions
* Unsupported file formats
* Adversarial or malformed inputs
* Model uncertainty
* False-positive and false-negative risks
* Secure artifact storage
* Automatic data deletion
* Reproducible model evaluation
* Explainability and documented limitations

This project focuses on those engineering and ML-system concerns rather than presenting a classifier as an official verification solution.

---

## Planned Release Scope

### Privacy-Safe Dataset

* Synthetic identity-card-style samples
* Fully redacted samples where legally permitted
* Documented source and license manifest
* Explicit train, validation and test partitions
* Duplicate and near-duplicate detection
* Class-distribution analysis
* Tampering-category labels
* Dataset versioning
* Reproducible generation or download scripts
* No real PAN numbers or personal information

### Image Processing

* Secure image decoding
* File type and MIME validation
* Image-dimension validation
* Upload-size limits
* Color-space normalization
* Resizing and scaling
* Data augmentation
* Corrupted-image handling
* Metadata removal
* Configurable image preprocessing

### Model Development

* Historical CNN baseline
* Compact transfer-learning model
* Frozen and fine-tuned training stages
* Class weighting or balanced sampling
* Early stopping
* Learning-rate scheduling
* Model checkpointing
* Versioned preprocessing configuration
* Saved model signatures

### Evaluation

The evaluation pipeline will generate:

* Precision
* Recall
* F1 score
* ROC-AUC where appropriate
* Confusion matrix
* Per-class performance
* False-positive analysis
* False-negative analysis
* Confidence distribution
* Calibration analysis
* Inference latency
* Grad-CAM explanations

No accuracy result will be published without documenting the dataset version, split strategy, sample counts, model version, hardware, and evaluation command.

### Inference Service

* Secure image-upload endpoint
* Synchronous inference option
* Asynchronous job-submission option
* Job-status endpoint
* Confidence score
* Predicted screening category
* Grad-CAM explanation
* Model-version metadata
* Structured validation errors
* Health and readiness endpoints

---

## Architecture

```mermaid
flowchart TD
    A[Client Upload] --> B[FastAPI Service]
    B --> C[Security Validation]
    C --> D[Synchronous Inference]
    C --> E[Amazon S3 Adapter]
    E --> F[Amazon SQS]
    F --> G[AWS Lambda Preprocessing]
    G --> H[TensorFlow Model]
    H --> I[(DynamoDB Job Results)]
    D --> J[Prediction and Grad-CAM]
    I --> J
    H --> K[MLflow]
```

---

## Component Responsibilities

| Component             | Responsibility                                             |
| --------------------- | ---------------------------------------------------------- |
| FastAPI               | Validates requests and exposes inference and job APIs      |
| Security validation   | Enforces MIME, extension, size and image-dimension limits  |
| OpenCV                | Decodes, validates and preprocesses image inputs           |
| TensorFlow/Keras      | Trains and serves baseline and transfer-learning models    |
| Grad-CAM              | Highlights image regions influencing the model output      |
| MLflow                | Tracks datasets, parameters, metrics, models and artifacts |
| S3-compatible storage | Temporarily stores controlled inputs and model artifacts   |
| Amazon SQS            | Buffers asynchronous analysis jobs                         |
| AWS Lambda            | Performs lightweight validation and preprocessing          |
| DynamoDB              | Stores job status, model version and result metadata       |
| Docker                | Provides a reproducible local runtime                      |

---

## Technology Stack

### Machine Learning

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* scikit-learn
* Transfer learning
* Grad-CAM
* MLflow

### Backend

* FastAPI
* Pydantic
* REST APIs
* OpenAPI
* Secure file-upload handling
* Structured validation

### Cloud and Data

* Amazon S3
* Amazon SQS
* AWS Lambda
* Amazon DynamoDB
* MinIO for local S3-compatible storage
* LocalStack for local AWS service emulation

### Infrastructure and Quality

* Docker
* Docker Compose
* GitHub Actions
* PyTest
* Dependency scanning
* Secret scanning
* Structured logging

---

## Data Policy

This repository will not contain:

* Real PAN cards
* Real PAN numbers
* Names, dates of birth, signatures, photographs or addresses belonging to real individuals
* Unredacted government documents
* Private customer or employer data
* Scraped personal information
* Unlicensed datasets
* Production credentials
* Large generated model files that should be stored externally

Synthetic samples must not copy a real person’s identity. Any redacted sample must remove all identifying information irreversibly before entering the repository.

---

## Intended Project Structure

```text
Pan-Fraud-Detection/
├── app/
│   ├── api/
│   ├── core/
│   ├── models/
│   ├── schemas/
│   └── services/
├── configs/
├── data/
│   ├── manifests/
│   └── synthetic-samples/
├── docs/
├── ml/
│   ├── data/
│   ├── evaluation/
│   ├── explainability/
│   ├── models/
│   └── training/
├── scripts/
├── tests/
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── LICENSE
└── README.md
```

Sensitive uploads, generated datasets, large model artifacts, local MLflow runs, credentials, and temporary files will be excluded from Git.

---

## Model Development Workflow

1. Generate or obtain permitted synthetic and redacted samples.
2. Record every data source and applicable license.
3. Scan the dataset for personal information.
4. Detect duplicate and near-duplicate images.
5. Create fixed train, validation and test partitions.
6. Fit preprocessing using training data only.
7. Train the historical CNN baseline.
8. Train and fine-tune the transfer-learning model.
9. Select the model using validation performance.
10. Evaluate once on the untouched test set.
11. Generate Grad-CAM explanations and error analysis.
12. Log parameters, metrics and artifacts through MLflow.
13. Register the selected model and preprocessing version.
14. Test secure synchronous and asynchronous inference.
15. Publish only reproducible results with documented limitations.

---

## Testing Strategy

The completed release will include:

### Data Tests

* Dataset manifest validation
* Personal-information exclusion checks
* Duplicate-detection tests
* Partition-separation tests
* Class-distribution validation
* Image decoding and schema tests

### Model Tests

* Input and output shape validation
* Preprocessing consistency
* Baseline training smoke test
* Transfer-model loading
* Metric calculation
* Model serialization
* Grad-CAM output validation
* Reproducibility checks where practical

### API and Security Tests

* Valid upload requests
* Unsupported MIME types
* Oversized files
* Corrupted images
* Invalid image dimensions
* Missing files
* Authentication and rate limits where enabled
* Temporary-file deletion
* Structured error responses
* Health and readiness endpoints

### Integration Tests

* MLflow logging
* S3-compatible storage
* SQS job submission
* Lambda-compatible preprocessing
* DynamoDB job-status updates
* End-to-end inference smoke test
* Docker service health

---

## Privacy and Security Controls

The release implementation is intended to include:

* Strict upload-size limits
* MIME and extension validation
* Safe image decoding
* Pixel-dimension limits
* Randomized storage keys
* Short retention periods
* Automatic input deletion
* No original documents in application logs
* No sensitive values in metrics or traces
* Rate limiting
* Request correlation IDs
* Least-privilege cloud permissions
* Encryption configuration for hosted storage
* Signed object access where required
* Structured audit events
* Dependency and container scanning

Uploaded images will not be retained longer than necessary for the selected demonstration workflow.

---

## Responsible AI Limitations

This model will have important limitations:

* It cannot verify whether a document was issued by a government authority.
* It cannot verify the identity of the person presenting a document.
* It may fail on manipulation types absent from the training data.
* Grad-CAM does not prove why a model made a decision.
* Confidence scores are not guarantees of correctness.
* Synthetic-data performance may not transfer to real documents.
* Compression, scanning, lighting and camera quality may affect predictions.
* False positives could incorrectly flag legitimate-looking samples.
* False negatives could miss manipulated samples.
* The output must always be treated as an educational screening result.

Human review and authoritative verification would be required for any real-world document process, which is outside this project’s scope.

---

## API Scope

The target API will support endpoints similar to:

| Endpoint                       | Purpose                         |
| ------------------------------ | ------------------------------- |
| `GET /health`                  | Application health              |
| `GET /ready`                   | Model and dependency readiness  |
| `GET /api/v1/models`           | Available model versions        |
| `POST /api/v1/analyze`         | Synchronous image analysis      |
| `POST /api/v1/jobs`            | Submit asynchronous analysis    |
| `GET /api/v1/jobs/{job_id}`    | Retrieve job status and results |
| `DELETE /api/v1/jobs/{job_id}` | Delete retained job information |

Final endpoint paths will be generated and documented from the implemented OpenAPI schema.

---

## Local Development

The completed release will run through Docker Compose using:

* FastAPI
* Local MLflow
* MinIO
* LocalStack
* DynamoDB-compatible local storage
* Reproducible training and evaluation scripts
* Health checks

The public implementation will include:

* Deterministic dependency files
* `.env.example`
* Synthetic-data generation command
* Training command
* Evaluation command
* API startup command
* Test command
* Docker startup instructions
* Data-removal instructions

Exact commands will be added after they are verified from a clean clone.

---

## Release Requirements

The first public implementation release will be considered complete when:

* No real government identifiers or personal information remain
* Dataset sources and licenses are documented
* Dataset partitions are reproducible
* Duplicate and leakage checks pass
* CNN baseline and transfer-learning model are compared
* Precision, recall, F1 and error analysis are generated by scripts
* Grad-CAM explanations are produced
* Secure synchronous or asynchronous inference works
* MLflow records experiments and artifacts
* Local cloud-service adapters operate through Docker Compose
* Unit, API, security and integration tests pass
* Privacy, model and data documentation are complete
* The repository contains no credentials or unsupported accuracy claims

---

## Project Goals

This project is intended to demonstrate practical experience with:

* TensorFlow computer vision
* Transfer learning
* OpenCV image processing
* Explainable ML
* Leakage-safe model evaluation
* MLflow experiment tracking
* Secure FastAPI development
* Asynchronous cloud workflows
* AWS storage, queues, functions and metadata services
* Docker-based development
* Automated testing and CI/CD
* Privacy-aware and responsible AI engineering

---

## Author

**Shriya Patel**

Software Engineer focused on backend systems, distributed architecture, cloud infrastructure, data platforms, and AI-enabled applications.

* GitHub: [spatel842002](https://github.com/spatel842002)
* Portfolio: [shriya-patel-software-portfolio.vercel.app](https://shriya-patel-software-portfolio.vercel.app/)
* Email: [spatel842002@gmail.com](mailto:spatel842002@gmail.com)

---

## License

The original application source code is intended to be released under the MIT License. Dataset, model and third-party asset licenses will remain separate from the source-code license.

A complete `LICENSE` file, privacy statement, model card, data card, and third-party attribution notices will be included with the public implementation release.
