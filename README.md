# Weather Chatbot — DeepSeek

Simple AI Weather Chatbot using DeepSeek's OpenAI-compatible API.

## Overview

This project demonstrates a minimal chat-based weather assistant that uses the DeepSeek API through an OpenAI-compatible client. The included example uses a small in-script `get_weather` function with fake data for learning and testing.

## Files

- [weather chatbot.py](weather%20chatbot/weather%20chatbot.py)

## Prerequisites

- Python 3.8+
- `openai`-compatible client installed (the code imports `from openai import OpenAI`).

Install dependencies (example):

```bash
python -m pip install --upgrade pip
pip install openai
```

Note: If you use a different package or client for DeepSeek, install accordingly.

## Configuration

Set your DeepSeek API key in an environment variable instead of hardcoding it. Example (PowerShell):

```powershell
$env:DEEPSEEK_API_KEY = "sk-REPLACE_WITH_YOUR_KEY"
python "weather chatbot.py"
```

In the script you can change the model or base URL:

- `MODEL` — model identifier (default in script: `deepseek-v4-flash`)
- `base_url` — DeepSeek API base URL (default in script: `https://api.deepseek.com`)

## Run

From the project folder run:

```powershell
python "weather chatbot.py"
```

Type messages like "What's the weather in Tokyo?" and the chatbot will respond. Type `quit` to exit.

## How it works

- The script uses the OpenAI-compatible `OpenAI` client pointed at DeepSeek's `base_url`.
- It provides a `tools` menu describing a `get_weather` function to the model.
- When the model requests the `get_weather` tool, the local `get_weather(city)` function returns a fake response from an internal dictionary.
- The conversation history is updated with tool outputs and the model is prompted a second time to produce a final assistant reply.

## Fake Data / Testing

The current `get_weather` implementation is faked for learning. To use a real weather API, replace `get_weather` implementation with requests to a weather provider (OpenWeatherMap, WeatherAPI, etc.) and return a human-readable string.

## Security

- Do NOT commit API keys to source control. Use environment variables or a secrets manager.
- Rotate keys if exposed.

## Extending

- Add real weather API integration in `get_weather`.
- Improve conversation state management and error handling.
- Store logs or analytics if needed (mind privacy and API terms).

## License

MIT — adapt as needed.
