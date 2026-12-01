# 📦 Docu-Tools Kit

<div align="center">

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7.3.7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Suite completa de herramientas para procesamiento de imágenes, PDFs y Videos**

</div>

---
## 📸 Fotos del proyecto

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/90742948-824c-4c10-a887-dfe2b30ca826" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/09ff72d0-d09e-4105-9577-ca97e466cf50" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8cf1b9d6-b138-4b49-82c8-1ca920fb39fe" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/49988276-2979-488c-8431-706cda00505a" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b6677b9d-87d4-4d6c-95e2-c0667f768894" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/da553e54-784c-4577-b0dd-a566ffb573e9" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5b18c98c-df7f-41a6-8e20-254f7bb1fcbc" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3bf790bb-b553-4997-9f6d-72fc62b18db3" />



## 📋 Web Demo

https://docutoolskit.em4nu3l69dll.dev/

## 📋 Descripción

**Docu-Tools Kit** es una aplicación web moderna y completa que ofrece un conjunto de herramientas profesionales para el procesamiento de imágenes y documentos PDF. Todas las operaciones se realizan **100% en el navegador**, sin un backend propio para subir documentos. Algunas funciones descargan motores, modelos y recursos de terceros al iniciarse.

### 🔒 Privacidad y Seguridad

- ✅ **Procesamiento local**: Todos los archivos se procesan directamente en tu navegador
- ✅ **Sin servidores**: No se almacenan ni transmiten archivos a servidores externos
- ✅ **Código abierto**: Código completamente transparente y auditable
- ✅ **Sin registro**: No requiere crear cuenta ni proporcionar datos personales

---

## ✨ Características

### 🖼️ Herramientas de Imagen

| Herramienta | Descripción |
|------------|-------------|
| **Comprimir Imagen** | Reduce el peso de tus imágenes manteniendo la mejor calidad posible |
| **Redimensionar Imagen** | Cambia el tamaño por píxeles o porcentaje con precisión |
| **Recortar Imagen** | Recorta partes específicas de la imagen seleccionando un área |
| **Convertir a JPG** | Convierte PNG, GIF, TIF, PSD, SVG, WEBP o RAW a JPG por lotes |
| **Convertir desde JPG** | Transforma imágenes JPG a PNG o GIF fácilmente |
| **Editor de Fotos** | Aplica filtros, efectos, rotaciones y transformaciones a tus imágenes |
| **Girar Imagen** | Gira múltiples imágenes JPG, PNG o GIF simultáneamente |
| **Marca de Agua** | Añade texto o imágenes como marca de agua a tus fotografías |
| **HTML a Imagen** | Convierte HTML estático a PNG en una vista previa aislada |
| **Remover Fondo** | Elimina el fondo de tus imágenes automáticamente

### 📄 Herramientas de PDF

| Herramienta | Descripción |
|------------|-------------|
| **Unir PDF** | Combina múltiples archivos PDF en un solo documento |
| **Dividir PDF** | Extrae páginas específicas o divide un PDF en múltiples archivos |
| **Comprimir PDF** | Reduce el tamaño de archivos PDF manteniendo la calidad |
| **PDF a Word** | Extrae texto de un PDF y lo exporta como documento DOC editable |
| **PDF a JPG** | Extrae imágenes de un PDF o convierte cada página a JPG |
| **JPG a PDF** | Convierte imágenes JPG a documentos PDF con orientación personalizable |

### 🎬 Herramientas de Video  (NUEVO)

| Herramienta | Descripción |
|------------|-------------|
| **MP4 a GIF** | Convierte videos MP4 en GIFs animados de alta calidad con control de FPS, calidad y tamaño |
| **Convertir Video** | Convierte cualquier formato de video (MP4, WebM, MOV, AVI, MKV, WMV) a otro formato compatible |

---

## 🚀 Instalación

### Requisitos Previos

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0

### Pasos de Instalación

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/em4nu3i69dll/docu-tools-kit-demo.git
   cd docu-tools-kit-demo
   ```

2. **Instalar dependencias**
   ```bash
   npm installl
   ```

3. **Iniciar servidor de desarrollo**
   ```bash
   npm run dev
   ```

4. **Abrir en el navegador**
   ```
   http://localhost:5173
   ```

### 🏗️ Construcción para Producción

   ```
   npm run build
   ```

Los archivos optimizados se generarán en la carpeta `dist/`.

---

## 💻 Uso

### Desarrollo

```bash
# Iniciar servidor de desarrollo
npm run dev

# Ejecutar linter
npm run lint

