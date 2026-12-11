# DevSecOps 10-minute live demo
# read me

## What this demonstrates
1. A pull request triggers GitHub Actions.
2. CodeQL analyzes Python code and Gitleaks detects a deliberately fake training token in `demo-config.env`.
3. Trivy scans the repository filesystem and a built container image.
4. The release-gate job runs only after all required checks pass, and only for non-PR events.

> Safety: `demo-config.env` contains a synthetic marker value, not a real API key. Never paste real credentials into a demo repository.

## Before the webinar (one-time setup)
1. Create a new, private GitHub repository.
2. Upload these files and commit them to the default branch.
3. Ensure GitHub Actions is enabled.
4. Open a pull request from a demo branch, or use **Actions → DevSecOps 10-minute demo → Run workflow**.
5. Keep the Actions run page open before sharing your screen.

## 10-minute presenter runbook
- 0:00–1:00 — Show repository structure and workflow trigger.
- 1:00–3:00 — Open the `codeql` and `secret-scan` jobs. Gitleaks should flag the fake `DEMO_API_TOKEN`.
- 3:00–5:00 — Open `filesystem-scan` and `container-scan`; explain HIGH/CRITICAL findings and fixed-version context.
- 5:00–7:00 — Remediate: delete `demo-config.env` and keep it ignored by `.gitignore`.
- 7:00–9:00 — Commit and push. Re-run the workflow. Gitleaks should pass once the fake token is absent from the current working tree.
- 9:00–10:00 — Explain that the release-gate job is conditional on all required checks passing.

## Remediation commands
```bash
git rm demo-config.env
git add .gitignore
git commit -m "Remove demo token and ignore local config"
git push
```

## Run the app locally (optional)
```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Open http://localhost:8080/ and http://localhost:8080/health.

## Important notes
- The filesystem scan is informational (`exit-code: 0`) so the audience can see findings without blocking the entire demo.
- The container scan is configured to fail on HIGH/CRITICAL vulnerabilities when Trivy reports them. If the base image has no matching findings, explain that a clean scan is also a valid outcome.
- This teaching workflow builds locally on the GitHub runner; it does not push to Azure Container Registry or deploy to AKS. That avoids requiring cloud credentials during a short webinar. You can add ACR/AKS deployment after the demo using your organization's approved authentication and release controls.
