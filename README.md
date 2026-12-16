# Isolated quality assurance

A temporary software-development and testing harness. The application source, history, brand assets and commercial documentation remain in the original private repository. No deployments, production credentials, live database access or public build artifacts are configured here.

Only manually authorized private-source testing or a runner-readiness check is intended. Do not add application secrets, customer records or production data.

## Running private-source QA

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add an Actions secret named `CUSTOM_PLATFORM_READ_TOKEN`.
3. The secret must be a fine-grained GitHub token scoped only to `ShahriarDeep/custom-platform`, with **Contents: read-only** access. Do not use a broad personal token.
4. Open **Actions → Private Custom Platform QA → Run workflow** and run it manually. The workflow also runs automatically when the QA harness's `main` branch is updated.

The workflow checks out the fixed branch `feat/protected-owner-authority` from the private source repository and runs its existing CI checks. It does not deploy, publish artifacts, or write to the source repository. The token is passed only to the checkout action and is not printed.

Do not add production credentials, database secrets, customer data, or application source to this public QA repository.
