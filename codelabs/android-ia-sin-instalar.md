id: android-ia-sin-instalar
summary: Construye tu propia app Android nativa conversando con Gemini en Google AI Studio, sin instalar nada. Pruébala en el navegador y en tu teléfono, y llévala a Antigravity o Android Studio cuando quieras seguir.
status: Published
authors: Benjamin Pareja
categories: Android
environments: Web
feedback link: https://me7aben.github.io/gdg-codelabs/

# Tu app Android con IA, sin instalar nada

## Antes de empezar
Duration: 0:03:00

Este codelab tiene una sola regla: **vas a construir tu propia app, no la de alguien más**.

Vas a usar **Google AI Studio**, que desde 2026 crea apps Android nativas (Kotlin y Jetpack Compose) a partir de una conversación. Todo pasa en el navegador: no instalas Android Studio, ni el SDK, ni un emulador. Tu trabajo es saber qué quieres construir y guiar al agente.

Al terminar tendrás tu app corriendo en un emulador en el navegador y, si llevas un cable, en tu propio teléfono.

### Lo que aprenderás

- Cómo describir una app para que un agente de IA la construya bien
- Cómo iterar sobre una app conversando: pedir cambios, corregir errores y revisar el código
- Cómo instalar la app en un teléfono Android desde el navegador
- Cómo llevar el proyecto a Antigravity o Android Studio para seguir trabajando

### Lo que necesitas

| Qué | Para qué |
|---|---|
| **Cuenta de Google** | Entrar a Google AI Studio |
| **Chrome o Edge** (computadora) | El navegador debe soportar WebUSB para instalar en el teléfono |
| **Teléfono Android + cable USB** | Opcional: para probar la app en tu propio teléfono |

> **¿No tienes teléfono Android o cable?** No pasa nada: todo el codelab funciona con el emulador del navegador.

### Antes de abrir nada: tu idea de app

Responde estas tres preguntas en un papel o en tus notas:

1. **¿Qué problema resuelve?** (en una oración)
2. **¿Qué hace el usuario en la pantalla principal?**
3. **¿Necesita guardar datos?** (sí / no, y cuáles)

Si no se te ocurre nada, elige una de estas:

- Un contador de vasos de agua del día con meta diaria
- Una lista de tareas del curso con fecha de entrega
- Un conversor de notas (de 0–20 a letras, o a porcentaje)
- Un registro de gastos de la semana con total
- Un temporizador de estudio con descansos

> **Consejo:** mientras más pequeña la idea, mejor sale la primera versión. Siempre puedes agregar cosas después.

## Paso 1 — Abre Google AI Studio
Duration: 0:03:00

