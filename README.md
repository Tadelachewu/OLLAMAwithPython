# Ollama Local Chatbot

This is a simple command-line chatbot that interacts with a locally running Ollama model using Python.

## Requirements
- Python 3.7+
- Ollama running locally (default: http://localhost:11434)
- Python package: requests

## Setup
1. Install dependencies:
	```sh
	pip install -r requirements.txt
	```
2. Make sure Ollama is running locally. See https://ollama.com/ for installation and model setup.

## Usage
Run the chatbot:
```sh
python chatbot.py
```
Type your message and press Enter. Type 'exit' or 'quit' to stop.

## Configuration
- The default model is `llama2`. You can change it in `chatbot.py`.
- To use a different model, edit the `model` parameter in the `chat_with_ollama` function.

---
This project is for local/offline use with Ollama. No cloud API keys required.
