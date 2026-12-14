
# Troubleshooting Records

This document maintains a structured record of technical issues encountered while setting up, configuring, and using the AI Engineering Workspace.

**Operating System:** Windows 11
**Last updated:** 2026-12-14

---

## 1. Purpose

Record technical problems in a structured way so they can be diagnosed, resolved, and prevented efficiently.

Each troubleshooting record should include:

- Issue description.
- Date and affected environment.
- Exact error message.
- Root cause, if identified.
- Investigation steps.
- Resolution or workaround.
- Verification result.
- Current status.

This document records actual issues and their investigation history. Do not record an issue as resolved unless its solution has been verified.

---

## 2. Python and Conda Issues

### Issue 1: Python Command Not Found

**Problem:** Running `python` in PowerShell without activating a Conda environment did not resolve to the expected Python interpreter in the tested session.

**Environment:** Windows PowerShell / Anaconda

**Observed behavior:**

- Bare `python` command did not resolve in the tested session.
- `conda run -n ENVIRONMENT_NAME python ...` worked.
- Conda environments and their Python executables were verified.

**Workaround:**

Run Python through Conda:

```powershell
conda run -n DATASCIENCE python --version
```

Alternatively, activate the intended environment first:

```powershell
conda activate DATASCIENCE
python --version
```

**Status:** Workaround verified. Global Python command resolution has not been changed.

---

### Issue 2: Conda Not Found by where.exe

**Problem:** `where.exe conda` did not find the Conda executable.

**Observed behavior:**

- `Get-Command conda -All` showed a PowerShell alias named `Invoke-Conda`.
- Conda commands worked in the configured PowerShell session.
- The PowerShell integration provides Conda command functionality.

**Investigation:**

`where.exe` searches for executable files using Windows command lookup rules. A PowerShell alias or function is not necessarily discoverable through `where.exe`.

**Workaround:**

Use Conda directly in the configured PowerShell session.

Check command resolution:

```powershell
Get-Command conda -All
```

**Status:** Conda functionality verified in PowerShell.

---

### Issue 3: Python Input and Conversion Errors

**Problems encountered during practice:**

- `EOFError` when `input()` was called without supplied input.
- `ValueError` when converting space-separated input into a single integer.
- Incorrect handling of whitespace-separated numbers.

**Example:**

Incorrect:

```python
a = int(input())
```

When input is:

```text
13 17
```

The input contains two values, so converting the complete string into one integer raises `ValueError`.

Correct:

```python
a, b = map(int, input().split())
```

For multiple values:

```python
numbers = list(map(int, input().split()))
```

**Status:** Solutions demonstrated during Python practice.

---

## 3. VS Code Issues

### Issue 1: PowerShell Shell Integration Check

**Problem:** Running the VS Code shell integration location command with `powershell` returned an invalid shell type message.

**Observed behavior:**

- The command did not provide a valid shell integration path.
- The result did not establish that the integrated terminal itself was broken.
- PowerShell remained the configured VS Code terminal.

**Investigation result:** No confirmed functional failure.

**Resolution:** No configuration change made.

**Status:** Inconclusive diagnostic. Investigate further only if an actual terminal issue occurs.

---

## 4. Git and GitHub Issues

### Current Setup

- Git installed and version verified.
- GitHub remote repository configured.
- Learning repository initialized.
- Initial commit successfully pushed to GitHub.
- Main branch configured as `main`.

**Known unresolved issues:** None currently recorded.

### Future Issues to Record

- Authentication failures.
- Merge conflicts.
- Push rejections.
- Incorrect remote URLs.
- Branch management errors.
- Accidental commits.
- Incorrect `.gitignore` configuration.

**Status:** No unresolved Git or GitHub issue currently recorded.

---

## 5. PostgreSQL Issues

### Issue 1: Password Authentication Failed

**Problem:** PostgreSQL login attempts using the `postgres` user failed.

**Observed errors:**

```text
password authentication failed for user "postgres"
```

And:

```text
fe_sendauth: no password supplied
```

**Environment:**

- PostgreSQL 18.7
- Installation directory: `C:\Program Files\PostgreSQL\18`
- Executable: `C:\Program Files\PostgreSQL\18\bin\psql.exe`
- Windows service: `postgresql-x64-18`
- Port: 5432

