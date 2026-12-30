# Changelog

## v0.8.1 — 2026-12-30

`arx-isv-guide-v0.8.1.zip`: `apps/`, `docs/`, `.claude/skills/`, and `.agents/skills/`.

- The check tools now say which Python they need before they create or download anything, and print the command to run with another version.
- `make validate-templates` and `make check-chart` take Python 3.10 to 3.14. `make lint` and `make test`, used to maintain the examples, take 3.10 to 3.13. We recommend 3.12.
- `make validate-templates` and `make check-chart` no longer install the example apps' packages.
- Switching to another Python, or an install that failed halfway, now rebuilds the virtual environment.
- A `TEMPLATES_DIR` path with spaces is no longer split. Before, the check could read another folder and report success.
- The `arx-isv-check` and `arx-isv-package` skills state the Python versions.

Tested on Linux arm64. On macOS (Apple Silicon), only `make validate-templates` was tested: it runs with 3.10, 3.12, and 3.14, and stops with 3.9. Windows (WSL2) and Intel computers were not tested.

If you are updating from v0.8.0:

- Python 3.9 is no longer accepted. If your `python3` is 3.9, install 3.12 and add `PYTHON=python3.12` to your `make` commands.
- `make lint` and `make test` now use `.venv-dev`. `.venv` holds only the check tools.
- `make VENV=...` no longer changes where the virtual environment is created.

## v0.8.0 — 2026-12-30

`arx-isv-guide-v0.8.0.zip`: `apps/`, `docs/`, `.claude/skills/`, and `.agents/skills/`.

- Three skills, one for each stage. Each one stops and waits for you to confirm: `arx-isv-check` reads your project and lists what is missing, `arx-isv-package` builds and validates on your computer, and `arx-isv-publish` publishes and confirms that everything downloads without signing in.
- Publish to any public OCI registry, not only ghcr.io.
- `publish.sh` never overwrites a published version. It stops if the version exists, or if it cannot tell.
- `make check-chart` finds settings in your chart that ARX OS would refuse.
- New guide for installing, testing, and updating your app: `docs/install-and-verify.md`.
- GPU apps: the kit now uses a ResourceClaimTemplate. `nvidia.com/gpu` no longer works on ARX OS 1.0.0 or later.

Known limit: the ComfyUI example (`apps/comfyui`) still uses `nvidia.com/gpu`. Do not copy its GPU settings.

If you are updating from v0.7.0:

- `arx-isv-ghcr-release` is now part of `arx-isv-publish`. Use the new name in your prompts, and delete any `arx-isv-ghcr-release` folder you copied into your project.
- `ghcr-release.sh` is now `.claude/skills/arx-isv-publish/references/publish.sh`. The `login`, `image`, `chart`, and `check` commands, `--owner`, and `GHCR_TOKEN` still work.
- `arx-isv-porting` still works. It now points to the three new skills.

## v0.7.0 — 2026-12-04

`arx-isv-guide-v0.7.0.zip`: `apps/`, `docs/`, `.claude/skills/`, and `.agents/skills/`.

- Develop with GitHub: push your image and chart to ghcr.io as public packages, keep your templates in your own GitHub repository, and add that repository in the ARX OS console under "Add repository". See `docs/github-dev-path.md` and the `arx-isv-ghcr-release` skill.
- Template validation uses arx-marketplace-spec v1.0.17, the version stable firmware 1.1.0 uses.
- Works with Codex: `.agents/skills/` has the same content as `.claude/skills/`, and Codex reads `AGENTS.md`.
- `arx-auto-login.sh` adds `--password-file` and `--curl-config`, so your password and token stay out of command-line arguments.
- Formal listing: your image and chart stay in your own public registry, and you choose the target machine models in the Developer Center.

Repackaged on 2026-12-13 with some screenshot values masked and links that pointed to private repositories updated. The zip's SHA-256 changed; check it against the current `SHA256SUMS.txt`.

## v0.6.7 — 2026-11-15

No longer available for download. Use v0.8.1.

First public release of the full kit (`arx-isv-guide-v0.6.7.zip`): `apps/`, `docs/`, and `.claude/skills/`.

Compared with v0.6.4 from the Developer Guide (skills only):

- Full kit: runnable example apps and porting documentation are included alongside the skills
- Porting skills consolidated into `arx-isv-porting`
- For details of the changes, see the kit's own documentation and the [ARX ISV Cookbook](https://arx-isv-cookbook.pages.dev/en/isv/deploy-your-app/notes/)

## v0.6.5, v0.6.6

Internal versions, not released publicly. Their changes are included in v0.6.7.

## v0.6.4

Skills only (`arx-isv-skills-v0.6.4.zip`), available from the [ARX OS Developer Guide](https://developer.ardge.com/en/guide/isv/prepare-app-template).
