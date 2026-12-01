
# My Python Project

A simple Python application demonstrating environment-based configuration using python-dotenv.

## Requirements

- Python 3.10+
- pip

## Installation

Clone the repository:

```bash
git clone https://github.com/vladimip18/git-hub.git
cd git-hub
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Copy the example file:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and configure:

- `APP_NAME` — application name.
- `API_KEY` — your API key or test value.

Never upload your real `.env` file to GitHub.

## Run

```bash
python main.py
```

Expected output:

```text
Application: My Python Project
API_KEY loaded: True
```
