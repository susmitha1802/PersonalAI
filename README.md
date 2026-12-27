# PersonalAI: Multi-Agent Personal AI Assistant

A modular AI assistant that runs inside Google Colab, powered by [Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) through Hugging Face Transformers. A router sends each request to one of three specialized agents.

## Features

| Agent | What it does |
|---|---|
| Learning & DSA | Explains concepts, gives hints before solutions, reads recent conversation history |
| Research | Summarizes text-based PDF papers and searches arXiv |
| AI & Tech Briefing | Collects up to five recent stories with source, date and link |

## How it works

```
Gradio chat -> Router -> Agent -> Qwen3-4B -> Reply
                           |
                     SQLite memory
```

| Pattern | Where it is used |
|---|---|
| Routing | Choosing the agent |
| Prompt chaining | PDF chunks to notes to report |
| Evaluator-optimizer | Retrying a hint that contains code |
| Parallelization | Downloading news feeds |

**Stack:** Python, PyTorch, Transformers, LangChain, SQLite, PyPDF, Gradio

## Run it

1. Open the notebook in Google Colab.
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Run the cells in order. The model download is about 8 GB.
4. Allow Google Drive access if you want memory to persist.
5. Cell 6 waits for a PDF upload.
6. Use the chat window from the last cell.

An `HF_TOKEN` is optional. If you use one, store it in Colab Secrets, never in the code.

## Tested on

- Tesla T4 (14.6 GB usable VRAM)
- PyTorch 2.14.1 (CUDA 13.0), Transformers 5.24.1
- About 7.5 GB GPU memory for the loaded model, about 14 tokens/sec in one short test
- Router: 7 of 7 sample requests classified correctly (a small check, not a benchmark)

## Limitations

- A 4B model can give wrong explanations and summaries. Verify important results.
- The hint check detects code, not a solution described in words.
- Long papers are only partly read (first 8 chunks). Scanned PDFs are not supported.
- arXiv papers are not necessarily peer-reviewed.
- News feeds do not reliably list internships or jobs.
- One request goes to one agent.
- Only the Learning agent uses conversation history.
- A PDF attached in the chat may not be found by a later follow-up message.

## Planned

- ReAct loop for tool selection
- Plan-and-execute with a supervisor for multi-agent requests
- Dedicated internship source
- Follow-up questions about uploaded papers
- Broader tests for each agent

## Privacy

The memory database is kept in your own Google Drive. It stores Learning agent conversations and research notes. Do not commit `memory.db`, tokens or uploaded papers.
