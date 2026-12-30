# 🎙️ Grabador Prestocast

**Grabador Prestocast** es una aplicación nativa para Android desarrollada en Kotlin y Jetpack Compose, diseñada para grabar audio en alta fidelidad (formato `.m4a`/`AAC` nativo o archivos locales importados), transcodificar localmente a **MP3 genuino** mediante el motor C/JNI **LAME MP3**, integrarse con el servicio de postprocesamiento en la nube **Auphonic.com** (nivelación inteligente, reducción de ruido con IA y salida MP3), y proporcionar un sistema de guión / teleprompter para podcasts, boletines y locuciones.

---

## ✨ Funcionalidades Principales

### 🔴 Grabación de Audio Continua, Bluetooth y Guardado Configurable
- **⏱️ Cuenta Atrás Previa e Inicio Programado (3 Segundos)**: Al pulsar *Grabar* o *Guardar y Grabar*, la app activa una secuencia previa de 3 segundos antes de iniciar el audio:
  - **Primeros 2 segundos**: Reproducción de avisos sonoros de tonos ascendentes (1200 Hz y 1800 Hz).
  - **Tercer segundo**: Margen extra de silencio total para no captar ningún pitido en el micrófono.
  - Al completar la secuencia, se inicia la grabación de audio real y el autodesplazamiento del teleprompter.
- **📜 Autodesplazamiento de Teleprompter con Control de Velocidad en Tiempo Real 📜**: Controles integrados sobre el teleprompter en la pantalla de grabación:
  - **Checkbox sin texto**: Activa o desactiva el desplazamiento automático del guión durante la grabación.
  - **Slider de velocidad**: Regula la velocidad del autodesplazamiento a todo lo ancho de la pantalla. Cambiar la posición del slider modifica la velocidad instantáneamente en tiempo real.
  - **Exclusividad en pantalla de grabación**: Ocultos en reposo (pantalla principal) y visibles únicamente durante la grabación/pausa.
  - **Ciclo inteligente de estados**: Comienza al pulsar *Grabar*, se pausa automáticamente al pulsar *Pausa*, se reanuda en la misma posición al pulsar *Reanudar* y se detiene al pulsar *Stop*.
  - **Persistencia total**: Tanto el estado del Checkbox como el valor del Slider se guardan de forma persistente en `SharedPreferences`.
