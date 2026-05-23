# 1 - Initial Setup: GitHub MCP en OpenCode

## Contexto

OpenCode (antes Codex) es un agente de IA para terminal. Soporta MCP (Model Context Protocol) para extender sus capacidades con herramientas externas. En este caso, agregamos el MCP de GitHub para que OpenCode pueda interactuar con repos, PRs, issues, etc.

## Archivo de configuracion

La config de OpenCode se guarda en formato JSON en una de estas ubicaciones (por orden de precedencia):

| Ubicacion | Prioridad |
|-----------|-----------|
| Remote `.well-known/opencode` | Base (org defaults) |
| `~/.config/opencode/opencode.json` | Global |
| `opencode.json` (raiz del proyecto) | Proyecto |
| `.opencode/` directories | Agentes/comandos/plugins |

## Paso 1: GitHub MCP local (version inicial)

La primera version usaba el paquete npm `@modelcontextprotocol/server-github` con el token en texto plano:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "enabled": true,
      "environment": {
        "GITHUB_TOKEN": "ghp_xxx"  // TOKEN EN TEXTO PLANO - INSEGURO
      }
    }
  }
}
```

## Paso 2: Mover token a variable de entorno

Por seguridad, el token se movio a una variable de entorno referenciada con `{env:...}`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "github": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-github"],
      "enabled": true,
      "environment": {
        "GITHUB_TOKEN": "{env:GITHUB_TOKEN}"
      }
    }
  }
}
```

Y en `~/.zshrc`:
```bash
export GITHUB_TOKEN="ghp_xxx"
```

## Paso 3: GitHub MCP remoto (Copilot API, version final)

El VPS usaba el MCP remoto de GitHub Copilot, que ofrece mas funcionalidades
(repos, pull_requests, issues, actions, etc.). Lo adoptamos como version final:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.githubcopilot.com/mcp/",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:GITHUB_PAT}",
        "X-MCP-Toolsets": "repos,pull_requests"
      }
    }
  }
}
```

**Diferencias clave:**

| Aspecto | Local (npm) | Remote (Copilot API) |
|---------|------------|---------------------|
| Type | `local` | `remote` |
| Ejecucion | npx descarga y corre binario | Conexion HTTP |
| Toolsets | Limitados | Configurable (repos, PRs, etc.) |
| Token var | `GITHUB_TOKEN` | `GITHUB_PAT` |

## Paso 4: Personal Access Token

El token usado: `ghp_xxxxxxxxxxxx` (Personal Access Token de GitHub)

> Este token luego se movio a `pass` (password store) para sync seguro entre maquinas.
> Esto se explica en detalle en [5 - Pass Password Store](5-pass-secrets-sync.md).

## Comando personalizado: ponme-al-dia

Se trajo del VPS un comando de OpenCode para resumen rapido del proyecto:

```json
{
  "command": {
    "ponme-al-dia": {
      "description": "Resumen rapido del proyecto: contexto + ultimos registros del project log",
      "template": "Dame un resumen ejecutivo del proyecto. Solo necesitas:\n\n1. Lee CONTEXT.md para el contexto general (stack, estado, pendientes)\n2. Lee las ultimas ~30 lineas de project-log-telegram-v1.md para los cambios mas recientes\n3. Lee el ultimo commit (git log -1 --oneline)\n\nCon eso, dame un resumen en maximo 8 lineas: en que punto esta, que se hizo recientemente, que queda pendiente. NADA de explorar archivos ni leer logs grandes. Solo esos 3 fuentes. Se conciso."
    }
  }
}
```

Se invoca desde OpenCode con: `/ponme-al-dia`

## Configuracion final de OpenCode

Archivo: `~/.config/opencode/opencode.json` (symlink a `~/dotfiles/config/opencode/opencode.json`)

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "github": {
      "type": "remote",
      "url": "https://api.githubcopilot.com/mcp/",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:GITHUB_PAT}",
        "X-MCP-Toolsets": "repos,pull_requests"
      }
    }
  },
  "command": {
    "ponme-al-dia": {
      "description": "Resumen rapido del proyecto",
      "template": "Dame un resumen ejecutivo..."
    }
  }
}
```
