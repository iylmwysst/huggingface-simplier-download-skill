# Hugging Face Simplier Download Skill

A Codex skill for setting up `uv` and downloading public Hugging Face files or model artifacts with the `hf` CLI, without writing API code.

## What This Skill Covers

- Start from an empty folder
- Decide between `uv init .` and `uv venv .venv`
- Add `huggingface_hub`
- Use `uv run hf ...` without manual activation
- Build `hf download` commands for files, patterns, and model artifacts
- Handle `hf auth login` for private or gated repositories

## Folder Layout

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Main skill instructions and workflow |
| `agents/openai.yaml` | UI metadata for the skill |
| `references/commands.md` | Ready-to-use command patterns and examples |

## Example Commands

Project-style workflow:

```powershell
uv init .
uv add huggingface_hub
uv run hf download unsloth/gemma-4-31B-it-GGUF --include "README.md" --local-dir ./model
```

Classic activated environment workflow:

```powershell
uv venv .venv
.\.venv\Scripts\Activate.ps1
uv pip install huggingface_hub
hf download unsloth/gemma-4-31B-it-GGUF --include "README.md" --local-dir ./model
```

## Trigger Intent

Use this skill when the user wants a simple Hugging Face download flow with `uv`, especially for:

- `uv` project setup
- `hf download` command generation
- downloading one file, wildcard matches, or model artifacts into `./model`
- avoiding direct Hugging Face API integration

## Notes

- Public repositories often work without extra authentication.
- Private or gated repositories still require `hf auth login`.
- The recommended path is `uv run hf ...` unless the user explicitly prefers activating `.venv`.