- **Pausa Automática de Reproducción de Medios del Sistema**: Al presionar grabar, la app verifica de forma inteligente si hay reproducción activa (`isMusicActive`) y, solo si la hay, emite la señal de pausa del sistema (`KEYCODE_MEDIA_PAUSE` y `AUDIOFOCUS_GAIN_TRANSIENT` vía `AudioManager`) para pausar cualquier otra app que esté reproduciendo audio en el móvil (Spotify, podcasts, navegadores, etc.), asegurando que la reproducción **no se reanude** y evitando que el sistema inicie reproducciones no deseadas cuando no hay auriculares conectados.
- **⏱️ Avisos de Tiempo Sonoros Exclusivos por Auriculares**: Configuración de avisos sonoros que emiten pitidos de frecuencias ascendentes (800 Hz, 1000 Hz, 1200 Hz y 1500 Hz) a los **-20s, -10s, -5s y -2s** antes de alcanzar el tiempo fijado (1 min, 10 min o personalizado). Se reproducen **exclusivamente a través de auriculares** (Bluetooth o cable) para no ser captados por el micrófono ni sonar por el altavoz.
- **💬 Globos Flotantes de Aviso de Tiempo (Superposición sin Desplazamiento)**: En los mismos momentos de los avisos (-20s, -10s, -5s, -2s), la app despliega un globo flotante redondeado en la parte superior central de la pantalla (`Alignment.TopCenter`), **flotando sobre la aplicación sin desplazar ni un píxel del guión o controles**.
- **Teleprompter Expandible a Pantalla Completa**: Durante la grabación, el área del guión/teleprompter se expande hacia abajo hasta el borde inferior de la pantalla (`weight(1f)`), permitiendo una lectura cómoda de guiones extensos con desplazamiento vertical.
- **Ocultación Dinámica de Ajustes**: Durante la grabación se ocultan suavemente la tarjeta de ajustes superiores, el Checkbox de guardado automático y el botón de abrir archivo local para ofrecer una interfaz de grabación limpia y libre de distracciones.
- **Grabación en Formato Nativo `.m4a` / `AAC`**: Las grabaciones originales se crean con extensión `.m4a` ofreciendo máxima fidelidad y rendimiento sin latencia ni distorsiones.
- **Soporte Bluetooth SCO y Gestión de Micrófonos**: Ruteo nativo de voz con perfiles **Bluetooth SCO** (`startBluetoothSco` y `setCommunicationDevice` para Android 12+) para grabar audio a través de auriculares y micrófonos Bluetooth sin silencios ni caídas de señal.
- **Selección de Fuente de Entrada de Audio**: Desplegable en el menú de opciones para elegir el micrófono activo (integrado del teléfono, auriculares con cable, Bluetooth SCO o USB) con botón de refresco en vivo 🔄 e indicador visual en la tarjeta superior.
- **Guardado Automático Configurable (Checkbox)**: Opción en la tarjeta de ajustes superior para activar o desactivar el guardado automático de la grabación original en la carpeta **Descargas** (`Environment.DIRECTORY_DOWNLOADS` / `MediaStore`) al detener la grabación. Su estado se guarda de forma persistente.
- **Respeto de Extensión de Archivos Importados**: Al abrir o recibir archivos mediante el menú *"Compartir"* desde otras aplicaciones (WhatsApp, Telegram, etc.), se conserva intacta la extensión del archivo original (ej. `.mp3` o `.m4a`).
- **Grabación Opcional sin Guión**: Diálogo de confirmación al presionar el botón de grabar cuando el guión está vacío (*"Continuar sin Guión"* o *"Escribir Guión"*).
- **Grabación Continua con Pantalla Apagada**: Integración con **Foreground Service** (`AudioRecordingService.kt`) y `PARTIAL_WAKE_LOCK` para evitar interrupciones si la pantalla del móvil se apaga durante la sesión.
- **Parámetros y Nomenclatura Personalizables**: Bitrate (64, 96, 128, 160, 192, 256, 320 kbps), Canales (Stereo/Mono), Hercios (22.05, 32, 44.1, 48 kHz), prefijo de grabación (`Grabacion_`) y sufijo para Auphonic (`_procesado`).
- **Resaltado Visual en Desplegables**: En todos los desplegables de configuración, la opción elegida actualmente aparece resaltada con **texto en negrita**, **icono de verificación ✔️** y **fondo coloreado**.

### 📜 Editor de Guión / Escaleta e Integración Avanzada de Portapapeles
- **Preservación de Cursor y Texto con Teclado en Pantalla**: El editor mantiene visible y centrado el cursor en todo momento cuando se abre el teclado y el cuadro de edición se reduce de tamaño, evitando que el texto se desplace o el cursor se pierda.
- **Persistencia en Rotación de Pantalla 🔄**: El contenido del guión, posición del cursor y selecciones se conservan intactos al rotar la pantalla del móvil mediante `rememberSaveable(stateSaver = TextFieldValue.Saver)`.
- **Diálogo de Confirmación de Cambios sin Guardar ⚠️**: Al intentar salir del editor sin haber guardado los cambios realizados, la app muestra un cuadro de diálogo interactivo con las opciones *"Guardar y Salir"*, *"Descartar"* o *"Cancelar"*.
- **Inserción en la Posición Exacta del Cursor 📋**: El botón **"Pegar"** utiliza `TextFieldValue` para insertar el texto del portapapeles directamente en la posición donde se encuentra el cursor o selección activa, **sin añadir saltos de línea ni espacios adicionales**.
- **Botones "Pegar" y "Borrar" Siempre Visibles**: Ambos botones se mantienen permanentemente visibles lado a lado en la barra de instrucciones, sin importar si el cuadro de texto está vacío o lleno.
- **Título "Guión / Escaleta"**: Título limpio y compacto en la TopBar.
- **Botón Inferior "Guardar y Grabar"**: Ajustado con tamaño de fuente compacto para que encaje perfectamente en una sola línea.
- **Persistencia de Texto**: El guión introducido se guarda de forma persistente en `SharedPreferences` para no perderlo al cerrar o reiniciar la aplicación.

