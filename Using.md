### CarPlate Class

#### Initialization
- model_path (str): Path to the YOLO model.
- **tesseract_path (str): Path to Tesseract executable.
- tesseract_white_list (str): Whitelist for Tesseract OCR characters.
```python
cp = CarPlate(r"D:\Neuro.pt", r"C:\tesseract.exe", r"ABCDEFG")
```
#### Methods

1. readtext(image: Union[str, Image.Image]) -> str
   - This method reads text from an image using Tesseract OCR.
   - **Parameters**:
     - image (Union[str, Image.Image]): Input image file path or Pillow image object.
   - **Returns**:
     - recognizedtext (str): Extracted text from the image.
```python
text = cp.read_text(image) -> str
```

2. CarPlatedetect(path: str) -> Pillow.Image
   - This method detects and extracts a car plate from an image using YOLO model.
   - **Parameters**:
     - path (str): Path to the input image.
   - **Returns**:
     - croppedimage (Image.Image): Cropped image of the detected car plate.
     - False: If no car plate is detected in the image.
```python
image = cp.CarPlate_detect(r"D:\example.jpg") -> Pillow.Image
```