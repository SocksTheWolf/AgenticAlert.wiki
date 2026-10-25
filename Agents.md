A list of ai agents whose markers that need to be added/checked.

A lot of these have been found from [this repository](https://github.com/obra/superpowers).

* Hermes
* muse
* kimi
* devin
* clide
* openclaw

there's a lot of good repos to sniff via [this file](https://github.com/corosolto/client/blob/main/skills-lock.json)

If you know what these markers are for the given agent, please [open a ticket](https://github.com/SocksTheWolf/AgenticAlert/issues). Only absolute certain markers (no chance for false positives) will be added. 


The following will NEVER be added because many very human repos use that to fuck with genAI agents:

* AGENTS.md
* llm.txt
* llm.[langcode].txt


---

If we wanted to expand out file scanning, here's what we would scan for each file:

## Python

Scan requirements.txt, look for the following:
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