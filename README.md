# Object Detection using TFLite and PyTorch

This project demonstrates an end-to-end object detection pipeline using **YOLOv8** (PyTorch) and exporting it to **TensorFlow Lite** for mobile/edge deployment.

## 🚀 Features
- Trained using **PyTorch** on Google Colab.
- Exported to **TFLite** for efficient inference.
- Uses the **COCO8** dataset for proof-of-concept.

## 📂 Project Structure
- `Untitled0.ipynb`: The Google Colab notebook used for training.
- `best_float32.tflite`: The final trained model ready for deployment.

## 🛠️ How to use
1. Open the `.ipynb` file in Google Colab.
2. Run the cells to see the training logs.
3. Use the `.tflite` model in your Android/iOS or Web application.
