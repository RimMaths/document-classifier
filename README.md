# Document Classification Engine — PDF Automatic Classifier

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![Tesseract](https://img.shields.io/badge/Tesseract-OCR-red)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

> End-to-end NLP pipeline that automatically classifies each page of a PDF document into one of 5 document types, using OCR text extraction and machine learning.

---

## What it does

Given any PDF file, the engine returns a structured JSON with the predicted document type for each page:

```json
{
  "file_name": "document.pdf",
  "nb_pages": 3,
  "pages": [
    { "page": 1, "type": "avis_impot" },
    { "page": 2, "type": "avis_impot" },
    { "page": 3, "type": "avis_impot" }
  ]
}
```

---

## Pipeline

```
PDF ──► Images ──► Rotation ──► Grayscale ──► OCR ──► Correction ──► Cleaning ──► ML Model ──► JSON
       pdf2image   OpenCV OSD   cv2           pytesseract  dict        regex/SW    TF-IDF+SVC
```

| Step | Tool | Detail |
|------|------|--------|
| 1. PDF → Images | `pdf2image` | 300 DPI, one image per page |
| 2. Auto-rotation *(bonus)* | `pytesseract` OSD + `cv2.warpAffine` | Detects and corrects skew |
| 3. Grayscale | `OpenCV` | `cv2.cvtColor(COLOR_BGR2GRAY)` |
| 4. OCR | `pytesseract` | `--oem 3 --psm 6`, French language |
| 5. OCR correction | Custom dict | Fixes common OCR errors (e.g. *inpot → impôt*) |
| 6. Text cleaning | `re` + `NLTK` | Removes digits, punctuation, stopwords |
| 7. ML classification | `scikit-learn` | TF-IDF + LinearSVC (best model) |

---

## Model Performance

Three models were trained and compared on a dataset of **58 pages** across **5 classes**:

| Model | Vectorizer | Classifier | Test Accuracy |
|-------|-----------|-----------|---------------|
| Method 1 | Bag of Words | LinearSVC | ~100% |
| **Method 2 (selected)** | **TF-IDF** | **LinearSVC** | **~100%** |
| Method 3 | TF-IDF | Naive Bayes | ~100% |

> High accuracy is expected: each document class has a very distinctive vocabulary (*impôt, fiscal* vs *salaire, cotisation* vs *foncière, cadastrale*), making the classes linearly separable. Cross-validation (5-fold) confirms the model generalises well.

---

## Document Classes

| Label | Document type |
|-------|--------------|
| `avis_impot` | French tax assessment notice |
| `taxe_fonciere` | Property tax notice |
| `attestation_hebergement` | Housing certificate |
| `bulletin_paie` | Payslip |
| `releve_compte` | Bank statement |

---

## Tech Stack

- **Python 3.11**
- **pdf2image** — PDF to image conversion
- **OpenCV (cv2)** — image processing
- **pytesseract** — OCR engine (Tesseract 5 + French language pack)
- **NLTK** — stopwords
- **scikit-learn** — TF-IDF vectorization, LinearSVC, Pipeline, cross-validation
- **pandas / matplotlib / seaborn** — data analysis and visualization

---

## Project Structure

```
TP_Note/
├── data/
│   ├── raw_pdf/                     # 27 source PDF files (5 classes)
│   ├── dataset_core.csv             # Generated dataset (58 pages)
│   └── classification_results.json  # Classification output for all files
├── stopwords.txt                    # French stopwords list
├── tp_note.ipynb                    # Main notebook (full pipeline)
└── compte_rendu.docx                # Project report (French)
```

---

## How to run

**Prerequisites:**
```bash
pip install pdf2image opencv-python pytesseract nltk scikit-learn pandas matplotlib seaborn
```

- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) with French language pack (`fra`)
- [Poppler](https://github.com/oschwartz10612/poppler-windows/releases/) (Windows only)

**Update paths in the CONFIG cell:**
```python
CONFIG = {
    "poppler_path": r"C:\path\to\poppler\bin",
    "tesseract_cmd": r"C:\path\to\tesseract.exe",
}
```

**Run all cells** in `tp_note.ipynb` — the final cell classifies any PDF:
```python
result = classify_document("path/to/your/file.pdf")
print(json.dumps(result, indent=2))
```

---

## Author

**Rim El Guennouni** — Data & AI Engineering Student (CNAM)  
*3rd year — seeking international internship in Data Science / ML / Data Engineering*
