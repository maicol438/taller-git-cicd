# 🚀 Taller Git — Módulo 1: Fundamentos de Git y CI/CD

## 📁 Estructura del proyecto

```
taller-git/
├── .github/
│   └── workflows/
│       └── main.yml          ← Pipeline CI/CD (GitHub Actions)
├── home.html                 ← Página principal
├── styles.css                ← Estilos globales
├── login.html                ← Formulario de inicio de sesión
├── listadoUsuarios.html      ← Tabla de usuarios
└── README.md
```

---

## ⚙️ Pipeline CI/CD

El archivo `.github/workflows/main.yml` se dispara automáticamente con cada `push` a la rama `main`.

### Job CI — Integración Continua
Verifica que los siguientes archivos existan en el repositorio:
- ✅ `home.html`
- ✅ `styles.css`
- ✅ `login.html`
- ✅ `listadoUsuarios.html`

### Job CD — Despliegue Continuo
Se ejecuta solo si el Job CI pasó exitosamente.  
Simula el empaquetado y despliegue de artefactos al entorno de Staging.

---

## 🛠️ Comandos Git utilizados

```bash
# Inicializar el repositorio
git init

# Agregar archivos y primer commit
git add .
git commit -m "Commit inicial: archivos base del proyecto"

# Conectar con repositorio remoto
git remote add origin <URL-del-repo>

# Subir cambios a main (dispara el pipeline)
git push origin main
```

---

## 📄 Archivos del proyecto

| Archivo | Descripción |
|---|---|
| `home.html` | Página de inicio con navegación y tarjetas informativas |
| `styles.css` | Hoja de estilos global para todas las páginas |
| `login.html` | Formulario de login con campos Usuario y Contraseña |
| `listadoUsuarios.html` | Tabla con listado de 6 usuarios de ejemplo |

---

© 2025 Taller Git — Módulo 1
