
# Software Installation Records

This document maintains a chronological record of software installations, upgrades, environment creation, and configuration changes in the AI Engineering Workspace.

**Operating System:** Windows 11
**Package Manager:** Anaconda / Conda
**Last updated:** 2026-12-14

---

## 1. Purpose

This document tracks:

- Software installation history.
- Installed software versions.
- Installation and upgrade dates.
- Conda environment creation.
- Important configuration changes.
- Installation issues and their resolutions.

This file records installation history. For current system configuration and package inventories, refer to the corresponding documents in `00_Setup_and_Resources`.

---

## 2. Python and Conda

### Anaconda

- Installation directory: `C:\Users\ayush\anaconda3`
- Conda version: 26.5.3
- Base Python version: 3.14.6

### Conda Environments

| Environment | Python Version | Purpose |
|---|---|---|
| DATASCIENCE | 3.13.18 | Data Science and Machine Learning |
| DEEP_LEARNING | 3.12.16 | Deep Learning |
| GEN_AI_RAG | 3.12.16 | Generative AI and RAG |
| AGENTIC_AI | 3.12.16 | Agentic AI |
| CREWAI | 3.12.16 | CrewAI development |

### Installation and Verification Record

- Anaconda: Existing installation verified.
- Conda: Version 26.5.3 verified.
- Conda environments: Five environments verified.
- Python executables: Verified for all five environments.
- Environment package inventories: Recorded separately in `06_AI_and_ML_Libraries`.

---

## 3. Code Editor and Development Tools

### Visual Studio Code

- Version: 1.150.0
- Architecture: 64-bit
- Installation path: `C:\Users\ayush\AppData\Local\Programs\Microsoft VS Code`

### Installed Extensions

- Python
- Pylance
- Python Debugger
- Python Environments
- Jupyter
- Jupyter Keymap
- Jupyter Renderers
- Jupyter Cell Tags
- Jupyter Slideshow
- Ruff
- Black Formatter
- GitHub Actions
- Google Antigravity

For exact extension IDs and versions, refer to `INSTALLED_TOOLS.md`.

### Configuration

- Default Python interpreter: DATASCIENCE environment.
- Integrated terminal: PowerShell.
- Conda startup configuration: `C:\Users\ayush\PowerShellProfile\conda-startup.ps1`

---

## 4. Git and GitHub

### Git

- Version: 2.56.1.windows.2
- Installation path: `C:\Program Files\Git\cmd\git.exe`

### GitHub

- Learning repository initialized and connected to GitHub.
- Remote repository: `https://github.com/Ayush-Mhatarmare/ai-engineering-learning-Copy.git`
- Default branch: `main`
- Initial commit successfully pushed.

### Repository Structure

- `01_LEARNING`: One Git repository.
- `02_PROJECTS`: Each individual project will have its own Git repository.
- `03_PERSONAL_PRACTICE`: Not connected to GitHub.
- `C:\PERSONAL_WORKSPACE`: Separate workspace, not connected to GitHub.

---

## 5. Database Software

### PostgreSQL

- Version: 18.7
- Installation path: `C:\Program Files\PostgreSQL\18`
- Windows service: `postgresql-x64-18`
- Service status: Running
- Port: 5432
- Authentication configuration: SCRAM password authentication configured.
- Login verification: Pending; password authentication has not succeeded.

### MySQL

- Version: 8.4.13
- Installation path: `C:\Program Files\MySQL\MySQL Server 8.4`
- Windows service: `MySQL84`
- Service status: Running
- Root login: Successfully tested.
- Database created: `ai_learning`
- Table created: `students`

---

## 6. Data Science and Machine Learning Libraries

The following libraries are recorded in the `DATASCIENCE` environment:

- NumPy
- Pandas
- SciPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- XGBoost
- CatBoost
- LightGBM
- MLflow
- FastAPI
- Flask
- JupyterLab

For exact versions, refer to:

`06_AI_and_ML_Libraries/README.md`

---

## 7. Deep Learning Libraries

The following tools are recorded in the `DEEP_LEARNING` environment:

- PyTorch
- Torchvision
- Hugging Face Datasets
- Hugging Face Hub
- Accelerate
- ONNX
- TensorBoard

### GPU Configuration

- NVIDIA GeForce RTX 2050 detected.
- PyTorch CUDA availability: True.
- CUDA version reported by PyTorch: 13.2.

GPU detection was successfully verified in the `DEEP_LEARNING` environment.

---

## 8. Generative AI and RAG Libraries

The following tools are recorded in the `GEN_AI_RAG` environment:

- LangChain
- LangGraph
- LlamaIndex
- OpenAI SDK
- ChromaDB
- FAISS CPU
- Qdrant Client
- Sentence Transformers
- Transformers
- Streamlit
- Gradio
- LangSmith

For exact versions, refer to:

`06_AI_and_ML_Libraries/README.md`

---

## 9. Agentic AI and CrewAI Libraries

### AGENTIC_AI

- LangChain
- LangGraph
- OpenAI Agents SDK
- Google ADK
- MCP
- DeepEval
- Ragas
- Promptfoo
- LanceDB
- Qdrant Client

### CREWAI

- CrewAI
- CrewAI CLI
- CrewAI Core
- MCP
- OpenAI SDK
- Instructor
- LanceDB
- Qdrant Client

For exact versions, refer to:

`06_AI_and_ML_Libraries/README.md`

---

## 10. Installation and Verification History

The following table records when the installation or configuration was documented and verified. The record date does not necessarily represent the original installation date.

| Record Date | Software / Component | Recorded Status |
|---|---|---|
| 2026-12-14 | Anaconda and Conda | Existing installation verified |
| 2026-12-14 | Five Conda environments | Verified |
| 2026-12-14 | VS Code | Version and configuration verified |
| 2026-12-14 | Git | Version and configuration verified |
| 2026-12-14 | PostgreSQL 18 | Service running; login pending |
| 2026-12-14 | MySQL 8.4 | Service and login verified |
| 2026-12-14 | PyTorch GPU | CUDA availability verified |
| 2026-12-14 | AI/ML package inventories | Recorded for five environments |

---

## 11. Future Installation Records

Add new entries whenever software is installed, upgraded, or removed.

Use this format:

| Date | Software | Previous Version | New Version | Environment | Status |
|---|---|---|---|---|---|
| YYYY-MM-DD | Software name | Version | Version | Environment | Verified / Pending |

For significant installations, record:

- Official download or documentation URL.
- Installation command.
- Installation directory.
- Version.
- Verification command and result.
- Errors and resolution.

---

## 12. Related Documentation

- `01_System_Information/README.md` — Hardware and Windows details.
- `02_Python_and_Conda/README.md` — Python and Conda configuration.
- `03_IDE_and_Editors/README.md` — VS Code and editor configuration.
- `04_Git_and_GitHub/README.md` — Git configuration.
- `05_Databases/README.md` — PostgreSQL and MySQL configuration.
- `06_AI_and_ML_Libraries/README.md` — Complete AI/ML package inventory.
- `08_Troubleshooting/README.md` — Troubleshooting records.
- `09_Useful_Commands/README.md` — Useful commands.
- `10_Documentation_and_Links/README.md` — Official documentation links.

---

**Document owner:** AI Engineering Learning Workspace

**Document location:** `00_Setup_and_Resources/07_Installation_Records/README.md`
