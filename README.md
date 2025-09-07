# Pothole Detection System

This project is a machine learning application designed to detect potholes on roads using computer vision and deep learning. It utilizes a Convolutional Neural Network (CNN) to classify images as either containing a pothole or not. The system can be trained on a custom dataset and can also perform real-time pothole detection using a webcam.

## Features

*   **Train a CNN Model**: The project includes scripts to train a CNN model from scratch on a dataset of pothole and plain road images.
*   **Model Evaluation**: After training, the model can be evaluated to assess its accuracy and performance.
*   **Real-time Detection**: The system can use a webcam to capture live video and identify potholes in real-time.

## Technology Stack

*   **Python**: The core programming language used for this project.
*   **TensorFlow & Keras**: Used for building and training the deep learning model.
*   **OpenCV**: Used for image preprocessing and real-time video capture.
*   **Scikit-learn**: Used for data splitting and evaluation metrics.
*   **NumPy**: For numerical operations and data manipulation.

## File Descriptions

*   `main.py`: The main script for training the CNN model. It handles data loading, model creation, training, and saving the trained model.
*   `Predictor1.py`: A script to evaluate the performance of the trained model on a test dataset.
*   `one.py` & `realtimePredictor.py`: These scripts use a webcam to perform real-time pothole detection.
*   `pothole.py` & `import tensorflow as tf.py`: Additional scripts related to model definition and data preprocessing.
*   `sample.h5` & `latest_full_model.h5`: These are saved Keras models. The training script (`main.py`) outputs `latest_full_model.h5`.
*   `yolov3.cfg`: A configuration file for the YOLOv3 object detection model. This is not currently used by the Keras scripts but suggests a potential for future integration of a more advanced model.
*   `LICENSE`: The MIT License file for the project.

## Setup and Usage

### 1. Dependencies

To run this project, you need to have Python installed, along with the following libraries:

```bash
pip install tensorflow keras opencv-python scikit-learn numpy imutils
```

### 2. Dataset

This project requires a dataset of images categorized into "Pothole" and "Plain" (or "non-Pothole") classes. The current scripts contain hardcoded paths to a local dataset.

**IMPORTANT**: You will need to modify the paths in `main.py`, `Predictor1.py`, and other scripts to point to the location of your dataset on your local machine.

The expected directory structure is:

```
My Dataset/
├── train/
│   ├── Pothole/
│   │   ├── image1.jpg
│   │   └── ...
│   └── Plain/
│       ├── image1.jpg
│       └── ...
└── test/
    ├── Pothole/
    │   ├── image1.jpg
    │   └── ...
    └── Plain/
        ├── image1.jpg
        └── ...
```

### 3. Training the Model

To train the model, run the `main.py` script:

```bash
python main.py
```

This will train the model and save it as `latest_full_model.h5`.

### 4. Evaluating the Model

To evaluate the accuracy of the trained model, run `Predictor1.py`:

```bash
python Predictor1.py
```

Make sure the path to the model in this script is correct.

### 5. Real-time Pothole Detection

To run the real-time pothole detection, you can use either `one.py` or `realtimePredictor.py`.

```bash
python one.py
```

This will open a window showing the webcam feed with predictions.

## Known Issues & Future Improvements

*   **Hardcoded Paths**: The scripts currently use absolute paths for datasets and models. This should be updated to use relative paths or a configuration file for better portability.
*   **Object Detection Model**: The current model performs image classification. For more precise pothole detection, an object detection model like YOLO (the `yolov3.cfg` file suggests this was considered) could be implemented to draw bounding boxes around potholes.
*   **User Interface**: A more user-friendly interface (e.g., a GUI) could be developed to make the application easier to use.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
