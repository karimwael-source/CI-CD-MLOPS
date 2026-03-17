# CI Pipeline Bug Fix Report

## Repository Link
https://github.com/MrFr0g-X/MlOps-CI_CD

## Objective
Fix and complete the GitHub Actions workflow to automate validation for the ML project.

## Original Issues Found in YAML
1. Invalid YAML indentation in the provided starter snippet under `on`, `push`, and `jobs`.
2. Missing checkout step (`actions/checkout`) which is required before accessing repository files.
3. Missing command under `Linter Check` step.
4. Trigger configuration needed to run on every `push` except `main`.
5. Missing artifact upload step for `README.md` named `project-doc`.

## Fixes Applied
1. Rewrote the workflow with valid YAML structure and indentation.
2. Added `Checkout Code` step using `actions/checkout@v4`.
3. Implemented linter execution with `flake8 .`.
4. Configured trigger:
   - `on.push.branches-ignore: [main]`
   - Removed `pull_request` to satisfy the exact requirement.
5. Added artifact upload step using `actions/upload-artifact@v4`:
   - `name: project-doc`
   - `path: README.md`

## Final Workflow Behavior
- Runs on every push to all branches except `main`.
- Uses Python 3.10.
- Installs dependencies from `requirements.txt`.
- Runs lint checks.
- Performs ML environment dry test (`torch` import).
- Uploads `README.md` as artifact `project-doc`.

## Evidence
- Actions success screenshot file in repository:
  - `Screenshot 2026-03-15 001628.png`
- Workflow file path:
  - `.github/workflows/ml-pipeline.yml`

## Notes
If your branch protection or grading policy requires green runs on a specific branch, push these changes to that target branch and capture the Actions tab screenshot after completion.
