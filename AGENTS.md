# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

My-ChatGPT is a Flask + Python chatbot app that interfaces with the OpenAI (or Azure OpenAI) API. See `README.md` for setup instructions and environment variable docs.

### Key gotchas

- **Dependencies file typo**: The file is named `requirments.txt` (missing an 'e'). Use `pip install -r requirments.txt`.
- **Werkzeug compatibility**: Flask 2.2.3 requires `Werkzeug<3.0`. The update script pins it. If you see `ImportError: cannot import name 'url_quote' from 'werkzeug.urls'`, run `pip install "Werkzeug>=2.2.2,<3.0"`.
- **OpenAI SDK version**: The codebase uses `openai==2.1.0` with the legacy API pattern (`openai.ChatCompletion.create`). This is only compatible with the pinned version.
- **API key required**: `chat.py` raises `ValueError` on import if `OPENAI_API_KEY` is not set. For dev/test, set a dummy key in `.env`. Tests in `tests/test_chat.py` use mocking and do not call the real API.

### Running the app

```bash
# Web mode (Flask dev server on port 5000)
python3 chat.py --mode web

# Console mode (interactive CLI)
python3 chat.py --mode console
```

### Running tests

```bash
cd tests && python3 -m unittest test_chat -v
```

### Linting

No linter is configured in the repo. You can run `flake8` if installed:

```bash
flake8 chat.py tests/ --max-line-length=120
```
