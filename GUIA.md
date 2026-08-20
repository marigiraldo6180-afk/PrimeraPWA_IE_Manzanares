Para este laboratorio, utilizaremos un entorno en la nube como **Google IDX o DevTools del navegador**. Construiremos una aplicación básica pero profesional llamada **"Poke-Clima PWA"** que consumirá la **PokeAPI** en tiempo real (Módulo 2) e implementará un **Service Worker** para soporte sin conexión, depurando todo desde la consola y midiendo el rendimiento (Módulo 1).

A continuación, tienes la guía docente completa, paso a paso, con los bloques de código y el protocolo de pruebas estructurado para tu clase.

---

### Estructura de Archivos del Proyecto

Pide a tus estudiantes que creen una carpeta limpia en Google IDX con estos 4 archivos fundamentales:

```text
 ├── index.html        (Interfaz visual y registro del Service Worker)
 ├── manifest.json     (Metadatos de instalación móvil)
 ├── sw.js             (Service Worker - Tolerancia a fallos offline)
 └── app.js            (Lógica de red, asincronismo y renderizado)
```

---

### 1. Los Bloques de Código de la PWA

#### A. La Interfaz Visual (`index.html`)

Este archivo define la interfaz de la aplicación. Es crucial explicarles que para cumplir con los estándares de usabilidad, la web debe incluir etiquetas de diseño responsivo y registrar el Service Worker al cargar.

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Poke-Clima PWA</title>
    <link rel="manifest" href="manifest.json" />
    <meta name="theme-color" content="#ef5350" />
    <style>
      body {
        font-family: "Segoe UI", sans-serif;
        background-color: #121212;
        color: #fff;
        text-align: center;
        margin: 0;
        padding: 20px;
      }
      .container {
        max-width: 500px;
        margin: 0 auto;
      }
      h1 {
        color: #ef5350;
      }
      button {
        background-color: #ef5350;
        color: white;
        border: none;
        padding: 12px 24px;
        font-size: 16px;
        border-radius: 8px;
        cursor: pointer;
        margin-top: 10px;
        transition: 0.3s;
      }
      button:hover {
        background-color: #d32f2f;
      }
      .card {
        background-color: #1e1e1e;
        padding: 20px;
        border-radius: 12px;
        margin-top: 20px;
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
        display: none;
      }
      .card img {
        width: 120px;
        height: 120px;
      }
      #loading {
        display: none;
        color: #ffeb3b;
        margin-top: 15px;
      }
      #error-msg {
        color: #ff5252;
        margin-top: 15px;
        font-weight: bold;
      }
      .offline-badge {
        background-color: #ff9800;
        color: black;
        padding: 5px;
        border-radius: 4px;
        display: none;
        font-size: 12px;
        margin-bottom: 10px;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <div id="offline-badge" class="offline-badge">
        Modo sin conexión activo
      </div>
      <h1>Explorador PokeAPI</h1>
      <p>Consumiendo datos en tiempo real mediante programación asíncrona.</p>

      <button id="fetch-btn">Cargar Pokémon Aleatorio</button>
      <div id="loading">Consultando base de datos remota...</div>
      <div id="error-msg"></div>

      <div id="poke-card" class="card">
        <h2 id="poke-name">Nombre</h2>
        <img id="poke-img" src="" alt="pokemon" />
        <p>
          ID: <span id="poke-id"></span> | Peso: <span id="poke-weight"></span>
        </p>
      </div>
    </div>

    <script src="app.js"></script>
  </body>
</html>
```

#### B. El Archivo de Configuración Móvil (`manifest.json`)

Este archivo le dice al sistema operativo del celular que la web es en realidad una aplicación instalable.

```json
{
  "short_name": "PokePWA",
  "name": "Poke-Clima PWA Evaluativa",
  "icons": [
    {
      "src": "https://cdn-icons-png.flaticon.com/512/188/188987.png",
      "type": "image/png",
      "sizes": "512x512"
    }
  ],
  "start_url": "./index.html",
  "background_color": "#121212",
  "theme_color": "#ef5350",
  "display": "standalone",
  "orientation": "portrait"
}
```

#### C. Tolerancia a Fallos y Caché (`sw.js`)

El **Service Worker** funciona en segundo plano interceptando las peticiones de red. Esto materializa la **tolerancia a fallos** del Módulo 1, asegurando que si el usuario pierde internet, la app siga abriendo usando los archivos guardados en la caché local del dispositivo.

```javascript
const CACHE_NAME = "v1-poke-cache";
const ASSETS = [
  "./index.html",
  "./app.js",
  "./manifest.json",
  "https://cdn-icons-png.flaticon.com/512/188/188987.png",
];

// Instalar Service Worker y guardar recursos esenciales
self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      console.log("SW: Guardando archivos estáticos en caché");
      return cache.addAll(ASSETS);
    }),
  );
});

// Interceptar peticiones para dar soporte Offline
self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((cachedResponse) => {
      // Si el recurso está en caché (ej. index.html), lo devuelve. Si no, va a internet.
      return (
        cachedResponse ||
        fetch(event.request).catch(() => {
          // Fallback si internet falla y se pide una petición de datos (Módulo 2)
          return new Response(JSON.stringify({ error: "offline" }), {
            headers: { "Content-Type": "application/json" },
          });
        })
      );
    }),
  );
});
```

#### D. Lógica Asíncrona de Conexión a la API (`app.js`)

Aquí aplicamos el **Módulo 2** (programación asíncrona, promesas, consumo de JSON estructurado y no congelamiento de la UI) junto con el registro del Service Worker.

```javascript
// 1. Registro del Service Worker
if ("serviceWorker" in navigator) {
  window.addEventListener("load", () => {
    navigator.serviceWorker
      .register("./sw.js")
      .then((reg) => console.log("Service Worker registrado con éxito", reg))
      .catch((err) =>
        console.error("Error al registrar el Service Worker", err),
      );
  });
}

