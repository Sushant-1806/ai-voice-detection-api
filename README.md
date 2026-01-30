# AI Voice Detection API

REST API for detecting whether a voice sample is AI-generated or human across multiple languages (English, Hindi, Tamil, Telugu, Malayalam). Built for the AI-Generated Voice Detection (Multi-Language) challenge.

## 🎯 Overview

This API analyzes audio files and returns a probability score indicating whether the voice is AI-generated or human. The system uses machine learning models to extract audio features and make predictions.

## 🚀 Features

- Multi-language support (English, Hindi, Tamil, Telugu, Malayalam)
- Audio feature extraction using MFCC (Mel-Frequency Cepstral Coefficients)
- RESTful API architecture
- Health check endpoint for monitoring
- Python-based ML service with FastAPI
- Node.js/Express backend for API routing

## 📋 Prerequisites

- Node.js (v18 or higher)
- Python (v3.8 or higher)
- npm or yarn package manager
- pip for Python package management

## 🛠️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/GitbyDushyanth/ai-voice-detection-api.git
cd ai-voice-detection-api
```

### 2. Install Node.js dependencies

```bash
npm install
```

### 3. Install Python dependencies

```bash
cd ml_service
pip install -r requirements.txt --break-system-packages
cd ..
```

### 4. Configure environment variables

Create a `.env` file in the root directory:

```bash
cp .env.example .env
```

Edit `.env` and add your configuration:

```
PORT=3000
# Add your API key if needed
# API_KEY=your_api_key_here
```

## 🏃 Running the Application

### Development Mode

Start the Node.js server with auto-reload:

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

### Start the ML Service

In a separate terminal, start the FastAPI ML service:

```bash
cd ml_service
uvicorn app:app --reload --port 8000
```

## 📡 API Endpoints

### Health Check

```http
GET /health
```

**Response:**
```json
{
  "status": "ok"
}
```

### Predict Voice (ML Service)

```http
POST http://localhost:8000/predict
Content-Type: multipart/form-data
```

**Parameters:**
- `file`: Audio file (supported formats: wav, mp3, flac, etc.)

**Response:**
```json
{
  "probability": 0.75,
  "is_ai_generated": true
}
```

**Interpretation:**
- `probability`: Score between 0 and 1 (higher = more likely AI-generated)
- `is_ai_generated`: Boolean (true if probability > 0.5)

## 🧪 Testing

### Using cURL

```bash
curl -X POST http://localhost:8000/predict \
  -F "file=@/path/to/audio.wav"
```

### Using Postman

1. Set method to POST
2. URL: `http://localhost:8000/predict`
3. Body → form-data
4. Key: `file` (type: File)
5. Select your audio file
6. Click Send

## 🏗️ Project Structure

```
ai-voice-detection-api/
├── ml_service/              # Python ML service
│   ├── app.py              # FastAPI application
│   ├── model.py            # ML model and feature extraction
│   └── requirements.txt    # Python dependencies
├── src/                    # Node.js application
│   ├── app.js             # Express app configuration
│   └── server.js          # Server entry point
├── .env.example           # Environment variables template
├── .gitignore            # Git ignore rules
├── package.json          # Node.js dependencies
└── README.md            # This file
```

## 🔧 Tech Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework

### ML Service
- **Python** - Programming language
- **FastAPI** - Modern web framework
- **librosa** - Audio analysis library
- **NumPy** - Numerical computing

### Features
- **MFCC** - Audio feature extraction
- **REST API** - Standard API architecture

## 🚧 Current Status

**Backend:** ✅ Initialized and running
**ML Service:** ✅ Basic structure implemented
**Model:** ⚠️ Using placeholder/random predictions (needs training)

### Next Steps

1. **Train the ML Model**
   - Collect labeled dataset (AI vs. human voices)
   - Train a proper classifier (e.g., SVM, Random Forest, Neural Network)
   - Replace the placeholder `predict()` function in `model.py`

2. **Add API Routes**
   - Integrate ML service with Node.js backend
   - Add file upload handling in Express

3. **Improve Features**
   - Add authentication
   - Implement rate limiting
   - Add more audio features (spectral features, pitch, etc.)
   - Support batch predictions

4. **Testing**
   - Unit tests
   - Integration tests
   - Load testing

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 🐛 Issues

## 📞 Support

For questions or support, please open an issue on GitHub.

## ⚠️ Important Notes

- The current ML model uses random predictions for demonstration purposes
- You need to train a proper model with real data for production use
- Audio files are temporarily stored and deleted after processing
- Supported audio formats depend on librosa capabilities

## 🔮 Future Enhancements

- [ ] Real ML model training and integration
- [ ] Support for more languages
- [ ] Real-time audio streaming analysis
- [ ] Web interface for easy testing
- [ ] Docker containerization
- [ ] API documentation with Swagger/OpenAPI
- [ ] Confidence scores and detailed analysis
- [ ] Audio preprocessing and normalization
- [ ] Model versioning and A/B testing
