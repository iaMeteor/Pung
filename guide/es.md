# Pung

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · **Español** · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="Habla y el texto aparecerá donde esté el cursor"></p>

## Habla y el texto aparecerá donde esté el cursor

Pung convierte lo que dices en texto listo para editar. Tú eliges los servicios de transcripción y revisión.

**[Guía de configuración ↗](https://iameteor.github.io/Pung/es.html#setup)** · [Vista de la aplicación](https://iameteor.github.io/Pung/es.html#features) · [MIT](../LICENSE)

> Las funciones varían según la plataforma. Las capturas muestran la interfaz en chino simplificado de la edición de macOS que distribuye directamente el equipo de Pung. Las capturas de pantalla usan datos de demostración.

### Ejemplo

| Lo que dices | Texto revisado |
| --- | --- |
| Eh, nos reunimos el miércoles, ah, no, el jueves a las tres de la tarde. Acuérdense de traer la documentación de la API. | Nos reunimos el jueves a las tres de la tarde. Recuerden traer la documentación de la API. |

## Primeros pasos en el Mac

### 1. Primer inicio

Si ya tienes Pung instalado en el Mac, abre la aplicación y permite el acceso al micrófono. Concede también el permiso de accesibilidad para usar el atajo de una sola tecla y el pegado automático en otras apps.

### 2. Elige el reconocimiento de voz

En los ajustes, abre «识别与模型». El reconocimiento de macOS funciona sin clave. Si eliges la transcripción en tiempo real de Alibaba Cloud Model Studio, introduce tu clave de API de DashScope, autoriza el envío del audio y prueba la conexión.

**ASR personalizado** — El servicio ASR personalizado admite una API de transcripción compatible con OpenAI que no requiera autenticación. Introduce la URL y el nombre del modelo, y haz una prueba de audio. Usa HTTPS en Internet.

### 3. Conecta un modelo de lenguaje

Activa «整理与翻译», elige el proveedor y abre «连接设置». Introduce el modelo y tu clave de API. Revisa el destinatario, autoriza el envío del texto y del vocabulario, guarda la clave y prueba la conexión. Omite este paso si solo quieres transcribir.

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="¿Qué datos necesita cada servicio?"></p>

### 4. Dicta una frase

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="Dictado"> → <kbd>Ctrl</kbd>

Coloca el cursor en un campo vacío. Pulsa Control izquierda, di una frase y vuelve a pulsar la tecla. Comprueba el resultado. Cierra las demás apps de dictado que usen el mismo atajo.

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="Atajos de teclado"></p>

## Funciones principales

### Dictado

En el Mac, pulsa la tecla Control izquierda para empezar y vuelve a pulsarla al terminar. Pung pega el texto revisado en el campo activo. Si no se puede pegar, puedes copiarlo.

<p align="center"><img width="700" src="../docs/assets/result.png" alt="Texto revisado"></p>

### Traducción

En el Mac, pulsa el botón de traducción para elegir entre 16 idiomas de destino. Para traducir un solo dictado, el atajo predeterminado es Opción + Mayús + E.

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="Traducción"></p>

<details><summary>Idiomas de salida</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="Idiomas de salida"></p>

</details>

### Preguntas por voz

Pulsa «百科问答» para ver la respuesta en la ventana principal. Con el atajo de preguntas, se abre una ventana flotante. Puedes copiar la respuesta. Pung no la pega automáticamente ni busca en la web.

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="Preguntas por voz"></p>

## Privacidad y datos

Pung solo graba cuando tú lo activas. Según tu configuración, envía el audio o el texto a los servicios elegidos. Estos pueden cobrar por el uso o conservar los datos. Nunca publiques tus claves de API. Si el proceso termina correctamente, la versión de producción solo conserva el texto. Si falla, el audio permanece en tu dispositivo para que puedas volver a intentarlo.

## Si tienes problemas

Si el texto no se inserta automáticamente, revisa el permiso de accesibilidad y mantén la ventana original en primer plano. Si necesitas copiar el texto del historial, comprueba antes que no se haya pegado ya.

Al informar de un problema, indica el sistema operativo, la versión de Pung y los pasos para reproducirlo. No incluyas claves de API, grabaciones privadas, direcciones completas de los servicios ni capturas con datos personales.

---

Este repositorio solo contiene una presentación y una guía de uso. No incluye la aplicación Pung ni su código fuente. La licencia MIT se aplica únicamente a la documentación pública y no cubre la aplicación.

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · **Español** · [Tiếng Việt](../guide/vi.md) · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)