### 🎨 Pantalla Splash Screen Vistosa y Diálogo "Acerca de"
- **Apertura Inicial (Splash Screen)**: Pantalla de presentación colorida a toda pantalla (dentro de los límites de la app, respetando la barra de notificaciones) con un fondo degradado vibrante, icono central heroico de audio, nombre de la app, versión actual (`v1.3.5.3`) y timestamp de compilación en formato `YYYYMMDDHHMM`. Se cierra automáticamente tras 2.0 segundos.
- **Sección "Acerca de" en Opciones**: Botón **"Acerca de"** ℹ️ añadido al final de la ventana de *Opciones de Grabación* que abre este cuadro informativo con la versión y fecha/hora exacta de compilación.

### ⚡ Conversión Local a MP3 (`Mp3Transcoder.kt` + `libandroidlame.so`)
- **Compatibilidad 16 KB Page Size Alignment**: Configuración de empaquetado nativo `useLegacyPackaging = false` para eliminar advertencias de alineación de páginas de 16 KB en Android 15/16 (API 35+).
- **Botón Dedicado "Convertir a MP3"**: Ubicado en la tarjeta del reproductor entre los botones *"Guardar"* y *"Enviar a Auphonic.com"*.
- **Transcodificación On-Device**: Convierte localmente archivos `.m4a` a **MP3 nativo real** (`.mp3`) usando el motor C nativo de **LAME MP3** (`libandroidlame.so`).
- **Mantenimiento 1:1 de Parámetros**: Extrae la tasa de bits (kbps), la frecuencia de muestreo (Hz) y los canales (Stereo/Mono) del archivo de origen y los aplica exactamente al archivo MP3 generado.
- **Guardado Directo en Descargas**: Escribe la pista `.mp3` con el mismo nombre base directamente en la carpeta **Descargas** (ej. `Grabacion_20250228_153000.mp3`), de forma limpia sin modificar la sección de Auphonic.

### 🎛️ Integración Avanzada con Auphonic.com (Postprocesamiento Cloud)
- **Procesamiento de Voz con Inteligencia Artificial**: Envío directo a la API v2 de Auphonic para nivelación automática de volumen (Loudness Normalization / -16 LUFS), reducción de ruido de fondo y codificación a MP3.
- **Sincronización de Presets**: Presets del sistema (`auphonic_cleaner`, `default`, `speech_isolation`), sincronización automática de presets de la cuenta del usuario desde Auphonic.com y entrada manual personalizada.
- **Ventana Dedicada de Recorte y Escucha (`AuphonicResultScreen`)**:
  - **Reproductor Integrado**: Permite escuchar el audio recibido de Auphonic antes de aplicar el recorte.
  - **Métricas de Duración**: Visualiza la duración original, la duración recibida de Auphonic y el tiempo excedente a recortar.
  - **Opciones de Recorte Excluyentes**:
    - `⚫ Cortar al final`: Conserva el inicio y desecha la cola sobrante.
    - `⚪ Cortar al inicio`: Conserva el final y desecha la cabecera sobrante.
    - `⚪ Sin recortar`: Mantiene todo el audio recibido.
  - Al confirmar, aplica el recorte, elimina etiquetas ID3/APE sobrantes y guarda el resultado MP3 en **Descargas** (ej. `Grabacion_20250228_153000_procesado.mp3`).

---

## 📜 Historial de Cambios (Changelog)

### 🟢 v1.4.0.2
- **Reorganización de la Pantalla de Postproceso de Auphonic**: Rediseñada `AuphonicResultScreen` para que quepa en una sola pantalla sin eliminar ninguna opción ni dato: título de `TopAppBar` en una sola línea, métricas de duración (`Original`, `Recibido MP3` y `Excedente`) dispuestas en fila horizontal, reproductor compacto con botón circular y tiempos alineados bajo el `Slider`, opciones de recorte más compactas con selección en toda la fila (`selectable` / `Role.RadioButton`), y barra inferior optimizada con soporte *edge-to-edge*.
- **Subida de Versión**: Actualizado a `v1.4.0.2` (`versionCode = 21`).

### 🟢 v1.4.0.1
- **Ajuste en la Secuencia del Modo Silencio**: Se trasladó la activación del Modo Silencio para que ocurra justamente tras completar la cuenta atrás y la emisión de los pitidos de aviso (1200 Hz y 1800 Hz), asegurando que los tonos de advertencia sean siempre audibles antes de silenciar el dispositivo para la grabación.
- **Subida de Versión**: Actualizado a `v1.4.0.1` (`versionCode = 20`).

