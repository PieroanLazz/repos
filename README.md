# NODO STUDIO — Laboratorio 3D

Sitio web profesional para **NODO SAC**, laboratorio peruano de innovación especializado en Impresión 3D, Arquitectura BIM y Programación y Actualización de Sistemas.

## 🚀 Tecnologías

- [Next.js 16](https://nextjs.org/) (App Router)
- [React 19](https://react.dev/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [Framer Motion](https://www.framer.com/motion/) (animaciones)
- [Next/Image](https://nextjs.org/docs/app/api-reference/components/image) (optimización de imágenes)

## 📁 Estructura del proyecto

```
nodo-lab/
├── src/
│   ├── app/
│   │   ├── api/contact/route.js          # API de contacto (guarda leads)
│   │   ├── blog/                          # Blog (listado y artículos)
│   │   ├── proyectos/[slug]/              # Páginas individuales de proyectos
│   │   ├── globals.css                    # Estilos globales + modo claro/oscuro
│   │   ├── layout.js                      # Layout raíz + metadata SEO
│   │   ├── page.js                        # Página principal (Home)
│   │   ├── robots.js                      # robots.txt
│   │   └── sitemap.js                     # sitemap.xml dinámico
│   ├── components/
│   │   ├── About.jsx                      # Sección "Nosotros" + Stack tecnológico
│   │   ├── Contact.jsx                    # Formulario de cotización → API
│   │   ├── Footer.jsx                     # Pie de página
│   │   ├── Header.jsx                     # Navegación + modo claro/oscuro
│   │   ├── Hero.jsx                       # Hero section + VideoCarousel
│   │   ├── Logo.jsx                       # Logo de NODO
│   │   ├── Preloader.jsx                  # Pantalla de carga inicial
│   │   ├── Projects.jsx                   # Portafolio con filtros y modal
│   │   ├── SecurityProtection.jsx         # Protección anti-copia
│   │   ├── ScrollReveal.jsx               # Animaciones al hacer scroll
│   │   ├── Testimonials.jsx               # Testimonios de clientes

│   │   ├── VideoCarousel.jsx              # Carrusel de videos con modal
│   │   └── WhatsAppButton.jsx             # Botón flotante de WhatsApp
│   └── data/
│       ├── blog.js                        # Artículos del blog
│       ├── siteConfig.js                  # Configuración de la empresa
│       └── testimonials.js                # Testimonios de clientes
├── public/
│   ├── images/
│   │   ├── videos/                        # Videos del portafolio (subir aquí)
│   │   ├── arquitectura.jpg
│   │   ├── project-3dprint.jpg
│   │   ├── project-animation-2.jpg
│   │   ├── project-bim.jpg
│   │   └── project-systems.jpg
│   ├── icon.png
│   ├── logo.png
│   └── opengraph-image.png
├── middleware.ts                          # Headers de seguridad + protección de videos
├── next.config.mjs
├── package.json
└── tsconfig.json
```

## 🔐 Seguridad incluida

- **Content Security Policy (CSP)** — restringe scripts, estilos, imágenes y medios externos.
- **X-Frame-Options: DENY** — previene clickjacking.
- **X-Content-Type-Options: nosniff** — previene MIME sniffing.
- **Referrer-Policy: strict-origin-when-cross-origin** — controla información de referencia.
- **Protección de videos** — el middleware bloquea acceso directo a `/images/videos/*` si no proviene de tu dominio.
- **Anti-copia** — deshabilita click derecho, arrastrar imágenes/videos y teclas de desarrollador (F12, Ctrl+Shift+I/J/C, Ctrl+U).
- **Videos sin precarga completa** (`preload="metadata"`) — no descarga videos innecesarios al entrar.

## 📋 Rutas disponibles

| Ruta | Descripción |
|------|-------------|
| `/` | Página principal (Hero, About, Projects, Testimonials, Contact) |
| `/blog` | Listado de artículos del blog |
| `/blog/[slug]` | Artículo individual del blog |
| `/proyectos/[slug]` | Página individual de cada proyecto del portafolio |
| `/api/contact` | API POST para recibir solicitudes de cotización |

## 🛠️ Instalación y desarrollo local

```bash
# Clonar el repositorio
git clone https://github.com/PieroanLazz/pagina_jhenn.git
cd pagina_jhenn/nodo-lab

# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run dev

# Abrir en el navegador
# http://localhost:3000
```

## 📦 Despliegue en Vercel

1. Sube este código a tu repositorio de GitHub: `https://github.com/PieroanLazz/pagina_jhenn`
2. Ve a [Vercel](https://vercel.com/) e importa el repositorio.
3. Configura el proyecto:
   - **Framework preset:** Next.js
   - **Directorio raíz:** `nodo-lab` (si el repo contiene la carpeta nodo-lab)
   - **Variables de entorno:** no son obligatorias para el funcionamiento básico
4. Haz clic en **Deploy**.

Tu sitio quedará publicado en: `https://pagina-jhenn.vercel.app` (o el dominio que elijas).

## 📷 Fotos y videos necesarios

Para que el sitio quede completo, sube estos archivos a `public/images/`:

### Videos (en `public/images/videos/`)
- `diseño 3d.mp4` — video de diseño 3D
- `arquitectura.mp4` — video de arquitectura
- `sistemas_dividido.mp4` — video de sistemas

### Imágenes
- `logo.png` — logo de NODO
- `icon.png` — ícono del sitio (favicon)
- `opengraph-image.png` — imagen para compartir en redes sociales (1200x630 px)
- Las imágenes de los proyectos ya están incluidas.

## 📬 Formulario de contacto

El formulario envía los datos a `/api/contact` y los guarda en `src/data/leads.json`.

Si quieres recibir los leads por correo electrónico, configura un servicio de email (Resend, SendGrid, Nodemailer, etc.) dentro de `src/app/api/contact/route.js` donde está el bloque comentado:

```javascript
// Ejemplo con Resend (descomentar y configurar):
/*
if (process.env.RESEND_API_KEY) {
  const { Resend } = require("resend");
  const resend = new Resend(process.env.RESEND_API_KEY);
  await resend.emails.send({
    from: "NODO Studio <noreply@nodolab.pe>",
    to: [email],
    subject: "Confirmación de cotización — NODO Studio",
    text: `Hola ${name}, recibimos tu solicitud de ${service}.`,
  });
}
*/
```

## 🌍 Información de la empresa

Configurada en `src/data/siteConfig.js`:

- **Nombre:** NODO SAC / NODO STUDIO
- **Web:** https://nodolab.pe
- **Email:** nodolabstudio.pe@gmail.com
- **Teléfono:** +51 947 388 523
- **Dirección:** Av. Santa Catalina 631, Lima, Perú
- **Sedes:** Lima, Piura, Chiclayo
- **Horario:** Lun – Sáb · 9:00 a.m. – 6:00 p.m.

## 📸 Screenshots

![Pantalla 1](imagenes/nodo-lab-studio/readme1.png)
![Pantalla 2](imagenes/nodo-lab-studio/readme2.png)
![Pantalla 3](imagenes/nodo-lab-studio/readme3.png)

## 📄 Licencia

MIT License — ver archivo `LICENSE`.

---

**Desarrollado con ❤️ para NODO Studio — Perú**
