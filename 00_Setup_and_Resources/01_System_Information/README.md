# System Information

## 1. Operating System

| Property | Value |
|---|---|
| Windows Edition | Windows 11 Home Single Language |
| Display Version | 26H2 |
| OS Build | 26300.10251 |
| Architecture | 64-bit |
| Edition ID | CoreSingleLanguage |

**Verification note:** Windows Management Instrumentation reports Windows 11 Home Single Language. The registry `ProductName` value reports Windows 10 Home Single Language, indicating an inconsistent legacy product-name entry.

## 2. Processor (CPU)

| Property | Value |
|---|---|
| Processor | 12th Gen Intel Core i5-1240P |
| CPU Cores | 12 |
| Logical Processors | 16 |

## 3. Memory (RAM)

| Property | Value |
|---|---|
| Installed RAM | 15.71 GB |
| Approximate Capacity | 16 GB |

## 4. Graphics Processing Units (GPU)

### Integrated GPU

| Property | Value |
|---|---|
| GPU | Intel UHD Graphics |
| Driver Version | 32.0.101.7095 |

### Dedicated GPU

| Property | Value |
|---|---|
| GPU | NVIDIA GeForce RTX 2050 |
| Driver Version | 32.0.16.1091 |

## 5. Storage

| Property | Value |
|---|---|
| Drive | C: |
| File System | NTFS |
| Total Capacity | 474.73 GB |
| Available Space | 320.91 GB |

## 6. Development Purpose

This computer is used for:

- Python development
- Data Science and Machine Learning
- Deep Learning
- Generative AI
- Retrieval-Augmented Generation (RAG)
- Agentic AI development
- API development and deployment
- Database development

## 7. Verification

Information collected using Windows PowerShell:

- `Get-ComputerInfo`
- `Get-CimInstance Win32_OperatingSystem`
- `Get-CimInstance Win32_Processor`
- `Get-CimInstance Win32_ComputerSystem`
- `Get-CimInstance Win32_VideoController`
- `Get-Volume`
- `Get-ItemProperty` (Windows registry)

Last verified: 2026-12-14
