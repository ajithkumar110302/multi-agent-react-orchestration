# Multi-Agent ReAct Orchestration System

A progressive, from-scratch implementation of agentic LLM workflows in Python,
built on Google Gemini 2.5 Flash. This project explores four agent architectures —
from a basic ReAct loop to a full multi-agent orchestrator with task planning and
specialist routing.

---

## What's Inside

### 1. Core ReAct Agent
A vanilla Reason + Act loop where the agent iterates through:
- **Thought** — reasoning about the next step
- **Action** — selecting a tool to call
- **Observation** — receiving the tool result

Includes structured output parsing, graceful format-error recovery, and
token usage tracking across iterations.

### 2. Summarizing ReAct Agent
Extends the base ReAct agent with **context compression** — every N iterations,
the conversation history is summarized by the LLM and replaced with a compact
digest. Reduces prompt token growth in long-running tasks.

### 3. Plan → Execute Agent
Separates planning from execution. A dedicated **Planner LLM call** produces a
numbered step-by-step plan upfront; each step is then handed off to a fresh
ReAct loop. Makes agent behavior inspectable and debuggable before execution starts.

### 4. Multi-Agent Orchestrator
Two specialist agents with isolated toolsets, coordinated by an Orchestrator:

| Agent | Tools |
|---|---|
| `ResearcherAgent` | `wikipedia_search`, `fetch_webpage` |
| `CoderAgent` | `calculator`, `read_file`, `write_file` |

The Orchestrator uses a **hybrid routing strategy**: fast keyword matching on
tool names (zero LLM cost), with LLM-based classification as fallback for
ambiguous subtasks.

---

## Tool Registry

| Tool | Description |
|---|---|
| `calculator` | Evaluates arithmetic expressions safely (regex-filtered input) |
| `wikipedia_search` | Two-step Wikipedia API lookup (OpenSearch → REST summary) |
| `fetch_webpage` | Fetches and strips HTML to plain text via BeautifulSoup |
| `read_file` | Reads a local file by path |
| `write_file` | Writes content to a local file (`path|||content` format) |

---

## Architecture

```
User Task
    │
    ▼
Orchestrator
    ├── make_plan() → [subtask1, subtask2, subtask3]
    │
    ├── route(subtask) → "researcher" | "coder"
    │       ├── keyword match (fast path, zero LLM cost)
    │       └── LLM classification (fallback for ambiguous subtasks)
    │
    ├── ResearcherAgent → ReAct loop [wikipedia_search, fetch_webpage]
    └── CoderAgent      → ReAct loop [calculator, read_file, write_file]
```

---

## Key Design Decisions

- **Retry logic with exponential backoff** — all LLM calls retry up to 3 times
  with 2s → 4s → 8s waits, handling transient 429 rate limits and empty responses.
- **Token estimation** — lightweight `char / 4` heuristic tracks prompt growth
  across iterations without additional API calls.
- **Safe eval** — the calculator tool uses regex pre-filtering to allow only
  digits and arithmetic operators before invoking `eval()`.
- **Routing fast path** — checking for tool names in subtask text before making
  an LLM classification call avoids misrouting and saves tokens.
- **Format recovery** — when the model breaks the Thought/Action/Observation
  format, the agent sends a corrective nudge prompt rather than crashing.

---

## Setup

```bash
# Install dependencies
pip install openai google-genai requests beautifulsoup4
```

Open the notebook in Google Colab and set your Gemini API key when prompted.
The key is stored in `os.environ` and never hardcoded.

```python
# The notebook prompts securely via:
import getpass
os.environ["GEMINI_API_KEY"] = getpass.getpass("Enter your Gemini API key: ")
```

---

## Experiments & Results

| Architecture | Task | Approx Tokens |
|---|---|---|
| Plain ReAct | Gandhi + Independence movement lookup | ~900 |
| Summarizing ReAct | Same task | ~1228 |
| Plan → Execute | Same task | ~2519 |
| Multi-Agent Orchestrator | Wright brothers fact + 15×24 + file write | Partial (free-tier quota) |

**Key observation:** Context summarization does not always reduce token usage on
short tasks — the extra LLM call for compression can outweigh the savings. The
benefit is most apparent on longer, multi-step tasks where raw history would
otherwise grow linearly.

---

## Concepts Demonstrated

- ReAct (Reason + Act) agent loop built from scratch without LangChain
- Context window management via periodic LLM summarization
- Plan → Execute vs. pure ReAct — tradeoffs in token cost and debuggability
- Multi-agent orchestration with specialist sub-agents and hybrid routing
- Tool registry pattern with pluggable function-based tools
- LLM output parsing with regex and graceful error recovery
- Exponential backoff for API rate limit handling

---

## Tech Stack

| Layer | Technology |
|---|---|
| LLM | Google Gemini 2.5 Flash (`google-genai`) |
| HTTP / Scraping | `requests`, `BeautifulSoup4` |
| Agent Pattern | ReAct (Yao et al., 2022) |
| Environment | Google Colab / Python 3.10+ |

---

## File Structure

```
api_to_agents_assignment.ipynb   ← Main notebook (all cells)
README.md                        ← This file
```

---

## Author

**Ajithkumar A**  
[linkedin.com/in/ajithkumar-athimoolam](https://linkedin.com/in/ajithkumar-athimoolam) · [github.com/ajithkumar110302](https://github.com/ajithkumar110302)
