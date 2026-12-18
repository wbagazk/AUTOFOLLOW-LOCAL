# AutoFollow Studio Local

Tu propio trabajador de seguimiento de PR.Social, en tu propia computadora.

[English](en.md) · [Bahasa Indonesia](id.md) · [Русский](ru.md) · [Español](es.md) · [Português](pt.md) · [Türkçe](tr.md) · [العربية](ar.md) · [हिन्दी](hi.md) · [اردو](ur.md) · [বাংলা](bn.md) · [Tiếng Việt](vi.md) · [ไทย](th.md)

## ¿Qué es este programa?

AutoFollow Studio Local se ejecuta en tu propia computadora o servidor. Toma tareas de seguimiento de Instagram de PR.Social, sigue la cuenta con tus cookies, confirma la tarea y cobra la recompensa. No se envía nada al vendedor: tus cookies se quedan en tu máquina y solo hablan con pr.social e instagram.com.

## Instalar y empezar

Necesitas Node.js 18 o más nuevo. Descomprime el programa, abre una terminal en su carpeta y ejecuta: node server.js — luego abre http://127.0.0.1:3000 en tu navegador. Los usuarios de Windows pueden hacer doble clic en start-windows.bat. Las instrucciones para Docker y Android (Termux) están en la carpeta readme.

### Requisitos

Node.js 18 o más nuevo. Sin npm install, sin base de datos.

Windows: `start-windows.bat`

macOS / Linux:

```sh
./start.sh
```

```sh
node server.js
# http://127.0.0.1:3000
```

### Docker

Con Docker no necesitas Node.js en el equipo:

```sh
docker compose up -d
# http://127.0.0.1:3000
```

### Android (Termux)

Instala Termux y luego:

```sh
pkg update && pkg install nodejs unzip
unzip autofollow-studio-local.zip
cd autofollow-studio-local
termux-wake-lock
node server.js
# http://127.0.0.1:3000
```

Mantén Termux abierto mientras el worker funciona. Ejecuta primero termux-wake-lock para que Android no lo congele.

## Consigue tus cookies

Inicia sesión en pr.social e instagram.com en tu navegador. Instala una extensión para exportar cookies (por ejemplo Cookie-Editor), abre el sitio, exporta las cookies como JSON y pégalas aquí. También puedes pegar el texto sin procesar del encabezado Cookie. Las cookies de PR.Social necesitan «token»; Instagram necesita sessionid, ds_user_id y csrftoken.

## Iniciar sesión

Pega tus cookies de PR.Social en la página de inicio de sesión. El programa las comprueba solo con PR.Social y las guarda localmente en data/config.json. Para cambiar de cuenta de PR.Social más tarde, reemplaza las cookies en la página Cookies.

## Ejecutar el trabajador

Añade las cookies de Instagram, activa Auto y luego pulsa Iniciar Auto-Pilot. El trabajador toma una tarea a la vez, sigue la cuenta, espera un retraso aleatorio, confirma con PR.Social y pasa a la siguiente tarea. Detenlo en cualquier momento con Detener trabajador.

## Ajustes en palabras simples

La velocidad de retraso es la pausa entre acciones: se recomienda Normal. El límite de acciones / ciclo es cuántos seguimientos exitosos se hacen antes de descansar. El descanso automático es cuánto dura ese descanso; después, el trabajador continúa solo. «Volver a empezar automáticamente cuando termine el descanso» hace lo mismo. Si falla: Detener deja el trabajador apagado; Empezar de nuevo lo reintenta hasta el número que elijas.

## Billetera y retiros

La página Billetera muestra tu saldo de PR.Social, los métodos de retiro con sus mínimos, las direcciones guardadas y el historial. Para retirar, escribe la cantidad, elige un método, revisa la dirección dos veces y confirma. PR.Social puede retener los retiros nuevos un tiempo antes de pagar.

## Mantente seguro

Las cookies son como tu contraseña: nunca las compartas y nunca las pegues en sitios en los que no confíes. Este programa se enlaza a 127.0.0.1 por defecto, así que solo tu computadora puede abrirlo. Si lo ejecutas en tu propio servidor con HOST=0.0.0.0, protégelo con un cortafuegos o un proxy inverso: cualquiera que pueda abrir la página podrá usar tus cookies. Usa retrasos y descansos moderados para proteger tu cuenta de Instagram.

## Problemas comunes

«Cookies vencidas»: inicia sesión de nuevo en el sitio y pega cookies nuevas. «Sin tareas»: PR.Social a veces pausa las tareas o las limita por hora; el trabajador espera y lo reintenta solo. «Instagram limitado»: deja descansar la cuenta unas horas y usa un retraso más lento. «Se están comprobando los seguimientos»: PR.Social está comprobando tu lista de seguidos; el trabajador espera 5 minutos y continúa automáticamente.

## Idioma

La interfaz sigue automáticamente el idioma de tu navegador. También puedes elegir un idioma manualmente en la parte superior de la página; tu elección se recordará en esta computadora.

## Actualizar

Descarga la nueva versión, descomprímela sobre la carpeta anterior y conserva tu carpeta data/: tus cookies y ajustes se mantienen.
