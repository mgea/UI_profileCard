# UI_profileCard launcher

CCBY Miguel Gea, 14 dic, 2026 v1.0 

Tarjeta de presentación. Objetivos: 

* Tener perfil personal (foto, contacto, redes sociales) en una única tarjeta
* Ser un "launcher" de proyectos y contenidos de formación
* Que se pueda compartir ficha como recurso (a través de WhatsApp, Drive..)
* Que se pueda editar contenido fácilmente (usando JSON)
* Que se pueda instalar rápidamente desde una página personal en GitHub
* Que se pueda instalar como WepApp (aplicacion nativa) 
* Adaptado al móvil
* Basado en un [diseño predefinido](https://codepen.io/kiaraelix/pen/NPxMEMd)



Estilos de diseño UI en repositorio:  https://github.com/mgea/UI_Cards

ProfileCard-launcher: https://github.com/mgea/UI_profileCard

<img src="./_gemini/demo_gemini.png" alt="demo_gemini" style="zoom: 25%;" />

## Prompt 



> Desarrollar una Single Page Application (SPA) autocontenida (HTML, CSS y JS) que funcione como una tarjeta de presentación digital interactiva (*profile card / launcher*) optimizada para dispositivos móviles (PWA).
>
> **1. Carga de Datos (JSON):**
>
> - Al iniciar, la app debe intentar cargar automáticamente `./autoload.json` mediante `fetch()`.
> - **Fallback:** Si el archivo no existe o falla la carga, mostrar en la parte superior una zona compacta de **Drag & Drop** (y selector de archivo) para cargar un `.json` localmente. Incluir un botón opcional para descargar/ver un `autoload.json` de ejemplo.
>
> **2. Estructura y Contenido (alimentado desde el JSON):**
>
> - **Cabecera:** Foto de perfil circular (que hace zoom cuando está mouse over), nombre completo, descripción de 2-3 líneas y lista de hashtags.
> - **Redes Sociales:** Lista horizontal dinámica (variable según el JSON) con icono y enlace de cada red. Renderizar usando iconos de **FontAwesome** (seleccionando dinámicamente el icono de marca más adecuado según el nombre, ej. `fa-linkedin`, `fa-github`, `fa-instagram`, `fa-youtube`, o un icono de enlace genérico si no coincide) usando el color de acento. El nombre se muestra como  alt en mouseover.
> - **Pestañas de Contenido:** Dos pestañas interactivas: **"Productos"** y **"Formación"**. Cada una muestra una lista de tarjetas compactas con: imagen cuadrada a la izquierda, título, subtítulo y botón de acción a la derecha (`>` / chevron) que abre el enlace correspondiente.
> - **Barra de Acciones Inferiores:**
>   1. **Compartir:** Usar la *Web Share API* (`navigator.share`) para abrir el selector nativo del móvil (WhatsApp, Drive, etc.). Si el navegador no lo soporta (ej. escritorio), copiar la URL al portapapeles y mostrar un toast de confirmación.
>   2. **Instalar / Acceso directo:** Configurar la app como **PWA** (incluir configuración de `manifest` y *Service Worker* básico). El botón debe disparar el evento `beforeinstallprompt` en Android/Chrome, o mostrar un modal breve con instrucciones ("Pulsa Compartir -> Añadir a pantalla de inicio") si se abre desde iOS/Safari.
> - **Footer:** Mostrar los metadatos leídos del objeto `footer` del JSON: ID de proyecto, versión, fecha y licencia **CC-BY** con enlace a la asignatura *"Creatividad e IA"*.
>
> **3. Diseño, Layout y Responsive (Estilo \*Minimalist Clean Profile\*):**
>
> - **Estética:** Diseño sobrio y elegante inspirado en el diseño suizo/minimalista, con bordes sutiles, espaciado preciso y tipografía **Inter** (Google Fonts).
> - **Viewport Móvil (Sin scroll global):** En móvil, la tarjeta debe ocupar el alto exacto de la pantalla (`100dvh`) sin scroll horizontal (`overflow-x: hidden`) ni scroll vertical de página. Si los elementos de las pestañas superan el espacio disponible, el scroll debe ocurrir **únicamente dentro del contenedor de la lista** de la pestaña activa, manteniendo fijos la cabecera, los botones inferiores y el footer.
> - **Tema Claro / Oscuro:** Selector fluido en la esquina superior para alternar entre Modo Claro (fondos neutros suaves `#F8FAFC` / `#FFFFFF`) y Modo Oscuro (`#0F172A` / `#1E293B`).
> - **Color Primario:** Azul Midnight Blue (`#191970`) para el Modo Claro, adaptándose automáticamente a un tono azul/índigo luminoso (ej. `#7B8CDE` o `#818CF8`) en Modo Oscuro para mantener el contraste y la accesibilidad.
>
> **4. Entregables:**
>
> - Proporciona el código completo y funcional, junto con la estructura exacta del archivo `autoload.json` de ejemplo con datos realistas para probar todas las secciones. 
>
> - *(Opcional: pega aquí debajo el código CSS/HTML de referencia del CodePen https://codepen.io/kiaraelix/pen/NPxMEMd o de VibeCodingCards si quieres que copie su estructura exacta).*



Análisis: 

**Arquitectura de datos**: (*Direct Drag & Drop File Loader Zone*) La lógica de `fetch('./autoload.json')` con fallback a un área de *Drag & Drop* es excelente y muy clara para una IA.

**Estructura visual:** La jerarquía (Avatar -> Nombre -> Bio -> Hashtags -> Redes -> Pestañas -> Lista de items -> Acciones -> Footer) está descrita en orden lógico de lectura.

**Sistema de diseño:** Definir la fuente (`Inter`), el color primario (`#191970`), el estilo (Suizo/Minimalista) y los detalles (badge de disponibilidad con pulso, modo claro/oscuro) ayuda mucho a que el resultado no sea genérico.



**Refinement of Design System**:

- Header inspired by `[https://mgea.github.io/TSBuilder/](https://mgea.github.io/TSBuilder/)` with institutional/brand identity.
- Organic color palette featuring soft cream, beige, and terracotta accents (`#D96B43`).
- Integrated **FontAwesome 6** with dynamic icon mapping for social media and platforms (Twitter, Instagram, GitHub, CodePen, LinkedIn, YouTube, etc.).
- **FontAwesome 6 Icon Mapping**: `getSocialIconClass()` maps platform names directly to FontAwesome brand icons (e.g., Twitter/X, Instagram, GitHub, LinkedIn).

- **Embedded Container Normalizer**: `makeResponsiveEmbed()` processes raw HTML embed strings and resizes `iframe` and `embed` elements dynamically using CSS `clamp()`.



### 1. Arquitectura y Stack Tecnológico

- **Modelo SPA Autocontenido:** Aplicación desarrollada en *Vanilla Web Stack* (HTML5 semántico, CSS3 moderno y JavaScript ES6+ puro), sin *frameworks* externos (React/Vue), lo que garantiza carga instantánea y portabilidad en un único paquete o archivo.

- **Dependencias Externas Mínimas (CDN):**

  - **Tipografía:** Google Fonts (`Inter`) para garantizar legibilidad y estética suiza.
  - **Iconografía:** FontAwesome (vía CDN) para renderizado dinámico de iconos vectoriales de marcas e interfaz.

- **Patrón *Data-Driven UI*:** La interfaz actúa como una plantilla vacía que se carga dinámicamente a partir de un esquema de datos externo (`JSON`), separando por completo la lógica y el diseño del contenido.

  

### 2. Gestión de Datos  (Data Layer)

- **Carga Asíncrona Inicial:** Uso de la API nativa `fetch()` con manejo de promesas (`async/await`) para leer `./autoload.json` al instanciar el DOM. 
- **Sistema de *Fallback* Interactivo:** Manejo de errores de red o ausencia de archivo mediante la **FileReader API** y eventos **HTML5 Drag & Drop** (`dragover`, `drop`), permitiendo inyectar un archivo `.json` local en tiempo de ejecución.
- **Generación de Datos en Memoria:** Creación dinámica de un `Blob` o `Data URL` para permitir la descarga o visualización de un JSON de ejemplo sin depender del servidor.

> **Arquitectura de datos**: (*Direct Drag & Drop File Loader Zone*) La lógica de `fetch('./autoload.json')` con fallback a un área de *Drag & Drop* es excelente y muy clara para una IA.



### 3. Capacidades PWA y APIs Nativas del Navegador

- **Instalabilidad (Web App Manifest):** Configuración de metadatos (`manifest.json` o inyectado vía *Data URI* / `Blob` si es un único HTML) con `display: standalone`, iconos y colores de tema.
- **Ciclo de Vida Offline (Service Worker):** Registro de un *Service Worker* básico para habilitar los criterios de instalabilidad de los navegadores modernos y cachear los recursos estáticos esenciales.
- **Gestión Multiplataforma de Instalación:**
  - **Chromium/Android:** Interceptación y almacenamiento del evento `beforeinstallprompt` para disparar el diálogo nativo de instalación bajo demanda.
  - **iOS/Safari:** Detección de *User-Agent* para ofrecer un flujo alternativo (modal informativo) ante la ausencia de soporte para `beforeinstallprompt` en WebKit.
- **Integración con el Sistema Operativo:** Implementación de la **Web Share API** (`navigator.share`) con degradación elegante (*graceful degradation*) hacia la **Clipboard API** (`navigator.clipboard.writeText`) acompañada de notificaciones no intrusivas (*Toast UI*).
- Necesita los siguientes archivos: 

```
├── index.html
├── autoload.json
├── manifest.webmanifest
├── sw.js
├── logo.jpg
└── favicon.ico
```

**`index.html` (El núcleo y la interfaz):** Es el punto de entrada de la aplicación. Contiene toda la estructura visual, los estilos adaptativos (modo claro/oscuro y control de viewport móvil `100dvh`), la lógica de renderizado y los enlaces críticos en su cabecera (`<head>`) hacia el manifiesto (`manifest.webmanifest`) y los iconos, además del script que registra el Service Worker (`sw.js`) y gestiona el botón de instalación.

**`autoload.json` (La base de datos):** Almacena todo el contenido dinámico de la tarjeta (nombre, biografía, avatar, hashtags, enlaces a redes sociales, listas de productos, formación y metadatos del pie de página). Al separarlo del HTML, puedes actualizar la información de la tarjeta editando solo este archivo sin tocar el código de la aplicación.   

```
{
  "profile": {
    "name": "Elena Valdés",
    "avatar": "https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?auto=format&fit=crop&w=400&q=85",
    "bio": "Diseñadora de Producto Digital & Consultora en IA Generativa. Ayudo a equipos creativos a integrar flujos de trabajo inteligentes y sistemas de diseño escalables.",
    "hashtags": [
      "#ProductDesign",
      "#CreatividadIA",
      "#DesignSystems",
      "#UXStrategy"
    ]
  },
  "socials": [
    {
      "name": "LinkedIn",
      "url": "https://linkedin.com"
    },
    {
      "name": "GitHub",
      "url": "https://github.com"
    },
    {
      "name": "Instagram",
      "url": "https://instagram.com"
    },
    {
      "name": "YouTube",
      "url": "https://youtube.com"
    },
    {
      "name": "X",
      "url": "https://x.com"
    },
    {
      "name": "Portfolio Web",
      "url": "https://example.com"
    }
  ],
  "productos": [
    {
      "title": "Swiss UI Kit + AI Prompts",
      "subtitle": "Sistema de diseño minimalista para Figma con librería de prompts integrados.",
      "image": "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/swiss-ui-kit"
    },
    {
      "title": "PromptCraft Studio",
      "subtitle": "Aplicación web para versionar, evaluar y compartir flujos de IA generativa.",
      "image": "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/promptcraft"
    },
    {
      "title": "Guía de Diseño Editorial Digital",
      "subtitle": "E-book práctico sobre retículas suizas, tipografía y microinteracciones.",
      "image": "https://images.unsplash.com/photo-1544716278-ca5e3f4abd8c?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/guia-editorial"
    },
    {
      "title": "Minimal Icons Pack (400+ SVG)",
      "subtitle": "Colección de iconos geométricos con trazo consistente de 1.5px.",
      "image": "https://images.unsplash.com/photo-1611162617474-5b21e879e113?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/icons-pack"
    }
  ],
  "formacion": [
    {
      "title": "Máster en Creatividad e Inteligencia Artificial",
      "subtitle": "Dirección de arte generativa, prototipado rápido y ética en IA aplicada.",
      "image": "https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/master-creatividad-ia"
    },
    {
      "title": "Workshop: Sistemas de Diseño con Tokens",
      "subtitle": "Arquitectura multiplataforma y sincronización automatizada Figma-Código.",
      "image": "https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/workshop-tokens"
    },
    {
      "title": "Mentoría 1:1 Portfolio & Carrera UX",
      "subtitle": "Sesiones personalizadas de revisión de casos de estudio y posicionamiento.",
      "image": "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=200&q=80",
      "url": "https://example.com/mentoria"
    }
  ],
  "footer": {
    "projectId": "PRJ-2026-CARD01",
    "version": "v1.2.0",
    "date": "2026",
    "license": "CC-BY 4.0",
    "courseName": "Creatividad e IA",
    "courseUrl": "https://www.ugr.es"
  }
}


```











**`manifest.webmanifest` (La identidad de la app):** Es el archivo de configuración que le dice al sistema operativo (Android/Windows/macOS) cómo comportarse al instalarse. Define el nombre completo y corto de la app, la URL de inicio (`start_url`), el color de tema de la barra superior (`theme_color`), la orientación vertical (`portrait`), los iconos y el modo de visualización `standalone` (para abrirse como una app nativa sin la barra de direcciones del navegador).   

```
{
  "name": "Tarjeta de Presentación Digital",
  "short_name": "Perfil Digital",
  "description": "Tarjeta de presentación digital interactiva y launcher móvil.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#000000",
  "theme_color": "#191970",
  "icons": [
    {
      "src": "./logo.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "./logo.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "./logo.png",
      "sizes": "1024x1024",
      "type": "image/png",
      "purpose": "any"
    }
  ]
}
```

**`sw.js` (El Service Worker — motor offline y requisito de instalación):** Es un script que se ejecuta en segundo plano independiente de la página web. Intercepta las peticiones de red para guardar los archivos esenciales en la caché del dispositivo, permitiendo que la app cargue de forma instantánea y funcione incluso sin conexión a internet (estrategia *Network-First* para `autoload.json` y *Stale-While-Revalidate* para los recursos estáticos). En Android/Chrome, tener un Service Worker activo es un requisito obligatorio para habilitar la instalación nativa.   

**`logo.jpg` / `logo.png` (El icono de la aplicación):** Es la imagen que el sistema operativo utilizará como icono en la pantalla de inicio, en el cajón de aplicaciones y en la pantalla de carga (*splash screen*). Para que Android acepte la instalación nativa con este icono en lugar de mostrar uno genérico de Chrome, el archivo debe estar en formato **PNG** (`logo.png`) con una resolución mínima de 512×512 píxeles y coincidir exactamente con lo declarado en `manifest.webmanifest`.   

**`favicon.ico` (El icono de pestaña):** Es el icono clásico de baja resolución que muestran los navegadores web en la pestaña del navegador, en la barra de marcadores o en el historial cuando se visita la página desde un ordenador.







# Mejoras 

### 1 - Sobre la instalacion como webApp

* Cuando un usuario abre la URL por primera vez desde el navegador, la barra inferior muestra dos botones al 50% de ancho: **Compartir** e **Instalar App**. El comportamiento al pulsar **Instalar App** depende del sistema operativo:

  * **En Android (Google Chrome / Edge):** Al cargar la página bajo HTTPS con el `manifest.webmanifest` y el `sw.js` válidos, el navegador dispara internamente el evento `beforeinstallprompt`. La aplicación captura y guarda este evento; cuando el usuario pulsa **Instalar App**, se abre directamente el cuadro de diálogo nativo del sistema operativo mostrando tu icono (`logo.png`) y el botón **Instalar**.

  - **En iOS (iPhone / iPad con Safari):** Apple no permite disparar la instalación mediante código JavaScript. Al detectar que el dispositivo es iOS, el botón abre el modal con las instrucciones visuales (*"Pulsa Compartir → Añadir a pantalla de inicio"*), utilizando las etiquetas `<link rel="apple-touch-icon">` y `<meta name="apple-mobile-web-app-capable">` del `<head>` para configurar el acceso directo.

  - **En navegadores internos (WhatsApp, Instagram, Telegram) o escritorio:** Si el navegador no soporta la instalación o aún no ha disparado el evento, el modal muestra un aviso indicando cómo abrir la web en el navegador principal o instalarla desde el menú del navegador (`⋮`).

### 2. Durante la instalación

- **Android / Chrome:** Al confirmar en el diálogo nativo, Android descarga los recursos definidos en `sw.js` (`index.html`, `autoload.json`, `logo.png`, `favicon.ico`) para permitir el uso sin conexión, genera un icono independiente en el cajón de aplicaciones y en la pantalla de inicio, y dispara el evento `appinstalled`.
- **iOS / Safari:** Al completar *"Añadir a pantalla de inicio"*, Safari crea el acceso directo en el escritorio del iPhone/iPad con el título y el icono configurados.

### 3. Una vez instalada (Ejecución en modo *Standalone*)

Cuando el usuario abre la tarjeta desde el icono de su pantalla de inicio (o inmediatamente tras aceptar la instalación en Android), la aplicación cambia su estado y apariencia:

- **Detección automática:** Mediante la consulta `window.matchMedia('(display-mode: standalone)').matches` (y `window.navigator.standalone` en iOS) más el evento `appinstalled`, la aplicación reconoce que ya no se está ejecutando dentro de una pestaña del navegador.
- **Ocultación del botón de instalar:** El botón ``Instalar App`` se oculta (`display: none`) y se añade la clase `.single-action` a la barra inferior, haciendo que el botón ``Compartir`` se expanda automáticamente al **100% del ancho**.
- **Experiencia de app nativa:** Se eliminan la barra de direcciones y los controles del navegador; la tarjeta ocupa el `100dvh` exacto de la pantalla, pinta la barra de estado superior del móvil con el color `#191970` (o `#0F172A` en modo oscuro) y funciona incluso sin conexión a internet gracias a la caché del Service Worker.

