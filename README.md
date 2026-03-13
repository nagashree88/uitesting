# uitesting
AI-powered browser automation framework using local LLMs (Ollama) and cloud LLMs (OpenAI, Anthropic) to execute test cases from natural language instructions.
# Browser-Use Test Automation Framework

AI-powered browser automation framework that converts plain English test instructions into executable browser actions. Built on top of [browser-use](https://github.com/browser-use/browser-use) and [Playwright](https://playwright.dev/), it supports both local LLMs (Ollama) and cloud LLMs (OpenAI, Anthropic).

## What It Does

Instead of writing Selenium/Playwright scripts manually, you describe what you want in plain English:

```
Go to https://www.google.com and search for Nutanix
```

The AI agent opens a real browser, analyzes the page via screenshots, and performs actions (click, type, scroll) to complete the task — just like a human would.

## Key Features

- **Natural Language Testing** — Write test cases in plain English, no code required
- **Auto-Generated Playwright Scripts** — Every test run produces a reusable Playwright Python script
- **Multiple LLM Support** — Works with Ollama (free, local), OpenAI (GPT-4o), and Anthropic (Claude)
- **Three Execution Modes**:
  - **Interactive Mode** — Type test instructions live in a REPL
  - **Batch Mode** — Run multiple test cases from a JSON file
  - **Web UI** — Visual interface powered by Gradio
- **Test Results & History** — JSON result files with pass/fail status and timestamps

## Architecture

```
┌──────────────────────────────────────────────┐
│              User Input                       │
│   (English instruction or JSON test cases)    │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│           run_tests.py (Test Runner)          │
│   Interactive / Batch / Single URL modes      │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│        LLM Provider (get_llm)                 │
│   Ollama (local) │ OpenAI │ Anthropic         │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│        browser-use Agent                      │
│   1. Takes screenshot of browser              │
│   2. Sends to LLM: "What should I do next?"  │
│   3. LLM returns action (click, type, etc.)   │
│   4. Agent executes action in browser          │
│   5. Repeats until task is done               │
└──────────────┬───────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│           Playwright Browser                  │
│   Chromium (headless or visible)              │
└──────────────────────────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────────┐
│              Outputs                          │
│   • Playwright script (replayable)            │
│   • JSON result (pass/fail)                   │
│   • GIF recording (optional)                  │
└──────────────────────────────────────────────┘
```

## Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/) (for local LLM) or OpenAI/Anthropic API key

## Installation

```bash
git clone <repo-url>
cd browser-use-webui
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
playwright install chromium

# For local LLM (free)
ollama pull llama3.1:8b
ollama serve
```

## Usage

### Interactive Mode (CLI)

```bash
python my_tests/run_tests.py
```

At the `>` prompt:

```
> add https://www.google.com
  Target URL set to: https://www.google.com
> Search for Nutanix and click the first result
  Running: case_0 ...
> list
  [0] [passed] case_0: Search for Nutanix and click the first result...
> rerun 0
> quit
```

### Batch Mode (from JSON)

```bash
python my_tests/run_tests.py --cases my_tests/sample_cases.json
```

### Quick Single URL Test

```bash
python my_tests/run_tests.py --url https://www.google.com
```

### Web UI (Gradio)

```bash
python webui.py
# Open http://127.0.0.1:7788
```

### Using Cloud LLMs

```bash
# OpenAI (faster, paid)
export OPENAI_API_KEY="sk-your-key"
python my_tests/run_tests.py --provider openai

# Anthropic (faster, paid)
export ANTHROPIC_API_KEY="sk-ant-your-key"
python my_tests/run_tests.py --provider anthropic
```

### CLI Options

| Flag | Default | Description |
|------|---------|-------------|
| `--provider` | `ollama` | LLM provider: `ollama`, `openai`, `anthropic` |
| `--model` | (auto) | Override default model name |
| `--cases` | (none) | Path to JSON test cases file |
| `--url` | (none) | Quick single-URL test |
| `--headless` | `false` | Run browser in headless mode |

## Project Structure

```
browser-use-webui/
├── webui.py                          # Gradio Web UI launcher
├── requirements.txt                  # Python dependencies
├── .env                              # Configuration (LLM keys, browser settings)
├── my_tests/
│   ├── run_tests.py                  # CLI test runner (interactive/batch/single)
│   ├── sample_cases.json             # Example test cases
│   ├── generated_scripts/            # Auto-generated Playwright scripts
│   └── results/                      # JSON test results
└── src/
    ├── agent/browser_use/
    │   └── browser_use_agent.py      # AI agent engine (extends browser-use Agent)
    ├── webui/                        # Gradio UI components
    └── controller/                   # Custom browser controllers
```

## Sample Test Cases (JSON)

```json
[
  {
    "name": "google_search",
    "url": "https://www.google.com",
    "task": "Search for 'browser automation testing', click the first result, and verify the page loads"
  },
  {
    "name": "wikipedia_navigate",
    "url": "https://en.wikipedia.org",
    "task": "Search for 'Playwright testing framework', read the first paragraph, and verify the article title"
  }
]
```

## Performance Notes

| LLM Provider | Speed per Step | Cost | Quality |
|-------------|---------------|------|---------|
| Ollama (llama3.1:8b) | 10-30 sec | Free | Moderate |
| OpenAI (GPT-4o) | 2-3 sec | ~$0.01/step | High |
| Anthropic (Claude) | 2-3 sec | ~$0.01/step | High |

For practical test execution, cloud LLMs (OpenAI/Anthropic) are recommended — they are 5-10x faster per step. Local models (Ollama) are ideal for experimentation and development without API costs.

## Outputs

After each test run, the framework generates:

- **`generated_scripts/`** — Standalone Playwright Python scripts that replay the exact browser actions without needing an LLM. Run with: `python generated_scripts/<script_name>.py`
- **`results/`** — JSON files with test name, task, pass/fail status, and timestamps

