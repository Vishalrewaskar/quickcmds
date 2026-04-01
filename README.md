# Setup Guide

## Git Commands

```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/username/repo-name.git
git push -u origin main
```

**Check status:** `git status`  
**Remove git:** `rmdir /s /q .git`

## Conda Setup

```bash
conda create -p venv python==3.10 -y
conda activate venv/
pip install -r requirements.txt
```

## UV Package Manager

```bash
uv init
uv venv
.venv\Scripts\activate
uv add openai langchain networkx pandas fastapi uvicorn
uv pip install -r requirements.txt
```
