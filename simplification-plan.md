# Simplification plan: consistent scripts and invocation

Goal: one way to install, configure, and run every part of the repo. All Python
tools are reached through a single `lagasafn` CLI built with `click`, and every
workflow, Python or not, is reached through `just`.

Execute the phases in order. Each phase ends with a check that must pass
before the next one starts.

## Current state (what is inconsistent)

| Entry point | Location | Arg parsing | How it's run | Notes |
|---|---|---|---|---|
| `lagasafn-xml` | repo root, no `.py` | hand-rolled `sys.argv` loop + `usage()` | `./lagasafn-xml` | Options are stored as `settings.options["--flag"]` and read deep in library code, partly inside pool workers (`patch_law` → `patching.py:26`, `utils.py:647`), which only works because Linux pools fork. Mode switches are flags (`--index-only`, `--references-only`, `--population-game`). |
| `advert-xml` | repo root, no `.py` | `click.command` with action flags | `./advert-xml --retrieve` | Actions are boolean flags, not subcommands. Prints help and exits 2 if no flag is given. |
| `searchengine.py` | repo root | `click.group` with subcommands | `./searchengine.py search …` | Default index is `search_index.pkl` in the **cwd**, but the API reads `data/search_index.pkl` (`SEARCH_INDEX_FILENAME`). Uses raw ANSI escape codes. |
| `billmaker.py` | repo root | `click.command` | `./billmaker.py A B -o out.xml` | |
| `lagasafn/diff_patch_utils.py` | inside package | `argparse` | `python lagasafn/diff_patch_utils.py -mp …` | README gives the wrong path (`python diff_patch_utils.py`). Shebang is `#!/usr/bin/python`. |
| `codex-api/manage.py` | Django | Django | `cd codex-api && python3 manage.py …` | `mechlaw/settings.py` does `sys.path.append("..")`, so it only works with cwd = `codex-api/`. SQLite `NAME`, `TEMPLATES` `DIRS`, `LOCALE_PATHS`, and `tests.py`'s `.env.tests` are also cwd-relative. |
| `codex-ui` | npm | npm scripts | `cd codex-ui && npm run …` | Not mentioned in the root README or justfile. |
| `justfile` + `justfile.d/*.just` | root | just modules | `just generate legal-codex`, `just test web`, `just deploy …` | Covers a fraction of the workflows. `deployment.just` was moved from `deployment/mod.just` (commit `87b65c345`) without updating `helm` paths, so `deploy` looks for `justfile.d/helm`. (`docker build ..` still works only because `..` from `justfile.d/` happens to be the repo root.) `clean-image-all` calls a nonexistent root recipe. Recipe shebangs are mixed (`#!/usr/bin/env bash` and `#!/bin/bash`, `set -e` in some only). |

Other inconsistencies:
- `lagasafn/` has no `__init__.py`, so it's an implicit namespace package that only imports when the cwd (or `sys.path`) contains the repo root. Its subpackages `advert`, `chaostemple`, and `models` do have one.
- Env templates are named `env-example` (root, `codex-api/`, `codex-ui/`) but `.env.tests.example` in `codex-api/`. The root template has no "Copy this file to …" header. Locally, the untracked `.env` and `codex-api/.env` are symlinks to `env-example`.
- Dependencies are spread over `requirements.txt`, `requirements-dev.txt`, and `requirements-freeze.txt`. The README calls the last one `requirements-frozen.txt` and refers to `LICENSE.md`, which doesn't exist (the file is `LICENSE`).
- `CURRENT_PARLIAMENT_VERSION` is imported from both `lagasafn.settings` and `lagasafn.constants`, which re-exports it without using it. `lagasafn/models/law.py` imports it from both, and `advert-xml` imports it from `constants`.
- `lagasafn/settings.py` hardcodes `DEBUG = True`, so the non-debug branch at the bottom of `lagasafn-xml` never runs.
- The README describes "MechLaw" and "RefBuilder" as top-level parts. MechLaw is now `codex-api`, RefBuilder is in `attic/`, and `codex-ui` isn't mentioned.

