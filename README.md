# Multilingual OCR using PaddleOCR

## Project Overview

This project implements multilingual Optical Character Recognition (OCR) using pretrained PaddleOCR models.

It identifies and extracts text from images containing any one of four supported languages:

- Tamil
- English
- Hindi
- Telugu

Instead of training a new model, four separate pretrained OCR models are used to recognize text in the input image. The recognition results are compared to determine the most likely language.

## Objectives

- Extract text from images using pretrained OCR models.
- Support four different languages.
- Identify the language of the input image.
- Evaluate recognition performance using Character Error Rate (CER), Exact Match Word Accuracy and inference time.

## Technologies Used

- Python
- PaddleOCR
- PaddlePaddle
- Google Colab
- Editdistance

## Methodology

1. Upload an input image.
2. Process the image using four pretrained language-specific OCR models.
3. Obtain the recognized text from each model.
4. Analyse the recognized characters using Unicode script ranges.
5. Predict the most likely language based on the recognition results.
6. Display the predicted language and extracted text.

## Supported Languages

| Language | Script |
|---|---|
| Tamil | Tamil |
| English | Latin |
| Hindi | Devanagari |
| Telugu | Telugu |

## Performance Evaluation

The project uses the following metrics:

- **Character Error Rate (CER):** Measures character-level recognition errors.
- **Exact Match Word Accuracy:** Evaluates exact word matching against reference text.
- **Inference Time:** Measures the time taken for OCR processing.

## Implementation

The implementation is available in the Jupyter Notebook:

`OCR_Project_CPU_Backup.ipynb`

## Limitations

- Recognition accuracy depends on image quality and text clarity.
- The current implementation is designed primarily for images containing one language at a time.
- Performance may vary across different fonts, handwriting styles and image conditions.

## Future Improvements

- Support for mixed-language images.
- Improved language prediction.
- Better handling of noisy and low-resolution images.
- Additional language support.

## Author

Electrical Engineering Undergraduate
## Sample Results

### Telugu OCR Output

![Telugu OCR Output](./results/telugu_ocr_output.png)

### Hindi OCR Output

![Hindi OCR Output](./results/hindi_ocr_output.png)
