# AI and Machine Learning Libraries

This document records the Python libraries and frameworks installed in the Conda environments used for Data Science, Deep Learning, Generative AI, RAG, and Agentic AI development.

**Last inventory verification:** 2026-12-14
**Operating system:** Windows 11
**Python environment manager:** Anaconda / Conda

---

## 1. DATASCIENCE

**Conda environment:** `DATASCIENCE`
**Python version:** 3.13.18

### Data Analysis and Scientific Computing
- NumPy — 2.5.5
- Pandas — 2.3.3
- SciPy — 1.18.1
- PyArrow — 23.0.1

### Data Visualization
- Matplotlib — 3.11.2
- Seaborn — 0.13.2
- Plotly — 7.2.0

### Statistics
- Statsmodels — 0.15.0

### Machine Learning
- Scikit-learn — 1.10.0
- XGBoost — 3.4.1
- CatBoost — 1.2.10
- LightGBM — 4.7.0
- Imbalanced-learn — 0.14.2
- SHAP — 0.54.1
- Optuna — 5.1.0

### MLOps and Experiment Tracking
- MLflow — 3.12.0

### API and Backend Development
- FastAPI — 0.163.2
- Uvicorn — 0.56.0
- Flask — 3.1.3
- Pydantic — 2.14.4
- SQLAlchemy — 2.1.10
- Alembic — 1.20.1
- Waitress — 3.0.2

### Database and Data Connectivity
- Openpyxl — 3.1.5

### Development and Productivity
- JupyterLab — 4.6.7
- Notebook — 7.6.6
- IPykernel — 7.4.0
- Docker — 7.2.0
- GitPython — 3.2.1

---

## 2. DEEP_LEARNING

**Conda environment:** `DEEP_LEARNING`
**Python version:** 3.12.16

### Deep Learning Framework
- PyTorch — 2.15.0+cu132
- Torchvision — 0.29.2+cu132

### Model Training and Acceleration
- Accelerate — 1.16.0

### Datasets and Model Distribution
- Hugging Face Datasets — 5.2.0
- Hugging Face Hub — 2.7.0
- Safetensors — 0.8.0

### Model Interoperability
- ONNX — 1.23.2

### Numerical Computing and Data Processing
- NumPy — 2.5.4
- Pandas — 3.1.2
- SymPy — 1.14.0
- NetworkX — 3.7

### Visualization and Monitoring
- TensorBoard — 2.22.0

### Development and Notebooks
- JupyterLab — 4.6.7
- IPykernel — 7.4.0
- IPython — 9.19.1

### GPU Configuration

Verified using PyTorch:

- PyTorch version — 2.15.0+cu132
- CUDA available — True
- CUDA version reported by PyTorch — 13.2
- Detected GPU — NVIDIA GeForce RTX 2050

**GPU verification status:** Successfully detected by PyTorch.

---

## 3. GEN_AI_RAG

**Conda environment:** `GEN_AI_RAG`
**Python version:** 3.12.16

### LLM and API Integration
- OpenAI SDK — 3.68.0
- LangChain OpenAI — 1.8.9
- LlamaIndex OpenAI Embeddings — 0.8.0
- LlamaIndex OpenAI LLM — 0.9.1

### LangChain Ecosystem
- LangChain — 1.6.0
- LangChain Classic — 1.1.0
- LangChain Core — 1.9.4
- LangChain Community — 0.4.2
- LangChain Text Splitters — 1.2.0

### LlamaIndex Ecosystem
- LlamaIndex — 0.14.26
- LlamaIndex Core — 0.14.26

### Agent Orchestration
- LangGraph — 1.3.3
- LangGraph Checkpoint — 4.3.2
- LangGraph Prebuilt — 1.1.3
- LangGraph SDK — 0.4.17

### Vector Databases and Search
- ChromaDB — 1.5.9
- FAISS CPU — 1.16.1
- Qdrant Client — 1.20.1

### Embeddings and Tokenization
- Sentence Transformers — 6.3.0
- Transformers — 5.27.1
- Tokenizers — 0.23.3
- Tiktoken — 0.14.0

### NLP and Model Runtime
- NLTK — 3.10.4
- ONNX Runtime — 1.32.0
- PyTorch — 2.15.0

### API and Application Development
- FastAPI — 0.168.0
- Uvicorn — 0.56.0
- Streamlit — 1.68.0
- Gradio — 6.33.0

### Evaluation and Observability
- LangSmith — 0.16.12
- Pytest — 9.2.0
- Pytest-cov — 7.1.0

### Data and Development
- NumPy — 2.5.5
- Pandas — 3.1.2
- Pydantic — 2.14.4
- Pydantic Settings — 2.16.4
- SQLAlchemy — 2.1.10
- JupyterLab — 4.6.7

**Important notes:**
- FAISS CPU is the CPU version, not FAISS GPU.
- Qdrant Client is a Python client library; its installation does not establish that a Qdrant server is running.
- PyTorch is installed, but GPU availability has not been separately verified in this environment.

---

## 4. AGENTIC_AI

**Conda environment:** `AGENTIC_AI`
**Python version:** 3.12.16

