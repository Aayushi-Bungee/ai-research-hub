# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AI Research Intelligence System — a research aggregation and intelligence platform built with a Python/Flask backend, SQLite database, and a vanilla HTML/CSS/JS frontend.

## Tech Stack

- **Backend:** Python + Flask
- **Frontend:** Vanilla HTML, CSS, JavaScript — never use jQuery or any JS framework
- **Database:** SQLite

## Commands

### Setup
```bash
pip install -r requirements.txt
```

### Development
```bash
flask run
python -m pytest
python -m pytest tests/test_<name>.py  # single test file
flask --app app lint                   # or: flake8 .
```

## Architecture

<!-- Fill in as the project grows: describe how Flask routes, DB models, and frontend pages connect -->

## Rules

See `.claude/rules/` for detailed rule files:
- `code-style.md` — frontend/backend constraints
- `design-system.md` — colors, font, CSS naming
- `git-workflow.md` — commit format
- `guardrails.md` — file safety and skill triggers