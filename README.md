# Pitraco Web — Guía de entrada al servidor

Página web estática (una sola página) con la guía para entrar al servidor de Minecraft **Pitraco** (1.21.1).
No necesita build ni dependencias: es HTML puro, se despliega en **Vercel** en segundos.

## Archivos
```
Pitraco-Web/
├── index.html     ← la página (todo el contenido)
├── favicon.png    ← icono del servidor
└── README.md      ← esto
```

## ✅ Listo para desplegar
Ambos enlaces de descarga (Método A y Método B) ya están puestos en `index.html`. No falta nada: puedes desplegar directamente.

## 🚀 Desplegar en Vercel (elige un método)

### Opción 1 — Arrastrar y soltar (lo más fácil, sin instalar nada)
1. Entra en **https://vercel.com/new** (crea cuenta gratis si no tienes).
2. Arrastra la carpeta **`Pitraco-Web`** a la zona de subida (o usa "deploy" de un proyecto estático).
3. Vercel detecta que es un sitio estático y lo publica. Te da una URL tipo `https://pitraco-web.vercel.app`.

### Opción 2 — Vercel CLI
```bash
npm i -g vercel        # instalar la CLI (una vez)
cd Pitraco-Web
vercel                 # primer deploy (te hace unas preguntas, acepta por defecto)
vercel --prod          # publicar en producción
```
Cuando pregunte el framework, elige **"Other"** (es estático, sin build).

### Opción 3 — GitHub + Vercel (para actualizar fácil)
1. Sube esta carpeta a un repositorio de GitHub.
2. En Vercel → **New Project** → importa el repo.
3. Framework: **Other**. Build command: *(vacío)*. Output dir: *(raíz)*.
4. Deploy. Cada `git push` actualizará la web automáticamente.

## 🌐 Dominio propio (opcional)
En el proyecto de Vercel → **Settings → Domains** puedes añadir tu propio dominio
(por ejemplo apuntar `pitraco.modpack.gg` o un subdominio) siguiendo las instrucciones de DNS que te da Vercel.

## ✏️ Editar la web
Todo está en `index.html` (contenido y estilos juntos). Ábrelo con cualquier editor de texto,
cambia lo que quieras y vuelve a desplegar. Para previsualizar en local, simplemente **abre `index.html`
con tu navegador** (doble clic).
