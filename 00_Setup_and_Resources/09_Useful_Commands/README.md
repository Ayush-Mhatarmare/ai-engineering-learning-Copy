# Useful Commands Reference

A practical command reference for managing the AI Engineering Workspace on Windows.

**Operating System:** Windows 11
**Shell:** PowerShell
**Python Manager:** Anaconda / Conda
**Last updated:** 2026-12-14

---

## 1. Windows and PowerShell Commands

### Check Current Location

```powershell
Get-Location
```

### List Files and Folders

```powershell
Get-ChildItem
```

### Change Directory

```powershell
cd "C:\AI_ENGINEERING_WORKSPACE"
```

### Go to Parent Directory

```powershell
cd ..
```

### Create a Folder

```powershell
New-Item -ItemType Directory -Path "FolderName"
```

### Create a File

```powershell
New-Item -ItemType File -Path "README.md"
```

### Check Whether a Path Exists

```powershell
Test-Path "C:\AI_ENGINEERING_WORKSPACE"
```

### Display a File

```powershell
Get-Content "README.md"
```

### Find a Command

```powershell
Get-Command python -All
Get-Command conda -All
Get-Command git -All
```

### Clear the Terminal

```powershell
Clear-Host
```

---

## 2. Python Commands

**Important:** In the current PowerShell setup, bare `python` may not resolve unless a Conda environment is activated. Use `conda run` when you want to target an environment explicitly.

### Check Python Version

```powershell
python --version
```

Or:

```powershell
conda run -n DATASCIENCE python --version
```

### Check Python Executable

```powershell
python -c "import sys; print(sys.executable)"
```

### Check Python Installation Details

```powershell
python -m sysconfig
```

### Run a Python File

```powershell
python filename.py
```

### Run Python Interactively

```powershell
python
```

### Exit Python Interpreter

```python
exit()
```

### Check pip Version

```powershell
python -m pip --version
```

### List Installed Packages

```powershell
python -m pip list
```

### Inspect a Package

```powershell
python -m pip show numpy
```

### Check Package Dependency Compatibility

```powershell
python -m pip check
```

### Install a Package

```powershell
python -m pip install package_name
```

### Upgrade a Package

```powershell
python -m pip install --upgrade package_name
```

### Export pip Dependencies

```powershell
python -m pip freeze > requirements.txt
```

This exports Python packages visible to pip. It does not capture every Conda-level dependency.

### Install pip Dependencies from a File

```powershell
python -m pip install -r requirements.txt
```

### Run Python Without Activating an Environment

```powershell
conda run -n DATASCIENCE python filename.py
```

---

## 3. Conda Commands

### Check Conda Version

```powershell
conda --version
```

### List Environments

```powershell
conda env list
```

### Activate an Environment

```powershell
conda activate DATASCIENCE
```

### Deactivate an Environment

```powershell
conda deactivate
```

### Create an Environment

```powershell
conda create -n ENVIRONMENT_NAME python=3.12
```

### Install a Package

```powershell
conda install package_name
```

### Remove an Environment

```powershell
conda env remove -n ENVIRONMENT_NAME
```

**Warning:** Removing an environment deletes its installed packages and environment configuration. Verify the environment name before running this command.

### Export a Complete Conda Environment

```powershell
conda env export > environment.yml
```

### Export Environment Without Build-Specific Details

```powershell
conda env export --no-builds > environment.yml
```

### Export Only Explicitly Requested Conda Packages

```powershell
conda env export --from-history > environment.yml
```

### Create an Environment from a YAML File

```powershell
conda env create -f environment.yml
```

### Update an Environment from a YAML File

```powershell
conda env update -f environment.yml --prune
```

**Warning:** `--prune` removes packages not specified in the environment file. Review the file before using it.

### Run Without Activating an Environment

```powershell
conda run -n DATASCIENCE python --version
```

### List Packages in a Specific Environment

```powershell
conda run -n DATASCIENCE python -m pip list
```

### Check Python Version in Each Environment

