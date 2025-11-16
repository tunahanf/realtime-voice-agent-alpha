# Voice Agent

A real-time voice conversation application powered by Moshi AI, deployed on Modal. This project enables interactive voice chat with AI through a web interface using WebSocket connections.

## Features

- 🎤 **Real-time Voice Interaction**: Speak with the AI agent in real-time using your microphone
- 🔊 **Audio Streaming**: Low-latency audio streaming using Opus codec
- 💬 **Text Transcription**: See transcribed text as the AI responds
- ☁️ **Cloud Deployment**: Built on Modal for scalable cloud infrastructure
- 🚀 **WebSocket Communication**: Bidirectional WebSocket connection for seamless audio streaming

## Architecture

The application consists of three main components:

1. **Backend (Modal Functions)**:

   - `web()`: Serves the frontend static files
   - `Moshi`: Handles the AI voice model and WebSocket connections

2. **Frontend (React)**:

   - Real-time audio recording and playback
   - WebSocket client for communication
   - Text display for AI responses

3. **AI Model**:

   - Moshi language model for voice generation
   - Mimi audio codec for encoding/decoding

## Prerequisites

- Python 3.12+
- [Modal](https://modal.com) account and CLI installed
- Modal API token configured

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd voice-agent
```

2. Install dependencies using `uv`:

```bash
uv sync
```

3. Set up Modal:

```bash
modal token new
```

## Usage

### Deploy to Modal

Deploy the application to Modal:

```bash
modal deploy src.app
```

This will deploy both the web frontend and the Moshi AI service.

### Access the Application

After deployment, Modal will provide you with URLs for:

- Frontend web interface
- Moshi WebSocket endpoint

Open the frontend URL in your browser and allow microphone access to start chatting with the AI.

## Project Structure

```
voice-agent/
├── src/
│   ├── app.py          # Main web server (serves frontend)
│   ├── common.py       # Modal app definition
│   ├── moshi.py        # Moshi AI model and WebSocket handler
│   └── frontend/
│       ├── index.html  # HTML entry point
│       └── app.jsx     # React frontend application
├── pyproject.toml      # Project dependencies
└── README.md          # This file
```

## How It Works

1. **Audio Input**: The frontend captures audio from the user's microphone and encodes it using Opus
2. **WebSocket Connection**: Encoded audio is sent to the backend via WebSocket
3. **AI Processing**: The Moshi model processes the audio, generates responses, and produces both audio and text
4. **Audio Output**: The AI's voice response is decoded and played back to the user
5. **Text Display**: Transcribed text from the AI is displayed in real-time

## Technical Details

- **Audio Codec**: Opus (24kHz sample rate)
- **Model**: Moshi AI with Mimi audio codec
- **GPU**: A10G (required for Moshi model inference)
- **Framework**: FastAPI for backend, React for frontend
- **Deployment**: Modal cloud platform

## Dependencies

- `modal>=1.2.2`: Cloud deployment platform
- `fastapi`: Web framework
- `moshi`: AI voice model
- `sphn`: Opus audio codec wrapper
- `torch`: PyTorch for model inference
- `huggingface-hub`: Model downloading

## Configuration

The application uses Modal volumes for model caching. The first run will download the Moshi models from Hugging Face, which are then cached in a Modal volume for faster subsequent deployments.
