# Git and GitHub Configuration

## 1. Git Installation

- Git version: `2.56.1.windows.2`
- Executable: `C:\Program Files\Git\cmd\git.exe`
- Installation configuration: System Git configuration at `C:\Program Files\Git\etc\gitconfig`

## 2. Global Git Identity

- User name: `Ayush Mhatarmare`
- User email: `ayushsmhatarmare@gmail.com`

## 3. Effective Git Configuration

| Setting | Value | Configuration level |
|---|---|---|
| `init.defaultBranch` | `main` | System |
| `credential.helper` | `manager` | System |
| `core.editor` | VS Code (`code --wait`) | Global |
| `core.autocrlf` | `true` | System |
| `core.fscache` | `true` | System |
| `core.symlinks` | `false` | System |
| `pull.rebase` | `false` | System |

## 4. Git Credential Management

- Credential manager: Git Credential Manager
- Configuration: `credential.helper=manager`
- Configuration level: System

## 5. Git LFS

Git Large File Storage (LFS) filters are configured:

- `filter.lfs.clean`
- `filter.lfs.smudge`
- `filter.lfs.process`
- `filter.lfs.required=true`

## 6. Git Commands for Verification

Check Git version:
```powershell
git --version
```

Check global identity:
```powershell
git config --global user.name
git config --global user.email
```

Check effective default branch:
```powershell
git config --show-origin --get init.defaultBranch
```

Check credential helper:
```powershell
git config --show-origin --get-all credential.helper
```

View all configuration:
```powershell
git config --list --show-origin
```

## 7. Notes

- Global Git identity is configured.
- Default branch is `main`, inherited from system configuration.
- Git Credential Manager is configured at system level.
- VS Code is configured as the default Git editor.
- No additional global configuration changes were required.

**Verification date:** 2026-12-14
## GitHub Repository Connection

- GitHub account: `Ayush-Mhatarmare`
- Repository name: `ai-engineering-learning-Copy`
- Repository URL: `https://github.com/Ayush-Mhatarmare/ai-engineering-learning-Copy`
- Remote name: `origin`
- Local branch: `main`
- Remote tracking branch: `origin/main`

### Verification

- GitHub remote connection: Verified
- Local branch: Verified
- Remote tracking: Verified
- Initial commit: `48fcd1f`

**Verification date:** 2026-12-14
