# F.I.S.H. Ultimate Storyboard

This repository is a static storyboard site.

## Run locally

### Requirements
- Python 3 (for a simple local HTTP server)

### Start the site
From the repository root:

```bash
python3 -m http.server 8000
```

Then open:
- http://127.0.0.1:8000/index.html

## Quick execution check (CI/local)

Run this from the repository root to verify the site serves successfully:

```bash
python3 -m http.server 8000 >/tmp/fish_http.log 2>&1 &
SERVER_PID=$!
trap 'kill $SERVER_PID' EXIT
sleep 2
curl -fsS http://127.0.0.1:8000/index.html >/dev/null
```

A successful `curl` exit code confirms the primary execution path is working.

## Environment variables

No environment variables are required.
