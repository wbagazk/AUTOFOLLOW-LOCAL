# AutoFollow Studio Local

Tu propio worker de seguimiento de Instagram para PR.Social, funcionando
por completo en tu propia computadora, teléfono o servidor. Sin servidor
del vendedor, sin telemetría, sin base de datos, sin clave API, sin
comprobación de licencia, sin `npm install`: solo Node.js 18 o más nuevo
y tus propias cookies.

**Guides / Panduan / Руководства:**
[English](en.md) · [Bahasa Indonesia](id.md) ·
[Русский](ru.md) · [Español](es.md) ·
[Português](pt.md) · [Türkçe](tr.md) ·
[العربية](ar.md) · [हिन्दी](hi.md) ·
[اردو](ur.md) · [বাংলা](bn.md) ·
[Tiếng Việt](vi.md) · [ไทย](th.md)

## Contenido

1. [Qué hace este programa](#1-qué-hace-este-programa)
2. [Funciones](#2-funciones)
3. [Requisitos](#3-requisitos)
4. [Árbol de archivos](#4-árbol-de-archivos)
5. [Instalación](#5-instalación)
6. [Primera ejecución, paso a paso](#6-primera-ejecución-paso-a-paso)
7. [Cómo obtener tus cookies](#7-cómo-obtener-tus-cookies)
8. [Explicación de las páginas](#8-explicación-de-las-páginas)
9. [Explicación de los ajustes del worker](#9-explicación-de-los-ajustes-del-worker)
10. [Mensajes de estado y registro](#10-mensajes-de-estado-y-registro)
11. [Monedero y retiros](#11-monedero-y-retiros)
12. [Cambiar de cuenta, eliminar cookies, cerrar sesión](#12-cambiar-de-cuenta-eliminar-cookies-cerrar-sesión)
13. [Idioma](#13-idioma)
14. [Copia de seguridad y traslado a otro dispositivo](#14-copia-de-seguridad-y-traslado-a-otro-dispositivo)
15. [Actualización a una nueva versión](#15-actualización-a-una-nueva-versión)
16. [Detener y desinstalar](#16-detener-y-desinstalar)
17. [Seguridad y privacidad](#17-seguridad-y-privacidad)
18. [Solución de problemas](#18-solución-de-problemas)
19. [Preguntas frecuentes (FAQ)](#19-preguntas-frecuentes-faq)
20. [Licencia](#20-licencia)

## 1. Qué hace este programa

AutoFollow Studio Local toma tareas de seguimiento de Instagram de
PR.Social, sigue la cuenta objetivo usando tus cookies de Instagram,
espera una pausa aleatoria natural, confirma la tarea con PR.Social y
cobra la recompensa en tu saldo de PR.Social. Lo repite automáticamente
(Auto-Pilot) hasta que lo detienes, se acaban las tareas o un límite de
seguridad lo hace descansar.

Todo funciona en tu propia máquina. El programa solo habla con dos
lugares: **pr.social** (tareas, saldo, retiros) e **instagram.com** (la
acción de seguir). No hay servidor del vendedor, ni telemetría, ni
comprobación de versión, ni clave API. Instagram es la única red
compatible.

## 2. Funciones

- Auto-Pilot para tareas de seguimiento de Instagram, una tarea a la vez
- Inicia sesión pegando tus cookies de PR.Social, sin cuenta adicional
- Ajustes del worker: velocidad de pausa (5 preajustes), límite de
  acciones por ciclo, descanso automático, actualización automática,
  manejo de fallos, reinicio tras el descanso
- Saldo en vivo, ganancias de hoy, totales en revisión y ya pagados,
  cantidad de tareas disponibles, registro de actividad en lenguaje
  sencillo con búsqueda
- Monedero: saldo, métodos de retiro con sus mínimos, direcciones
  guardadas, formulario de retiro e historial
- Página Cuenta: perfil de PR.Social y cuenta de Instagram vinculada
- Página Cookies: cambia la cuenta de PR.Social, añade/elimina cookies
  de Instagram
- Página de guía pública que funciona sin iniciar sesión
- Interfaz y registro en 12 idiomas, siguiendo el idioma de tu navegador
- Muy ligero: cero dependencias, sin paso de compilación, funciona en
  computadoras viejas y teléfonos Android (Termux)
- Diseño adaptable; navegación inferior en el móvil

## 3. Requisitos

- **Node.js 18 o más nuevo** (gratis desde https://nodejs.org), o Docker,
  que no necesita Node.js en el equipo anfitrión
- Una cuenta de PR.Social con una cuenta de Instagram vinculada en
  pr.social
- Cookies de Instagram de la misma cuenta de Instagram que está vinculada
- Unos 1 MB de espacio en disco; muy poca RAM y CPU

Sin `npm install`, sin base de datos, sin archivos de configuración que
editar.

## 4. Árbol de archivos

Tras descomprimir, la carpeta del programa se ve así:

```text
autofollow-studio-local/
├── README.md               Esta guía (en inglés)
├── package.json            Nombre del programa, versión, requisito de Node.js
├── server.js               Todo el servidor web local: inicia este archivo
├── start-windows.bat       Windows: doble clic para iniciar
├── start.sh                macOS / Linux: ejecuta ./start.sh para iniciar
├── Dockerfile              Receta para construir la imagen Docker
├── docker-compose.yml      Inicio de Docker con un comando (datos en ./data)
├── .gitignore              Mantiene tu carpeta data/ fuera de git
├── lib/                    Lógica del programa (no editar)
│   ├── core.js             Peticiones a PR.Social + Instagram, análisis de cookies
│   ├── worker.js           Bucle de Auto-Pilot, pausas, descansos, límites
│   ├── store.js            Lee/escribe data/config.json
│   ├── i18n.js             Detección de idioma y carga de traducciones
│   └── locales/            Textos de interfaz + registro, un archivo por idioma
│       ├── en.json  id.json  ru.json  es.json  pt.json  tr.json
│       └── ar.json  hi.json  ur.json  bn.json  vi.json  th.json
├── public/                 La interfaz web que se muestra en tu navegador
│   ├── index.html          Estructura de la página
│   ├── app.js              Lógica de la interfaz (worker, monedero, cuenta, …)
│   └── style.css           Estilos (tema oscuro, adaptable, navegación inferior)
├── readme/                 Esta guía traducida, un archivo por idioma
│   ├── en.md  id.md  ru.md  es.md  pt.md  tr.md
│   └── ar.md  hi.md  ur.md  bn.md  vi.md  th.md
├── tests/
│   └── app.test.js         Pruebas automáticas (node --test tests/app.test.js)
└── data/                   Se crea automáticamente en la primera ejecución
    └── config.json         TUS cookies, ajustes, idioma (modo 600)
```

El único archivo que contiene tus secretos es `data/config.json`. Haz una
copia para trasladarlo a otro dispositivo; elimínalo para borrar todo
(ver las secciones 14 y 16). Nunca lo compartas con nadie.

## 5. Instalación

### 5.1 Windows

1. Instala Node.js 18+ (LTS) desde https://nodejs.org, aceptando los
   valores predeterminados.
2. Descomprime el programa donde quieras, por ejemplo en
   `C:\autofollow-studio-local`.
3. Haz doble clic en **`start-windows.bat`**. Se abre una ventana negra y
   permanece abierta: es el programa en funcionamiento. No la cierres
   mientras trabajas.
4. Abre **http://127.0.0.1:3000** en tu navegador.

Si Windows SmartScreen o tu antivirus pregunta, permítelo: el programa es
solo Node.js ejecutando `server.js` desde la carpeta que descomprimiste.

### 5.2 macOS

1. Instala Node.js 18+ (LTS) desde https://nodejs.org.
2. Descomprime el programa, abre **Terminal** y ve a la carpeta:
   `cd ~/Downloads/autofollow-studio-local` (ajusta la ruta).
3. Ejecuta `./start.sh` (o `node server.js`).
4. Abre **http://127.0.0.1:3000** en tu navegador.

Si macOS bloquea `start.sh` ("permission denied"), ejecuta
`chmod +x start.sh` una vez, o simplemente usa `node server.js`.

### 5.3 Linux

1. Instala Node.js 18+ con tu gestor de paquetes o desde nodejs.org.
   Compruébalo con `node --version`: debe imprimir v18 o superior.
2. Descomprime, abre una terminal en la carpeta, ejecuta `./start.sh` o
   `node server.js`.
3. Abre **http://127.0.0.1:3000**.

Para que siga funcionando tras cerrar la terminal, usa `screen`, `tmux` o
un servicio systemd que ejecute `node server.js` en la carpeta del
programa.

### 5.4 Android (Termux)

1. Instala **Termux** (se recomienda la versión de F-Droid).
2. En Termux ejecuta:

   ```sh
   pkg update && pkg install nodejs unzip
   unzip autofollow-studio-local.zip
   cd autofollow-studio-local
   termux-wake-lock
   node server.js
   ```

3. Abre **http://127.0.0.1:3000** en el navegador de tu teléfono.
4. Mantén Termux abierto mientras el worker funciona.
   `termux-wake-lock` impide que Android lo congele; desactiva también la
   optimización de batería para Termux en los ajustes de Android. Detén
   con **Ctrl+C** en Termux.

### 5.5 Docker

Con Docker no necesitas Node.js en el equipo anfitrión:

```sh
docker compose up -d
# abre http://127.0.0.1:3000
```

Tus cookies y ajustes viven en `./data` en el anfitrión (montados dentro
del contenedor), así que sobreviven a las reconstrucciones del contenedor.
Detén con `docker compose down`. El archivo compose se enlaza solo a
`127.0.0.1` por defecto; quitar ese prefijo expone la página a tu red:
hazlo solo detrás de un cortafuegos o un proxy inverso (ver la sección
17).

### 5.6 Tu propio servidor (VPS / nube)

Instala Node.js 18+, descomprime y ejecuta:

```sh
HOST=0.0.0.0 PORT=3000 node server.js
```

`PORT` cambia el puerto (predeterminado 3000). `HOST=0.0.0.0` hace que la
página sea alcanzable desde otros dispositivos. **Advertencia:** cualquiera
que pueda abrir la página puede usar tus cookies y retirar tu saldo.
Protégela con un cortafuegos, un proxy inverso con HTTPS y autenticación,
o un túnel SSH (`ssh -L 3000:127.0.0.1:3000 user@server`, y luego mantén
el `HOST` predeterminado). El túnel SSH es la opción más segura.

## 6. Primera ejecución, paso a paso

1. Inicia el programa (sección 5) y abre http://127.0.0.1:3000.
2. Llegas a **Iniciar sesión** (`/login`). Si quieres leer primero, pulsa
   el botón de la guía: `/guide` es pública y no necesita iniciar sesión.
3. Pega tus **cookies de PR.Social** (sección 7) y pulsa **Iniciar
   sesión**. El programa las comprueba solo con PR.Social y las guarda
   localmente en `data/config.json`.
4. Una ventana emergente dice **Conecta Instagram primero** si faltan las
   cookies de Instagram. Pulsa **Añadir cookies de Instagram** para ir a
   `/cookies`, o cierra la ventana con **×** / **Más tarde**: entonces
   queda un aviso en la página Worker hasta que Instagram esté conectado.
5. En `/cookies`, pega tus **cookies de Instagram** y guarda. No se hace
   ninguna comprobación del nombre de usuario; solo deben estar presentes
   las claves de cookies obligatorias.
6. Ve a **Worker** (`/worker`), asegúrate de que **Auto** esté activado
   para Instagram y pulsa **Iniciar Auto-Pilot**. Observa el registro de
   actividad: tarea tomada → seguido → esperando → confirmando → hecho,
   con las recompensas sumándose.
7. Pulsa **Detener worker** en cualquier momento. Termina el paso actual
   de forma segura en lugar de cortar una tarea por la mitad.

## 7. Cómo obtener tus cookies

Las cookies son la sesión de inicio que tu navegador ya tiene. Este
programa las usa en lugar de tu contraseña, así que aquí nunca escribes
una contraseña.

### En una computadora

1. Instala una extensión para exportar cookies en tu navegador, por
   ejemplo **Cookie-Editor** o **EditThisCookie**.
2. Abre **pr.social**, inicia sesión y asegúrate de que es la cuenta
   correcta.
3. Haz clic en el icono de la extensión y en **Export** (formato JSON).
   Las cookies se copian a tu portapapeles.
4. Pégalas en este programa (página de inicio de sesión para PR.Social).
5. Repite en **instagram.com** con la cuenta de Instagram vinculada en
   PR.Social, y pégalas en el cuadro de Instagram en `/cookies`.

### En un teléfono

Usa un navegador compatible con extensiones (por ejemplo Quetta, Kiwi o
Mises), inicia sesión allí en pr.social e instagram.com, exporta con la
extensión de cookies y pega de la misma manera. Haber iniciado sesión en
la **aplicación** de Instagram no basta: las cookies deben venir de una
sesión del navegador.

### Formatos aceptados y claves obligatorias

- Exportación JSON de una extensión de cookies, **o** el texto sin
  procesar del encabezado Cookie (`name=value; name2=value2; …`). Ambos
  funcionan para los dos sitios.
- Las cookies de PR.Social deben contener **`token`** (normalmente
  también `kd`, `door`).
- Las cookies de Instagram deben contener **`sessionid`**,
  **`csrftoken`** y **`ds_user_id`**.
- Pega las cookies de cada sitio en su propio cuadro: las cookies de
  Instagram no funcionan para PR.Social y viceversa.

Las cookies caducan cuando cierras sesión en el sitio, cambias tu
contraseña o tras algunas semanas. Cuando eso ocurra, exporta cookies
nuevas y pégalas de nuevo (sección 12). Nunca compartas las cookies con
nadie: son tan poderosas como tu contraseña.

## 8. Explicación de las páginas

- **`/login` — Iniciar sesión.** Pega las cookies de PR.Social para
  iniciar sesión. Contiene un botón a la guía pública. Si las cookies de
  PR.Social ya están guardadas, vas directo a la página Worker.
- **`/worker` — Worker.** La página principal. Saldo, ganancias de hoy,
  totales en revisión y ya pagados; cuántas tareas de seguimiento de
  Instagram hay disponibles ahora; la tarjeta de control de Auto-Pilot
  (Auto activado/desactivado, Restablecer, reinicio tras el descanso,
  Iniciar/Detener); todos los ajustes del worker; tareas recientes; y el
  registro de actividad en vivo con búsqueda y borrado. Si Instagram no
  está conectado, una ventana emergente (cerrable con ×) y un aviso
  permanente te lo recuerdan.
- **`/wallet` — Monedero.** Saldo de PR.Social, métodos de retiro con sus
  mínimos y comisiones, tus direcciones guardadas, el formulario de retiro
  y el historial de transacciones. Ver la sección 11.
- **`/account` — Cuenta.** Tu perfil de PR.Social (nombre de usuario,
  saldo, estadísticas) y la cuenta de Instagram vinculada en PR.Social.
  Úsala para confirmar que iniciaste sesión con la cuenta correcta.
- **`/cookies` — Cookies.** Reemplaza las cookies de PR.Social (esto
  cambia la cuenta para la que trabaja el programa; el worker se detiene
  primero) y añade/reemplaza/elimina las cookies de Instagram. Los valores
  guardados de las cookies nunca se vuelven a mostrar, solo si están
  instaladas.
- **`/guide` — Guía.** Ayuda paso a paso dentro del programa, en tu
  idioma. Pública: se abre sin iniciar sesión.

En el móvil, la navegación es una barra inferior; en el escritorio, una
barra lateral. El selector de idioma y Cerrar sesión están arriba.

## 9. Explicación de los ajustes del worker

Los ajustes se guardan automáticamente al cambiarlos. La velocidad de
pausa solo se puede cambiar con el worker detenido.

- **Auto (tarjeta de Instagram)**: interruptor de activación de la
  automatización de Instagram. Auto-Pilot solo puede iniciarse con Auto
  activado. Desactivarlo detiene el trabajo de Instagram.
- **Restablecer**: reinicia el contador de acciones del ciclo actual a 0,
  para que el siguiente descanso automático llegue más tarde. Úsalo con
  moderación; los descansos protegen tu cuenta.
- **Volver a empezar automáticamente cuando termine el descanso**: cuando
  un descanso o enfriamiento termina, iniciar el worker de nuevo por sí
  solo. Desactivado por defecto: tras un descanso largo el worker
  permanece apagado hasta que pulses Iniciar.
- **Velocidad de pausa**: la pausa aleatoria usada dos veces por tarea
  (después de seguir, antes de confirmar; y antes de la siguiente tarea):
  - Muy lenta: 22–30 segundos
  - Lenta: 15–22 segundos
  - **Normal: 10–15 segundos (recomendado)**
  - Rápida: 8–10 segundos
  - Muy rápida: 6–8 segundos
  Más lenta es más suave para tu cuenta de Instagram. Las cuentas nuevas
  o débiles deberían usar Lenta o Muy lenta.
- **Límite de acciones / ciclo** (predeterminado **50**, rango 1–100):
  cuántos seguimientos exitosos antes de que el worker tome un descanso
  automático.
- **Descanso automático, minutos** (predeterminado **60**, rango 1–240):
  cuánto dura ese descanso. Después, el worker continúa por sí solo (o te
  espera, si el reinicio tras el descanso está desactivado y el descanso
  fue un enfriamiento).
- **Actualización automática de la lista de tareas**: cuando está
  activada, la cantidad de tareas disponibles en la página Worker se
  actualiza cada 30 segundos. No afecta al worker en sí, que siempre carga
  tareas nuevas.
- **¿Si falla?**: qué ocurre cuando el worker falla repetidamente:
  **Detener** lo deja apagado; **Empezar de nuevo** lo reintenta
  automáticamente.
- **Reintentos máximos** (1–10, predeterminado 3): cuántos reinicios
  automáticos se permiten cuando se elige «Empezar de nuevo».

Punto de partida recomendado: velocidad Normal, límite 50, descanso de 60
minutos, actualización automática activada, ¿Si falla? = Detener. Baja el
límite y reduce la velocidad si Instagram alguna vez advierte tu cuenta.

## 10. Mensajes de estado y registro

El registro usa palabras sencillas. Los mensajes más comunes:

- **Tarea tomada / Seguido / Confirmando / Tarea hecha**: el ciclo normal.
  «Recompensa de la sesión» es lo que ganaste desde que pulsaste Iniciar.
- **Ya seguido**: ya seguías esa cuenta; la tarea igualmente se confirma y
  se paga.
- **Ahora no hay tareas de seguimiento**: PR.Social no tiene tareas para
  ti en este momento. El worker espera y vuelve a comprobar por sí solo.
- **PR.Social está pausando las tareas (paused)**: PR.Social pausó
  temporalmente las tareas de Instagram. No es un error de la cuenta; el
  worker espera y reintenta.
- **Se están comprobando los seguimientos**: PR.Social está comprobando tu
  lista de seguidos. El worker espera 5 minutos y continúa
  automáticamente. No dejes de seguir cuentas durante este tiempo.
- **Límite por hora/diario alcanzado**: el propio límite de PR.Social para
  tu cuenta. El worker descansa aproximadamente los minutos indicados y
  luego continúa.
- **Nos pidieron ir más despacio (rate limit)**: Instagram o PR.Social
  quiere un ritmo más lento. El worker descansa y continúa; considera una
  velocidad de pausa más lenta.
- **Límite de acciones alcanzado / Descansando / Descanso terminado**: tu
  propio límite de ciclo y descanso automático (sección 9) funcionando
  como están configurados.
- **No se pudo seguir / omitiendo esta tarea**: esa tarea falló (cuenta
  privada, eliminada o bloqueada). Se cancela y el worker sigue adelante;
  tu saldo no sale perjudicado.
- **La tarea necesita una captura de pantalla**: Auto-Pilot no hace tareas
  de captura de pantalla; la tarea se cancela y se omite.
- **Sesión rechazada / cookies caducadas**: las cookies dejaron de
  funcionar. Exporta cookies nuevas y pégalas en `/cookies`, luego empieza
  de nuevo.
- **Acciones de seguir limitadas temporalmente (soft block)**: Instagram
  limitó tu cuenta. Déjala descansar unas horas y luego usa una velocidad
  más lenta y un límite de acciones más bajo.
- **En revisión** (Worker/Monedero): recompensas que PR.Social aún está
  comprobando antes de convertirse en saldo retirable. Esto es normal.

## 11. Monedero y retiros

1. Abre **Monedero** y deja que se sincronice con PR.Social.
2. Revisa el **saldo** y la tabla de **métodos**: cada método (por
   ejemplo USDT BEP-20, USDT TRC-20, TRX, TON, BTC, ETH, SOL, lo que
   PR.Social ofrezca a tu cuenta) tiene su propio mínimo y comisión.
3. En el formulario de retiro, escribe la **cantidad** (o «retirar todo»),
   elige el **método/red** y revisa la **dirección de destino**. Viene
   rellenada con tu dirección guardada de PR.Social cuando está
   disponible.
4. **Vuelve a comprobar la dirección y la red.** Las criptomonedas
   enviadas a una dirección equivocada o a una red equivocada no las puede
   recuperar nadie.
5. Confirma. La solicitud va directamente a PR.Social; este programa
   nunca toca tu dinero.
6. PR.Social puede **retener** los retiros nuevos un tiempo (retención de
   seguridad, confirmación por correo) antes de pagar. El estado y el
   historial en la página Monedero muestran lo que informa PR.Social.

Retira solo a una dirección que controles, en la red exacta que nombra el
método. Si el saldo está por debajo del mínimo de un método, sigue
haciendo tareas o elige un método con un mínimo más bajo.

## 12. Cambiar de cuenta, eliminar cookies, cerrar sesión

- **Cambiar de cuenta de PR.Social:** abre `/cookies`, pega las cookies de
  PR.Social de la otra cuenta y guarda. El worker se detiene primero;
  luego el inicio de sesión, el saldo, el monedero y las tareas pertenecen
  todos a la nueva cuenta. Las cookies de Instagram quedan como están:
  reemplázalas también si la nueva cuenta de PR.Social tiene otro
  Instagram vinculado.
- **Reemplazar las cookies de Instagram:** pega unas nuevas en `/cookies`
  y guarda. Haz esto cada vez que el registro diga que la sesión de
  Instagram fue rechazada.
- **Eliminar las cookies de Instagram:** usa el botón de eliminar en
  `/cookies`. La ventana emergente/el aviso vuelven y el worker no puede
  iniciarse hasta que se añadan cookies nuevas.
- **Cerrar sesión:** usa **Cerrar sesión** arriba. Esto elimina las
  cookies guardadas de PR.Social de esta computadora y detiene el worker.
  Tu cuenta de PR.Social en sí no se toca; inicia sesión de nuevo en
  cualquier momento pegando las cookies.

## 13. Idioma

La interfaz, la guía y el registro siguen el **idioma de tu navegador**
automáticamente en la primera visita. Elige otro idioma manualmente en la
parte superior de cualquier página; la elección se recuerda en esta
computadora. Disponibles: English, Bahasa Indonesia, Русский, Español,
Português, Türkçe, العربية (de derecha a izquierda), हिन्दी, اردو (de
derecha a izquierda), বাংলা, Tiếng Việt, ไทย. Esta guía está traducida en
la carpeta `readme/`.

## 14. Copia de seguridad y traslado a otro dispositivo

Todo lo personal está en **`data/config.json`** (cookies, ajustes, idioma,
último método/dirección de retiro).

- **Copia de seguridad:** copia la carpeta `data/` a un lugar seguro y
  privado. Contiene cookies vivas: trata la copia como una contraseña.
- **Traslado:** instala el programa en el dispositivo nuevo, ejecútalo una
  vez, detenlo, reemplaza su `data/config.json` con tu copia y ejecútalo
  de nuevo. Has iniciado sesión con las mismas cuentas y ajustes.
- No ejecutes las mismas cookies en dos máquinas al mismo tiempo; las
  tareas pueden chocar y PR.Social/Instagram pueden limitar la cuenta.

## 15. Actualización a una nueva versión

1. Detén el worker y cierra el programa (Ctrl+C / cierra la ventana /
   `docker compose down`).
2. Descomprime la nueva versión **sobre** la carpeta anterior,
   reemplazando archivos, pero **mantén tu carpeta `data/`** intacta.
3. Empieza de nuevo. Las cookies, los ajustes y el idioma siguen ahí.

Si algo se ve mal después de actualizar, recarga la página del navegador
con Ctrl+F5 para que cargue los archivos nuevos de la interfaz.

## 16. Detener y desinstalar

- **Detener el worker:** botón Detener en `/worker`.
- **Detener el programa:** Ctrl+C en su terminal, cierra la ventana negra
  en Windows, o `docker compose down` para Docker.
- **Desinstalar:** elimina la carpeta del programa. Eliminar `data/`
  dentro de ella también elimina tus cookies guardadas de esta
  computadora. No se instaló nada más en ningún sitio (sin entradas del
  registro, sin servicios en segundo plano), aparte de Node.js/Docker en
  sí, que puedes conservar.

## 17. Seguridad y privacidad

- Las cookies se guardan solo en `data/config.json` en tu máquina (modo
  de archivo 600 donde es compatible) y se envían solo a **pr.social** e
  **instagram.com**. Sin servidor del vendedor, sin telemetría, sin
  analítica.
- El programa se enlaza a **127.0.0.1** por defecto: solo tu propia
  computadora puede abrirlo. `HOST=0.0.0.0` lo expone a otros
  dispositivos: cualquiera que pueda abrir la página puede usar tus
  cookies y retirar tu saldo. Protégelo (cortafuegos, proxy inverso HTTPS
  con inicio de sesión, túnel SSH).
- Nunca compartas las cookies, capturas de pantalla que muestren cookies o
  `data/config.json` con nadie, incluidas personas que dicen ser de
  soporte. El soporte real nunca necesita tus cookies.
- La automatización siempre conlleva algún riesgo para la cuenta. Usa
  pausas y descansos moderados, no lo ejecutes 24/7 a velocidad muy
  rápida, mantén completo tu perfil de Instagram (foto, publicaciones) y
  detente unas horas si Instagram advierte o limita la cuenta.
- Las ganancias dependen de la oferta de tareas y las reglas de PR.Social;
  este programa no garantiza ninguna cantidad.

## 18. Solución de problemas

- **«Node.js no está instalado» / `node: command not found`**: instala
  Node.js 18+ desde https://nodejs.org, luego abre una terminal **nueva**
  e inténtalo de nuevo. Compruébalo con `node --version`.
- **Versión de Node demasiado vieja (por debajo de 18)**: actualiza
  Node.js; las versiones viejas carecen del `fetch` integrado que usa este
  programa.
- **Puerto 3000 ya en uso (EADDRINUSE)**: otra copia probablemente sigue
  funcionando; ciérrala o empieza en otro puerto:
  `PORT=3001 node server.js`, luego abre http://127.0.0.1:3001.
- **La página no se abre**: ¿sigue abierta la ventana/terminal del
  programa? ¿Usaste `http://127.0.0.1:3000` (no https)? En un servidor,
  revisa `HOST`/`PORT` y el cortafuegos.
- **El inicio de sesión rechaza las cookies de PR.Social**: exporta de
  nuevo con la sesión iniciada en pr.social; asegúrate de que lo pegado
  contiene `token`; no pegues cookies de Instagram en el cuadro de
  PR.Social. Cierra sesión/vuelve a iniciar en pr.social y exporta cookies
  nuevas si sigue fallando.
- **Cookies de Instagram rechazadas al guardar**: lo pegado debe contener
  `sessionid`, `csrftoken` y `ds_user_id`. Exporta desde instagram.com en
  un navegador donde esa cuenta tenga la sesión iniciada.
- **La ventana emergente/el aviso «Conecta Instagram primero» sigue
  apareciendo**: las cookies de Instagram aún no están guardadas. Añádelas
  en `/cookies`; el aviso desaparece en cuanto están instaladas.
- **El worker no se inicia**: Auto debe estar activado, las cookies de
  Instagram deben estar instaladas y una cuenta de Instagram debe estar
  vinculada en PR.Social (revisa `/account`). Lee las primeras líneas del
  registro; dicen qué falta.
- **Sin tareas durante mucho tiempo**: la oferta de tareas es decisión de
  PR.Social; los estados de pausa/límite se manejan automáticamente.
  Revisa pr.social directamente para ver si hay tareas para tu cuenta.
- **Las tareas fallan o Instagram limita la cuenta**: descansa unas horas,
  cambia a Lenta/Muy lenta, baja el límite de acciones y asegúrate de que
  las cookies de Instagram pertenecen a la cuenta vinculada en PR.Social.
- **El saldo se ve viejo**: abre `/wallet` para sincronizar, o espera la
  siguiente confirmación de tarea; las recompensas en revisión aún no son
  saldo.
- **El worker de Termux se detiene con la pantalla apagada**: ejecuta
  `termux-wake-lock`, desactiva la optimización de batería para Termux y
  mantén Termux abierto. Algunos teléfonos también necesitan «permitir
  actividad en segundo plano».
- **La página de Docker no se abre**: `docker compose ps` para ver si
  funciona, `docker compose logs` para ver errores; la dirección es
  http://127.0.0.1:3000 en el anfitrión de Docker.
- **Olvidaste qué cuenta tiene la sesión iniciada**: abre `/account`;
  muestra el nombre de usuario de PR.Social y el Instagram vinculado.

## 19. Preguntas frecuentes (FAQ)

- **¿Funciona sin que mi computadora esté encendida?** No. Funciona donde
  lo inicies: tu computadora, teléfono (Termux), Docker o tu servidor.
- **¿Puedo cerrar la pestaña del navegador?** Sí. El worker funciona en el
  programa, no en la pestaña. Mantén el programa en sí en funcionamiento.
- **¿Puedo usar varias cuentas de PR.Social?** Una a la vez por copia.
  Cambia de cuenta en `/cookies`, o ejecuta copias separadas en carpetas
  separadas con valores de `PORT` diferentes (y cuentas de Instagram
  diferentes). Nunca ejecutes las mismas cookies dos veces a la vez.
- **¿Hace me gusta, comentarios u otras redes?** No: solo tareas de
  seguimiento de Instagram. Las tareas de captura de pantalla se omiten
  automáticamente.
- **¿Se necesita mi contraseña?** Nunca. Solo cookies, guardadas
  localmente.
- **¿Por qué las recompensas fueron a «en revisión»?** PR.Social comprueba
  algunas tareas antes de pagar. Pasan al saldo cuando PR.Social las
  aprueba.
- **¿Puedo cambiar el puerto o abrirlo desde mi teléfono en la misma
  Wi-Fi?** `PORT=8080 node server.js` cambia el puerto. `HOST=0.0.0.0` lo
  abre a tu red: lee primero la advertencia de la sección 17.
- **¿Qué hace Restablecer?** Solo pone a cero el contador del ciclo
  actual; no elimina cookies, ajustes ni ganancias.

## 20. Licencia

Se proporciona para el uso propio del comprador. No redistribuir.
