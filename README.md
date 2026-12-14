# Rice Plant Disease Detection

A CNN and OpenCV project for detecting rice leaf diseases, with a Streamlit interface for image predictions.

## Overview

A CNN and OpenCV project for detecting rice leaf diseases, with a Streamlit interface for image predictions.

## Features

- Rice leaf image classification
- trained CNN model
- Streamlit upload interface
- OpenCV-based image handling

## Tech Stack

- **Language:** Python
- **Machine learning:** scikit-learn, TensorFlow, or pandas as configured
- **Interface:** Streamlit, Flask, or FastAPI

## Prerequisites

- Python 3.9 or newer
- pip
- A virtual environment is recommended

## Installation

```bash
git clone https://github.com/HusnainAhmed77/Plant-Disease-Detection-using-CNN---OpenCV.git
cd Plant-Disease-Detection-using-CNN---OpenCV
python -m venv .venv

# macOS/Linux
. .venv/bin/activate
# Windows
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

## Usage

```bash
streamlit run app.py
```
Upload a rice leaf image through the browser interface to receive a class prediction.

## Repository Structure

```text
.DS_Store
.gitattributes
README.md
Untitled.ipynb
app.py
class_indices.json
image_names.txt
requirements.txt
rice_leaf_disease_model.h5
script.py
split_data
test_image.jpg
```

## Data and Model Notes

- Verify the repository dataset or model artifacts before deploying or using predictions for real-world decisions.
- Notebook outputs and pre-trained artifacts may reflect the environment and data available at the time of training.
- This project is for educational and demonstration purposes unless explicitly stated otherwise.

## Contributing

Contributions are welcome. Please open an issue describing a bug or enhancement before submitting a pull request.

## License

A license is not specified in the repository. Ask the repository owner before reuse or redistribution.
