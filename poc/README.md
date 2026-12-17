# Internal Operations Assistant: PoC

Requires Python 3.8+. No packages to install.

    python eval.py     # 10 test cases
    python app.py      # interactive chat

Without an API key it runs in mock mode and returns the source text.
To use Groq: set GROQ_API_KEY (optional GROQ_MODEL, default openai/gpt-oss-120b).
Linux/macOS: `export GROQ_API_KEY=...`  PowerShell: `$env:GROQ_API_KEY="..."`

All data is invented.

## Simplifications compared with the architecture
- Keyword search replaces embeddings and pgvector.
- Rule-based tool routing replaces model tool calling.
- The role is typed in, instead of coming from SSO.
- History is kept in memory, and there is no question rewriting.
- The output checks and LLM judge are not implemented; the tests check status and source only.
- Masking covers known customer names, emails and Egyptian mobile numbers.

## Demo video
Add your 3–5 minute video link here.
