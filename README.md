# OCR/OMR Backend API

Flask-based backend for automated exam grading. Supports OCR on handwritten answer sheets, OMR bubble sheet processing, and AI-powered evaluation using Google Gemini.

**Live API**: `https://aswinmathew-ocr-omr-backend.hf.space`

## Features

- **Handwritten OCR** - Extract text from handwritten answer sheets using EasyOCR and Tesseract
- **Question Paper Processing** - Extract questions and answers from typed PDFs/images using Gemini
- **OMR Bubble Sheet Processing** - Detect filled bubbles from scanned OMR answer sheets
- **AI-Powered Evaluation** - Grade student answers against answer keys using Google Gemini
- **Supabase Integration** - Store and retrieve evaluation results

## Tech Stack

| Component | Version |
|-----------|---------|
| Python | 3.11.15 |
| Flask | 3.1.3 |
| EasyOCR | 1.7.2 |
| PaddleOCR | 3.4.0 |
| PaddlePaddle | 3.3.0 |
| PyTorch | 2.10.0+cpu |
| Tesseract | 5.5.0 |
| OpenCV | 4.13.0 |
| Google Generative AI | 0.8.6 |
| Supabase | 2.28.0 |
| Poppler | 25.03.0 |

<details>
<summary>Full dependency versions</summary>

| Package | Version |
|---------|---------|
| easyocr | 1.7.2 |
| opencv-python | 4.13.0.92 |
| flask | 3.1.3 |
| flask-cors | 6.0.2 |
| pytesseract | 0.3.13 |
| pillow | 12.0.0 |
| pdf2image | 1.17.0 |
| fuzzywuzzy | 0.18.0 |
| python-levenshtein | 0.27.3 |
| google-generativeai | 0.8.6 |
| python-dotenv | 1.2.2 |
| supabase | 2.28.0 |
| paddlepaddle | 3.3.0 |
| paddleocr | 3.4.0 |
| openpyxl | 3.1.5 |
| deepmerge | 2.0 |
| dotmap | 1.3.30 |
| jsonschema | 4.26.0 |
| matplotlib | 3.10.8 |
| numpy | 2.3.5 |
| pandas | 3.0.1 |
| rich | 14.3.3 |
| screeninfo | 0.8.1 |
| requests | 2.32.5 |
| torch | 2.10.0+cpu |
| torchvision | 0.25.0+cpu |
| scipy | 1.17.1 |
| scikit-image | 0.26.0 |
| shapely | 2.1.2 |
| pyclipper | 1.4.0 |
| pydantic | 2.12.5 |

</details>

## API Endpoints

### Health & Info

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Health check |
| GET | `/` | API info and available endpoints |

### OCR

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/easyocr` | Extract text using EasyOCR (best for handwriting) |
| POST | `/tesseract` | Extract text using Tesseract OCR |

**Request**: `multipart/form-data` with `images` field (one or more image files)

```bash
curl -X POST -F "images=@answer_sheet.jpg" https://aswinmathew-ocr-omr-backend.hf.space/easyocr
```

### Question Paper Processing

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/process_question_paper` | Extract questions and answers from PDF or image |

**Request**: `multipart/form-data` with `file` field (PDF or image)

```bash
curl -X POST -F "file=@question_paper.pdf" https://aswinmathew-ocr-omr-backend.hf.space/process_question_paper
```

**Response**:
```json
{
  "questions": ["1. What is the capital of India?", ...],
  "answers": ["Delhi", ...]
}
```

### OMR Processing

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/process_omr_answer_key` | Process OMR answer key PDF (extracts correct answers) |
| POST | `/process_omr` | Detect filled bubbles from OMR sheet image |
| POST | `/evaluate_omr` | Evaluate OMR results against answer key using Gemini |
| GET | `/get_omr_answer_key` | Retrieve last processed answer key |

```bash
# Step 1: Upload answer key
curl -X POST -F "file=@omr_answer_key.pdf" .../process_omr_answer_key

# Step 2: Upload filled OMR sheet
curl -X POST -F "images=@omr_sheet.jpg" .../process_omr

# Step 3: Evaluate
curl -X POST .../evaluate_omr
```

### Answer Evaluation

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/evaluate_answers` | Evaluate handwritten answers against question paper using Gemini |
| GET | `/get_evaluation_result/<unique_key>` | Retrieve evaluation result by key |
| GET | `/get_teacher_evaluations/<teacher_email>` | Get all evaluations for a teacher |