## Target state

```
lagasafn codex build [LAW_ID...] [--try-broken] [--single-thread] [--auto-patch]
                     [--rebuild-straytextmap] [--verbose] [--skip-index] [--skip-references]
lagasafn codex index
lagasafn codex references [LAW_ID...]
lagasafn codex population-game
lagasafn advert retrieve
lagasafn advert convert [ADVERT_ID...]
lagasafn advert index
lagasafn advert apply [ADVERT_ID...] [--codex-version V]
lagasafn advert full                      # retrieve + convert + index
lagasafn search index XML_DIR [--empty] [--exclude FILE...] [--index PATH]
lagasafn search query QUERY [--index PATH]
lagasafn search repl [--index PATH]
lagasafn search top [--num N] [--index PATH]
lagasafn bill ORIGIN TARGET [-o OUTPUT]
lagasafn patch make FILE_A FILE_B -o OUTPUT [--context N]
```

- `lagasafn` is a console script defined in `pyproject.toml`. `python -m lagasafn` behaves identically.
- Every `--index PATH` defaults to `lagasafn.constants.SEARCH_INDEX_FILENAME`.
- `just` is the front door for everything (setup, CLI, API, UI, tests, deploy).
- No script depends on the cwd.

---

## Phase 1: Packaging (`pyproject.toml`)

1. Create `pyproject.toml` at the repo root:
   - `[build-system]`: setuptools.
   - `[project]`: `name = "lagasafn"`, `requires-python = ">=3.12"` (matches the Dockerfile), `dependencies` = the exact contents of `requirements.txt`, with the djalthingi line written as `"djalthingi @ git+https://github.com/althingi-net/djalthingi"`.
   - `[project.optional-dependencies] dev` = the contents of `requirements-dev.txt`.
   - `[project.scripts] lagasafn = "lagasafn.cli:cli"`.
   - `[tool.setuptools] packages = { find = { include = ["lagasafn*"] } }`.
2. Add an empty `lagasafn/__init__.py`. Without it, `find` skips the top-level package and the install only works from the repo root.
3. Remove `args: ["--line-length=88"]` from `.pre-commit-config.yaml`. 88 is Black's default, so no `[tool.black]` section is needed.
4. Delete `requirements.txt` and `requirements-dev.txt`. Keep `requirements-freeze.txt`, which the Dockerfile and Dependabot security updates use. There's no `.github/dependabot.yml`; the bumps come from repo-level security updates.
5. Install locally with `pip install -e '.[dev]'` into the active virtualenv (currently `~/.venv/althingi.lagasafn-xml`, not a repo-local `.venv`). It must be editable because `lagasafn/settings.py` derives `DATA_DIR` from the package location.

Check: `pip install -e '.[dev]'` succeeds in a fresh venv, and `cd /tmp && python -c "import lagasafn.settings as s; print(s.DATA_DIR)"` prints `<repo>/data`.

## Phase 2: Single `click` CLI

Create this package layout:

```
lagasafn/__main__.py       # from lagasafn.cli import cli; cli()
lagasafn/cli/__init__.py   # root group `cli`; registers subgroups
lagasafn/cli/codex.py
lagasafn/cli/advert.py
lagasafn/cli/search.py
lagasafn/cli/bill.py
lagasafn/cli/patch.py
lagasafn/codex.py          # non-CLI logic moved out of lagasafn-xml
```

Rules for every CLI module:
- Use `click` only. No `argparse`, no manual `sys.argv` handling.
- Keep CLI modules thin: parse options, call library functions, print. Domain logic stays in `lagasafn/*`.
- Print with `click.echo` and color with `click.style`. Don't use `colorama` or raw ANSI in `lagasafn/cli/`.
- Exit with `ctx.exit(code)` or `raise click.ClickException(msg)`, never `quit()`.
- Write a docstring for every command, since it becomes the `--help` text.

### 2a. Root group (`lagasafn/cli/__init__.py`)
- `@click.group()` named `cli`. In its body, run the two `sys.stdout/stderr.reconfigure(encoding="utf-8")` lines currently at the top of `lagasafn-xml`.
- `cli.add_command(...)` for `codex`, `advert`, `search`, `bill`, `patch`.

