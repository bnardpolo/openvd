# OpenVD - OCR and PDF Processing

OCR (Optical Character Recognition) tool for processing PDF documents using Tesseract and OpenCV.

## Features

- PDF to image conversion with configurable DPI
- OCR using Tesseract with confidence scoring
- Automatic fallback to OpenCV when Tesseract confidence is low
- Diagram feature extraction using edge detection
- Table row detection using morphological operations
- Image preprocessing with adaptive thresholding

## Requirements

- Python 3.7+
- Tesseract OCR 5.x
- Poppler (for PDF conversion)

## Installation

### 1. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 2. Install Tesseract OCR

#### Windows (using Scoop)
```bash
scoop install tesseract
```

#### Windows (Manual)
Download from: https://github.com/UB-Mannheim/tesseract/wiki

#### Linux
```bash
sudo apt-get install tesseract-ocr
```

#### macOS
```bash
brew install tesseract
```

### 3. Install Poppler

#### Windows (Scoop)
```bash
scoop install poppler
```

#### Windows (Manual)
Download from: https://github.com/oschwartz10612/poppler-windows/releases

## Setup

### Tesseract Language Data

Tesseract requires language data files to perform OCR. The most common error is:

```
TesseractError: Error opening data file .../tessdata/eng.traineddata
```

#### Quick Fix

1. Open `notebook.ipynb`
2. Run the Tesseract configuration cell (Cell 23)
3. If `eng.traineddata` is missing, run the download helper cell
4. The language data will be automatically downloaded

#### Manual Fix

1. Download `eng.traineddata` from:
   https://github.com/tesseract-ocr/tessdata/raw/main/eng.traineddata

2. Save it to one of these locations:
   - Windows (Scoop): `C:\Users\<username>\scoop\apps\tesseract\current\tessdata\`
   - Linux: `/usr/share/tesseract-ocr/5/tessdata/`
   - macOS: `/usr/local/share/tessdata/`

3. Set the `TESSDATA_PREFIX` environment variable to point to the tessdata directory

## Usage

### Running the Notebook

1. Open `notebook.ipynb` in Jupyter
2. Run Cell 23 to configure Tesseract
3. Update the PDF path and output directory in the configuration cells
4. Run the cells sequentially

### Key Functions

#### `ocr_with_confidence(image_path, conf_threshold=70)`
Performs OCR on an image with confidence scoring.

```python
result = ocr_with_confidence("page_1.png")
print(result["text"])
print(f"Confidence: {result['avg_confidence']:.2f}%")
if result["use_opencv"]:
    print("Low confidence - consider using OpenCV")
```

#### `extract_diagram_features(image_path)`
Extracts diagram features using edge detection.

```python
features = extract_diagram_features("page_1.png")
print(f"Edge density: {features['edge_density']}")
print(f"Lines detected: {features['num_lines']}")
```

## Troubleshooting

### TesseractError: Could not initialize tesseract

**Cause**: Tesseract cannot find the language data files (tessdata).

**Solution**:
1. Run the Tesseract configuration cell in the notebook
2. Follow the instructions to download `eng.traineddata`
3. Verify the `TESSDATA_PREFIX` environment variable is set correctly

### TesseractError: Failed loading language 'eng'

**Cause**: The `eng.traineddata` file is missing or corrupted.

**Solution**:
1. Re-download `eng.traineddata` from the official repository
2. Ensure it's saved in the correct tessdata directory
3. Verify file integrity (should be ~1.8 MB)

### Low OCR Confidence

If OCR confidence is consistently low:
1. Increase image DPI (try 300 instead of 200)
2. Apply preprocessing (Gaussian blur, adaptive thresholding)
3. Check image quality and contrast
4. Try different Tesseract page segmentation modes

### PDF Conversion Issues

If `convert_from_path()` fails:
1. Verify Poppler is installed correctly
2. Check the `POPPLER_PATH` variable points to the bin directory
3. Ensure the PDF is not password-protected or corrupted

## Configuration

Edit these variables in the notebook to match your environment:

```python
# PDF and output paths
PDF_PATH = r"C:\path\to\your\document.pdf"
OUTPUT_DIR = r"C:\path\to\output\directory"

# Poppler path (Windows)
POPPLER_PATH = r"C:\path\to\poppler\Library\bin"

# Tesseract executable (if not in PATH)
pytesseract.pytesseract.tesseract_cmd = r"C:\path\to\tesseract.exe"

# Tessdata directory
os.environ["TESSDATA_PREFIX"] = r"C:\path\to\tessdata"
```

## Project Structure

```
openvd/
├── notebook.ipynb          # Main Jupyter notebook
├── requirements.txt        # Python dependencies
├── README.md              # This file
└── data/
    └── pages_gray/        # Output directory for processed images
```

## Dependencies

- `pytesseract` - Python wrapper for Tesseract
- `pdf2image` - PDF to image conversion
- `opencv-python` - Image processing
- `Pillow` - Image manipulation
- `numpy` - Numerical operations
- `matplotlib` - Visualization
- `langchain-core` - Document processing

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Support

If you encounter issues:
1. Check the Troubleshooting section above
2. Verify all dependencies are installed correctly
3. Ensure Tesseract and tessdata are properly configured
4. Open an issue with error details and environment info
