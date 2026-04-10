# AI Agent 

[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![CLI](https://img.shields.io/badge/interface-CLI-111111)](#usage)

A lightweight command-line coding agent powered by the Google GenAI SDK. The agent can inspect and modify local project files through controlled function calls, fix issues, and write code.

## Features

- File and directory discovery
- File content reading
- Safe file creation and updates
- Code generation and code fixes
- Python script execution with optional arguments

## Requirements

- Python 3.11 or newer
- A valid Gemini API key

## Installation

Using `uv` (recommended):

```bash
uv sync
```

Using `pip` and virtual environment:

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -e .
```

## Configuration

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

Optional override:

```env
GEMINI_MODEL=gemini-2.5-flash-lite
```

## Usage

Run the agent with a prompt to inspect the project, write code, or fix issues:

```bash
python main.py "summarize this project"
```

Verbose mode:

```bash
python main.py "summarize this project" --verbose
```

## Testing

`tests.py` is a lightweight manual test runner for local tool functions.

```bash
python tests.py
```

## Troubleshooting

### 429 RESOURCE_EXHAUSTED

This indicates that the current API key/project has no available quota for the requested model.

Useful references:

- Gemini API quotas and limits: https://ai.google.dev/gemini-api/docs/rate-limits
- Current usage dashboard: https://ai.dev/rate-limit

Recommended actions:

- Wait for quota reset.
- Use a project/key with billing enabled.
- Switch to a model and quota tier available to your account.

### `VIRTUAL_ENV ... does not match the project environment path .venv`

This appears when the active virtual environment differs from the project's expected `.venv`.

Fix options:

- Activate this repository's `.venv` before running commands.
- Use `uv --active ...` if you intentionally want to use the currently active environment.
