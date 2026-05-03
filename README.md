# AI Tutorial

This repository is a hands-on Python notebook tutorial for working with large language models, embeddings, retrieval-augmented generation, prompt engineering, and simple LangChain agents.

The examples use OpenAI, Gemini, LangChain, ChromaDB, and a sample Bonitas PDF for RAG experiments.

## Contents

| Chapter | Notebook | Topics |
| --- | --- | --- |
| CH-1 LLMs | `CH-1_LLMs/1_API_Calls.ipynb` | OpenAI SDK calls and Gemini SDK calls |
| CH-1 LLMs | `CH-1_LLMs/2_Embeddings.ipynb` | Creating embeddings with OpenAI |
| CH-2 RAG | `CH-2_RAG/1_RAG.ipynb` | Loading PDFs, splitting text, embedding chunks, storing in Chroma, and answering with retrieved context |
| CH-3 Prompt Engineering | `CH-3_Promt_engineering/promt_call.ipynb` | Zero-shot, one-shot, few-shot, and chain-of-thought prompting examples |
| CH-4 Agents | `CH-4_Agent/1_Tool_Binding.ipynb` | Defining tools and binding them to an LLM |
| CH-4 Agents | `CH-4_Agent/2_ReAct_agent.ipynb` | Building a ReAct-style agent |
| CH-4 Agents | `CH-4_Agent/3_Structured_Output.ipynb` | Structured model responses |
| CH-4 Agents | `CH-4_Agent/4_Prompt_Template.ipynb` | Prompt templates |
| CH-4 Agents | `CH-4_Agent/5.1_RAG_Semantic.ipynb` | Semantic chunking and RAG over the Bonitas PDF |
| CH-4 Agents | `CH-4_Agent/5.2_RAG_Agent.ipynb` | Combining RAG with agent tooling |
| CH-4 Agents | `CH-4_Agent/6_Agent_Memory.ipynb` | Agent memory and multi-tool examples |

## Project Structure

```text
.
├── CH-1_LLMs/
├── CH-2_RAG/
│   ├── 1_RAG.ipynb
│   └── Bonitas.pdf
├── CH-3_Promt_engineering/
├── CH-4_Agent/
├── main.py
├── pyproject.toml
├── requirement.txt
└── uv.lock
```

Generated Chroma vector database folders, such as `chroma_db/` and `chroma_db_semantic/`, are ignored by git and can be recreated by running the relevant notebooks.

## Requirements

- Python 3.14 or newer, as declared in `pyproject.toml`
- `uv` for dependency management, or `pip` with `requirement.txt`
- OpenAI API key for OpenAI and LangChain OpenAI examples
- Gemini API key for Gemini examples

## Setup

Clone the repository and install dependencies:

```bash
git clone <repo-url>
cd ai-tutorial
uv sync
```

If you prefer `pip`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirement.txt
```

Create your local environment file:

```bash
cp .env.example .env
```

Then fill in:

```bash
OPENAI_API_KEY="your-openai-api-key"
GEMINI_API_KEY="your-gemini-api-key"
```

Never commit `.env` or real API keys.

## Running the Notebooks

Start Jupyter from the activated environment:

```bash
jupyter lab
```

Then open the chapter notebooks in order. The recommended learning path is:

1. `CH-1_LLMs/1_API_Calls.ipynb`
2. `CH-1_LLMs/2_Embeddings.ipynb`
3. `CH-2_RAG/1_RAG.ipynb`
4. `CH-3_Promt_engineering/promt_call.ipynb`
5. `CH-4_Agent/1_Tool_Binding.ipynb`
6. `CH-4_Agent/2_ReAct_agent.ipynb`
7. The remaining CH-4 agent notebooks

## Notes

- The notebooks may call live model APIs and can incur provider costs.
- RAG notebooks create local ChromaDB indexes in chapter folders.
- Some examples use external tools such as DuckDuckGo, Wikipedia, and arXiv through LangChain community integrations.
- `main.py` is currently a minimal starter script and is not required for the notebook lessons.
