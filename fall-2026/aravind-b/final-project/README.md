# Capstone Final Project: CodeSentinel, and how often it is right

Student: aravind-b
Course and term: INFO 7375, Fall 2026
Problem and intended audience: A security scanner prints findings with a CWE, an OWASP category and a fix, and gives a developer no way to tell how often they are right. For developers and security leads deciding whether to trust a scanner's output.

## Links

- Repository: https://github.com/AravindB98/CodeSentinel-v3 (private; `nikbearbrown` invited as a collaborator with read access)
- Pull requests (merged with merge commits): https://github.com/AravindB98/CodeSentinel-v3/pulls?q=is%3Apr+is%3Amerged
- Final commit hash: `a3dc66be7e456b089ea602525ca3b331fc86bdc0`
- Portfolio piece: https://aravindb98.github.io/codesentinelv3-website/#case-study
- Explainer video: https://aravindb98.github.io/codesentinelv3-website/#video (also `docs/video/CodeSentinel_Explainer.mp4` in the repository)

## Predict

`PREDICTIONS.md` in the repository: fifteen predictions, each written before its run. Fourteen are closed with what happened; one is still open.

## Build It

A code security scanner (line rules for several languages; the measured part is Python) with line rules and a data-flow check that follows web-request data to dangerous calls, labelling each finding with a CWE and an OWASP Top 10:2025 category; an optional second opinion from a local open-weights model that needs no key and no account; a validation harness with five phase gates that scores the scanner on the OWASP Benchmark for Python against Bandit and Semgrep, alone and combined; and a folder of labelled test cases anyone can extend. Sources and licenses are in `SOURCES.md` and `CONTRIBUTIONS.md`.

## Use It

From a fresh clone: `pip install -e ".[dev]"`, `codesentinel scan examples/demo --exit-zero`, `python -m pytest`, then `pip install bandit semgrep`, `python scripts/reproduce.py` and `codesentinel cases cases --expect reports/cases/latest.json`. To add a test, copy `cases/TEMPLATE.py`, edit it, and run `codesentinel cases cases`. No API key and no model. Inputs are a public synthetic benchmark, public rule tests, six public library releases, one public intentionally vulnerable application and synthetic fixtures. Actual outputs are in `reports/` and `reports/transcripts/`.

## Ship It

`README.md`, `SUBMISSION.md`, `ATTESTATION.md`, `reports/HONEST_RUN.md`, `docs/MATH.md`, `recipes/codesentinel-validate.md` and its card, `RUN_LOG.md`, `CONTRIBUTIONS.md`, `FRICTIONAL.md`, `docs/CASE_STUDY.md`, `cases/`.

## Verify

`VERIFICATION.md`, the test suite and README section 3.9. Bounded conclusion: the scanner was measured on three sets of tests and the three disagree. On held-out files of the benchmark it was built on, it catches every vulnerable file. On hand-written cases it gets some wrong, and Bandit or Semgrep catch several it misses. On rule tests written by other people for another tool, it first flagged far fewer vulnerable statements than Bandit; after new rules written from one half of that suite, it still flags fewer than Bandit on the other half, and fewer statements marked safe. Combining the three tools helps where they miss different things and adds false alarms everywhere. Unresolved: accuracy on real code is unknown, the case labels are an AI assistant's judgment until the owner has read them, data flow is followed for one framework only, and the three AI agents were compared on a handful of cases with one small local model, which supports no general claim. Handoff status: see the signature in `ATTESTATION.md`.
