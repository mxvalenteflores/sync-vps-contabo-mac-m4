# Sync: VPS Contabo ↔ Mac M4

Documentacion completa de la configuracion de sincronizacion entre un VPS Contabo (Ubuntu/Debian) y una Mac M4, cubriendo OpenCode MCPs, dotfiles, secrets y mas.

## Arquitectura final

```
┌─────────────────────────┐     ┌─────────────────────────┐
│         Mac M4          │     │     VPS Contabo         │
│                         │     │                         │
│  ~/dotfiles/            │     │  ~/dotfiles/            │
│  ~/.password-store/     │     │  ~/.password-store/     │
│  ~/.config/opencode/    │     │  ~/.config/opencode/    │
└───────────┬─────────────┘     └───────────┬─────────────┘
            │                               │
            │     GitHub (HTTPS + gh CLI)     │
            │                               │
   ┌────────┴───────────┐       ┌──────────┴───────────┐
   │  mxvalenteflores/  │       │  mxvalenteflores/    │
   │    dotfiles        │       │    pass-store (priv) │
   └────────────────────┘       └──────────────────────┘
```

## Tabla de contenidos

| # | Documento | Tema |
|---|-----------|------|
| 1 | [Initial Setup](1-initial-setup.md) | Instalacion de GitHub MCP en OpenCode |
| 2 | [Conexion SSH al VPS](2-vps-ssh-connection.md) | SSH desde Mac al VPS Contabo |
| 3 | [Sync de Configuraciones](3-syncing-configs.md) | Traer configs del VPS a la Mac |
| 4 | [Repo de Dotfiles](4-dotfiles-repo.md) | Git repo para sync continuo de configs |
| 5 | [Pass Password Store](5-pass-secrets-sync.md) | Sincronizacion de secrets con GPG + git |
| 6 | [Auto-Sync con Hooks](6-auto-sync-hooks.md) | Git hooks y flujo de trabajo diario |

## Comandos rapidos

```bash
# Sincronizar todo
~/dotfiles/sync.sh

# Agregar un password nuevo
pass insert nueva-categoria/nuevo-secreto

# Ver todos los secrets
pass ls

# Ver un secret especifico
pass show categoria/secreto
```

## Datos de conexion

| Recurso | Detalle |
|---------|---------|
| VPS IP | `89.117.18.0` |
| VPS User | `root` |
| GitHub User | `mxvalenteflores` |
| GitHub Email | `valente.contacto@gmail.com` |
| GPG Key ID | `F6D6560D54DADC88F2AE60EBE0AF88959C516478` |
| GPG Email | `vadeflo@gmail.com` |