### 2b. `codex` (replaces `lagasafn-xml`)
1. Move these functions verbatim from `lagasafn-xml` into `lagasafn/codex.py`: `prepare_environment`, `clean_content`, `clean_law`, `make_xml`, `process_law`, `get_available_law_ids`, `get_broken_law_ids`, `report`, `display_errors`, `get_parliament_version_dates`, `update_index`. Then move the body of `main()` after option parsing (pool run, errormap write, index, references, error display) into `build(law_ids)` in the same module.
2. Replace the module global `VERBOSE_MODE` with `settings.options["verbose"]`. Also change the `--index-only` hint in the `LawException` message in `get_parliament_version_dates` to `lagasafn codex index`.
3. Re-key `settings.options` without dashes and update every reader:
   - `lagasafn/multiprocessing.py:96`: `"--single-thread"` → `settings.options.get("single_thread")`
   - `lagasafn/patching.py:26` and the `prepare_environment` check: `"--auto-patch"` → `"auto_patch"`
   - `lagasafn/utils.py:647`: `"--rebuild-straytextmap"` → `"rebuild_straytextmap"`
   - `lagasafn/multiprocessing.py:12` (module docstring): refer to `lagasafn codex build --single-thread`.

   Afterwards, run `rg '"--' lagasafn` and confirm nothing in it still reads `settings.options`. The `"Run with --single-thread …"` hints in `contenthandlers.py:707` and `utils.py:721` stay, since the flag keeps its name.
3a. Pass the options to pool workers explicitly instead of relying on `fork`. `patching.py:26` and `utils.py:647` read `settings.options` inside workers, and Python 3.14 (allowed by `requires-python = ">=3.12"`) defaults Linux pools to `forkserver`, so the workers would see an empty dict. Change `init_pool()` to `init_pool(options)`, which does `settings.options.update(options)`, and have `CustomPool.__init__` default to `initargs=(dict(settings.options),)` when it supplies `init_pool`.
4. In `lagasafn/cli/codex.py`:
   - `build`: `LAW_ID` arguments, validated against `^\d{1,4}/\d{4}$` with a click callback. Flags: `--try-broken`, `--single-thread`, `--auto-patch`, `--rebuild-straytextmap`, `--verbose`, `--skip-index`, `--skip-references`. Store the flags in `settings.options`, call `prepare_environment()`, resolve the law IDs exactly as `main()` does now (broken + explicit, else all available, then `sorted_law`), and call `build`.
   - `index` → `prepare_environment(); update_index()` (was `--index-only`).
   - `references [LAW_ID...]` → resolve IDs the same way, then `parse_references(law_ids)` (was `--references-only`).
   - `population-game` → `population_game()`.
5. Delete `usage()`, `main()`, the `settings.DEBUG` branch, and `DEBUG` in `lagasafn/settings.py`. Then delete `lagasafn-xml`. `report()` keeps using `colorama`, since it's moved verbatim into library code (see Out of scope).

### 2c. `advert` (replaces `advert-xml`)
- Make the action flags into subcommands: `retrieve`, `convert [IDS]`, `index`, `apply [IDS] --codex-version`, and `full`, which runs retrieve, convert, and index in order.
- Factor the `from_date`/`to_date` computation into a helper and call it only from `retrieve` and `full`.
- Import `CURRENT_PARLIAMENT_VERSION` from `lagasafn.settings`, not `lagasafn.constants` (see 2g).
- Delete `advert-xml`.

### 2d. `search` (replaces `searchengine.py`)
- Move `add_bold_ansi` and `print_results` into `lagasafn/cli/search.py`. Rewrite the bold markup with `click.style(..., bold=True, fg="blue")`.
- Rename `search` → `query` and `search-cli` → `repl`. Keep `index` and `top`.
- Set every `--index` default to `SEARCH_INDEX_FILENAME`. Also change the default of `SearchEngine.__init__` (`lagasafn/search.py:100`) to `SEARCH_INDEX_FILENAME`.
- Delete `searchengine.py`.

