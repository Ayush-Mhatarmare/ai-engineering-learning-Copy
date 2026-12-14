# Setup and Resources

This directory contains the technical documentation for the AI Engineering Workspace.

It records the computer configuration, development tools, Python and Conda environments, Git and GitHub setup, databases, AI/ML libraries, installation history, troubleshooting records, useful commands, and official learning resources.

**Operating System:** Windows 11
**Python Manager:** Anaconda / Conda
**Last updated:** 2026-12-14

---

## 1. Purpose

The purpose of this directory is to maintain a reliable technical reference for the development environment.

It helps with:

- Understanding the system and hardware configuration.
- Managing Python installations and Conda environments.
- Tracking installed development tools and extensions.
- Maintaining Git and GitHub configuration records.
- Documenting database installations and configurations.
- Tracking AI, ML, GenAI, and Agentic AI libraries.
- Recording software installation and upgrade history.
- Diagnosing and resolving technical issues.
- Maintaining frequently used commands.
- Accessing official technical documentation.

---

## 2. Documentation Structure

| Folder | Purpose |
|---|---|
| [01_System_Information](01_System_Information/README.md) | Windows, hardware, CPU, RAM, GPU, and storage information |
| [02_Python_and_Conda](02_Python_and_Conda/README.md) | Anaconda, Python versions, and Conda environments |
| [03_IDE_and_Editors](03_IDE_and_Editors/README.md) | VS Code configuration and installed extensions |
| [04_Git_and_GitHub](04_Git_and_GitHub/README.md) | Git installation, configuration, and GitHub connection |
| [05_Databases](05_Databases/README.md) | PostgreSQL and MySQL configuration |
| [06_AI_and_ML_Libraries](06_AI_and_ML_Libraries/README.md) | Installed AI, ML, GenAI, and Agentic AI packages |
| [07_Installation_Records](07_Installation_Records/README.md) | Software installation and upgrade history |
| [08_Troubleshooting](08_Troubleshooting/README.md) | Technical issues, investigations, and resolutions |
| [09_Useful_Commands](09_Useful_Commands/README.md) | Common PowerShell, Python, Conda, Git, and database commands |
| [10_Documentation_and_Links](10_Documentation_and_Links/README.md) | Official documentation and learning resources |

---

## 3. Important Configuration Documents

The following documents provide quick access to the main configuration records.

| Document | Description |
|---|---|
| [01_System_Information](01_System_Information/README.md) | Verified computer and operating system specifications |
| [02_Python_and_Conda](02_Python_and_Conda/README.md) | Python installations and Conda environment configuration |
| [03_IDE_and_Editors](03_IDE_and_Editors/README.md) | Installed development tools and VS Code extensions |
| [04_Git_and_GitHub](04_Git_and_GitHub/README.md) | Git configuration and GitHub repository connection |
| [05_Databases](05_Databases/README.md) | PostgreSQL and MySQL configuration |

---

## 4. Conda Environments

The workspace currently maintains the following Conda environments.

| Environment | Purpose |
|---|---|
| `DATASCIENCE` | Python, SQL, statistics, data analysis, and classical machine learning |
| `DEEP_LEARNING` | PyTorch and deep learning |
| `GEN_AI_RAG` | LLM applications, embeddings, RAG, and vector databases |
| `AGENTIC_AI` | AI agents, MCP, orchestration, and evaluation |
| `CREWAI` | CrewAI and multi-agent development |

The base Anaconda installation is also maintained separately.

Refer to [02_Python_and_Conda](02_Python_and_Conda/README.md) for Python versions and executable paths.

---

## 5. Installed Development Technologies

The documented environment includes:

- Python and Anaconda.
- Visual Studio Code.
- Git and GitHub.
- PostgreSQL and MySQL.
- NumPy, Pandas, SciPy, and Scikit-learn.
- PyTorch and Hugging Face.
- LangChain, LangGraph, and LlamaIndex.
- ChromaDB, FAISS, Qdrant Client, and LanceDB.
- OpenAI SDK and Google ADK.
- CrewAI and MCP.
- FastAPI, Streamlit, and Gradio.
- Pytest, MLflow, LangSmith, and OpenTelemetry.

Refer to `06_AI_and_ML_Libraries/README.md` for the recorded package versions and environment-wise inventories.

---

## 6. Important Verification Notes

Not every installed component has the same verification status.

- All five primary Conda environments have been checked.
- PyTorch CUDA detection has been verified in `DEEP_LEARNING`.
- MySQL service and root login have been verified.
- PostgreSQL service is running, but authentication for the `postgres` user remains unresolved.
- Package installation does not independently prove successful API connectivity or application integration.

Use the relevant documentation and troubleshooting records before making configuration changes.

---

## 7. Documentation Maintenance Rules

1. Record only verified system and software information.
2. Update package versions after actual installation or upgrade.
3. Record installation and configuration changes.
4. Document errors with their exact messages.
5. Distinguish resolved issues from unresolved issues.
6. Keep passwords, API keys, and tokens out of documentation.
7. Prefer official documentation links.
8. Update this index when new documentation folders are added.
9. Avoid maintaining duplicate information across multiple files.
10. Review the documentation after significant environment changes.

---

## 8. Related Workspace Structure

The setup documentation belongs to:

```text
C:\AI_ENGINEERING_WORKSPACE
└── 01_LEARNING
    └── 00_Setup_and_Resources
```

Other main workspace directories:

- `01_LEARNING` — Learning notes, exercises, and technical documentation.
- `02_PROJECTS` — Independent project repositories.
- `03_PERSONAL_PRACTICE` — Practice work that is not connected to GitHub.

The separate `C:\PERSONAL_WORKSPACE` directory is maintained outside the AI Engineering Workspace.

---

**Document location:** `00_Setup_and_Resources/README.md`
