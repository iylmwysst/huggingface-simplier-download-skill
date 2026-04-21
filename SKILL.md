---
name: huggingface-simplier-download-skill
description: "Set up uv for a new or empty Python workspace and download public Hugging Face files or model artifacts into a local folder with the Hugging Face CLI, without using the API directly. Use when Codex needs to initialize a folder for uv-based usage, add huggingface_hub to a uv project, explain uv run vs activate, log in to Hugging Face CLI when needed, or build and run hf download commands such as downloading README files, GGUF files, or whole file patterns into a model directory."
---

# Hugging Face Simplier Download Skill

Set up a clean workflow for downloading files from Hugging Face with `uv` and the `hf` CLI.

Prefer `uv run hf ...` over manual activation unless the user explicitly wants the classic `venv` flow.

## Workflow Decision

Choose one path first:

- If the folder is meant to be a real project, initialize it with `uv init .`, then add dependencies with `uv add`.
- If the folder is only for a temporary environment, create `.venv` with `uv venv .venv` and use `uv pip install`.
- If the user is worried about forgetting activation, use `uv run ...` for every command that depends on the project environment.

## Standard Project Workflow

Run these steps in order for a new or empty folder:

```powershell
uv init .
uv add huggingface_hub
uv run hf --help
```

Use this path when the user wants a reusable project and dependency tracking through `pyproject.toml`.

After setup, run downloads with:

```powershell
uv run hf download <repo_id> --include "<file_or_pattern>" --local-dir <output_dir>
```

## Temporary Environment Workflow

Use this only when the user does not want a project file:

```powershell
uv venv .venv
.\.venv\Scripts\Activate.ps1
uv pip install huggingface_hub
hf --help
```

Explain that this works like classic `venv`, but dependency tracking is weaker than the project workflow.

## Command Construction Rules

Build `hf download` commands from these user inputs:

- Repository or model name maps to `<repo_id>`.
- Exact filename or wildcard maps to `--include "<file_or_pattern>"`.
- Destination folder maps to `--local-dir <output_dir>`.

Default to `./model` as the output directory when the user asks to download a model and does not specify a folder.

If the user does not want activation, construct commands with:

```powershell
uv run hf download <repo_id> --include "<file_or_pattern>" --local-dir <output_dir>
```

If the user explicitly prefers activated environments, activate first and then use `hf download ...` directly.

## Authentication Rules

- Public repositories usually work without an API workflow.
- Private or gated repositories still require Hugging Face authentication.
- When authentication is needed, use `uv run hf auth login` in the project workflow or `hf auth login` in an activated environment.

Do not promise anonymous access for gated models.

## Response Rules

- Keep explanations short and operational.
- If the user is confused about `uv`, clarify that `uv init` creates project metadata while `uv venv` creates only the environment.
- If the user asks whether they must activate the environment, explain that `uv run` avoids that requirement.
- When the user asks for a concrete command, return the ready-to-run command, not just the pattern.

## Examples

Use patterns from [references/commands.md](references/commands.md) when the user asks for exact command shapes, variations, or examples.
