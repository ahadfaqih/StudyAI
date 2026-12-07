# StudyAI

### Learn smarter. Study better.

![Version](https://img.shields.io/badge/version-1.1-8B5CF6)
![Python](https://img.shields.io/badge/Python-3.10-blue)
![AI](https://img.shields.io/badge/Generative_AI-Qwen2.5-purple)
![Privacy](https://img.shields.io/badge/Inference-Local-green)

## Overview

StudyAI is a bilingual, privacy-focused Generative AI
academic assistant that transforms lecture materials
into personalized learning resources.

Developed as part of the KAUST Academy AI
Specialization open-ended project.

## Key Features

- AI-powered summaries
- Multiple-choice quiz generation
- Flashcard generation
- Academic concept explanations
- Arabic and English output
- PDF and TXT document processing
- Local AI inference
- Document statistics and text chunking
- Generation time measurement
- Downloadable study materials
- Session-based result retention
- Custom midnight-blue and violet interface

## Application Preview

![StudyAI Dashboard](screenshots/01_Homepage.jpeg)

Explore more application screenshots in the
[screenshots folder](screenshots/).

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | User interface |
| PyMuPDF | PDF text extraction |
| Qwen2.5 3B | Large language model |
| Ollama | Local AI inference |
| REST API | Model communication |

## System Architecture

```mermaid
flowchart TD
    A[Document Upload] --> B[Text Extraction]
    B --> C[Text Chunking]
    C --> D[Prompt Engineering]
    D --> E[Ollama and Qwen2.5]
    E --> F[Generated Study Materials]
```

## Installation

Install Python and Ollama before proceeding.

Download the language model:

```bash
ollama pull qwen2.5:3b
```

Create a virtual environment on macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Ensure Ollama is running, then launch StudyAI:

```bash
python -m streamlit run app.py
```

## Privacy

StudyAI uses local model inference to process
academic materials without requiring a cloud AI
API or API key.

## Testing

Manual functional testing covered:

- Arabic and English summaries
- Quiz generation
- Flashcard generation
- Concept explanations
- Document processing
- Result downloading
- Session-based result retention
- Generation time measurement

## Limitations

- Generation is performed on selected document sections.
- Scanned PDFs requiring OCR are not supported.
- AI-generated information requires human verification.
- Performance depends on available hardware.
- Generated results are retained during the active session.

## Future Improvements

- Full-document summarization
- Retrieval-Augmented Generation (RAG)
- Interactive quizzes and scoring
- OCR support
- Persistent learning history
- Advanced multilingual support

## Developer

**Ahad Ibrahim AlFaqih**

Artificial Intelligence Student
Umm Al-Qura University

Project: KAUST Academy AI Specialization

Version: 1.1

Built using AI-assisted development and human testing.

---

**StudyAI — Learn smarter. Study better.**
