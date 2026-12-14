# UI_profileCard launcher

CCBY Miguel Gea, 14 dic, 2026 v1.0 

Tarjeta de presentación. Objetivos: 

* Tener perfil personal (foto, contacto, redes sociales) en una única tarjeta
* Ser un "launcher" de proyectos y contenidos de formación
* Que se pueda instalar como WepApp
* Que se pueda compartir ficha como recurso (a través de WhatsApp, Drive..)
* Que se pueda editar contenido fácilmente (usando JSON)
* Que se pueda instalar rápidamente como página personal en GitHub
* Adaptado al móvil
* Basado en un [diseño predefinido](https://codepen.io/kiaraelix/pen/NPxMEMd)



Estilos de diseño UI en repositorio:  https://github.com/mgea/UI_Cards

ProfileCard-launcher: https://github.com/mgea/UI_profileCard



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



