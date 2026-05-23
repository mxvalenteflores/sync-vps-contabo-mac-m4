# 4 - Repo de Dotfiles: Sync Continuo via Git

## Objetivo

Mantener sincronizadas las configuraciones entre VPS y Mac sin copiar archivos manualmente. Cada cambio en una maquina se refleja automaticamente en la otra via GitHub.

## Estructura del repo

Repositorio: `github.com/mxvalenteflores/dotfiles`

```
dotfiles/
├── .gitignore
├── README.md
├── install.sh        ← Script para deployar en una maquina nueva
├── sync.sh           ← Script para sincronizar ambos repos (dotfiles + pass)
├── config/
│   └── opencode/
│       └── opencode.json
├── home/
│   ├── .zshrc
│   ├── .gitconfig
│   └── .local-env    ← (se symlinkea como ~/.local/bin/env)
```

## Sistema de Symlinks

En vez de copiar archivos a sus ubicaciones, usamos symlinks. Asi, editar el archivo en `~/dotfiles` actualiza automaticamente el archivo "real".

```
~/.zshrc                       → ~/dotfiles/home/.zshrc
~/.gitconfig                   → ~/dotfiles/home/.gitconfig
~/.local/bin/env               → ~/dotfiles/home/.local-env
~/.config/opencode/opencode.json → ~/dotfiles/config/opencode/opencode.json
```

**Ventaja:** Un `git pull` en `~/dotfiles` actualiza todas las configuraciones al instante.

## install.sh

Script para configurar una maquina desde cero (primera vez o despues de formatear):

```bash
#!/bin/bash
set -e

DOTFILES="$(cd "$(dirname "$0")" && pwd)"

# --- Home dotfiles ---
ln -sf "$DOTFILES/home/.zshrc" "$HOME/.zshrc"
ln -sf "$DOTFILES/home/.gitconfig" "$HOME/.gitconfig"

# --- .local/bin/env ---
mkdir -p "$HOME/.local/bin"
ln -sf "$DOTFILES/home/.local-env" "$HOME/.local/bin/env"

# --- OpenCode config ---
mkdir -p "$HOME/.config/opencode"
ln -sf "$DOTFILES/config/opencode/opencode.json" "$HOME/.config/opencode/opencode.json"

# --- Fix git credential helper per platform ---
if command -v gh &>/dev/null; then
  gh auth setup-git 2>/dev/null || true
fi

# --- Secrets ---
if ! command -v pass &>/dev/null && [ ! -f "$HOME/.secrets" ]; then
  echo "  Crea ~/.secrets con tus API keys"
fi

echo "Dotfiles instalados. Ejecuta: source ~/.zshrc"
```

## Flujo de trabajo

### Agregar o modificar una config

```bash
# Editas directamente (el symlink lo refleja):
nano ~/.config/opencode/opencode.json

# O editas el archivo fuente:
nano ~/dotfiles/config/opencode/opencode.json

# Commiteas y pusheas:
cd ~/dotfiles
git add -A
git commit -m "opencode: agrego MCP de Hostinger"
git push
```

### Sincronizar en la otra maquina

```bash
cd ~/dotfiles && git pull
# Los symlinks ya apuntan a los archivos actualizados
# Recargar shell si cambiaste .zshrc:
source ~/.zshrc
```

### Instalar en una maquina NUEVA (tercera maquina)

```bash
git clone https://github.com/mxvalenteflores/dotfiles.git ~/dotfiles
cd ~/dotfiles && bash install.sh
source ~/.zshrc
```

## .gitignore

Solo excluimos `.DS_Store` (metadata de macOS Finder). Los secrets no estan en este repo — van en `pass-store` (ver [documento 5](5-pass-secrets-sync.md)).

```
.DS_Store
```

## GitHub Repo

- **URL:** `https://github.com/mxvalenteflores/dotfiles`
- **Visibilidad:** Publico (solo contiene configs sin secrets)
