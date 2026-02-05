# Emotion Detection with YOLO

A real-time emotion detection system built with YOLOv8 and Streamlit. This project detects human emotions from images, videos, and live webcam feeds.

## Features

- Real-time emotion detection from webcam
- Image-based emotion detection
- Video emotion detection with tracking
- Interactive Streamlit web interface
- Comprehensive model evaluation metrics
- Support for multiple emotion classes

## Project Structure

```
emotion_detection/
├── app_demo/                          # Streamlit application
│   ├── streamlit_app.py              # Main application entry point
│   ├── landing.py                    # Landing page
│   ├── camera_infer.py               # Webcam inference
│   ├── image_infer.py                # Image inference
│   ├── video_infer.py                # Video inference
│   ├── model/                        # Trained models
│   │   └── best.pt                   # Best YOLO model
│   ├── temp_images/                  # Temporary image storage
│   └── temp_videos/                  # Temporary video storage
├── emotion-8/                         # Dataset
│   ├── data.yaml                     # Dataset configuration
│   ├── train/                        # Training images and labels
│   ├── valid/                        # Validation images and labels
│   └── test/                         # Test images and labels
├── exploratory_data_analysis.ipynb   # EDA notebook
├── test_yolo_training.ipynb          # Model training notebook
├── model_evaluation.ipynb            # Model evaluation notebook
├── inference.ipynb                   # Inference examples notebook
├── model_eval_files/                 # Evaluation results
│   ├── test_set_detailed_predictions.csv
│   ├── test_set_per_class_metrics.csv
│   └── annotated_predictions/
└── runs/                             # Training and inference runs
```

## Installation

### Prerequisites

- Python 3.8 or higher
- Webcam (for live detection)
- GPU (optional, for faster inference)

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd emotion_detection
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install ultralytics streamlit opencv-python pillow numpy pandas matplotlib
```

## Usage

### Running the Streamlit Application

Navigate to the app directory and run:

```bash
cd app_demo
streamlit run streamlit_app.py
```

The application provides three inference modes:

1. **Webcam Inference**: Real-time emotion detection from your camera
   - Single frame capture
   - Live continuous feed

2. **Image Inference**: Upload and analyze images
   - Supports JPG, PNG, JPEG formats
   - Displays detection results with confidence scores

3. **Video Inference**: Process video files
   - Upload MP4, AVI, MOV files
   - Frame-by-frame emotion tracking
   - Downloadable annotated results

### Training the Model

Open and run the training notebook:

```bash
jupyter notebook test_yolo_training.ipynb
```

The notebook includes:
- Dataset preparation
- Model configuration
- Training with validation
- Hyperparameter tuning

### Model Evaluation

Evaluate model performance using:

```bash
jupyter notebook model_evaluation.ipynb
```

Evaluation includes:
- Per-class metrics (precision, recall, F1-score)
- Confusion matrix
- Detailed predictions analysis
- Annotated test set visualizations

## Dataset

The project uses the emotion-8 dataset with the following structure:
- Training set: Located in `emotion-8/train/`
- Validation set: Located in `emotion-8/valid/`
- Test set: Located in `emotion-8/test/`

Dataset configuration is defined in `emotion-8/data.yaml`.

## Model

- **Architecture**: YOLOv8
- **Task**: Object Detection (Emotion Detection)
- **Input**: RGB images
- **Output**: Bounding boxes with emotion class labels and confidence scores
- **Model Location**: `app_demo/model/best.pt`

## Performance

Model evaluation metrics are available in:
- `model_eval_files/test_set_per_class_metrics.csv`
- `model_eval_files/test_set_detailed_predictions.csv`

Annotated predictions can be found in `model_eval_files/annotated_predictions/`.

## Notebooks

- **exploratory_data_analysis.ipynb**: Dataset exploration and visualization
- **test_yolo_training.ipynb**: Model training and validation
- **model_evaluation.ipynb**: Comprehensive model evaluation
- **inference.ipynb**: Inference examples and demonstrations

## Technical Details

### Dependencies

- ultralytics: YOLOv8 implementation
- streamlit: Web application framework
- opencv-python: Image and video processing
- pillow: Image manipulation
- numpy: Numerical operations
- pandas: Data analysis
- matplotlib: Visualization

### Inference Configuration

- Default confidence threshold: 0.25
- Input resolution: Automatically adjusted
- Webcam resolution: 640x480 (default)

## Troubleshooting

### Webcam Issues

If webcam doesn't work:
1. Check camera permissions in system settings
2. Ensure no other application is using the camera
3. Try restarting the Streamlit application

### Model Loading Issues

If the model fails to load:
1. Verify `app_demo/model/best.pt` exists
2. Ensure the file is not corrupted
3. Check ultralytics installation

### Performance Issues

For better performance:
1. Use a GPU if available
2. Reduce input resolution
3. Adjust confidence threshold
4. Close unnecessary applications

## License

Please refer to the license file for usage terms.

## Acknowledgments

- YOLOv8 by Ultralytics
- Streamlit for the web framework
- Dataset contributors

## Contact

For questions or issues, please open an issue in the repository.
