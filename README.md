# SkillLens

**Find, explain and verify regressions between two versions of an AI skill, using only free, local models.**

> 🚧 **Work in progress.** The core pipeline, web interface, API and test suite work. Large-scale evaluation on real
> models is still being done, so there are no headline accuracy numbers yet (see [Status](#status-and-roadmap)).

---

## The problem

An AI "skill" (a prompt or instruction file) gets edited all the time. Each edit can quietly make some answers better
and others worse, and you usually only find out by accident. Existing eval tools tell you *that* a score dropped.
SkillLens also tells you **which edit caused it**, and **proves it** with a controlled experiment.

## What it does

Give it an old skill, a new skill, and test cases. SkillLens:

1. **Runs** both versions on every test case several times.
2. **Compares** pass rates, ignoring normal run-to-run noise.
3. **Finds the changes** between the two skills and numbers them (`c1`, `c2`, …).
4. **Asks a model** which change most likely caused the problem. Code rejects answers that don't match the text.
5. **Proves it:** puts back *only* the blamed change and re-runs the failing cases. If they recover, the cause is
   **confirmed**; if not, it is **rejected**.
6. **Backup search:** if nothing is confirmed, it tries putting back each change on its own.

```
old skill + new skill + test cases
        |
   [Runner]        run both versions k times on every case         plain code
        |
   [Comparator]    noise-aware pass-rate comparison                plain code + statistics
        |
   [Behavior]      how did the outputs change?                     plain code
        |
   [Investigator]  LLM: "which numbered change caused this?"       structured JSON, validated
        |
   [Verifier]      revert ONLY that change, re-run failures        controlled experiment
        |
   [Search]        leave-one-out fallback if nothing confirmed     no model guessing
        |
   report.md + report.json + events.jsonl
```

**Design rule:** plain code wherever possible, an LLM only where judgment is needed.

## What makes it different

- **Explains and verifies the cause**, not just "the score dropped".
- **Noise-aware:** every case runs several times; one random slip is not a regression.
- **The model can't just assert a cause:** it must quote the exact text it blames, and code checks the quote matches
  the change ids it named. A wrong guess is caught by the verifier.
- **No LLM judge:** answers are scored by rules (exact match, JSON fields, regex), so scoring is deterministic.
- **Fully local and free:** works with [Ollama](https://ollama.com); any OpenAI-compatible endpoint also works.
- **Measurable:** includes a benchmark harness that injects known bugs and measures detection and cause accuracy
  across four methods (single call, investigator only, full, and plain-code search only).

## Features

- Web interface with a live view of each pipeline stage
- AI-assisted test-case generation (the model writes messages; the expected answers come from the old skill's
  consistent answers, so a model never decides what is "correct")
- Command-line interface and HTTP API (API-key protected, background jobs)
- Run folders with everything needed to reproduce a run: report, event log, inputs, settings (API key never saved)
- On-disk response cache, retries with backoff, timeouts
- Optional [Langfuse](https://langfuse.com) tracing
- Demo mode with a built-in simulated model, so you can try the flow without installing a model
- Docker setup and a CI workflow
- 39 automated tests that run with a fake model (no Ollama needed)

## Quick start

Requires Python 3.10+ and, for real runs, [Ollama](https://ollama.com).

```powershell
# Windows PowerShell (use `python3 -m venv venv && source venv/bin/activate` on macOS/Linux)
py -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -q
```

### Try it with no model installed

```powershell
python -m skilllens serve
```

Open the address printed in the terminal, paste the one-time API key it shows, tick **Demo mode**, pick an example and
press **Compare the skills**. Demo mode uses a fake model that only understands the demo skills: it shows the flow,
**its results measure nothing about real models**.

### Run with a real local model

```powershell
ollama pull qwen2.5:7b-instruct
python -m skilllens serve          # untick Demo mode in the page
```

Or from the command line:

```powershell
python -m skilllens compare examples/sentiment_v1.md examples/sentiment_v2_rule_changed.md --cases examples/sentiment_cases.json
```

A run makes roughly `cases × repeats × 2` model calls, so expect a few minutes on a laptop. Responses are cached.
Use another model with `$env:SKILLLENS_MODEL = "<name from ollama list>"`.

## Using the web interface

1. Pick an example, or paste your own **old** and **new** skill.
2. Fill in **test cases**: a message and the answer it should produce. Or press **Generate test cases with AI** (give one
   example message so the AI copies the input format).
3. Press **Compare the skills** and watch the stages light up. The result lists which cases got worse, the changed lines,
   and the confirmed or rejected causes.

## Examples included

| example | what it shows |
|---|---|
| Sentiment Labeler (3 edited versions) | a simple skill: a changed rule, a removed format rule, and a harmless rewording that should be ignored |
| Support Ticket Router | 5 edits, 2 real bugs hidden among harmless changes |
| Refund Decider | 5 edits (swapped rule order, changed boundary) with 17 test cases whose answers were computed by a small program |

## Command line

```text
python -m skilllens compare OLD NEW --cases cases.json [--mode full] [--repeats 5] [--fail-on-regression]
python -m skilllens evaluate [--modes full search_only]     # benchmark of injected bugs
python -m skilllens serve                                   # web page + API
```

Modes: `single_call` (baseline), `investigator_only`, `full`, `search_only` (no LLM guessing).
`--fail-on-regression` exits with code 1, so it can gate a pull request in CI.

## API and Docker

```powershell
$env:SKILLLENS_API_KEY = "a-long-random-string"
python -m skilllens serve
```

`POST /investigate`, `POST /generate-cases`, `GET /runs/{id}`, `GET /runs/{id}/events`. Every call needs the
`X-API-Key` header, and the server refuses all requests if no key is configured.

```powershell
copy .env.example .env        # set SKILLLENS_API_KEY
docker compose up --build     # Ollama stays on your machine; only SkillLens runs in Docker
```

## Project structure

```
skilllens/
  models.py        data formats (Pydantic)            diffing.py     numbered changes, revert-and-rebuild
  config.py        settings                           behavior.py    "how did the outputs change" summary
  llm.py           client: timeout, retry, cache      structured.py  validate-and-retry for model JSON
  checks.py        rule-based scoring                 agents/        investigator.py, verifier.py
  runner.py        runs a skill on all cases          pipeline.py    the full flow and the four modes
  compare.py       noise-aware comparison             casegen.py     AI-proposed test inputs
  evaluate.py      benchmark harness                  api.py, cli.py, static/index.html
benchmarks/        injected-bug generator and demo cases
examples/          example skills and test cases
tests/             39 tests
```

## Status and roadmap

**Working now**
- [x] Full pipeline, four modes, report and event log
- [x] Web interface, CLI, API, Docker, CI workflow
- [x] AI-assisted test-case generation with safeguards
- [x] 39 passing tests (fake model)

**In progress**
- [ ] Larger injected-bug benchmark (target: 20–30 bugs across 2–3 skills) run on real local models
- [ ] Results table comparing the four methods (does the LLM investigator beat plain-code search?)
- [ ] Short technical report with the findings

**Ideas**
- [ ] Negative control in the verifier (also revert an unblamed change and show it fixes nothing)
- [ ] CrewAI adapter, compared against the plain-Python loop
- [ ] Local 7B vs a larger hosted model as the investigator
- [ ] Support for LLM-judged checks (with known caveats)

## Findings so far

A first run on a local `qwen2.5:7b-instruct` showed a real weakness: the investigator described the right edit in words
but named the wrong change ids, and the verifier correctly rejected it. This led to two safeguards, now in the code:
a **quote-grounding check** (the cause must quote text that really appears in the blamed change) and a
**leave-one-out search** that finds the cause without trusting the model. Deleting a rule is also a weak test bug for a
real model, which can fill the gap from its own knowledge, so the benchmark now favors bugs where the skill says the
wrong thing.

## Limitations

- Small local models are weaker investigators than large ones; this is to be measured, not assumed.
- Rule-based checks only cover answers you can check by rule.
- Generated test cases lock in whatever the old skill answers, so read the expected answers.
- With few repeats the statistics are weak; use more repeats for important decisions.
- Demo-mode results are not real results.

## Tech stack

Python · FastAPI · Pydantic · httpx · tenacity · pytest · Ollama (OpenAI-compatible API) · plain HTML/JS front end · Docker · GitHub Actions

## Author

Khushi Senghani

## License

To be added.
