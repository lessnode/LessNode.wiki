# AI Assistant Setup Guide

LessNode includes a built-in AI assistant that can generate mind maps from natural language descriptions. It connects to any **OpenAI-compatible API** endpoint, so you can use it with OpenRouter, OpenAI, or any local LLM server.

## Quick Start

1. Open LessNode
2. Right-click the canvas → **AI Settings**
3. Fill in your API details (see below)
4. Press **A** to open the AI Assistant panel
5. Type a prompt and press **Enter** to send

## Configuration

Open **AI Settings** from the canvas right-click menu. You'll see three fields:

### API Endpoint

The base URL of your OpenAI-compatible API provider.

| Provider | Endpoint |
|----------|----------|
| [OpenRouter](https://openrouter.ai) (recommended) | `https://openrouter.ai/api/v1` |
| OpenAI | `https://api.openai.com/v1` |
| Local (Ollama) | `http://localhost:11434/v1` |
| Local (LM Studio) | `http://localhost:1234/v1` |

### API Key

Your API key from your provider. This is stored locally in your LessNode settings file and is never sent anywhere except to the API endpoint you specified.

- **OpenRouter**: Get a key at [openrouter.ai/keys](https://openrouter.ai/keys)
- **OpenAI**: Get a key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
- **Local models**: Usually no key needed (leave blank or enter any string)

### Model

The model identifier to use. Examples:

| Provider | Model | Notes |
|----------|-------|-------|
| OpenRouter | `deepseek/deepseek-chat` | Fast, affordable, great for mind maps |
| OpenRouter | `anthropic/claude-sonnet-4` | High quality |
| OpenRouter | `openai/gpt-4o` | Good all-around |
| OpenAI | `gpt-4o` | Requires OpenAI API key |
| Ollama | `llama3` | Free, runs locally |

## Using the AI Assistant

### Generating Mind Maps

1. Press **A** to open the AI panel
2. Describe what you want, e.g.:
   - *"Create a mind map about machine learning fundamentals"*
   - *"Outline the key steps for launching a product"*
   - *"Break down the components of a web application"*
3. The AI will respond with structured content
4. Click **Insert as Nodes** to add the generated mind map to your canvas

### Tips for Better Results

- **Be specific**: "Outline the key concepts of distributed systems with 4 main branches" works better than "distributed systems"
- **Specify structure**: "Create a tree with 3 levels" helps the AI organize its output
- **Iterate**: You can ask follow-up questions to refine the structure

### Context Menu

Right-click inside the AI panel for options:
- **Copy** — Copy selected text
- **Clear Chat** — Start a fresh conversation

## Recommended Setup (OpenRouter)

[OpenRouter](https://openrouter.ai) is the easiest way to get started — it gives you access to many models with a single API key and pay-per-use pricing.

1. Go to [openrouter.ai](https://openrouter.ai) and create an account
2. Go to [openrouter.ai/keys](https://openrouter.ai/keys) and create an API key
3. In LessNode AI Settings:
   - **Endpoint**: `https://openrouter.ai/api/v1`
   - **API Key**: paste your key
   - **Model**: `deepseek/deepseek-chat` (affordable and fast)
4. Click OK — you're ready to go!

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection error" | Check your internet connection and verify the API endpoint URL |
| "Invalid API key" | Double-check your API key — make sure there are no extra spaces |
| "Model not found" | Verify the model name matches your provider's format exactly |
| Slow responses | Try a faster/smaller model, or check your provider's status page |
| Empty responses | Try rephrasing your prompt, or switch to a different model |

## Data Privacy

- Your API key is stored **locally** in the LessNode settings file on your computer
- Conversations are sent **only** to the API endpoint you configured
- LessNode does not collect, store, or transmit any of your data to third parties
- Chat history is kept in memory only and is cleared when you close the application
