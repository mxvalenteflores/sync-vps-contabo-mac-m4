# 2 - Conexion SSH al VPS Contabo

## Datos del VPS

| Campo | Valor |
|-------|-------|
| IP | `89.117.18.0` |
| Usuario | `root` |
| Puerta | `22` (default) |
| Proveedor | Contabo |
| OS | Ubuntu/Debian (basado en .bashrc) |

## Instalacion de sshpass

Como la Mac no tenia entrada en `~/.ssh/config`, usamos `sshpass` que permite pasar la contraseña directamente sin interaccion. Esto es util para scripts automatizados.

```bash
brew install sshpass
```

## Comando de conexion

```bash
sshpass -p 'TU_PASSWORD' ssh -o StrictHostKeyChecking=no root@89.117.18.0
```

**Flags explicadas:**
- `-p 'password'`: Pasa la contraseña directamente
- `-o StrictHostKeyChecking=no`: No pide confirmacion de fingerprint en primera conexion

## Mejora recomendada: clave SSH

Para mayor seguridad, conviene usar clave SSH en vez de password:

```bash
# En la Mac
ssh-keygen -t ed25519 -C "valente.contacto@gmail.com"
ssh-copy-id root@89.117.18.0

# Despues te conectas sin password:
ssh root@89.117.18.0
```

## Archivos de configuracion encontrados en el VPS

Listado de configuraciones relevantes en el VPS:

| Archivo | Proposito |
|---------|-----------|
| `~/.config/opencode/opencode.json` | OpenCode: MCPs, comandos |
| `~/.zshrc` | Shell: source `~/.local/bin/env` |
| `~/.bashrc` | Bash: aliases, PATH, exports |
| `~/.profile` | Login shell: carga .bashrc |
| `~/.gitconfig` | Git: usuario, credential helper |
| `~/.local/bin/env` | Agrega `~/.local/bin` al PATH |
| `~/.claude/.mcp.json` | Claude Desktop MCP (no usado en este sync) |

## Estructura de secrets en el VPS

El VPS usa `pass` (password-store de Unix) con GPG para cifrar secrets:

```
Password Store
├── deepseek
│   └── api-key       → sk-xxxxxxxxxxxxxxxx
├── github
│   └── pat           → ghp_xxxxxxxxxxxx
├── hostinger
│   ├── api-token     → (token de Hostinger API)
│   ├── ftp-password  → (password FTP Hostinger)
│   └── hpanel-url    → (URL panel Hostinger)
├── telegram-v1       → (config de Telegram bot)
└── vps
    └── filebrowser-password → (password FileBrowser)
```

**Como exporta los secrets el VPS** (en `~/.bashrc`):

```bash
export DEEPSEEK_API_KEY=$(pass deepseek/api-key)
export GITHUB_PAT=$(pass show github/pat)
```
