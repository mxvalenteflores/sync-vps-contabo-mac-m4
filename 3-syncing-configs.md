# 3 - Sincronizacion de Configuraciones VPS → Mac

## Proceso

Una vez establecida la conexion SSH, se leyeron todos los archivos de configuracion del VPS y se replicaron en la Mac, adaptandolos para el entorno macOS (Homebrew paths, etc.).

## Archivos sincronizados

### 1. `~/.zshrc`

**Antes (Mac original):**
```bash
export GEMINI_API_KEY="AIzaSyXxxxxxxxxxxxxxxxxxxxxxxx"
export GITHUB_TOKEN="ghp_xxxxxxxxxxxx"
```

**VPS original:**
```bash
. "$HOME/.local/bin/env"
```

**Despues (unificado, usa pass):**
```bash
. "$HOME/.local/bin/env"

if command -v pass &>/dev/null; then
  export GITHUB_PAT=$(pass show github/pat 2>/dev/null)
  export DEEPSEEK_API_KEY=$(pass show deepseek/api-key 2>/dev/null)
  export HOSTINGER_API_TOKEN=$(pass show hostinger/api-token 2>/dev/null)
fi

# Fallback si pass no esta disponible
if ! command -v pass &>/dev/null && [ -f "$HOME/.secrets" ]; then
  . "$HOME/.secrets"
fi
```

### 2. `~/.gitconfig`

```ini
[credential "https://github.com"]
	helper =
	helper = !/opt/homebrew/bin/gh auth git-credential
[credential "https://gist.github.com"]
	helper =
	helper = !/opt/homebrew/bin/gh auth git-credential
[user]
	name = mxvalenteflores
	email = valente.contacto@gmail.com
```

> La ruta de `gh` se ajusta por plataforma via `gh auth setup-git` en el install script.

### 3. `~/.local/bin/env`

Script que agrega `~/.local/bin` al PATH. Identico en ambas maquinas:

```bash
#!/bin/sh
case ":${PATH}:" in
    *:"$HOME/.local/bin":*)
        ;;
    *)
        export PATH="$HOME/.local/bin:$PATH"
        ;;
esac
```

### 4. `~/.config/opencode/opencode.json`

MCP de GitHub remoto + comando `ponme-al-dia`. Identico en ambas maquinas.

Ver detalle completo en [1 - Initial Setup](1-initial-setup.md).

## Que NO se sincronizo

| Item | Razon |
|------|-------|
| `.bashrc` del VPS | Es Debian-especifico (prompt, ls colors, etc.). macOS usa zsh. |
| `.profile` del VPS | Redundante con `.zshrc` en macOS. |
| `.claude/.mcp.json` | Es para Claude Desktop, no para OpenCode. |
| MCP de Hostinger | El binario `/usr/local/bin/hostinger-mcp-wrapper` solo existe en el VPS. |

## Adaptaciones macOS vs Linux

| Elemento | Linux VPS | macOS |
|----------|-----------|-------|
| Shell default | bash | zsh |
| `gh` path | `/usr/bin/gh` | `/opt/homebrew/bin/gh` |
| Package manager | apt | brew |
| Secrets | `pass` (ya instalado) | `pass` + `gpg` (instalados via brew) |