# Vista previa de producción
npm run preview
```

### Navegación

1. Accede a la aplicación en tu navegador
2. Selecciona la herramienta que necesitas desde la página principal
3. Arrastra y suelta tus archivos o haz clic para seleccionarlos
4. Configura las opciones según tus necesidades
5. Procesa y descarga los resultados

### Ejemplos de Uso

#### Comprimir Imágenes
- Arrastra una o múltiples imágenes
- Ajusta la calidad y resolución máxima
- Descarga las imágenes comprimidas

#### Unir PDFs
- Selecciona múltiples archivos PDF
- Reordena las páginas si es necesario
- Genera y descarga el PDF unificado

#### Convertir Formatos
- Sube imágenes en el formato origen
- Selecciona el formato destino
- Descarga los archivos convertidos

#### Remover Fondo
- Arrastra hasta 20 imágenes simultáneamente
- Procesa individualmente o todas a la vez
- Descarga imágenes individuales o todas en un ZIP
- Resultado en PNG con transparencia perfecta

#### MP4 a GIF
- Sube un video MP4 (hasta 45 segundos)
- Ajusta FPS (5-30), calidad (1-30) y ancho máximo (200-800px)
- Procesa los primeros 45 segundos automáticamente si el video es más largo
- Descarga el GIF generado con alta calidad

#### Convertir Video
- Sube cualquier formato de video (MP4, WebM, MOV, AVI, MKV, WMV)
- Selecciona el formato de salida deseado
- Convierte entre formatos manteniendo la calidad
- Procesamiento 100% local usando FFmpeg.wasm


## 🛠️ Tecnologías

### Frontend

- **[React 19.2.0](https://react.dev/)** - Biblioteca de UI
- **[Vite 7.2.4](https://vitejs.dev/)** - Build tool y dev server
- **[React Router DOM 7.11.0](https://reactrouter.com/)** - Enrutamiento
- **[Framer Motion 12.23.26](https://www.framer.com/motion/)** - Animaciones
- **[Lucide React 0.562.0](https://lucide.dev/)** - Iconos

### Procesamiento de Archivos

- **[browser-image-compression 2.0.2](https://github.com/Donaldcwl/browser-image-compression)** - Compresión de imágenes
- **[@imgly/background-removal 1.3.0](https://github.com/imgly/background-removal-js)** - Eliminación de fondos
- **[pdf-lib 1.17.1](https://pdf-lib.js.org/)** - Manipulación de PDFs
- **[pdfjs-dist 5.4.530](https://mozilla.github.io/pdf.js/)** - Renderizado de PDFs
- **[html2canvas 1.4.1](https://html2canvas.hertzen.com/)** - Conversión HTML a imagen
- **[react-easy-crop 5.5.6](https://github.com/ricardo-ch/react-easy-crop)** - Recorte de imágenes
- **[jszip 3.10.1](https://stuk.github.io/jszip/)** - Manejo de archivos ZIP
- **[file-saver 2.0.5](https://github.com/eligrey/FileSaver.js/)** - Descarga de archivos
- **[react-dropzone 14.3.8](https://react-dropzone.js.org/)** - Drag & drop de archivos
- **[@ffmpeg/ffmpeg 0.12.15](https://ffmpegwasm.netlify.app/)** - Conversión de video en el navegador
- **[@ffmpeg/util 0.12.2](https://ffmpegwasm.netlify.app/)** - Utilidades para FFmpeg.wasm

## 🎨 Características de Diseño

- **Interfaz moderna**: Diseño glassmorphism con efectos de vidrio
- **Responsive**: Adaptable a todos los dispositivos (móvil, tablet, desktop)
- **Animaciones fluidas**: Transiciones suaves con Framer Motion
- **Tema oscuro**: Interfaz optimizada para uso prolongado
- **UX intuitiva**: Drag & drop, feedback visual, y controles claros

## 📝 Licencia

Este proyecto esta libre para que lo utilicen de la forma que mas les guste, son libres de modificarlo y subirlo las veces que quieran a donde ustedes quieran siempre y cuando den los creditos correspondientes.

## 👤 Autor

**Emanuel Nazareno Duarte (EM4NU3L69dll)**

- 🌐 Website: [em4nu3l69dll.dev](https://em4nu3l69dll.dev)
- 💼 GitHub: [@em4nu3i69dll](https://github.com/em4nu3i69dll)


## Actualización 0.0.1

- La previsualización HTML se abre en un iframe aislado, sin scripts, formularios ni conexiones externas. Conserva HTML y CSS estáticos e imágenes incrustadas en base64.
- Límite de 200.000 caracteres para HTML y 32 megapíxeles para su exportación.
- El texto extraído de PDF se escapa antes de generar el documento Word.
- El worker de PDF.js se sirve desde la aplicación con la misma versión que el lector.
- Corregidas importaciones que impedían abrir las pantallas de PDF a Word y PDF a JPG.
- Actualizadas las dependencias con correcciones disponibles dentro de sus versiones compatibles.

Ejecutá `npm test` para las comprobaciones de exportación y política de contenido.

### Dependencia pendiente

`npm audit` mantiene dos alertas altas asociadas a la misma dependencia Zod que utiliza el motor de eliminación de fondos. El proveedor todavía requiere Zod 3 y también incluye código de esa versión dentro de su distribución. Cambiar solo la versión transitiva no corrige ese código incorporado. No se fuerza una versión mayor incompatible ni se oculta la alerta. El seguimiento corresponde a [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5).

## Autoría y derechos

Desarrollo propio de **Emanuel Nazareno Duarte (EM4NU3L69dll)**. Se conserva la licencia y los permisos de uso ya publicados. [Alcance y condiciones](AUTORIA.md).
