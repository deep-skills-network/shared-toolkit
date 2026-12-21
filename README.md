# shared-toolkit

Reusable building blocks for every lab and capstone in the Deep Skills Network AI Engineering & FDE Program. Labs import it as a **pinned** package; never copy its code into a module repo.

**Who this is for.** If you are a learner, you mostly use this package through your lab repositories, which already pin it. Read this page to install it on its own, try it in a few minutes, and understand what your labs call. Two parts are for course staff only and need access you won't have: `scripts/provision.py` (needs an org admin token) and [Building weekly quiz forms](#building-weekly-quiz-forms) (needs the private `instructor-solutions` repo). You can skip both.

The **Course link** column names where each part is taught: `Mxx` is a module and `FS-<AREA>-NN` is a failure scenario from the course.

| Module | What it gives you | Course link |
|---|---|---|
| `dsn_toolkit.config` | Provider and model in one `config/models.yaml`, a free local fallback, and guardrails: no moving model aliases, temperature 0–1, explicit overrides only | FS-MOD-01, FS-MOD-02 |
| `dsn_toolkit.evals` | Eval cases with simple checks, pass rates **with 95% confidence intervals**, per-segment results (e.g. English vs Hinglish), and a CI gate | M04, FS-EVAL-04 |
| `dsn_toolkit.quiz` | Quiz-bank schema and validation, two different weekly attempts plus spaced items, exports to Google Forms, GIFT and CSV | Assessment |
| `dsn_toolkit.faults` | Seeded, off-by-default fault injection at named hook points | Break-fix labs, game days |
| `scripts/provision.py` | Creates each learner's private repos in the org from a template (dry run by default). Staff only | Onboarding |
| `apps_script/build_forms.gs` | Builds a Google Forms quiz from an exported attempt. Staff only | Assessment |

## Install

```bash
# in a lab or capstone repo (pin a tag; never track main)
uv add "dsn-toolkit @ git+https://github.com/deep-skills-network/shared-toolkit@v0.1.0"

# not using uv? pip works too, inside a virtual environment
pip install "dsn-toolkit @ git+https://github.com/deep-skills-network/shared-toolkit@v0.1.0"
```

Requires Python 3.11+ and `git` on your PATH. The only runtime dependency is PyYAML. Your lab repositories already pin a version, so inside a lab you don't need to install it yourself. The current release is `v0.1.0`; see [CHANGELOG.md](CHANGELOG.md).

Check it installed: `dsn-quiz --help` and `dsn-eval --help` print their usage.

## Try it in five minutes

Clone this repository and run the toolkit against the files in [`examples/`](examples/), with a stand-in "system" so no model or API key is needed:

```bash
git clone https://github.com/deep-skills-network/shared-toolkit.git && cd shared-toolkit
python3 -m venv .venv && . .venv/bin/activate && pip install -e .
python - <<'PY'
from dsn_toolkit.config import load_models_config
from dsn_toolkit.evals import load_cases, run_suite, gate

profile = load_models_config("examples/models.yaml").select()
print(profile.name, profile.model)  # local llama3.2:3b, because COURSE_API_KEY isn't set

def my_system(question: str) -> str:  # stand-in for your app: input in, text out
    return "Refunds are issued within 30 days."

report = run_suite(load_cases("examples/golden.yaml"), my_system)
print(report.summary())
print(gate(report, min_pass_rate=0.8).message)
PY
dsn-quiz validate examples/practice-quiz.yaml
```

What you should see: the profile line `local llama3.2:3b`; a summary with 3 cases, 2 passing and the `structured-output` case failing its `json_keys` check (the stand-in never returns JSON); a gate message showing the pass rate 0.667 is below 0.800; and `OK: 2 items` from the quiz check. Change `my_system` to return `{"order_id": "A123"}` for the order question and run it again to see the pass rate move. Selecting the profile doesn't call any model, so this works without Ollama running.

## Quick start

The paths below are the ones a lab repository uses (`config/models.yaml`, `evals/golden.yaml`); outside a lab, use the files in `examples/` as above. `my_system` is your own function: it takes a case's `input` and returns the output text.

```python
from dsn_toolkit.config import load_models_config

profile = load_models_config("config/models.yaml").select()
print(profile.name, profile.model)  # hosted if COURSE_API_KEY is set, otherwise local (₹0)

from dsn_toolkit.evals import load_cases, run_suite, gate

report = run_suite(load_cases("evals/golden.yaml"), my_system)
print(report.summary())  # pass rate, 95% CI, per-segment rates, failures
assert gate(report, min_pass_rate=0.8).ok
```

