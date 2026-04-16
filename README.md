# Hand Gesture Writing Recognition

A real-time Python application that allows users to write in the air using hand gestures captured from a webcam. The system tracks hand movements, recognizes handwritten text, and converts drawings into editable text using OCR.

## Features

✨ **Core Features**
- Real-time hand detection and tracking using MediaPipe
- Virtual pen writing with finger movements
- Gesture-based controls for intuitive interaction
- Real-time OCR for handwriting recognition
- Drawing canvas with undo/clear functionality
- Save drawings and recognized text to files

🎮 **Gesture Controls**
- **Peace Sign**: Start/Stop writing
- **Open Palm**: Clear canvas
- **Thumbs Up**: Undo last stroke
- **Y Sign**: Save drawing and recognize text
- **Q Key**: Quit application
- **S Key**: Manual save and recognize

## Technology Stack

- **Python 3.8+**
- **OpenCV** - Video capture and image processing
- **MediaPipe** - Hand detection and landmark tracking
- **EasyOCR** - Handwriting recognition
- **NumPy** - Numerical computations
- **Pillow** - Image handling

## Installation

### Prerequisites
- Python 3.8 or higher
- Webcam
- 4GB+ RAM recommended for OCR

### Setup

1. Clone the repository:
```bash
git clone https://github.com/lakshyatripathi321-dev/hand-gesture-writing-recognition.git
cd hand-gesture-writing-recognition
```

2. Create a virtual environment (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

Run the main application:
```bash
python main.py
```

### Controls Guide

1. **Start Writing**: Make a peace sign (index and middle fingers up)
2. **Stop Writing**: Make the peace sign again to toggle
3. **Clear Canvas**: Open your palm (all fingers extended)
4. **Undo Last Stroke**: Thumbs up gesture
5. **Save & Recognize**: Y gesture (index, middle, thumb up)
6. **Manual Save**: Press 'S' key
7. **Quit**: Press 'Q' key

## Project Structure

```
hand-gesture-writing-recognition/
├── main.py                 # Main application entry point
├── config.py              # Configuration constants
├── hand_detector.py       # Hand detection module
├── gesture_recognizer.py  # Gesture recognition logic
├── drawing_manager.py     # Drawing canvas management
├── text_recognizer.py     # OCR wrapper
├── utils.py              # Utility functions
├── requirements.txt      # Python dependencies
└── README.md            # This file
```

## Configuration

Edit `config.py` to customize:

- **Camera settings**: Resolution, FPS, camera ID
- **Display settings**: Colors, line thickness, text properties
- **Detection settings**: Confidence thresholds
- **Drawing settings**: Stroke width, history limit
- **OCR settings**: Language, GPU usage
- **Output paths**: Where to save drawings and text

Example configuration changes:
```python
CAMERA_WIDTH = 1920  # Increase resolution
CAMERA_HEIGHT = 1080
DRAWING_LINE_WIDTH = 5  # Thicker lines
OCR_GPU = True  # Enable GPU for faster OCR
```

## How It Works

### 1. Hand Detection
- MediaPipe Hands detects 21 hand landmarks in real-time
- Identifies hand position, orientation, and finger positions
- Tracks both hands simultaneously

### 2. Gesture Recognition
- Analyzes finger positions to recognize specific gestures
- Uses stable gesture detection to prevent false triggers
- Supports 5 distinct gestures for control

### 3. Drawing System
- Tracks index finger tip as virtual pen
- Records points with minimum distance filtering for smooth lines
- Maintains stroke history for undo functionality
- Renders drawing on canvas overlay

### 4. Text Recognition
- Pre-processes drawing: grayscale conversion, thresholding, morphological operations
- Uses EasyOCR for accurate text recognition
- Filters results by confidence threshold
- Saves recognized text to file

## Troubleshooting

### Camera not detected
```bash
# Check available cameras
python -c "import cv2; print(cv2.getBuildInformation())"
```

### Low recognition accuracy
- Ensure good lighting conditions
- Write larger, more distinct letters
- Increase `DRAWING_LINE_WIDTH` in config.py
- Check OCR confidence threshold

### Slow performance
- Reduce `CAMERA_WIDTH` and `CAMERA_HEIGHT`
- Set `OCR_GPU = True` if you have CUDA-capable GPU
- Reduce processing frequency

### Gesture not recognized
- Make gestures clearly and hold for 0.1+ seconds
- Check `GESTURE_STABILITY_FRAMES` setting
- Ensure good hand visibility in camera

## Performance Tips

1. **Use GPU acceleration**: Set `OCR_GPU = True` if you have NVIDIA GPU
2. **Optimize resolution**: Start with 720p if experiencing lag
3. **Improve lighting**: Better lighting = better detection
4. **Write clearly**: Distinct strokes improve OCR accuracy

## Limitations

- Single-language support (configurable in `config.py`)
- Requires visible hands for tracking
- OCR accuracy depends on handwriting clarity
- Works best with English text currently

## Future Enhancements

- [ ] Multi-language support
- [ ] Handwriting style adaptation
- [ ] Real-time text editing
- [ ] Gesture customization UI
- [ ] Drawing templates and guides
- [ ] Mobile app version
- [ ] Cloud-based processing

## Contributing

Contributions are welcome! Please feel free to:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is open source and available under the MIT License.

## Author

Created by lakshyatripathi321-dev

## Support

For issues, questions, or suggestions, please create an GitHub Issue.

## Acknowledgments

- MediaPipe team for excellent hand tracking
- EasyOCR for text recognition capabilities
- OpenCV community for computer vision tools
