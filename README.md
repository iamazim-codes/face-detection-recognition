# Face Detection & Recognition with OpenCV

A command-line face application built with OpenCV. It detects faces in a webcam stream, an image or a video file, and can recognise registered people by name.

Built for the TechGuide AI Internship (Project 5).

## Features
- **Face detection** with a pre-trained Haar Cascade (Viola-Jones), with histogram equalisation for uneven lighting
- **Webcam mode:** live boxes, face count, FPS, press `s` to save a screenshot
- **Image mode:** detects faces and saves an annotated copy
- **Video mode:** processes a video file and writes an annotated `.mp4`
- **Register mode:** captures 40 grayscale face crops (200x200) of a person from the webcam, only when exactly one face is visible
- **Recognition mode:** trains an **LBPH** (Local Binary Patterns Histograms) model on the registered faces and labels each face live. Green = known, red = Unknown. The number shown is the distance: lower means a better match
- Adjustable matching threshold (default 70, lower = stricter) and camera index

## Install
```bash
pip install -r requirements.txt
```
Recognition needs `opencv-contrib-python` (it provides `cv2.face`). If you already have `opencv-python`, uninstall it first: `pip uninstall opencv-python`.

## Usage
```bash
python face_app.py webcam                   # live detection
python face_app.py image photo.jpg          # detect faces in an image
python face_app.py video clip.mp4           # detect faces in a video
python face_app.py register --name Azim     # capture training images
python face_app.py recognize                # live recognition
```
Press `q` to quit any window.

## How it works
- **Detection:** the Haar Cascade scans the image at many scales and finds regions that look like a frontal face (`scaleFactor=1.1`, `minNeighbors=5`, minimum size 60 px).
- **Recognition:** registered faces are saved as images in `dataset/<name>/`. The LBPH model is trained from them at start-up and predicts a name and a distance for each new face.

## Project structure
```
face_app.py        main program
requirements.txt   dependencies
dataset/           registered face images (created by "register", NOT uploaded)
output/            saved screenshots and results
```
<!-- Add screenshots: ![detection](detection.png)  ![recognition](recognition.png) -->

## Privacy
The `dataset/` folder contains photos of faces. It is listed in `.gitignore` and is not uploaded to GitHub.

## Limitations
- Haar Cascades work best on frontal faces with good lighting; side views and strong shadows can be missed
- LBPH is a classical method trained on a small number of images, so it is sensitive to lighting and angle and can mislabel unknown people. The threshold may need tuning
- This is a learning project and is not suitable for security or authentication

## Future improvements
- Deep-learning detectors (OpenCV DNN, MediaPipe or YuNet)
- Face embeddings (FaceNet / ArcFace) for more robust recognition
- A simple GUI for registering and recognising

## Author
Mohd Azim · [LinkedIn](https://www.linkedin.com/in/mohd-azim-697514378)