```bash
# Step 1: Process question paper first
curl -X POST -F "file=@question_paper.png" .../process_question_paper

# Step 2: Submit student answer sheet
curl -X POST \
  -F "student_answers=@student_sheet.jpg" \
  -F "teacher_email=teacher@school.com" \
  -F "exam_name=GK Test" \
  .../evaluate_answers
```

**Response**:
```json
{
  "exam_name": "GK Test",
  "students_evaluated": [{
    "correct_answers": 3,
    "wrong_answers": 2,
    "missing_answers": 1,
    "score_percentage": 50.0,
    "evaluation_results": [
      {"question_number": 1, "question_text": "...", "correct_answer": "Delhi", "status": "Wrong"},
      {"question_number": 2, "question_text": "...", "correct_answer": "Pacific", "status": "Correct"}
    ]
  }],
  "unique_key": "abc-123-def"
}
```

### Debug

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/debug_parsing` | Debug OCR text parsing |
| GET | `/get_question_details/<question_number>` | Get specific question details |

## Setup

### Option 1: Docker (Recommended)

```bash
# Build
docker build -t ocr-omr-app .

# Run
docker run -p 7860:7860 \
  -e GEMINI_API_KEY=your_key \
  -e SUPABASE_URL=your_url \
  -e SUPABASE_ANON_KEY=your_key \
  ocr-omr-app
```

API available at `http://localhost:7860`

### Option 2: Local Development

**Prerequisites**:
- Python 3.11+
- Tesseract OCR ([install guide](https://github.com/tesseract-ocr/tesseract))
- Poppler ([Windows download](https://github.com/oschwartz10612/poppler-windows/releases))

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # or .\venv\Scripts\activate on Windows

# Install dependencies
pip install -r requirements.txt

# Set environment variables
cp .env.example .env
# Edit .env with your keys

# Run
python app.py
```

API available at `http://localhost:5000`

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GEMINI_API_KEY` | Yes | Google Gemini API key for AI evaluation |
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Supabase anonymous key |
| `TESSERACT_CMD` | No | Path to Tesseract binary (auto-detected on Linux) |
| `POPPLER_PATH` | No | Path to Poppler binaries (auto-detected on Linux) |
| `PORT` | No | Server port (default: 5000 local, 7860 Docker) |
| `FLASK_DEBUG` | No | Enable debug mode (default: false) |

## Project Structure

```
.
├── app.py                  # Main Flask application with all endpoints
├── supabase_handler.py     # Supabase database integration
├── Dockerfile              # Docker build for HF Spaces deployment
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template
├── Images/                 # Reference test images
│   ├── question_paper.pdf  # Sample MCQ question paper
│   ├── question.png        # Sample short-answer question paper
│   ├── OMRTest.jpg         # Sample filled OMR sheet (scan-quality)
│   ├── OMRSheet.jpg        # Sample filled OMR sheet (camera photo)
│   ├── omr_answer_key.pdf  # Sample OMR answer key
│   ├── test.jpg            # Sample handwritten student answers
│   └── OCR2.jpg            # Sample handwritten text
├── OMRChecker/             # OMR bubble detection engine (submodule)
│   ├── main.py
│   └── src/
├── test_endpoints.py       # Endpoint test suite
└── outputs/                # Generated output files (gitignored)
    ├── Results/
    ├── CheckedOMRs/
    ├── Manual/
    └── Evaluation/
```

## Deployment (Hugging Face Spaces)

The app is deployed at: https://huggingface.co/spaces/AswinMathew/ocr-omr-backend

To redeploy:
1. Push code changes to the HF Space repo
2. Secrets are configured in Space Settings (GEMINI_API_KEY, SUPABASE_URL, SUPABASE_ANON_KEY)
3. Space auto-builds from the Dockerfile

**Note**: Free HF Spaces may sleep after inactivity. First request after sleep takes ~2-3 minutes.

## Testing

```bash
# Run all endpoint tests against local server
python test_endpoints.py http://localhost:5000

# Run against Docker container
python test_endpoints.py http://localhost:7860

# Run against HF Spaces
python test_endpoints.py https://aswinmathew-ocr-omr-backend.hf.space
```

## Notes

- **OMR sheets**: Use flat, well-lit scan-quality images for best bubble detection. Camera photos at angles may misread bubbles, though Gemini evaluation (`/evaluate_omr`) handles these well.
- **Handwriting OCR**: EasyOCR gives better results than Tesseract for handwritten text. Final grading uses Gemini vision which is the most accurate.
- **First startup**: EasyOCR and PaddleOCR download models on first run (~30s). Subsequent requests are fast.