### Agent Frameworks and Orchestration
- LangChain — 1.6.0
- LangGraph — 1.3.3
- OpenAI SDK — 3.68.0
- OpenAI Agents SDK — 0.27.0
- Google ADK — 2.16.1
- Google GenAI SDK — 3.9.0

### Agent Communication and Tool Integration
- MCP — 1.30.0

### Structured Outputs and Validation
- Instructor — 1.18.0
- Pydantic — 2.12.5
- Pydantic Settings — 2.16.4

### Agent Evaluation
- DeepEval — 4.3.7
- Ragas — 0.4.4
- Promptfoo — 0.2.0

### Vector Storage
- LanceDB — 0.42.1
- Qdrant Client — 1.14.3

### Observability and Monitoring
- LangSmith — 0.16.12
- OpenTelemetry API — 1.45.2
- OpenTelemetry SDK — 1.45.2

### API and Database Development
- FastAPI — 0.168.0
- Uvicorn — 0.56.0
- SQLAlchemy — 2.1.10

### Testing
- Pytest — 9.2.0

---

## 5. CREWAI

**Conda environment:** `CREWAI`
**Python version:** 3.12.16

### CrewAI Framework
- CrewAI — 1.15.52
- CrewAI CLI — 1.15.52
- CrewAI Core — 1.15.52

### Agent Communication and LLM Integration
- MCP — 1.30.0
- OpenAI SDK — 2.54.0
- Instructor — 1.15.4

### Vector Storage
- LanceDB — 0.42.1
- Qdrant Client — 1.14.3

### Data Validation
- Pydantic — 2.12.5
- Pydantic Settings — 2.16.4

### API Development
- Uvicorn — 0.56.0

### Observability
- OpenTelemetry API — 1.46.1
- OpenTelemetry SDK — 1.46.1

### Development and Data Processing
- NumPy — 2.5.5
- PyArrow — 26.0.1
- JupyterLab — 4.6.7

---

## 6. Conda Environment Overview

| Environment | Python | Primary Purpose |
|---|---|---|
| DATASCIENCE | 3.13.18 | Data Science, SQL integration, ML and MLOps |
| DEEP_LEARNING | 3.12.16 | Deep Learning and PyTorch GPU development |
| GEN_AI_RAG | 3.12.16 | LLMs, RAG, embeddings and vector databases |
| AGENTIC_AI | 3.12.16 | Agent frameworks, MCP and agent evaluation |
| CREWAI | 3.12.16 | Multi-agent applications using CrewAI |

### Environment Management Commands

List all Conda environments:

```powershell
conda env list
```

Activate an environment:

```powershell
conda activate DATASCIENCE
```

Check Python version:

```powershell
python --version
```

Check installed packages:

```powershell
python -m pip list
```

Check package compatibility:

```powershell
python -m pip check
```

Export installed packages:

```powershell
python -m pip freeze > requirements.txt
```

Run a command without activating an environment:

```powershell
conda run -n DATASCIENCE python --version
```

---

## 7. GPU Configuration and Verification

### Available Hardware

- GPU: NVIDIA GeForce RTX 2050
- Integrated Graphics: Intel UHD Graphics

### PyTorch GPU Verification

Run this command in the `DEEP_LEARNING` environment:

```powershell
conda run -n DEEP_LEARNING python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA available:', torch.cuda.is_available()); print('CUDA version:', torch.version.cuda); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'Not detected')"
```

**Recorded result:**

- PyTorch: 2.15.0+cu132
- CUDA available: True
- CUDA version: 13.2
- GPU: NVIDIA GeForce RTX 2050

---

## 8. Inventory Maintenance

### When to Update This Document

Update this README whenever:

1. A new Conda environment is created.
2. A major AI/ML library is installed or removed.
3. A package version is upgraded or downgraded.
4. GPU or CUDA configuration changes.
5. An environment is recreated or replaced.

### Inventory Commands

Get the package inventory for each environment:

```powershell
conda run -n DATASCIENCE python -m pip list
conda run -n DEEP_LEARNING python -m pip list
conda run -n GEN_AI_RAG python -m pip list
conda run -n AGENTIC_AI python -m pip list
conda run -n CREWAI python -m pip list
```

Export environment dependencies:

```powershell
conda env export -n DATASCIENCE > datascience-environment.yml
conda env export -n DEEP_LEARNING > deep-learning-environment.yml
conda env export -n GEN_AI_RAG > gen-ai-rag-environment.yml
conda env export -n AGENTIC_AI > agentic-ai-environment.yml
conda env export -n CREWAI > crewai-environment.yml
```

---

## 9. Verification Policy

This document records installed package inventories and selected hardware checks.

Keep these verification levels separate:

- **Package inventory verified:** The package appears in the environment's `pip list` output.
- **Import verified:** The package imports successfully in Python.
- **Functional test passed:** A real operation using the package completed successfully.
- **Integration verified:** The package successfully communicates with the required external service or another component.

An installed package does not automatically mean its API credentials, external service, GPU integration, or complete application workflow is working.

Record the verification date and test result when performing additional checks.

---

**Document owner:** AI Engineering Learning Workspace
**Document location:** `00_Setup_and_Resources/06_AI_and_ML_Libraries/README.md`