```powershell
conda run -n DATASCIENCE python --version
conda run -n DEEP_LEARNING python --version
conda run -n GEN_AI_RAG python --version
conda run -n AGENTIC_AI python --version
conda run -n CREWAI python --version
```

### Display the Python Executable in an Environment

```powershell
conda run -n DATASCIENCE python -c "import sys; print(sys.executable)"
```

---

## 4. VS Code Commands

### Open VS Code in the Current Folder

```powershell
code .
```

### Open a Specific Folder

```powershell
code "C:\AI_ENGINEERING_WORKSPACE\01_LEARNING"
```

### Open a Specific File

```powershell
code "README.md"
```

### Open a New VS Code Window

```powershell
code -n .
```

### Check VS Code Version

```powershell
code --version
```

### List Installed Extensions

```powershell
code --list-extensions
```

### Open VS Code Settings JSON

```powershell
code "$env:APPDATA\Code\User\settings.json"
```

---

## 5. Git Commands

**Important:** Run Git commands inside the intended repository. Do not initialize Git in the workspace root or project parent folders.

### Check Git Version

```powershell
git --version
```

### Initialize a Repository

```powershell
git init
```

Only run this inside a folder that is intended to become an independent Git repository.

### Check Repository Status

```powershell
git status
```

### Add a Specific File

```powershell
git add README.md
```

### Add All Changes

```powershell
git add .
```

**Warning:** Check `git status` and the current directory before using `git add .`. It stages all eligible changes under the current repository.

### Commit Changes

```powershell
git commit -m "Your commit message"
```

### View Commit History

```powershell
git log --oneline
```

### List Branches

```powershell
git branch
```

### Create a Branch

```powershell
git branch branch-name
```

### Switch Branch

```powershell
git switch branch-name
```

### View Remote Repositories

```powershell
git remote -v
```

### Push to GitHub

For an initial upstream setup:

```powershell
git push -u origin main
```

For subsequent pushes when upstream tracking is already configured:

```powershell
git push
```

### Pull Changes

```powershell
git pull
```

### View Differences

```powershell
git diff
```

### View Staged Differences

```powershell
git diff --staged
```

### Check Current Branch

```powershell
git branch --show-current
```

---

## 6. PostgreSQL Commands

### PostgreSQL Client Path

```powershell
$pgPath = "C:\Program Files\PostgreSQL\18\bin"
```

### Check PostgreSQL Version

```powershell
& "$pgPath\psql.exe" --version
```

### Check PostgreSQL Service

```powershell
Get-Service postgresql-x64-18
```

### Connect to PostgreSQL

```powershell
& "$pgPath\psql.exe" -U postgres -h localhost -p 5432
```

**Note:** PostgreSQL authentication for the `postgres` user has not yet been successfully verified in this workspace.

### Connect to a Specific Database

```powershell
& "$pgPath\psql.exe" -U postgres -h localhost -p 5432 -d database_name
```

### Useful Commands Inside the PostgreSQL Interactive Client

```sql
\l
\c database_name
\dt
\d table_name
\du
\conninfo
\q
```

These are PostgreSQL `psql` commands, not ordinary PowerShell commands.

---

## 7. MySQL Commands

### MySQL Client Path

```powershell
$mysqlPath = "C:\Program Files\MySQL\MySQL Server 8.4\bin"
```

### Check MySQL Version

```powershell
& "$mysqlPath\mysql.exe" --version
```

### Check MySQL Service

```powershell
Get-Service MySQL84
```

### Connect to MySQL

```powershell
& "$mysqlPath\mysql.exe" -u root -p
```

The client prompts for the password. Password characters normally do not appear while typing.

### Useful SQL Commands Inside MySQL

```sql
SHOW DATABASES;
USE ai_learning;
SHOW TABLES;
DESCRIBE students;
SELECT * FROM students;
EXIT;
```

---

## 8. Jupyter Commands

Run Jupyter commands after activating the intended Conda environment.

### Launch JupyterLab

```powershell
jupyter lab
```

### Launch Classic Notebook

```powershell
jupyter notebook
```

### List Jupyter Kernels

