# Job Application Agent

[![Tests](https://github.com/kelvinvaddoriya/job-application-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/kelvinvaddoriya/job-application-agent/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Prompts, scripts and portal knowledge that let a coding agent (built for
[Claude Code](https://claude.com/claude-code)) run job applications end to end: search, evaluate,
prepare documents, apply, verify and log. It works one job at a time and stops whenever it needs a
human.

## Requirements

- Python 3.10+
- A coding agent with shell access
- A browser harness connected to Chrome over CDP (Apply step only; not included — see
  [scripts/README.md](scripts/README.md))
- Optional: `xelatex` for tailored LaTeX CVs and cover letters
- Optional: a [Firecrawl](https://firecrawl.dev) API key (`FIRECRAWL_API_KEY`) to save postings from
  JavaScript-rendered career pages

## Installation

```bash
git clone https://github.com/kelvinvaddoriya/job-application-agent.git
cd job-application-agent
pip install -r requirements.txt
python scripts/setup_hooks.py
export JOBAGENT_EMAIL="you@example.com"   # the one mailbox you apply from
```

Then fill in `application/resume.md`, put your CV in `application/CV/primary/` and supporting
documents in `Other Docs/`.

## Usage

Start your agent in the repository and run a batch in two phases, clearing context between them:

```text
> Run Phase A: search and evaluate a batch of 20 jobs.
> Run Phase B: apply to the queue, 10 at a time.
```

Check progress with the tracker:

```bash
python scripts/tracker.py queue
python scripts/tracker.py stats
```

Search criteria, scoring and cover-letter style are configured in `prompts/`.

## Responsible use

You are responsible for every application sent in your name. Apply only to roles you would accept,
keep `resume.md` truthful, and respect the terms of the sites you use. The agent never enters
passwords, creates accounts or solves CAPTCHAs.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security issues: [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
