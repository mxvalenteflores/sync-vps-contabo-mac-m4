# 5 - Pass Password Store: Secrets Sincronizados

## Por que pass?

`pass` (password-store) es el gestor de contraseñas estandar de Unix. Ventajas:

- **Cifrado GPG:** Cada secret se cifra con tu clave GPG privada
- **Git nativo:** La store es un repo git, facil de sincronizar
- **Linea de comandos:** `pass show`, `pass insert`, `pass generate`
- **Sin servidores:** No depende de servicios cloud de terceros
- **Auditable:** Cada cambio queda en el historial de git

## Arquitectura

```
┌──────────────────────────────┐
│       ~/.password-store       │  ← Repo git con archivos .gpg
├──────────────────────────────┤
│  .gpg-id                     │  ← ID de la clave GPG que cifra
│  .gitattributes              │  ← Diff para archivos binarios
│  github/pat.gpg              │  ← ghp_xxx (cifrado)
│  deepseek/api-key.gpg        │  ← sk-xxx (cifrado)
│  hostinger/api-token.gpg     │  ← token (cifrado)
│  ...                         │
└──────────────────────────────┘
         │
         │  git push/pull
         ▼
┌─────────────────┐
│  GitHub (PRIVADO) │
│  mxvalenteflores/ │
│    pass-store     │
└─────────────────┘
```

El repo de pass-store es **PRIVADO** porque contiene secrets (aunque esten cifrados, por seguridad no se exponen publicamente).

## Paso a paso: configuracion

### 1. Instalar herramientas en la Mac

```bash
brew install gnupg pass
```

### 2. Exportar clave GPG del VPS

```bash
# En el VPS - exportar clave privada
gpg --export-secret-keys --armor F6D6560D54DADC88F2AE60EBE0AF88959C516478 > vps-gpg-private.asc

# En el VPS - exportar clave publica
gpg --export --armor F6D6560D54DADC88F2AE60EBE0AF88959C516478 > vps-gpg-public.asc
```

### 3. Importar clave GPG en la Mac

```bash
gpg --import vps-gpg-public.asc
gpg --import vps-gpg-private.asc
```

### 4. Inicializar pass con git en el VPS

```bash
pass git init
pass git remote add origin https://github.com/mxvalenteflores/pass-store.git
git push -u origin master
```

### 5. Clonar pass-store en la Mac

```bash
gh repo clone mxvalenteflores/pass-store ~/.password-store
```

### 6. Verificar acceso a los secrets

```bash
pass ls
# Password Store
# ├── deepseek
# │   └── api-key
# ├── github
# │   └── pat
# ├── hostinger
# │   ├── api-token
# │   ├── ftp-password
# │   └── hpanel-url
# └── vps
#     └── filebrowser-password

pass show github/pat
# ghp_xxxxxxxxxxxx
```

## Comandos utiles

```bash
# Agregar un password nuevo
pass insert servicio/nombre

# Generar password aleatorio
pass generate servicio/nombre 24

# Buscar un password
pass find github

# Ver todos los secrets
pass ls

# Editar un password existente
pass edit servicio/nombre

# Git operations
pass git log
pass git status
```

## Como se integra con .zshrc

```bash
if command -v pass &>/dev/null; then
  export GITHUB_PAT=$(pass show github/pat 2>/dev/null)
  export DEEPSEEK_API_KEY=$(pass show deepseek/api-key 2>/dev/null)
  export HOSTINGER_API_TOKEN=$(pass show hostinger/api-token 2>/dev/null)
fi
```

Asi, al abrir una shell, los secrets quedan disponibles como variables de entorno.

## Seguridad

- Los archivos `.gpg` en el repo estan cifrados con GPG (RSA 4096)
- Solo quien tiene la clave privada puede descifrarlos
- La clave GPG NO tiene passphrase (conveniencia, pero menos seguro)
- El repo es PRIVADO en GitHub
- Para MAXIMA seguridad: agregar passphrase a la clave GPG con `gpg --edit-key`