### 🟢 v1.4.0.0
- **Incremento de Pausa en Teleprompter**: Aumentado el tiempo de espera inicial para el autodesplazamiento del guión a 4 segundos (+2s adicionales) para mayor holgura antes del movimiento.
- **Vúmetro de Onda en Pantalla de Grabación**: Añadido un vúmetro dinámico de barras de ecualizador justo a la izquierda del contador de tiempo de grabación que reacciona en tiempo real a la amplitud de la voz sin alterar los tamaños del temporizador ni los botones.
- **Animación en Pantalla Splash**: Implementada animación síncrona de ondas y pulso en el icono del Splash Screen ajustada exactamente a los 2.0 segundos que dura la pantalla inicial.
- **Subida de Versión**: Actualizado a `v1.4.0.0` (`versionCode = 19`).

### 🟢 v1.3.6.1
- **Cambio de Modo No Molestar a Modo Silencio**: Se reemplazó la activación de No Molestar por el Modo Silencio (`AudioManager.RINGER_MODE_SILENT`), asegurando compatibilidad en teléfonos Xiaomi / MIUI / HyperOS y Android en general.
- **Restauración Automática de Sonido**: Al finalizar o cancelar la grabación, la aplicación restaura automáticamente el modo de sonido previo que tenía el teléfono.
- **Subida de Versión**: Actualizado a `v1.3.6.1` (`versionCode = 18`).

### 🟢 v1.3.6.0
- **Pausa de 2s en Autodesplazamiento del Teleprompter**: El desplazamiento automático del guión ahora espera 2 segundos desde el inicio real de la grabación antes de comenzar a moverse, dando un margen extra de comodidad al locutor.
- **Opción "Activar No Molestar"**: Nueva opción en la ventana de *Opciones de Grabación* (con persistencia en `SharedPreferences`) que, al activarse, pone automáticamente el teléfono en modo No Molestar (`INTERRUPTION_FILTER_NONE`) justo antes de iniciar la cuenta atrás de grabación. Requiere conceder el permiso *"No Molestar"* a la app desde los Ajustes del sistema. Si el permiso no ha sido concedido, la opción no tiene efecto.
- **Subida de Versión**: Actualizado a `v1.3.6.0` (`versionCode = 17`).

### 🟢 v1.3.5.3
- **Duración del Splash Screen Ajustada**: Tiempo de visualización de la pantalla de bienvenida reducido a 2.0 segundos (2000 ms) para un acceso más ágil.
- **Preservación del Cursor y Visibilidad en Editor de Guión**: Solucionado el problema por el cual al pulsar sobre el texto para editar y desplegarse el teclado en el móvil, el texto se desplazaba y la posición del cursor se perdía fuera de la vista. Se configuró `android:windowSoftInputMode="adjustResize"` en `AndroidManifest.xml` y se implementó un `ScrollState` dedicado con `BringIntoViewRequester` y seguimiento de los insets del teclado (`WindowInsets.ime`), asegurando que la posición del cursor permanezca visible y centrada en pantalla al encogerse el cuadro de edición.
- **Subida de Versión**: Actualizado a `v1.3.5.3` (`versionCode = 16`).

### 🟢 v1.3.5.2
- **Escala de Velocidad del Teleprompter Ajustada**: Reducida la escala a la mitad para que la velocidad máxima (100% del slider) equivalga a la que anteriormente correspondía al 50%, permitiendo un ajuste fino y una lectura mucho más cómoda y pausada.
- **Tonos de Pre-grabación Optimizados**: Frecuencias de cuenta atrás elevadas a 1200 Hz y 1800 Hz para mayor claridad sonora.
- **Pausa de 1s en Autodesplazamiento del Teleprompter**: El texto ya no comienza a desplazarse inmediatamente en el segundo 0:00, sino tras 1 segundo de cortesía desde el inicio de la grabación.
- **Pantalla Activa Automática durante Grabación con Guión**: Activado `FLAG_KEEP_SCREEN_ON` exclusivamente mientras se graba con un guión que tiene texto, evitando el apagado por inactividad pero permitiendo el bloqueo manual por parte del usuario.
- **Subida de Versión**: Actualizado a `v1.3.5.2` (`versionCode = 15`).

