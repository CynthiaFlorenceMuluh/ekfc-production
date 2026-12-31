# ekfc-production

## What must never be committed

This repository is public. Treat every commit as visible to anyone.

Never commit:

- Secrets, passwords, tokens, or API keys
- `.env` files or any `.env.*` variant (only `.env.example` with placeholders is allowed)
- Firebase service-account keys or Admin SDK JSON files
- Other credential files such as `.pem`, `.key`, `.p12`, or `credentials.json`
- Real business data or staff data, including spreadsheets and data exports

Copy `.env.example` to `.env` for local Firebase web config. Keep real values only in `.env`. Service-account keys must never go in the repo or in the frontend.

If a secret is accidentally committed:

1. Rotate it first. Revoke or replace the leaked key, password, or token immediately.
2. Then remove it from git history. Deleting it in a later commit is not enough, because the old value stays in history.

The secret-scan GitHub Action fails a push or pull request when Gitleaks finds a secret.
