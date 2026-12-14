# Python and Conda Environment Configuration

## 1. Anaconda Installation

| Property | Value |
|---|---|
| Distribution | Anaconda |
| Installation Directory | `C:\Users\ayush\anaconda3` |
| Conda Version | 26.5.3 |
| Package Manager | Conda |
| Shell | Windows PowerShell |

## 2. Conda Command Configuration

PowerShell resolves `conda` through an alias:

`conda -> Invoke-Conda`

The command `where.exe conda` does not locate a standalone Conda executable.

Conda is accessible through PowerShell, and `conda info --base` confirms the installation directory.

## 3. Installed Conda Environments

| Environment | Python Version | Purpose |
|---|---|---|
| `base` | 3.14.6 | Base Anaconda environment |
| `DATASCIENCE` | 3.13.18 | Data Science and Machine Learning |
| `DEEP_LEARNING` | 3.12.16 | Deep Learning |
| `GEN_AI_RAG` | 3.12.16 | Generative AI and RAG |
| `AGENTIC_AI` | 3.12.16 | Agentic AI development |
| `CREWAI` | 3.12.16 | CrewAI development |

## 4. Python Executable Paths

### Base

`C:\Users\ayush\anaconda3\python.exe`

### DATASCIENCE

`C:\Users\ayush\anaconda3\envs\DATASCIENCE\python.exe`

### DEEP_LEARNING

`C:\Users\ayush\anaconda3\envs\DEEP_LEARNING\python.exe`

### GEN_AI_RAG

`C:\Users\ayush\anaconda3\envs\GEN_AI_RAG\python.exe`

### AGENTIC_AI

`C:\Users\ayush\anaconda3\envs\AGENTIC_AI\python.exe`

### CREWAI

`C:\Users\ayush\anaconda3\envs\CREWAI\python.exe`

## 5. Environment Verification

All six environments successfully executed Python.

Verification commands:

```powershell
conda --version
conda info --base
conda env list
```

Python version and executable verification:

```powershell
conda run -n DATASCIENCE python -c "import sys; print(sys.version); print(sys.executable)"
```

Replace `DATASCIENCE` with another environment name to inspect it.

## 6. Environment Activation

Activate an environment:

```powershell
conda activate DATASCIENCE
```

Verify Python:

```powershell
python --version
```

Verify the executable:

```powershell
python -c "import sys; print(sys.executable)"
```

Deactivate the environment:

```powershell
conda deactivate
```

## 7. Python Command Availability

In the tested PowerShell session, the `python` command was not recognized before activating a Conda environment.

However, Python executed successfully through Conda:

```powershell
conda run -n DATASCIENCE python --version
```

No global PATH changes have been made as part of this verification.

## 8. Documentation Notes

- Conda environments are independently maintained.
- Each environment has its own Python executable.
- Environment-specific dependencies should be installed in the appropriate environment.
- Avoid installing all AI/ML libraries into the base environment.
- Verify package compatibility before upgrading Python or major dependencies.

Last verified: 2026-12-14