```bash
dsn-quiz validate quizzes/                         # schema + duplicate checks
dsn-quiz draw quizzes/ --week 3 --seed 2027        # two attempts -> exports/*.json for Google Forms
dsn-quiz export quizzes/ --format gift > m01.gift  # Moodle-class import
dsn-eval gate results.jsonl --min-pass-rate 0.8    # CI gate on recorded results
```

See [`examples/`](examples/) for a `models.yaml`, eval cases and practice quiz items. Point `dsn-quiz` at quiz files only: `dsn-quiz validate examples/` fails, because that folder also holds the eval cases and model config.

`dsn-eval gate` reads one JSON object per line, each with an `id`, a `passed` (true or false) and an optional `segment`, for example `{"id": "refund-policy-en", "passed": true, "segment": "en"}`. It exits with code 1 when the gate fails, so a CI step using it fails too.

Each eval case in a YAML file has an `id`, an `input`, optional `segment` and `tags`, and `checks` drawn from `contains`, `not_contains`, `regex`, `max_chars` and `json_keys`. An unknown check name or a duplicate `id` is an error when the file loads.

## Building weekly quiz forms

For course staff; learners take these quizzes on the learning platform.

1. In the private `instructor-solutions` repo, run `dsn-quiz draw` for the week.
2. Upload the two JSON files to Google Drive.
3. Run `buildQuizFromDriveFile(fileId, gradebookSheetId)` from [`apps_script/build_forms.gs`](apps_script/build_forms.gs) once per file.
4. Link both forms from the week's lesson on the learning platform (learn.sanjaynegi.in → COURSES). The gradebook sheet keeps the better attempt.

## What's next
- `tracing` (OpenTelemetry setup) — before M06
- `replay` (traffic replay with recorded model responses) — before M03
- Practice fault packs — from M03 ([`faultpacks/`](faultpacks/README.md))

## Development

```bash
uv venv && uv pip install -e ".[dev]"
uv run ruff check . && uv run ruff format --check . && uv run pytest
```

`uv run` uses the virtual environment uv just made; without it, `ruff` and `pytest` only work after you activate it (`. .venv/bin/activate`). This is what CI runs on every pull request, on Python 3.11 and 3.13.

Releases are tagged `vX.Y.Z`. Labs pin a tag, and each cohort's repos are tagged `cohort-YYYY-NN`, so changes on `main` never break a running cohort.

## If you're stuck

| Symptom | Fix |
|---|---|
| `uv: command not found` | Install uv ([docs.astral.sh/uv](https://docs.astral.sh/uv/)) or use the `pip install` line under [Install](#install). |
| Install fails with a git or authentication error | The package installs straight from GitHub, so `git` must be installed and github.com reachable. This repo is public: no token is needed. |
| `ConfigError: ... uses a moving alias` | Your `models.yaml` names a model ending in `latest`. Pin a dated model ID from your provider's model list. |
| `ConfigError: ... has temperature` | Course labs allow temperatures from 0.0 to 1.0 only. |
| `ValueError: case ... uses unknown checks` | A check name in your eval YAML is misspelt; the allowed names are listed under [Quick start](#quick-start). |
| `INVALID: ... missing fields` from `dsn-quiz validate` | The path includes a file that isn't a quiz bank. Validate quiz files or a folder that holds only quiz files. |
| A selected profile is `local` when you expected `hosted` | `COURSE_API_KEY` (or whatever `api_key_env` names) isn't set in the shell that runs your code. To force a profile, set `DSN_MODEL_PROFILE` to its name; if that profile needs a key that isn't set, you get a `ConfigError` instead of a silent fallback. |

Still stuck: the course-wide [troubleshooting page](https://github.com/deep-skills-network/course-hub/blob/main/setup/troubleshooting.md) covers setup problems shared by every repo.

---

## About the mentor

**Sanjay Negi** brings 22+ years of industry experience and helps experienced software engineers and technology leaders transition into high-value AI roles, including **AI Engineer**, **Forward Deployed Engineer** and **GenAI Architect**. He has trained more than 1,100 experienced engineers.

<p align="center">
  <img src="https://raw.githubusercontent.com/deep-skills-network/course-hub/main/assets/brand/skillupwithsanjay.png" alt="SkillUp with Sanjay logo" width="60">
</p>

<p align="center"><strong>#SkillUpWithSanjay</strong></p>

<p align="center">
  <a href="https://sanjaynegi.in/programs/" target="_blank" rel="noopener noreferrer"><strong>Join the program</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://learn.sanjaynegi.in/l/adff39aacd" target="_blank" rel="noopener noreferrer">Free bootcamps</a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.sanjaynegi.in" target="_blank" rel="noopener noreferrer">Website</a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/sanjay-negi-ai/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
</p>
