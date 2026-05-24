# Sanitization Report

**Source:** `C:\Users\anand\Downloads\agentic_sdlc_assistant-master(1)`
**Destination:** `C:\Users\anand\Downloads\_clean_uploads\agentic_sdlc_assistant-master(1)`

## Summary

- 93 files copied
- 0 files deleted
- 5 files had patterns scrubbed
- 0 files kept with suspicious names (manual review recommended)

## Scrubbed inline


### `agentic_sdlc_assistant-master\.env.example`

- [EMAIL] `your_email@your-org.com`
- [ENV_STYLE_SECRET] `JIRA_API_TOKEN=your_jira_api_token`
- [ENV_STYLE_SECRET] `GITHUB_PERSONAL_ACCESS_TOKEN=ghp_your_token_here`

### `agentic_sdlc_assistant-master\github_project_and_confluence_setup_guide.md`

- [EMAIL] `your@email.com`
- [ENV_STYLE_SECRET] `JIRA_API_TOKEN=your-jira-api-token`
- [ENV_STYLE_SECRET] `GITHUB_PERSONAL_ACCESS_TOKEN=ghp_your_token_here`
- [ENV_STYLE_SECRET] `METRICS_API_KEY=mysecretkey123`

### `agentic_sdlc_assistant-master\README.md`

- [EMAIL] `you@company.com`
- [ENV_STYLE_SECRET] `OPENAI_API_KEY=sk-...`
- [ENV_STYLE_SECRET] `JIRA_API_TOKEN=your_jira_api_token`
- [ENV_STYLE_SECRET] `GITHUB_PERSONAL_ACCESS_TOKEN=ghp_...`
- [ENV_STYLE_SECRET] `METRICS_API_KEY=your-secret-key`

### `agentic_sdlc_assistant-master\tests\unit\test_sanitizer.py`

- [EMAIL] `a@x.com`
- [EMAIL] `b@y.org`
- [EMAIL] `admin@corp.io`

### `agentic_sdlc_assistant-master\utils\sanitizer.py`

- [EMAIL] `user@domain.tld`

## Next step

```bash
python _github_sanitizer.py scan "C:\Users\anand\Downloads\_clean_uploads\agentic_sdlc_assistant-master(1)" --strict
```

Must return `OK — 0 findings` before any push.