### 🟢 v1.3.5.1
- **Corrección de Pausa de Medios sin Auriculares Bluetooth**: Comprobación estricta de reproducción multimedia activa en el sistema (`audioManager.isMusicActive`) antes de enviar comandos de pausa al comenzar a grabar. Esto evita que, al no tener auriculares bluetooth conectados y sin nada reproduciéndose, el sistema active involuntariamente la reproducción de música o podcasts de fondo mediante *Media Resumption*.
- **Subida de Versión**: Actualizado a `v1.3.5.1` (`versionCode = 14`).

### 🟢 v1.3.5
- **Cuenta Atrás Previa e Inicio Programado**: Pausa de 3 segundos al pulsar grabar (2s de avisos sonoros de tonos ascendentes + 1s de margen de silencio) antes del inicio real de la grabación de audio y del autodesplazamiento del teleprompter.
- **Controles Exclusivos en Pantalla de Grabación**: Checkbox y Slider de velocidad visibles únicamente cuando la grabación está activa/pausada, manteniéndose ocultos en reposo.
- **Solución de Fondo Oscuro en Emulador**: Fondo claro Material 3 con contenedor Surface explícito en `MainActivity.kt` y tema `android:Theme.Material.Light.NoActionBar`.
- **Subida de Versión**: Actualizado a `v1.3.5` (`versionCode = 13`).

### 🟢 v1.3.0
- **Autodesplazamiento de Teleprompter con Control de Velocidad**:
  - Checkbox sin texto y Slider de velocidad integrados entre el temporizador y el cuadro de texto.
  - Cambio de velocidad en tiempo real mientras el texto se desplaza.
  - Gestión limpia de estados: se activa al grabar, se pausa al pausar la grabación, se reanuda en la misma posición al despausar y se detiene al finalizar.
  - Persistencia total de la configuración en `SharedPreferences`.
- **Subida de Versión**: Actualizado a `v1.3.0` (`versionCode = 12`).

### 🟢 v1.2.7.1
- **Persistencia al Rotar Pantalla**: Conservación del texto, selección y cursor del editor de guión al cambiar la orientación del dispositivo mediante `rememberSaveable`.
- **Solución Compatibilidad 16 KB Page Size**: Configurado `useLegacyPackaging = false` en `packaging { jniLibs }` eliminando la advertencia de alineación de librerías JNI en Android 15/16.
- **Diseño Ultra-Compacto Responsivo de 1 Línea**: Reducidos tamaños de fuente y truncamiento `Ellipsis` para garantizar que encajen en 1 sola línea.

### 🟢 v1.2.7
- **Licencia MIT con Atribución**: Añadido archivo de licencia `LICENSE` reconociendo a **Xabi Otero** como desarrollador principal y a **Gemini** como asistente de IA.
- **Rediseño Vistoso de Splash Screen**: Fondo degradado a toda pantalla, icono de audio destacado, versión `v1.2.7` y timestamp `YYYYMMDDHHMM`.
- **Formato Limpio de Fecha/Hora**: Eliminado el prefijo `"Compilado: "`.

### 🟢 v1.2.6
- **Pantalla Splash Screen & "Acerca de"**: Presentación inicial e información en opciones.
- **Globos Flotantes de Aviso sin Desplazamiento**: Globos redondeados en `Alignment.TopCenter` por encima de la aplicación.
- **Diálogo de Confirmación en Editor**: Confirmación al salir sin guardar.
- **Avisos Sonoros de Tiempo por Auriculares**: Pitidos en auriculares (-20s, -10s, -5s, -2s).

---

## 🛠️ Requisitos del Proyecto

- **Android SDK**: Mínimo API 24 (Android 7.0) / Target API 35 (Android 15).
- **Versión de la App**: v1.3.6.0 (`versionCode 17`).
- **Lenguaje**: Kotlin 2.1.0.
- **UI Framework**: Jetpack Compose (Material 3).
- **Herramienta de Construcción**: Gradle 9.6 / AGP 8.7.3 (con Java 17/21).

---

## 📄 Licencia

Este proyecto está licenciado bajo la **Licencia MIT**.

- **Desarrollador Principal**: **Xabi Otero**
- **Asistencia de Desarrollo**: Desarrollado con la colaboración de **Gemini** como asistente de Inteligencia Artificial.

Consulta el archivo **[`LICENSE`](file:///G:/A%20mi%C3%B1a%20unidade/Documentos/Programacion/Android%20Studio/GrabadorparaPrestocast/LICENSE)** para más detalles.
