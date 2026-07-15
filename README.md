# 👟 La Tienda de Ian — Vintage & Thrift Sneaker Shop

Este es un proyecto académico de una tienda virtual moderna, de alto rendimiento y totalmente responsiva, especializada en zapatillas vintage y de segundo uso (*thrift/vintage sneakers*). 

Dado que está diseñado para ser alojado de forma estática en **GitHub Pages**, el proyecto utiliza una arquitectura de cliente pura (sin servidor ni base de datos activa), logrando una experiencia fluida e interactiva.

---

## 🛠️ Arquitectura y Tecnologías
1. **Frontend:** HTML5 semántico estructurado.
2. **Estilos:** **Tailwind CSS** (vía CDN Oficial) con una paleta personalizada estilo *streetwear* urbano (modo oscuro por defecto, acentos verde neón/lime, tipografías modernas).
3. **Tipografías:** `Space Grotesk` (para títulos agresivos y estilo técnico) y `Plus Jakarta Sans` (para un cuerpo de texto limpio y legible).
4. **Iconos:** **Lucide Icons** (vía CDN unpkg) renderizados dinámicamente.
5. **Base de Datos Estática:** `zapatillas.json` con 8 modelos reales y curados de Nike, Adidas, Jordan y New Balance.
6. **Lógica de Negocio (`app.js`):** 
   - Carga dinámica asíncrona (`fetch`).
   - Generación dinámica de filtros según el JSON (escalable).
   - Filtrado y ordenamiento en tiempo real en el cliente.
   - Carrito de compras persistente en `localStorage`.
   - Regla de negocio de segundo uso: **Stock limitado a 1 unidad por modelo** (con feedback visual interactivo).
   - Generación automática de pedidos estructurados para **WhatsApp Web** con emojis.

---

## 🚀 Cómo Ejecutar el Proyecto en tu Máquina Local

Debido a que el navegador restringe las peticiones `fetch` de archivos locales (CORS) cuando se abre un archivo HTML haciendo doble clic (`file://`), **es necesario ejecutar el proyecto utilizando un servidor local de desarrollo**. 

Aquí tienes las 3 formas más rápidas de hacerlo:

### Opción A: Con Python (Si ya lo tienes instalado)
Abre la terminal en la carpeta del proyecto (`C:\ianweb`) y ejecuta:
```bash
python -m http.server 8000
```
Luego, abre tu navegador e ingresa a: `http://localhost:8000`

### Opción B: Con Node.js / npm (Si tienes Node)
Ejecuta el siguiente comando rápido en tu terminal:
```bash
npx serve
```
Y abre la URL que se te indique en pantalla (normalmente `http://localhost:3000` o `http://localhost:5000`).

### Opción C: Con VS Code (Extensión Live Server)
1. Abre la carpeta `C:\ianweb` en **Visual Studio Code**.
2. Instala la extensión **Live Server** (creada por Ritwick Dey).
3. Haz clic en el botón **"Go Live"** en la esquina inferior derecha de VS Code.
4. Tu navegador se abrirá automáticamente con el proyecto listo.

---

## 🎨 Personalización del Número de WhatsApp
Por defecto, los pedidos se dirigen al número ficticio configurado en `app.js`. Para cambiar el número del receptor (Ian), abre `app.js` y modifica la siguiente línea en la parte superior:

```javascript
// Configuración de WhatsApp (Código de país + número, sin espacios ni símbolos)
const WHATSAPP_PHONE = '51987654321'; // Ejemplo: 51 (Perú) + 987654321
```

---

## 📦 Despliegue en GitHub Pages

Para subir el proyecto a producción de forma gratuita en GitHub Pages:
1. Crea un repositorio público en GitHub (por ejemplo, `la-tienda-de-ian`).
2. Sube tus tres archivos principales (`index.html`, `app.js`, `zapatillas.json`) a la rama principal (`main` o `master`).
3. Ve a la pestaña **Settings** (Configuración) de tu repositorio.
4. En el menú de la izquierda, selecciona **Pages**.
5. Bajo la sección **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`, luego haz clic en **Save**.
6. ¡Listo! En un par de minutos tu tienda virtual estará disponible en la URL provista por GitHub (`https://tu-usuario.github.io/la-tienda-de-ian/`).
