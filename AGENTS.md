# Auto-GPT Development

## Cursor Cloud specific instructions

### Overview
Auto-GPT is a Python CLI application (early 2023 vintage) that uses OpenAI's GPT-4/GPT-3.5 to autonomously reason and execute commands. Source code lives in `scripts/`, tests in `tests/`.

### Running the application
- Entry point: `python3 scripts/main.py` (run from repo root)
- The app is **interactive** (uses `input()` prompts). Use `--continuous` flag for unattended mode, `--gpt3only` to skip GPT-4.
- Requires `OPENAI_API_KEY` set in `.env` (copy from `.env.template`).
- Default memory backend is `local` (file-based numpy); Redis and Pinecone are optional.

### Key dependency notes
- `pyyaml==6.0` in `requirements.txt` does not build on Python 3.12+. The system already has `pyyaml>=6.0.1` installed, which satisfies the requirement. The update script installs deps individually to skip the pinned `pyyaml==6.0`.
- `duckduckgo-search` must be pinned to `==2.8.6` for compatibility with the `from duckduckgo_search import ddg` import in `commands.py`.
- The `requests` library warning about `urllib3`/`chardet` version mismatch is cosmetic and does not affect functionality.

### Testing
- Unit tests: `cd tests && python3 -m unittest json_tests -v`
- `test_invalid_json_minor` is a **pre-existing failure** on Python 3.12 (trailing-comma JSON handling). `test_invalid_json_major_with_gpt` requires a live OpenAI API key.
- Linting: `autopep8 --exit-code --recursive --diff --aggressive --aggressive .` (matches CI workflow in `.github/workflows/auto_format.yml`).

### Docker
- Docker is required for the `execute_code.py` sandboxed Python execution feature. Start the daemon with `sudo dockerd &` if not already running.
- In the cloud VM (nested container), Docker uses `fuse-overlayfs` storage driver and `iptables-legacy`.