**Investigation:**

- PostgreSQL Windows service was running.
- Local authentication configuration uses SCRAM password authentication.
- Login was not successfully verified.
- The password issue remains unresolved.

**Resolution:** Pending further diagnosis.

**Safety precautions:**

- Do not reset credentials without understanding the consequences.
- Do not weaken authentication settings.
- Do not modify `pg_hba.conf` without a clear diagnostic reason.
- Never expose database passwords in logs or documentation.

**Status:** Unresolved.

---

## 6. MySQL Issues

### Current Setup

- MySQL 8.4.13 installed.
- Windows service `MySQL84` running.
- Root login successfully tested.
- `ai_learning` database created.
- `students` table created.

**Known unresolved issues:** None currently recorded.

**Status:** Installation, service, and root login verified.

---

## 7. Machine Learning and GPU Issues

### GPU Detection

**Hardware:** NVIDIA GeForce RTX 2050

**Tested environment:** `DEEP_LEARNING`

**Verification result:**

```text
PyTorch: 2.15.0+cu132
CUDA available: True
CUDA version: 13.2
GPU: NVIDIA GeForce RTX 2050
```

**Status:** GPU detection verified successfully in the DEEP_LEARNING environment.

**Important:** This verification does not establish GPU availability in every other Conda environment.

---

## 8. AI and ML Library Issues

### Package Inventory

Package inventories have been collected for:

- DATASCIENCE
- DEEP_LEARNING
- GEN_AI_RAG
- AGENTIC_AI
- CREWAI

Refer to:

`06_AI_and_ML_Libraries/README.md`

**Important verification distinction:**

Package installation does not guarantee:

- Successful Python imports.
- Dependency compatibility.
- Successful model execution.
- Working API credentials.
- External service availability.
- GPU compatibility.
- Complete application functionality.

Record actual import, runtime, API, dependency, and integration failures in this document.

---

## 9. Troubleshooting Log Template

Use this format for every new issue.

### Issue: [Short title]

**Issue ID:** ISSUE-YYYY-MM-DD-001

**Date:** YYYY-MM-DD

**Priority:** Low / Medium / High / Critical

**Category:** Python / Conda / VS Code / Git / Database / AI / ML / Other

**Environment:** [Environment or software]

**Problem description:**

[Explain what happened.]

**Error message:**

```text
Paste the exact error message here.
```

**Investigation:**

[Record diagnostic commands and observations.]

**Root cause:**

[Record the confirmed cause, or write Unknown.]

**Resolution:**

[Record the steps that solved the problem.]

**Verification:**

[Record the command or test used to confirm the fix.]

**Status:** Resolved / Unresolved / Workaround

---

## 10. Troubleshooting Best Practices

1. Read the complete error message.
2. Identify the active Conda environment.
3. Check the Python and package versions.
4. Reproduce the issue before changing configuration.
5. Search official documentation for the error.
6. Make one change at a time.
7. Verify the result after each change.
8. Record the final solution and verification result.
9. Avoid reinstalling software without identifying the cause.
10. Back up important configuration files before modifying them.
11. Do not execute destructive commands without understanding their impact.
12. Never store passwords, API keys, tokens, or other secrets in this document.
13. Distinguish confirmed root causes from assumptions.
14. Keep unresolved issues visible until they are properly resolved.

---

## 11. Related Documentation

- `01_System_Information/README.md` — Hardware and Windows details.
- `02_Python_and_Conda/README.md` — Python and Conda configuration.
- `03_IDE_and_Editors/README.md` — VS Code and editor configuration.
- `04_Git_and_GitHub/README.md` — Git configuration.
- `05_Databases/README.md` — PostgreSQL and MySQL configuration.
- `06_AI_and_ML_Libraries/README.md` — AI/ML package inventory.
- `07_Installation_Records/README.md` — Software installation history.
- `09_Useful_Commands/README.md` — Useful commands.
- `10_Documentation_and_Links/README.md` — Official documentation links.

---

**Document owner:** AI Engineering Learning Workspace

**Document location:** `00_Setup_and_Resources/08_Troubleshooting/README.md`
