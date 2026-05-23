# 6 - Auto-Sync con Git Hooks y Flujo Diario

## Git Hooks: Auto-Push

Para que los cambios se pusheen automaticamente sin necesidad de correr `git push` manualmente, se configuraron **post-commit hooks** en ambos repos.

### post-commit hook para dotfiles

Archivo: `~/dotfiles/.git/hooks/post-commit` (en AMBAS maquinas)

```bash
#!/bin/bash
git push origin master 2>/dev/null &
```

El `&` al final hace que el push sea en background — no bloquea el commit.

### post-commit hook para pass-store

Archivo: `~/.password-store/.git/hooks/post-commit` (en AMBAS maquinas)

```bash
#!/bin/bash
git push origin master 2>/dev/null &
```

Mismo mecanismo: cada vez que `pass insert/edit/generate` hace un commit, se dispara el push automatico.

> Estos hooks se configuran automaticamente al correr `install.sh` de dotfiles.

## sync.sh: Pull manual desde cualquier maquina

Archivo: `~/dotfiles/sync.sh`

```bash
#!/bin/bash
set -e

DOTFILES="$(cd "$(dirname "$0")" && pwd)"

echo "  → Dotfiles..."
cd "$DOTFILES" && git pull --rebase 2>/dev/null || echo "    (no changes)"

echo "  → Pass store..."
if [ -d "$HOME/.password-store/.git" ]; then
  cd "$HOME/.password-store" && git pull --rebase 2>/dev/null || echo "    (no changes)"
fi

echo "  ✓ Sincronizado. source ~/.zshrc para recargar variables."
```

Ejecutarlo cuando llegas a la otra maquina para traer los ultimos cambios:

```bash
~/dotfiles/sync.sh && source ~/.zshrc
```

## Flujo de trabajo diario

### Escenario A: Agregas un secret en el VPS

```bash
# 1. En el VPS
pass insert nueva-api/key
# → commit + auto-push via hook

# 2. En la Mac
~/dotfiles/sync.sh
source ~/.zshrc
# → pass-store hace pull, variable queda disponible
```

### Escenario B: Modificas config de OpenCode en la Mac

```bash
# 1. En la Mac
nano ~/dotfiles/config/opencode/opencode.json
cd ~/dotfiles
git add -A
git commit -m "opencode: nuevo MCP"
# → auto-push via hook

# 2. En el VPS
~/dotfiles/sync.sh
# → dotfiles hace pull, symlinks reflejan cambios al instante
```

### Escenario C: Llegas a cualquiera de las dos maquinas

```bash
~/dotfiles/sync.sh && source ~/.zshrc
```

## Auto-Pull periodico (opcional)

Si queres que la Mac sincronice automaticamente sin intervencion manual, agrega un cron job:

```bash
crontab -e
```

Agregar:

```
# Cada 30 minutos, sincroniza dotfiles y pass-store
*/30 * * * * /bin/bash -c 'cd ~/dotfiles && ./sync.sh' > /dev/null 2>&1
```

> No se recomienda en el VPS porque usa pass para secrets en produccion.

## Resumen visual del flujo

```
MAQUINA A (ej: Mac)              GITHUB                   MAQUINA B (ej: VPS)
─────────────────────          ──────────                 ─────────────────────
                              ┌──────────┐
nano ~/.zshrc                │ dotfiles │
git commit ──auto-push──►    │  (pub)   │    ◄── ~/sync.sh (git pull)
                              └──────────┘
                              ┌──────────┐
pass insert x/y              │pass-store│
git commit ──auto-push──►    │ (priv)   │    ◄── ~/sync.sh (git pull)
                              └──────────┘
```

## Troubleshooting

### "git push" falla en el hook

Si el push automatico falla (ej: sin conexion), no pasa nada — el commit se hizo localmente.
El proximo push manual o `sync.sh` en la otra maquina lo resolvera.

```bash
cd ~/.password-store && git push
cd ~/dotfiles && git push
```

### La clave GPG no funciona

Si `pass show` da error de descifrado, re-importa la clave:

```bash
# Re-importar desde archivo de backup
gpg --import vps-gpg-private.asc
gpg --import vps-gpg-public.asc

# Verificar que este en el keyring
gpg --list-secret-keys
```

### Symlinks rotos

Si los symlinks se rompieron, re-ejecuta:

```bash
cd ~/dotfiles && bash install.sh
```