```powershell
jupyter kernelspec list
```

### Register a Conda Environment as a Kernel

First activate the intended environment:

```powershell
conda activate DATASCIENCE
```

Then register it:

```powershell
python -m ipykernel install --user --name DATASCIENCE --display-name "Python (DATASCIENCE)"
```

Repeat with the appropriate environment name when registering other environments.

**Requirement:** `ipykernel` must be installed in the environment being registered.

---

## 9. Machine Learning and Deep Learning Commands

Run these commands in the environment containing the relevant libraries.

### Check PyTorch Version

```powershell
python -c "import torch; print(torch.__version__)"
```

### Check CUDA Availability

```powershell
python -c "import torch; print(torch.cuda.is_available())"
```

### Check GPU Name

```powershell
python -c "import torch; print(torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'GPU not available')"
```

### Check NVIDIA GPU Status

```powershell
nvidia-smi
```

### Check NumPy and Pandas Versions

```powershell
python -c "import numpy, pandas; print('NumPy:', numpy.__version__); print('Pandas:', pandas.__version__)"
```

### Verify the Configured Deep Learning Environment

The following commands target the `DEEP_LEARNING` environment:

```powershell
conda run -n DEEP_LEARNING python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA available:', torch.cuda.is_available()); print('CUDA version:', torch.version.cuda); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not available')"
```

The RTX 2050 CUDA detection was verified in this environment.

---

## 10. FastAPI and Streamlit Commands

Run these commands after activating the Conda environment containing the required application packages.

### Run FastAPI

```powershell
python -m uvicorn filename:app --reload
```

Replace `filename` with the Python module name without `.py`, and `app` with the actual FastAPI application variable.

Example:

```powershell
python -m uvicorn fastapi_example:app --reload
```

### Run FastAPI on a Specific Port

```powershell
python -m uvicorn filename:app --reload --port 8000
```

### Run Streamlit

```powershell
python -m streamlit run app.py
```

### Stop a Running Application

Press:

```text
Ctrl + C
```

---

## 11. Workspace Navigation Commands

### Go to Workspace Root

```powershell
cd "C:\AI_ENGINEERING_WORKSPACE"
```

### Go to Learning Folder

```powershell
cd "C:\AI_ENGINEERING_WORKSPACE\01_LEARNING"
```

### Go to Projects Folder

```powershell
cd "C:\AI_ENGINEERING_WORKSPACE\02_PROJECTS"
```

### Go to Personal Practice Folder

```powershell
cd "C:\AI_ENGINEERING_WORKSPACE\03_PERSONAL_PRACTICE"
```

### Go to Separate Personal Workspace

```powershell
cd "C:\PERSONAL_WORKSPACE"
```

### Open Workspace in VS Code

```powershell
code "C:\AI_ENGINEERING_WORKSPACE"
```

---

## 12. Important Safety Practices

1. Check the current directory before running commands.
2. Activate the correct Conda environment before installing packages.
3. Use `python -m pip` instead of an ambiguous standalone `pip` command.
4. Never expose passwords, API keys, or tokens.
5. Avoid deleting Conda environments without checking their contents.
6. Run Git commands only inside the intended repository.
7. Check `git status` before staging and committing changes.
8. Verify installations after completion.
9. Do not run administrator commands unless necessary.
10. Review destructive commands before executing them.
11. Back up important files before modifying configuration.
12. Keep project dependencies isolated.
13. Do not assume that a successful package installation proves an application works.
14. Verify the active Python interpreter before executing important scripts.

---

## 13. Related Documentation

- `01_System_Information/README.md`
- `02_Python_and_Conda/README.md`
- `03_IDE_and_Editors/README.md`
- `04_Git_and_GitHub/README.md`
- `05_Databases/README.md`
- `06_AI_and_ML_Libraries/README.md`
- `07_Installation_Records/README.md`
- `08_Troubleshooting/README.md`
- `10_Documentation_and_Links/README.md`

---

**Document location:** `00_Setup_and_Resources/09_Useful_Commands/README.md`