### 2e. `bill` (replaces `billmaker.py`)
- Port it as a `click.command` named `bill`, unchanged apart from a new docstring and `click.echo`. Delete `billmaker.py`.

### 2f. `patch` (replaces the `__main__` block of `lagasafn/diff_patch_utils.py`)
- `lagasafn patch make FILE_A FILE_B -o OUTPUT [--context N]` calls `do_diff(file_a, file_b, context=N)` and writes the result.
- Delete the `if __name__ == "__main__":` block, the CLI-only `main(args)` above it, and the `#!/usr/bin/python` shebang. Then delete the `argparse`, `sys`, and `typing` imports, which only those used. Keep `datetime`, `os`, and `pathlib`.
- The module itself stays, since `lagasafn/patching.py` and `lagasafn/advert/intent/applier.py` import it.

### 2g. Settings import hygiene
- Remove `from lagasafn.settings import CURRENT_PARLIAMENT_VERSION` from `lagasafn/constants.py` (it's unused there) and fix the importers. `lagasafn/models/law.py:17` imports it from `constants`; delete that line and keep the `settings` import on line 26. The only other importer, `advert-xml`, is replaced in 2c.
- Make `.env` loading explicit: in `lagasafn/settings.py`, use `load_dotenv(path.join(BASE_DIR, ".env"))`, with `BASE_DIR` defined before the call. Today's bare `load_dotenv()` searches upward from `settings.py`, so it already finds the root `.env` regardless of cwd. This change only makes that explicit.

Check (run all of these):
- `lagasafn --help` and each `lagasafn <group> --help` list the commands above.
- `python -m lagasafn --help` produces the same output as `lagasafn --help`.
- `lagasafn codex build --skip-references 33/1944` writes `data/xml/<version>/1944.33.xml`, and `git diff data/xml` shows no change. `--skip-references` is required here because `parse_references` rewrites `data/xml/<version>/references.xml` from only the laws it was given.
- `lagasafn codex build --single-thread --skip-references 33/1944` also works (exercises the re-keyed option).
- `lagasafn codex build --auto-patch --skip-references 33/1944` works. It exercises `settings.options` inside pool workers (step 3a).
- `lagasafn codex build 1944/33` is rejected with a usage error.
- `lagasafn codex index` regenerates `index.xml` with no diff.
- `lagasafn patch make data/cleaned/1944-33.html data/cleaned/1944-33.html -o /tmp/p` writes an empty file. `data/cleaned/` is gitignored, so this relies on the build check above having run.
- `lagasafn search top` reads `data/search_index.pkl`.

Stale references to the old scripts (README, `justfile.d/generate.just`) are removed in Phases 4 and 5. The search for them is part of the final check.

## Phase 3: Make codex-api cwd-independent

1. `codex-api/mechlaw/settings.py`: delete `sys.path.append("..")` and the `sys` import. `lagasafn` now resolves through the editable install.
2. `codex-api/mechlaw/settings.py`: change `DATABASES["default"]["NAME"]` to `os.path.join(BASE_DIR, "djalthingi.sqlite")`, `TEMPLATES[0]["DIRS"]` to `[os.path.join(BASE_DIR, "templates")]`, and `LOCALE_PATHS` to `(os.path.join(BASE_DIR, "locale"),)`.
3. `codex-api/mechlaw/local_settings.py`: `load_dotenv(os.path.join(BASE_DIR, ".env"))`, with `BASE_DIR` computed the same way as in `settings.py`. Today's bare `load_dotenv()` searches upward from `mechlaw/`, so a missing `codex-api/.env` silently falls through to the root `lagasafn` `.env`.
4. `codex-api/tests.py` (lines 28–31): resolve `.env.tests` and `.env.tests.example` against `settings.BASE_DIR`. The git repo path on line 68 already uses `settings.BASE_DIR`.
5. `Dockerfile`, `codex-api` stage: add `ENV PYTHONPATH=/app` so `/app/lagasafn` stays importable without the `sys.path` hack. This keeps `DATA_DIR` = `/app/data`. Do **not** `pip install .` (non-editable) in the image, because `DATA_DIR` would then point into site-packages.

Check: `python codex-api/manage.py check` succeeds from the repo root, and `cd codex-api && python manage.py check` succeeds too. `just deploy build codex-api` builds, and `just deploy run codex-api` serves `/law/list/` on :8000.

## Phase 4: `just` as the single front door

Conventions for every `.just` file:
- Module recipes run with cwd = `justfile.d/`. Start every recipe body with `cd "{{ justfile_directory() }}/<subdir>"`. Don't use `cd ..` or bare relative paths.
- Multi-line recipes use the shebang `#!/usr/bin/env bash` followed by `set -euo pipefail`. Don't use `#!/bin/bash`.
- Name each module file after its `mod` name.
- Put a `#` doc comment on every public recipe. Prefix private ones with `_`.
- Require `just >= 1.31`, where modules are stable, and document it in the README.

- Recipes that forward arbitrary arguments (`*args`) use `[positional-arguments]` and `"$@"` instead of `{{ args }}`, so quoted arguments like `just lagasafn search query "lög um"` survive.
- Recipes assume the project virtualenv is active and use `lagasafn`, `python3`, `black`, and `pre-commit` from `PATH`. No recipe creates or hardcodes a venv path.

Root `justfile`:

```just
mod codex  'justfile.d/codex.just'
mod advert 'justfile.d/advert.just'
mod api    'justfile.d/api.just'
mod ui     'justfile.d/ui.just'
mod test   'justfile.d/test.just'
mod deploy 'justfile.d/deploy.just'

_default:
    @just -l -u --list-submodules

# Installs Python (editable, dev) and UI deps into the active virtualenv, installs the pre-commit hook, and creates missing .env files from their templates.
setup:
    #!/usr/bin/env bash
    set -euo pipefail
    cd "{{ justfile_directory() }}"
    if [ -z "${VIRTUAL_ENV:-}" ]; then
        echo "Error: activate a virtualenv first." >&2
        exit 1
    fi
    pip install -e '.[dev]'
    pre-commit install
    for dir in . codex-api codex-ui; do
        [ -e "$dir/.env" ] || cp "$dir/.env.example" "$dir/.env"
    done
    (cd codex-ui && npm install)

# Formats Python code.
fmt:
    cd "{{ justfile_directory() }}" && black lagasafn codex-api

# Runs the lagasafn CLI with arbitrary arguments.
[positional-arguments]
lagasafn *args:
    cd "{{ justfile_directory() }}" && lagasafn "$@"
```

(`setup`'s env-copy loop needs the `.env.example` names, so do Phase 5 step 1 before you run `just setup`.)

Module contents:

| File | Recipes → command |
|---|---|
| `codex.just` (replaces `generate.just`) | `build *args` → `lagasafn codex build "$@"`; `index`; `references`; `retry-broken` → `lagasafn codex build --try-broken --single-thread` |
| `advert.just` | `retrieve`, `convert *ids`, `index`, `apply *args`, `full` → `lagasafn advert …` |
| `api.just` | `dev` → `cd codex-api && python3 manage.py runserver`; `migrate`; `manage *args` → `python3 manage.py "$@"` |
| `ui.just` | `dev` → `npm run dev`; `build`; `lint` → `npm run lint`; `sdk` → `npm run generate-client-sdk` (needs `just api dev` running) |
| `test.just` | keep `web` and `advert-applying` (switch to the `justfile_directory()` convention); add `ui-lint` → `just ui lint` |
| `deploy.just` (rename from `deployment.just`) | See fixes below |

Fixes in `deploy.just`:
- `helm upgrade --install lagasafn helm -f helm/values-….yaml` → use `{{ justfile_directory() }}/deployment/helm` for both paths.
- `docker build ..` → `docker build "{{ justfile_directory() }}"`.
- `clean-image-all`: `just clean-image X` → `just deploy clean-image X`.
- `clean-image` and `run`: switch the shebang to `#!/usr/bin/env bash` + `set -euo pipefail`. Keep the `|| true` guards in `clean-image`.

Delete `justfile.d/generate.just`. `common.just` stays as is (it's imported by `deploy.just`).

Check: `just` lists all modules. `just codex build --skip-references 33/1944`, `just api manage check`, `just ui lint`, `just lagasafn search query "lög um"` (one argument, not two), and `just --dry-run deploy deploy staging` all run without errors, and the dry run shows `deployment/helm` paths. (Installed locally: just 1.60, Python 3.12.3, Node 24.)

## Phase 5: Config files and docs

1. Rename the env templates to one convention:
   - `env-example` → `.env.example`
   - `codex-api/env-example` → `codex-api/.env.example`
   - `codex-ui/env-example` → `codex-ui/.env.example`
   - `codex-api/.env.tests.example` stays (already matches).

   Update the "Copy this file to …" comments in `codex-api/` and `codex-ui/`, and add one to the root template, which has none. `.gitignore` already ignores `.env` only, so `.env.example` stays tracked. Verify with `git check-ignore -v .env.example`, which should print nothing.

   The local, untracked `.env` and `codex-api/.env` are symlinks to `env-example` and will dangle after the rename. Re-point them with `ln -sf .env.example .env` (in both directories), or delete them and rerun `just setup`.
2. Fix the shebang in `attic/polycat` to `#!/usr/bin/env python3`. Don't refactor anything else in `attic/`.
3. Rewrite `README.md`:
   - Parts: `lagasafn` (parser library + CLI), `codex-api` (Django), `codex-ui` (SolidStart), `data`, `deployment`, `attic`. Drop "MechLaw" and "RefBuilder" as top-level parts.
   - Setup: requires Python ≥ 3.12, Node ≥ 22, just ≥ 1.31, plus `patch`/`diff`. Then run `just setup`. Remove the `apt-get` package list and the `requirements*.txt` instructions.
   - Configuration: what each `.env.example` is for (root = `lagasafn`, i.e. OpenAI/ChaosTemple; `codex-api/` = Django; `codex-ui/` = Vite; `codex-api/.env.tests.example` = tests).
   - Replace every `./lagasafn-xml …` with `lagasafn codex …`, following the mapping in Phase 2b (`--index-only` → `codex index`, `--references-only` → `codex references`).
   - Patch section: use `data/cleaned/…` and `data/patched/…` paths. Replace the `diff_patch_utils.py` command with `lagasafn patch make data/cleaned/1995-134.html data/patched/1995-134.html --context 10 -o data/patches/151c/1995-134.html.patch`.
   - Add a "Common tasks" table mapping tasks to `just` recipes.
   - Fix the `LICENSE.md` reference to `LICENSE`.
4. Replace the boilerplate `codex-ui/README.md` with a short pointer to `just ui …` and `codex-ui/.env.example`.

Final check: run the Phase 2 and Phase 4 checks once more. Then run `pre-commit run --all-files` and `just test advert-applying`. Finally,
`rg -n '\./lagasafn-xml|advert-xml|searchengine\.py|billmaker\.py|diff_patch_utils\.py|just generate' --hidden --glob '!data/**' --glob '!.git/**' --glob '!simplification-plan.md'`
must return nothing. The pattern anchors `./lagasafn-xml` because the repo itself is named `lagasafn-xml`, as in the README's GitHub URL. The `diff_patch_utils` imports aren't matched because the pattern requires `.py`.

## Out of scope

- Making the codex version selectable at runtime, e.g. a global `--codex-version` option. Modules bind `CURRENT_PARLIAMENT_VERSION` at import time (`from lagasafn.settings import CURRENT_PARLIAMENT_VERSION` in 11 `lagasafn` modules and 6 `codex-api` modules), so this is a separate refactor.
- Replacing `colorama` in library code (`lagasafn/advert/intent/applier.py`, and `report()` in the new `lagasafn/codex.py`).
- Anything in `attic/` beyond the shebang fix.
