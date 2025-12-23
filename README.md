# Face Verification Service

A production-ready face verification API built with **FastAPI** and state-of-the-art face recognition models. The service compares two facial images and returns a similarity score with a verification decision. Designed for performance, clarity, and security in real-world identity verification scenarios.

---

## Features

- Real-time face verification
- Robust to appearance changes (beard, accessories, etc.)
- High-performance deep learning inference
- Clean, scalable backend architecture
- RESTful API with clear contracts
- Secure and production-ready

---

## 🧠 Technology Stack

- **Python 3.10+**
- **FastAPI** – High-performance API framework
- **InsightFace** – State-of-the-art face recognition models
- **OpenCV** – Image processing
- **NumPy** – Numerical computations
- **Uvicorn** – ASGI server

---

## 📁 Project Structure

```
face-verification/
│
├── app/
│ ├── main.py # Application entry point
│ │
│ ├── api/
│ │ └── compare.py # HTTP endpoints
│ │
│ ├── services/
│ │ └── face_service.py # Face verification business logic
│ │
│ ├── models/
│ │ └── response.py # API response schemas
│ │
│ ├── config/
│ │ └── settings.py # Configuration & thresholds
│ │
│ └── utils/
│ └── image.py # Image utilities
│
├── requirements.txt
└── README.md
```


This structure follows real-world backend service design principles:
- Clear separation of concerns
- Easy to maintain and extend
- Suitable for production environments

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone <repository-url>
cd face-verification
```

2. Create and activate virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

Windows

venv\Scripts\activate


Linux / Mac

source venv/bin/activate

3. Install dependencies
pip install -r requirements.txt

▶️ Running the Application
uvicorn app.main:app --reload


The API will be available at:

http://127.0.0.1:8000


Interactive API documentation:

http://127.0.0.1:8000/docs

📡 API Usage
Endpoint
POST /api/compare

Request

multipart/form-data

Two image files:

image1

image2

Response
{
  "match": true,
  "similarity": 0.82
}

Response Fields
Field	Type	Description
match	boolean	Indicates whether the two images belong to the same person
similarity	float	Cosine similarity score between facial embeddings
🧪 Verification Logic

Faces are detected and embedded using a deep learning model

Cosine similarity is calculated between embeddings

A configurable similarity threshold determines the final decision

The threshold can be adjusted in:

app/config/settings.py

🖥️ CPU / GPU Configuration

For CPU-only environments:

model.prepare(ctx_id=-1)


For GPU-enabled environments:

model.prepare(ctx_id=0)

🔐 Security Notes

No images are stored or persisted

Processing is done in-memory

Designed for real-time verification only

Suitable for sensitive identity verification workflows

📌 Use Cases

Identity verification systems

Access control validation

Law enforcement & governmental workflows

Secure biometric authentication services

📄 License

This project is provided for evaluation and development purposes.
Licensing for production usage of underlying models should be reviewed separately.