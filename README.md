# 🌀 Cyclone Intensity Predictor

A complete end-to-end deep learning project for **tropical cyclone (hurricane/typhoon) intensity estimation** using satellite images. This repository includes:

- Automatic data downloading from NOAA HURSAT archives.
- Data preprocessing and balancing.
- A powerful Convolutional Neural Network (CNN) for multi-output regression (predicting wind speed and central pressure).
- An interactive Streamlit web app for AI-powered cyclone analysis.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Directory Structure](#directory-structure)
- [Setup & Installation](#setup--installation)
- [Data Acquisition: Downloading HURSAT Storm Archives](#data-acquisition-downloading-hursat-storm-archives)
- [Data Preparation](#data-preparation)
- [Model Training](#model-training)
- [Running the Web App](#running-the-web-app)
- [How It Works](#how-it-works)
- [Model Architecture](#model-architecture)
- [Usage Example](#usage-example)
- [References](#references)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

This project predicts two vital cyclone metrics directly from satellite images:

- **Maximum Sustained Wind Speed (knots)**
- **Minimum Central Pressure (hPa)**

The workflow includes automated data downloading, image preprocessing, model training, and an intuitive web interface for cyclone analysis.

---

## Features

- **Automated Data Download**: Fetches historical cyclone satellite imagery archives from NOAA.
- **Robust Data Preprocessing**: Cleans, normalizes, and resizes images for modeling.
- **Deep Multi-Output CNN**: Simultaneously predicts wind speed and pressure.
- **Interactive Streamlit App**: Upload a cyclone satellite image and get instant AI analysis, wind speed/pressure predictions, and storm category.
- **Visualizations**: Gauge chart, intensification path, and Saffir-Simpson scale reference.

---

## Directory Structure

```
├── app2.py                 # Streamlit web app for predictions and visualizations
├── train_model.py          # Model training script
├── download_data.py        # Script to download HURSAT storm archives
├── [prepare_data.py]       # (Create this script to preprocess & balance data)
├── storm_data/             # Directory for processed/balanced data files
├── hursat_storm_archives/  # Directory for raw downloaded HURSAT archives
├── hurricane_intensity_model.h5 # Saved trained model
├── README.md               # (This file)
```

---

## Setup & Installation

### 1. Clone the Repository

```bash
git clone https://github.com/KINGSTABLE/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
```

### 2. Install Requirements

You will need Python 3.8+ and the following packages:

```bash
pip install -r requirements.txt
```

**Example `requirements.txt`:**
```
tensorflow
numpy
pandas
opencv-python
scikit-learn
streamlit
plotly
Pillow
beautifulsoup4
requests
```

---

## Data Acquisition: Downloading HURSAT Storm Archives

The script `download_data.py` fetches satellite storm archives from NOAA.

**Steps:**
1. Edit `BASE_URL` in `download_data.py` to select a year (e.g., 2015, 2017).
2. Run:

    ```bash
    python download_data.py
    ```

3. This will create `hursat_storm_archives/` and download all `.tar.gz` files for the chosen year.

> **Note:** You must write or obtain a script (`prepare_data.py`) to extract, parse, and convert the raw HURSAT archives into a clean, balanced dataset (`storm_data/balanced_storm_data.pkl`). This step is crucial and not included here.

---

## Data Preparation

**Requirements:**
- Input: Satellite images and associated metadata (wind speed, pressure, category) as a DataFrame.
- Output: A balanced dataset in pickle format at `storm_data/balanced_storm_data.pkl`.

**(You must implement your own `prepare_data.py` for this step.)**

---

## Model Training

Once you have your processed and balanced dataset, train the CNN with:

```bash
python train_model.py
```

- The script will:
    - Load the balanced dataset.
    - Preprocess images (resize, normalize, grayscale).
    - Train a deep multi-output CNN.
    - Save the trained model to `hurricane_intensity_model.h5`.
    - Print validation Mean Absolute Errors (MAE) for wind speed and pressure.

---

## Running the Web App

Launch the Streamlit interface:

```bash
streamlit run app2.py
```

- Upload a cyclone satellite image (JPG/PNG).
- Click **Analyze Cyclone**.
- View predicted **Wind Speed, Central Pressure, Category**, and detailed visualizations.

---

## How It Works

1. **Image Upload**: User uploads a cyclone satellite image.
2. **Preprocessing**: Image is grayscaled, resized to 96x96, and normalized.
3. **Prediction**: Image is fed to the trained CNN to predict wind speed and pressure.
4. **Visualization**: Results are shown as metrics and interactive charts. The app also displays the corresponding Saffir-Simpson hurricane category.

---

## Model Architecture

Implemented in `train_model.py`. The CNN uses:

- 4 Convolutional Blocks (Conv2D + BatchNorm + MaxPooling)
- Dense layers for feature extraction
- Dropout for regularization
- Two output neurons (wind speed, pressure)
- Loss: Mean Squared Error (for regression)

```python
model = Sequential([
    Conv2D(32, (3,3), activation='relu', padding='same', input_shape=(96, 96, 1)),
    BatchNormalization(),
    MaxPooling2D((2,2)),
    # ... (additional Conv2D blocks)
    Flatten(),
    Dense(512, activation='relu'),
    Dropout(0.5),
    Dense(2)  # Output: [wind_speed, central_pressure]
])
```

---

## Usage Example

**Training:**

```bash
python train_model.py
```

**Web App:**

```bash
streamlit run app2.py
```
- Upload an image like `cyclone_satellite_example.jpg`.
- See instant AI predictions and analysis.

---

## References

- [NOAA NCEI HURSAT Data](https://www.ncei.noaa.gov/data/hurricane-satellite-hursat-b1/archive/)
- [Saffir-Simpson Hurricane Wind Scale](https://www.nhc.noaa.gov/aboutsshws.php)
- [TensorFlow Keras Documentation](https://keras.io/)
- [Streamlit Documentation](https://docs.streamlit.io/)

---

## Acknowledgements

- [NOAA National Centers for Environmental Information (NCEI)](https://www.ncei.noaa.gov/) for providing open-access hurricane satellite data.
- [TensorFlow](https://www.tensorflow.org/) and [Streamlit](https://streamlit.io/) teams for their open-source tools.

---

> **Disclaimer:** This project is for research and educational purposes. Predictions should **not** be used for official forecasting or emergency management.

---

## Contact

For questions or contributions, please open an issue or pull request.

---
