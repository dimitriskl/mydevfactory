# python-code-reviewer · v1.0.0

Evidence-first, independent review of Python, FastAPI, PostgreSQL, data pipelines, OCR and RAG code; reports concrete correctness, performance, security and test risks without implementing fixes.

Install using the pinned MyDevFactory installer, which places the Claude Code Markdown and Codex TOML files in the chosen scope. To use it, set `agents.reviewer.name` in your project's `.mydevfactory.json` to `python-code-reviewer`. Keep your chosen model and effort settings. Restart the coding-agent session after installation.

The agent does not replace independent security review or human sign-off. Source code and test evidence remain subject to project privacy constraints. Licensed under the repository's MIT License.