// 2. Elementos del DOM
const fetchBtn = document.getElementById("fetch-btn");
const loadingDiv = document.getElementById("loading");
const errorMsg = document.getElementById("error-msg");
const pokeCard = document.getElementById("poke-card");
const pokeName = document.getElementById("poke-name");
const pokeImg = document.getElementById("poke-img");
const pokeId = document.getElementById("poke-id");
const pokeWeight = document.getElementById("poke-weight");
const offlineBadge = document.getElementById("offline-badge");

// Detectar estado de conexión del navegador
window.addEventListener("online", () => (offlineBadge.style.display = "none"));
window.addEventListener(
  "offline",
  () => (offlineBadge.style.display = "block"),
);

// 3. Módulo 2: Petición asíncrona a la API externa
fetchBtn.addEventListener("click", async () => {
  // Limpieza inicial de la interfaz
  loadingDiv.style.display = "block";
  errorMsg.textContent = "";
  pokeCard.style.display = "none";

  // Generamos un ID de Pokémon aleatorio entre 1 y 151
  const randomId = Math.floor(Math.random() * 151) + 1;

  try {
    // La app realiza la petición en segundo plano y la interfaz sigue activa sin congelarse
    const response = await fetch(
      `https://pokeapi.co/api/v2/pokemon/${randomId}`,
    );

    if (!response.ok) {
      throw new Error("Servidor remoto devolvió un error de comunicación.");
    }

    const data = await response.json(); // Transformación de los datos JSON estructurados

    // Si el Service Worker nos devolvió un JSON simulado de offline:
    if (data.error === "offline") {
      throw new Error(
        "Estás desconectado. Conéctate a internet para descubrir nuevos Pokémon.",
      );
    }

    // 4. Renderizar datos en pantalla
    pokeName.textContent = data.name.toUpperCase();
    pokeImg.src = data.sprites.front_default;
    pokeId.textContent = data.id;
    pokeWeight.textContent = `${data.weight / 10} kg`;

    pokeCard.style.display = "block";
  } catch (error) {
    // Módulo 1: Captura de errores de red o lógica
    console.error("Fallo de conexión o parseo: ", error);
    errorMsg.textContent = error.message;
  } finally {
    loadingDiv.style.display = "none";
  }
});
```

---

### 2. Protocolo de Pruebas y Depuración en Clase (Laboratorio de Módulo 1)

Guía a tus estudiantes para realizar las siguientes actividades en las herramientas de desarrollo (**DevTools**) del navegador (F12) para validar el código bajo estándares industriales:

#### Prueba 1: Depuración e Identificación de Errores (Debugging)

- **Paso 1:** Pide a los estudiantes que vayan a la pestaña **Console** (Consola).
- **Paso 2:** En su archivo `app.js`, indícales que coloquen un breakpoint (punto de interrupción) en la línea del `await fetch` utilizando la pestaña **Sources** (Fuentes).
- **Paso 3:** Hagan clic en "Cargar Pokémon". La ejecución se detendrá. Haz que analicen el panel lateral derecho para inspeccionar el valor generado para `randomId` antes de que la petición sea enviada a internet.

#### Prueba 2: Prueba de Rendimiento (Performance) y Consumo

- **Paso 1:** En DevTools, vayan a la pestaña **Network** (Red).
- **Paso 2:** Denle clic a "Cargar Pokémon" varias veces y observen el gráfico de carga de recursos en cascada.
- **Paso 3:** Pídeles que analicen el tamaño de transferencia de la API y el peso de la imagen devuelta. Esto sirve para justificar técnicas de optimización como cargar imágenes comprimidas o ligeras para evitar cuellos de botella en la memoria RAM y procesador del celular.

#### Prueba 3: Tolerancia a Fallos y Simulación Offline

- **Paso 1:** En la pestaña **Network** (Red) de DevTools, busquen el menú desplegable que dice "No throttling" (Sin limitación) y cámbienlo a **Offline** (Sin conexión).
- **Paso 2:** Intenten recargar la página completa. Gracias al **Service Worker**, la página web cargará instantáneamente desde el caché local.
- **Paso 3:** Denle clic al botón "Cargar Pokémon". Al no haber internet, la petición fallará de forma controlada. El bloque `try/catch` de `app.js` evitará que la app colapse, y mostrará un mensaje amigable: _"Estás desconectado..."_ en lugar de una pantalla en blanco, garantizando la calidad de la experiencia.

#### Prueba 4: Prueba de Usabilidad y Responsividad

- **Paso 1:** Activen la emulación de dispositivos móviles en DevTools presionando el ícono del celular/tablet (en la esquina superior izquierda de DevTools).
- **Paso 2:** Seleccionen diferentes resoluciones (ej. iPhone SE, Samsung Galaxy S20, iPad).
- **Paso 3:** Comprueben que la tarjeta de información y el botón mantengan una correcta usabilidad táctil: que el botón sea lo suficientemente grande para presionarse con facilidad y que los textos no se desborden de la pantalla.

---

### 3. Criterios de Evaluación Sugeridos para esta Actividad

Como docente de la asignatura, puedes asignar los siguientes pesos rápidos para evaluar esta práctica (alineados a tu plan evaluativo general):

1.  **Registro y Funcionamiento del Service Worker Offline (Tolerancia a fallos):** 40%
2.  **Manejo Asíncrono Correcto (uso de async/await, try/catch y estados de carga):** 30%
3.  **Usabilidad y Diseño Responsivo en Móviles:** 20%
4.  **Depuración guiada (capacidad del estudiante para leer los logs de consola y explicar el flujo de red):** 10%
