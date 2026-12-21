# OpenPromptKit

A small, framework-free toolkit for organizing, validating, and rendering reusable AI prompts.

OpenPromptKit helps developers keep prompts versionable, reusable, testable, and easy to share. It runs locally and does not require an API key or send prompt content anywhere.

## Features

- Store prompts as plain Markdown files with lightweight YAML-style front matter.
- Declare required variables and validate prompt inputs before use.
- Render prompts from the command line or Python.
- Keep prompt assets in Git alongside application code.
- No external runtime dependencies.

## Quick start

```bash
git clone https://github.com/YOUR-USERNAME/openpromptkit.git
cd openpromptkit
python -m pip install -e .
openpromptkit list
openpromptkit render examples/code-review.md --var language=Python --var focus=security
```

Requires Python 3.10+.

## Prompt format

A prompt is a Markdown file with optional front matter:

```markdown
---
name: code-review
description: Review a code change for correctness and maintainability.
variables:
  - language
  - focus
---

You are an experienced {{ language }} reviewer.
Review the supplied code with special attention to {{ focus }}.

Return:
1. Important findings, ordered by severity.
2. A concise explanation for each finding.
3. Suggested fixes where appropriate.
```

Variables use `{{ variable_name }}` placeholders. Every declared variable must be supplied when rendering.

## Python usage

```python
from openpromptkit import load_prompt, render_prompt

prompt = load_prompt("examples/code-review.md")
result = render_prompt(
    prompt,
    {"language": "Python", "focus": "security"},
)
print(result)
```

## CLI

```bash
openpromptkit list [DIRECTORY]
openpromptkit validate [DIRECTORY]
openpromptkit render FILE --var key=value [--var key=value ...]
```

The default directory is `prompts/` for `list` and `validate`.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## Project status

This is an early-stage community project. Contributions, bug reports, documentation improvements, and example prompts are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

- [ ] Prompt metadata schema and stronger validation
- [ ] Prompt comparison and version-diff helpers
- [ ] Optional JSON output for automation
- [ ] More tested examples for common developer workflows

## License

MIT. See [LICENSE](LICENSE).
