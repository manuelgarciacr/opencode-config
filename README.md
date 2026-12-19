# OpenCode Config Repository

Compact centralized configuration for OpenCode / Opencode across all projects and workspaces.
## 📦 Reinstalling OpenCode

```bash
rm -r ~/.opencode # It is a link, the configuration is saved within the centralized configuration.
curl -fsSL https://opencode.ai/v2/install | bash
```
#### If the configuration has changed, please make a commit and push the changes to github.

#### If the configuration has been lost, you can clone the last saved configuration from GitHub. It must be cloned within the OpenCode workspace. In the folder ~/Documentos/vscode/_OpenCode/config

```bash
git clone https://github.com/manuelgarciacr/opencode-config.git ~/Documentos/vscode/_OpenCode/config
```
#### Move the OpenCode binary inside the cloned configuration object

```bash
mv ~/.opencode/* ~/Documentos/vscode/_OpenCode/config/.opencode/
```
#### Recreate the link from ~/.opencode

```bash
rm -r ~/.opencode
ln -sfn ~/Documentos/vscode/_OpenCode/config/.opencode ~/.opencode
```
### Rotate password in .opencode/config/service.json

```bash
opencode service set password "$(openssl rand -hex 32)"
opencode service restart
```
## ⚠️ VS Code Workspace Naming Convention

All workspace directories must follow the `_UpperCamelCase` naming convention
(e.g., `_Angular`, `_AnyWorkspace`, etc.).

## 📂 OpenCode Config Structure Overview

- `_AnyWorkspace/` - VS Code workspace inside ~/Documentos/vscode (e.g., _Angular, _Docker, etc.)
    - `.opencode/` - General configuration for the VS Code workspace (symlink `~/Documentos/vscode/_AnyWorkspace/.opencode/`)
    - `any-project/.opencode/` - Specific project configuration (symlink `~/Documentos/vscode/_AnyWorkspace/any-project/.opencode/`)
- `.config/opencode/` - Global configuration, agents, plugins, and commands (symlink `~/.config/opencode/`)
- `.opencode/` - Work data, plans, and dependencies of the installation or version used (symlink `~/.opencode/`)
- `vscode/.opencode/` - General configuration (language-agnostic) for all the VS Code workspaces (symlink `~/Documentos/vscode/.opencode/`)

### Project-level `.opencode/` directories

Each project repo (oauth2, demo, etc.) has its own `.opencode/` directory that is:
- **Symlinked** to `config/_AnyWorkspace/any-project/.opencode/`
- **Ignored by git** via `.gitignore` (`.opencode/`)
- **Detected by Opencode** via its natural directory hierarchy

### Skill Hierarchy (priority order)

When Opencode starts in a directory, it searches `.opencode/skills/` from **project level upward**:

1. **Project level** (highest priority) - e.g., `oauth2/.opencode/skills/refactor-project/`
2. **Workspace level** - e.g., `_Angular/.opencode/skills/refactor-angular/`
3. **Global level** - `~/.config/opencode/` → `_OpenCode/config/.config/opencode/`
4. **System level** - Integrated Opencode skills

**Only the first level that contains skills is used** (no skills are merged).

### OpenCode Config Contents Overview

#### `.config/opencode/`
User preferences merged from `~/.config/opencode/`:
- `cli.json` - CLI preferences (tabs, etc.)
- `opencode.jsonc` - Main configuration schema
    ```bash
    {
	  ...,
	  "instructions": [".opencode/AGENTS.md"]  // Required for a centralized OpenCode configuration
    }
    ```
- `service.json` - Service connection info
- `.gitignore` - Git exclusions for user config

#### `.opencode/plan/`
Plan files and notes (e.g., `oauth2-parameters-rfc7009.md`).

### Usage

Use symlinks:

```bash
# Adding opencode configuration to a newly created VS Code workspace called _AnyWorkspace
mkdir -p ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/.opencode
ln -sfn ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/.opencode ~/Documentos/vscode/_AnyWorkspace/.opencode
# Adding opencode configuration to a newly created project called any-project
mkdir -p ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/any-project/.opencode
ln -sfn ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/any-project/.opencode ~/Documentos/vscode/_AnyWorkspace/any-project/.opencode
# Link for the global configuration ~/.config/opencode
ln -sfn ~/Documentos/vscode/_OpenCode/config/.config/opencode ~/.config/opencode
# Link for the work data, plans, and dependencies of the installation or version used ~/.opencode
ln -sfn ~/Documentos/vscode/_OpenCode/config/.opencode ~/.opencode
# Link for the general configuration (language-agnostic) for all the VS Code workspaces 
ln -sfn ~/Documentos/vscode/_OpenCode/config/vscode/.opencode ~/Documentos/vscode/.opencode
```
~/Documentos/vscode/_AnyWorkspace/.opencode -> ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/.opencode
~/Documentos/vscode/_AnyWorkspace/any-project/.opencode -> ~/Documentos/vscode/_OpenCode/config/_AnyWorkspace/any-project/.opencode
~/.config/opencode -> ~/Documentos/vscode/_OpenCode/config/.config/opencode
~/.opencode -> ~/Documentos/vscode/_OpenCode/config/.opencode
~/Documentos/vscode/.opencode -> ~/Documentos/vscode/_OpenCode/config/vscode/.opencode

This will make OpenCode detect skills from _OpenCode/config/ automatically when launched from any directory.

License
MIT License - see accompanying file or opensource.org/licenses/MIT