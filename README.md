\# LLM Chat Application



A real-time chat application using Vue.js frontend and Python/FastAPI backend with a language model. Created for experimentation and understanding of frontend stack, thus the LLM is not very powerful as it does not need to be. This application requires 2 terminal windows running simultaneously.



\## Tech Stack



\*\*Frontend:\*\*

\- Vue 3

\- Vite

\- WebSocket API



\*\*Backend:\*\*

\- Python 3

\- FastAPI

\- Transformers (HuggingFace)

\- PyTorch

\- Uvicorn



\## Features

\- Real-time chat interface

\- WebSocket communication

\- DialoGPT language model integration



\## Setup



\### Backend

```bash

cd Backend

python3 -m venv venv

source venv/bin/activate  # On Windows WSL

pip install fastapi uvicorn transformers torch

python3 main.py

```



\### Frontend

```bash

cd frontend

npm install

npm run dev

```



\## Usage

1\. Start backend server (runs on port 8000)

2\. Start frontend dev server (runs on port 5173)

3\. Open http://localhost:5173 in browser

