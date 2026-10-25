# Find

* [This list](https://github.com/marketplace?category=ai-assisted&type=apps)
* [This too](https://github.com/marketplace?type=apps&category=agent-apps)

A list of ai agents whose markers that need to be added/checked.

A lot of these have been found from [this repository](https://github.com/obra/superpowers).

* Hermes
* muse

there's a lot of good repos to sniff via [this file](https://github.com/corosolto/client/blob/main/skills-lock.json)

[sniff here too](https://github.com/punkpeye/awesome-mcp-servers)

# Add

* [cto.new](https://github.com/marketplace/engine-labs) - need to find integration id
* [kiro](https://github.com/marketplace/amazon-q-developer) - the new recommendation with the sunset
* [linearcode](https://github.com/marketplace/linear-code) - might be genai, need to check
* [lovablebot](https://github.com/marketplace/lovablebot)
* [qodo](https://github.com/marketplace/qodo-merge-pro)

---

# Packages

If we wanted to expand out file scanning, here's what we would scan for each file:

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