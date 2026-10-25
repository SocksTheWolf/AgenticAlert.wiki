# Package Dependency Scanning

If we wanted to expand out file scanning, here's what we would scan for each file. I do think this is super overkill and will just make the entire process slower.

## Python

Scan requirements.txt or pyproject.toml, look for the following:
```
# LangChain Core
langchain
langchain-core

# OpenAI Integration
langchain-openai
openai

# Anthropic Integration
langchain-anthropic

# Google Gemini (PaLM) Integration
langchain-google-genai
google-generativeai

# Hugging Face Integration
langchain-huggingface
transformers
huggingface-hub
```

## NodeJS

TODO (also a nightmare because nodejs has many different package file formats)

## PHP

Look at composer?