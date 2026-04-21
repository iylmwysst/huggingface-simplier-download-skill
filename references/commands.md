# Command Patterns

## Standard Project Setup

```powershell
cd <project_dir>
uv init .
uv add huggingface_hub
uv run hf --help
```

## Standard Download Pattern

```powershell
uv run hf download <repo_id> --include "<file_or_pattern>" --local-dir <output_dir>
```

## Examples

Download a README file:

```powershell
uv run hf download unsloth/gemma-4-31B-it-GGUF --include "README.md" --local-dir ./model
```

Download one GGUF file:

```powershell
uv run hf download unsloth/gemma-4-31B-it-GGUF --include "imatrix_unsloth.gguf_file" --local-dir ./model
```

Download all matching GGUF files:

```powershell
uv run hf download unsloth/gemma-4-31B-it-GGUF --include "*.gguf" --local-dir ./model
```

## Classic Activated Venv Flow

```powershell
uv venv .venv
.\.venv\Scripts\Activate.ps1
uv pip install huggingface_hub
hf download <repo_id> --include "<file_or_pattern>" --local-dir <output_dir>
```

## Authentication

Project workflow:

```powershell
uv run hf auth login
```

Activated environment workflow:

```powershell
hf auth login
```
