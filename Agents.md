# Find

Check the github marketplace. Anything over 4k installs has a chance to survive. Anything less will likely die.

* [This list](https://github.com/marketplace?category=ai-assisted&type=apps) - the big bumpin list, has all the popular agents
* [This too](https://github.com/marketplace?type=apps&category=agent-apps) - apps mostly have less than 900 installs

* [sniff here too](https://github.com/punkpeye/awesome-mcp-servers)
* [and here](https://github.com/punkpeye/awesome-mcp-clients) - sniffed oct 25th

# Add

* [cto.new](https://github.com/marketplace/engine-labs) - need to find integration id
* [linearcode](https://github.com/marketplace/linear-code) - might be genai, need to check
* muse
* hermes

---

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