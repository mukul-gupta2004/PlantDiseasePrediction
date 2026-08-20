# Plant Disease Prediction CNN

A deep-learning image classifier for plant disease prediction, built with Python, TensorFlow, and Streamlit. The project provides a simple web interface where users can upload a plant image and classify it using a pre-trained CNN model.

## Features

- Upload plant images in `.jpg`, `.jpeg`, or `.png` format.
- Resize uploaded images to `224 × 224` pixels.
- Normalize image pixel values to the `[0, 1]` range.
- Run inference with a pre-trained TensorFlow/Keras model.
- Display the predicted plant-disease class in a Streamlit web application.

## Project Structure

```text
.
├── Plant_Disease_Prediction_CNN_Image_Classifier.ipynb
├── main.py
├── requirements.txt
├── Dockerfile
├── class_indices.json
└── trained_model/
    └── plant_disease_prediction_model.h5
```

> The trained model and `class_indices.json` are expected by `main.py` at the paths shown above.

## How It Works

1. The Streamlit application accepts a plant image upload.
2. The image is opened with Pillow and resized to `224 × 224`.
3. The image is converted to a NumPy array, given a batch dimension, and scaled by `255`.
4. The pre-trained Keras model generates predictions.
5. The class with the highest prediction score is selected.
6. `class_indices.json` maps the predicted class index to the corresponding class name.
7. The predicted disease/class is displayed in the application.

The preprocessing and prediction flow are implemented in `main.py`.

## Dataset

The project uses the PlantVillage dataset available on Kaggle:

[Kaggle PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)

## Requirements

The project pins the following dependencies:

```text
numpy==1.26.3
streamlit==1.30.0
tensorflow==2.15.0
```

Install them with:

```bash
pip install -r requirements.txt
```

## Run Locally

Clone or download the project, make sure the trained model and `class_indices.json` are in the expected locations, install the dependencies, and start Streamlit:

```bash
streamlit run main.py
```

Then open the local Streamlit URL shown in the terminal.

## Using the Application

1. Start the application with `streamlit run main.py`.
2. Upload a plant image.
3. Click **Classify**.
4. View the predicted class displayed by the application.

Supported upload formats:

- JPG
- JPEG
- PNG

## Docker

A `Dockerfile` is included in the project for containerized deployment.

Build the image:

```bash
docker build -t plant-disease-classifier .
```

Run the container:

```bash
docker run -p 8501:8501 plant-disease-classifier
```

Open the Streamlit application at `http://localhost:8501`.

## Training Notebook

The repository also contains:

`Plant_Disease_Prediction_CNN_Image_Classifier.ipynb`

The notebook is the project artifact for the CNN image-classification workflow, while `main.py` provides the Streamlit inference application.

## Limitations

- The application predicts only among the classes represented by the trained model and `class_indices.json`.
- Prediction quality depends on the trained model and the quality/relevance of the uploaded image.
- The available project files do not specify model accuracy or other evaluation metrics, so no performance figures are claimed here.