1. Entra a [aistudio.google.com/apps](https://aistudio.google.com/apps) e inicia sesión con tu cuenta de Google.
2. Estás en el modo **Build** (también lo encuentras en el panel de la izquierda).
3. En el selector de plataforma, elige **Android**.

Ahora verás el cuadro donde escribes lo que quieres construir.

> **¿Qué va a generar?** Un proyecto Android real: Kotlin, Jetpack Compose y Material 3, con una sola actividad. Es el mismo stack que usan los equipos profesionales.

> **Ojo:** Los nombres de los botones pueden cambiar un poco o aparecer en inglés. Si no ves la opción **Android**, busca un selector de plataforma o un chip con ese nombre arriba del cuadro de texto.

## Paso 2 — Describe tu app
Duration: 0:08:00

El primer prompt es el más importante: el agente va a tomar cientos de decisiones con lo que le digas.

Copia este prompt y **reemplaza todo lo que está entre corchetes** con tu idea:

```
Crea una app Android llamada [nombre de tu app].

Para qué sirve: [describe en 2 o 3 oraciones qué problema resuelve y para quién].

Pantalla principal: [qué ve el usuario al abrir la app y qué puede hacer ahí].

[Si aplica: "También tiene una pantalla de [nombre] donde el usuario puede [acción]."]

Datos: [qué debe recordar la app aunque se cierre, o "no guarda datos"].

Estilo: interfaz limpia con Material 3, textos en español, modo claro y oscuro.

Empieza solo con la pantalla principal funcionando. No agregues inicio de sesión
ni funciones que no te pedí.
```

Envíalo y espera. El agente va a generar el proyecto y lo abrirá en el **emulador del navegador**.

> **¿Por qué la última línea?** Los agentes tienden a agregar cosas "por si acaso". Pedir solo la pantalla principal te da algo funcionando rápido y fácil de entender.

### Mientras esperas

Mira el panel del agente: va contando qué archivos crea y qué decide. Leerlo es la mejor forma de aprender qué hay dentro de una app Android.

## Paso 3 — Prueba tu app en el emulador
Duration: 0:07:00

Cuando termine, tu app aparece en un teléfono virtual dentro del navegador.

- Toca, escribe y desplázate como en un teléfono real.
- Gira la pantalla con el botón de rotación del emulador.
- Cada vez que el agente haga un cambio, el emulador se actualiza.

### Revisa con ojo de usuario

Responde con honestidad:

1. ¿La pantalla principal hace lo que describiste?
2. ¿Hay algo confuso o que no funciona al tocarlo?
3. ¿Qué es lo **primero** que cambiarías?

> **Ojo:** El emulador del navegador no tiene cámara, NFC ni Bluetooth, el GPS es simulado y no trae los servicios de Google Play (por ejemplo, Google Maps). Si tu idea depende de eso, pruébala en tu teléfono (Paso 6).

## Paso 4 — Mejora tu app conversando
Duration: 0:15:00

Ahora iteras. La regla de oro: **un cambio por mensaje**, y bien específico.

### Prompts que funcionan

Malo: `Mejora el diseño.`

Bueno:

```
En la pantalla principal, el botón "Agregar" queda muy abajo y se pierde.
Conviértelo en un botón flotante redondo abajo a la derecha, con un ícono de "+".
```

Otros ejemplos que puedes adaptar:

```
Cuando la lista está vacía, muestra un mensaje amable en el centro:
"Aún no tienes [cosas]. Toca + para agregar la primera."
```

```
Guarda los datos en el teléfono para que no se borren al cerrar la app.
```

```
Agrega una segunda pantalla de [nombre] a la que se llega desde un botón
en la pantalla principal, con flecha para volver.
```

### Usa capturas

Si algo se ve mal y no sabes cómo explicarlo, usa el botón para **tomar una captura** del emulador: se adjunta al mensaje y el agente ve exactamente lo mismo que tú.

```
En esta captura el texto del total se corta en la derecha. Arréglalo
para que se vea completo en pantallas pequeñas.
```

### Si algo se rompe

Es normal. Copia el mensaje de error que aparezca y escríbele:

```
Apareció este error: [pega el error]. Explícame en una oración qué pasó
y corrígelo.
```

> **La habilidad que estás entrenando** no es escribir Kotlin: es describir con precisión lo que quieres y revisar lo que recibes. Eso sirve con cualquier herramienta de IA.

## Paso 5 — Entiende lo que se construyó
Duration: 0:05:00

Abre la pestaña **Code** del panel de vista previa. Ahí está el proyecto completo.

Busca estos archivos (los nombres exactos pueden variar):

| Archivo | Qué es |
|---|---|
| `MainActivity.kt` | La puerta de entrada de la app |
| Archivos que terminan en `Screen.kt` | Las pantallas, escritas en Jetpack Compose |
| Archivos que terminan en `ViewModel.kt` | La lógica de cada pantalla |
| `AndroidManifest.xml` | La "ficha" de la app: nombre, permisos, pantalla inicial |
| `build.gradle.kts` | Qué librerías usa y cómo se compila |

Pídele al agente que te lo explique:

```
Explícame como a alguien que recién empieza: ¿qué hace cada archivo de este
proyecto y por dónde pasa el flujo cuando el usuario toca el botón principal?
```

## Paso 6 — Instálala en tu teléfono
Duration: 0:08:00

Este paso es opcional, pero es el momento en que la app se vuelve **tuya**.

### Prepara el teléfono (una sola vez)

1. Abre **Ajustes → Acerca del teléfono**.
2. Toca **Número de compilación** siete veces hasta que diga que ya eres desarrollador.
3. Vuelve a Ajustes, entra a **Opciones de desarrollador** (a veces está en **Sistema**) y activa **Depuración por USB**.

### Instala desde el navegador

1. Conecta el teléfono a la computadora con el cable USB.
2. En AI Studio, en el panel de vista previa, haz clic en **Install on Device** (instalar en el dispositivo).
3. El navegador te muestra una lista de dispositivos USB: elige tu teléfono.
4. En el teléfono aparece **¿Permitir depuración por USB?**: acepta.
5. La app se instala y se abre sola.

> **Ojo:** Necesitas Chrome o Edge en una computadora: Safari y Firefox no soportan WebUSB. Si el teléfono no aparece en la lista, prueba otro cable (algunos solo cargan) y revisa que la depuración por USB siga activada.

## Paso 7 — Llévala más lejos
Duration: 0:04:00

Tu app ya es un proyecto Android real. Cuando quieras seguir, tienes tres caminos:

### Opción A: seguir en AI Studio

Sigue conversando. Si le pides cosas como guardar datos en la nube, iniciar sesión con Google o usar Gemini dentro de la app, AI Studio puede conectar **Firebase** por ti (Firestore, Authentication y Firebase AI Logic), sin que copies claves en el código.

### Opción B: Google Antigravity en tu computadora

1. Descarga el proyecto como **ZIP** desde AI Studio y descomprímelo.
2. Instala Antigravity desde [antigravity.google](https://antigravity.google) y abre la carpeta del proyecto.
3. Antigravity ya trae el **Android CLI** y las **Android Skills**, así que el agente sabe compilar, correr y seguir las buenas prácticas de Android. Pídele, por ejemplo:

```
Este proyecto Android viene de Google AI Studio. Revisa su estructura,
compílalo con el Android CLI y dime qué mejorarías primero.
```

Para el flujo completo con el agente en la terminal, sigue el codelab [Tu app Android con IA: de idea a emulador](https://me7aben.github.io/gdg-codelabs/android-agente-tu-app/).

### Opción C: Android Studio

Abre la carpeta del ZIP en Android Studio para usar sus herramientas profesionales: depurador, perfilador y vistas previas de Compose.

### Publicarla en Google Play

Desde la configuración de AI Studio puedes publicar en la **prueba interna** de Google Play (hasta 100 testers). Necesitas una cuenta de desarrollador de Google Play; revisa en la Play Console los requisitos y el pago de registro vigentes antes de hacerlo en clase.

## ¡Listo!
Duration: 0:02:00

Construiste una app Android nativa conversando, la probaste y, si llegaste al Paso 6, la tienes en tu teléfono.

### Lo que hiciste

- Convertiste una idea en un prompt que un agente puede construir
- Iteraste con cambios pequeños y específicos, y usaste capturas para explicar
- Leíste la estructura de un proyecto Kotlin + Compose
- Instalaste tu app en un teléfono real desde el navegador

### Para seguir aprendiendo

- [Tu app Android con IA: de idea a emulador](https://me7aben.github.io/gdg-codelabs/android-agente-tu-app/): el mismo camino con Android CLI y Antigravity en tu computadora
- [Tu primera app Android construida conversando: PomodoroTec](https://me7aben.github.io/gdg-codelabs/pomodorotec-v2/): una app completa con varias pantallas y base de datos
- [Documentación de apps Android en Google AI Studio](https://aistudio.google.com/docs/aistudio-android)

## Para el docente
Duration: 0:00:00

Notas para usar este codelab en una sesión de clase de 60 a 90 minutos.

- **Antes de clase:** pruébalo tú con la cuenta y la red del laboratorio. Confirma que los alumnos pueden iniciar sesión en AI Studio con sus cuentas (algunas cuentas institucionales o de menores de edad pueden tener AI Studio bloqueado).
- **Ritmo sugerido:** idea y prompt (15 min), emulador y mejoras (35 min), código y teléfono (20 min), cierre (10 min).
- **Teléfonos:** basta con dos o tres cables y teléfonos por aula para mostrar la instalación; el resto trabaja con el emulador.
- **Evaluación rápida:** pide una captura de la app y el mejor prompt que escribió cada alumno, con una línea de por qué funcionó.
- **Límites del emulador:** sin cámara, NFC, Bluetooth ni servicios de Google Play; GPS simulado. Orienta las ideas hacia apps que no dependan de eso.
- **Publicar en Play** no hace falta para la clase; dejarlo como reto opcional.
