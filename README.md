# CONDOMINAR · Sitio Decreto 462

Sitio de CONDOMINAR, software de administración de condominios hecho en Quito, Ecuador.
Es HTML, CSS y JavaScript puro: no necesita instalar nada ni compilar.

## Estructura

Todos los archivos están en la raíz, sin subcarpetas: `index.html`, las fotos (.jpg/.png), las fuentes (.woff2), `vercel.json`, `CREDITOS.md`.

## 1. Subir a GitHub

1. Entra a github.com, haz clic en **New repository**, ponle un nombre (por ejemplo `condominar-decreto462`) y créalo.
2. En el repositorio vacío, haz clic en **uploading an existing file**.
3. Selecciona **todos los archivos** de esta carpeta a la vez (Ctrl/Cmd + A) y arrástralos juntos.
4. Haz clic en **Commit changes**.

Con Git desde la terminal:

```bash
cd condominar-decreto462
git init
git add .
git commit -m "Sitio CONDOMINAR Decreto 462"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/condominar-decreto462.git
git push -u origin main
```

## 2. Publicar en Vercel

1. Entra a vercel.com e inicia sesión con tu cuenta de GitHub.
2. Haz clic en **Add New… → Project** y elige el repositorio `condominar-decreto462` (si no aparece, da permiso a Vercel sobre ese repositorio en **Adjust GitHub App Permissions**).
3. En la configuración:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command** y **Output Directory:** déjalos vacíos
4. Haz clic en **Deploy**. En menos de un minuto el sitio queda en una dirección `https://condominar-decreto462.vercel.app`.

Cada vez que subas un cambio a GitHub, Vercel publica la nueva versión sola.

## 3. Conectar el dominio condominar.com

1. En Vercel, abre el proyecto → **Settings → Domains** → escribe `condominar.com` y también `www.condominar.com`.
2. Vercel te muestra los registros DNS que debes crear donde está registrado el dominio (normalmente un registro **A** apuntando a `76.76.21.21` y un **CNAME** de `www` hacia `cname.vercel-dns.com`; usa siempre los valores que te muestre Vercel).
3. Cuando el DNS se actualice (de minutos a unas horas), Vercel activa el certificado HTTPS automáticamente.

Importante: al apuntar el dominio a Vercel, el sitio actual de condominar.com deja de mostrarse. Hazlo solo cuando el nuevo sitio esté aprobado.

## Antes de publicar

- Conectar los botones "Agendar reunión" a la agenda real (hoy abren un correo a hola@condominar.com).
- Validar con el equipo de producto las funciones mostradas (avisos con fecha, alerta de convenios, lista de copropietarios al día, liquidación).
- Pedir a un abogado una revisión rápida de los textos legales del Decreto 462.

## Cambiar una foto

Reemplaza el archivo por otro con **el mismo nombre** (JPG, idealmente de 1400 px de ancho; la foto del inicio es `hero-quito.jpg`). No hace falta tocar el HTML.

---
Elaborado por Kevin Meneses, Head of Marketing (Studio Ojo).
