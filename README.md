# AzureBot — Azure AI Integrated Chatbot

A traditional rule-based chatbot enhanced with Microsoft Azure AI Language Service as part of MSAI 631 coursework.

## Architecture

Three-layer matching pipeline:

| Layer | Technology | Purpose |
|---|---|---|
| 1 | Regex pattern matching | Fast, deterministic intent matching |
| 2 | TF-IDF + cosine similarity | Fuzzy fallback for paraphrased inputs |
| 3 | Azure AI Language Service | Sentiment analysis, key phrase extraction, language detection |

## Azure AI Features Used

- **Sentiment Analysis** — detects positive/neutral/negative tone
- **Key Phrase Extraction** — identifies main topics in unrecognized inputs
- **Language Detection** — identifies the language of user input

## Setup

### 1. Get Azure Credentials
1. Create a free account at portal.azure.com
2. Create a **Language Service** resource (F0 free tier)
3. Copy your **API Key** and **Endpoint** from Keys and Endpoint

### 2. Add Credentials to Notebook
Open `azure_integrated_chatbot.ipynb` and replace:
```python
AZURE_KEY      = "YOUR_AZURE_API_KEY_HERE"
AZURE_ENDPOINT = "https://YOUR-RESOURCE-NAME.cognitiveservices.azure.com/"
```

### 3. Run in Google Colab
1. Go to colab.research.google.com
2. File → Upload notebook → select `azure_integrated_chatbot.ipynb`
3. Run cells top to bottom with Shift+Enter

## Special Commands

| Command | Example |
|---|---|
| Full Azure analysis | `analyze: I love building AI projects!` |
| Math calculation | `calculate 25 * 4` |
| Exit | `bye` or `quit` |

## Test Suite

19 automated test cases covering:
- All 12 intents (regex layer)
- 3 math calculations
- 3 input validation edge cases
- 1 Azure analyze command

## Project Structure

```
azure_chatbot_project/
├── azure_integrated_chatbot.ipynb   # Main notebook
└── README.md                        # This file
```

## Course

University of the Cumberlands — MSAI 631: Artificial Intelligence

## Author

Abhirag Reddy Pathuri
