# Javascript-Client-Speech-API-Utility-Class-ES-Module

# `SpeechAgent` — JavaScript Speech Recognition & Synthesis Client (Web Speech API)

`SpeechAgent` is an ES6+ JavaScript client class wrapping the browser-native **Web Speech API** (`SpeechRecognition` and `SpeechSynthesis`). It provides web applications with bidirectional voice capabilities: real-time Speech-to-Text (STT) with hands-free voice dictation commands and sequential Text-to-Speech (TTS) playback via a FIFO queue.

---

## 📋 Table of Contents
- [Key Features](#-key-features)
- [Browser Compatibility](#-browser-compatibility)
- [Installation & Import](#-installation--import)
- [Built-In Voice Dictation Commands](#-built-in-voice-dictation-commands)
- [API Reference](#-api-reference)
- [Complete Usage Example](#-complete-usage-example)
- [Sequence Diagram (Mermaid)](#-sequence-diagram-mermaid)

---

## ✨ Key Features
* **Sequential Playback Queue (`messageQueue`):** Chains multiple utterances via `#processQueue()` to prevent overlapping or cut-off speech.
* **Continuous Recognition with Interim Results:** Configures `continuous = true` and `interimResults = true` to stream live transcription feedback while distinguishing finalized text (`fixedText`) from provisional speech (`provisionaltext`).
* **Hands-Free Voice Control Commands:** Intercepts spoken Spanish dictation keywords (`"borrar todo"`, `"punto y aparte"`, `"punto y final"`) to clear, format, or conclude dictation without keyboard interaction.
* **Dynamic Voice Selection:** Loads OS-installed voices (handling asynchronous loading via `onvoiceschanged`) filtered by language code and preferred voice name.

---

## 🌐 Browser Compatibility
* **Speech Synthesis (`window.speechSynthesis`):** Supported across all modern browsers (Chrome, Edge, Firefox, Safari).
* **Speech Recognition (`SpeechRecognition` / `webkitSpeechRecognition`):** Natively supported in **Google Chrome**, **Microsoft Edge**, and **Safari**. The class automatically detects Firefox (`this.isFirefox`) and logs an error if the recognition engine is unavailable.

---

## 📦 Installation & Import

Save the file as `SpeechAgent.js` and import it as an ES6 module:

```javascript
import SpeechAgent from './path/to/SpeechAgent.js';
```

---

## 🎙 Built-In Voice Dictation Commands

During active listening inside `hear()`, the engine detects the following case-insensitive spoken commands:

| Spoken Command | Result Type | Action Executed |
| :--- | :--- | :--- |
| **`"borrar todo"`** *(Clear all)* | Interim or Final | Clears all accumulated text (`fixedText = ""`), triggers `onReturnText("")`, aborts the active recognition session (`recognition.abort()`), and automatically restarts listening after `100 ms`. |
| **`"punto y aparte"`** *(New paragraph)* | Final (`isFinal`) | Strips the command phrase from the transcript, appends a period and newline (`.\n`), and continues listening. |
| **`"punto y final"`** *(Full stop / Finish)* | Final (`isFinal`) | Appends a trailing period (`. `), dispatches the final text to `onReturnText()`, stops the microphone (`stopHearing()`), and invokes `onFinish()`. |

---

## 📖 API Reference

### `constructor({ inputLanguage = 'es-Es', outputLanguage = 'es-Es' } = {})`
Initializes the instance, sets default speech parameters, and configures the `SpeechRecognition` engine.

* **Parameters (Optional configuration object):**
  * `inputLanguage` (`string`): BCP-47 language tag for speech recognition. Defaults to `'es-Es'`.
  * `outputLanguage` (`string`): BCP-47 language tag for speech synthesis. Defaults to `'es-Es'`.
* **Initialized Properties:**
  * `this.rate` (`number`): Speech rate (defaults to `1`).
  * `this.pitch` (`number`): Voice pitch (defaults to `1`).
  * `this.voice` (`SpeechSynthesisVoice | null`): Selected synthesis voice instance.
  * `this.messageQueue` (`Array<string>`): FIFO queue of pending text strings.
  * `this.speaking` (`boolean`): Indicates whether the synthesizer is actively speaking.
  * `this.hearing` (`boolean`): Indicates whether the microphone is actively listening.
### `setRecognitionLanguage(language = 'es-ES')`
Dynamically updates the recognition engine language (`this.recognition.lang`).

* **Parameters:** `language` (`string`) — Language tag (e.g., `'es-ES'`, `'en-US'`, `'ca-ES'`).

---

### `setVoice(language = 'es-Es', favouriteVoice = '')`
Searches for and assigns a browser voice matching the requested language and optional voice name substring (`favouriteVoice`). Hooks into `window.speechSynthesis.onvoiceschanged` for browsers that load voices asynchronously.

* **Parameters:**
  * `language` (`string`): Language filter (e.g., `'es'`, `'en-US'`).
  * `favouriteVoice` (`string`, optional): Partial or full name of the preferred voice (e.g., `'Google'`, `'Helena'`, `'Monica'`).

---

### `speak(text)`
Pushes a text string onto `this.messageQueue` and initiates playback if idle. Strips period characters (`.`) via regex (`replace(/\./g, '')`) beforehand to prevent unnatural pauses during synthesis.

* **Parameters:**
  * `text` (`string`): Text to be spoken aloud.

---

### `#processQueue()` *(Private)*
Dequeues the next item from `this.messageQueue`, instantiates a `SpeechSynthesisUtterance` configured with `lang`, `rate`, `pitch`, and `voice`, and chains subsequent playback via `onend` and `onerror` handlers.

---

### `stopHearing()`
Gracefully stops speech recognition by calling `this.recognition.stop()` if the engine is initialized.

---

### `async hear(onReturnText, onStateChange, onFinish)`
Acts as a listening toggle: starts audio capture when `this.hearing` is `false`, or stops recognition when `true`.

* **Parameters (Callbacks):**
  * `onReturnText(text: string)`: Continuously invoked with the concatenation of finalized and interim transcripts (`fixedText + provisionaltext`).
  * `onStateChange(isHearing: boolean)`: Fired on `onstart` (`true`) and `onend` (`false`) to update UI indicators (e.g., microphone button state).
  * `onFinish()`: Executed exclusively when the user speaks the `"punto y final"` command.

---

## 🚀 Complete Usage Example

```javascript
import SpeechAgent from './SpeechAgent.js';

// 1. Instantiate the speech agent
const speech = new SpeechAgent({
  inputLanguage: 'es-ES',
  outputLanguage: 'es-ES'
});

// 2. Select a preferred voice
speech.setVoice('es', 'Google');

// 3. Toggle voice dictation
const btnMic = document.getElementById('btn-mic');
const outputBox = document.getElementById('transcription');

btnMic.addEventListener('click', () => {
  speech.hear(
    (currentText) => {
      outputBox.value = currentText;
    },
    (isListening) => {
      btnMic.textContent = isListening ? '🔴 Listening...' : '🎙 Speak';
    },
    () => {
      console.log('Dictation finished via voice command.');
      speech.speak('I received your message: ' + outputBox.value);
    }
  );
});
```

---

## 🔄 Sequence Diagram (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant UI as Web UI
    participant Agent as SpeechAgent
    participant STT as SpeechRecognition API
    participant TTS as SpeechSynthesis API

    Note over User, TTS: Flow 1: Speech Recognition & Dictation Commands (hear)
    User->>UI: Clicks microphone button
    UI->>Agent: hear(onReturnText, onStateChange, onFinish)
    Agent->>STT: recognition.start()
    STT-->>Agent: onstart -> hearing = true
    Agent-->>UI: onStateChange(true)
    User->>STT: Speaks ("Hello world punto y final")
    STT-->>Agent: onresult (isFinal: true)
    Agent-->>UI: onReturnText("Hello world. ")
    Agent->>STT: stopHearing()
    Agent-->>UI: onFinish()

    Note over User, TTS: Flow 2: Queued Speech Synthesis (speak)
    UI->>Agent: speak("Message 1")
    UI->>Agent: speak("Message 2")
    Agent->>Agent: Pushes to messageQueue[]
    Agent->>TTS: speak(Utterance "Message 1")
    TTS-->>Agent: onend
    Agent->>TTS: speak(Utterance "Message 2")
    TTS-->>Agent: onend -> speaking = false
```



===============================================================================================================================



# `SpeechAgent` — Cliente JavaScript de Reconocimiento y Síntesis de Voz (Web Speech API)

`SpeechAgent` es una clase cliente en JavaScript (ES6+) que encapsula las APIs nativas del navegador **Web Speech API** (`SpeechRecognition` y `SpeechSynthesis`) para dotar a aplicaciones web de capacidades bidireccionales de voz: conversión de voz a texto (*Speech-to-Text* / STT) con comandos de dictado por voz en tiempo real y lectura de texto en voz alta (*Text-to-Speech* / TTS) mediante una cola secuencial FIFO.

---

## 📋 Tabla de Contenidos
- [Características Principales](#-características-principales)
- [Compatibilidad de Navegadores](#-compatibilidad-de-navegadores)
- [Instalación e Importación](#-instalación-e-importación)
- [Comandos de Voz Integrados (Dictado)](#-comandos-de-voz-integrados-dictado)
- [Referencia de la API](#-referencia-de-la-api)
- [Ejemplo de Uso Completo](#-ejemplo-de-uso-completo)
- [Diagramas de Secuencia (Mermaid)](#-diagramas-de-secuencia-mermaid)

---

## ✨ Características Principales
* **Cola de Reproducción Secuencial (`messageQueue`):** Encadena múltiples textos mediante `#processQueue()` evitando que las locuciones se solapen o se corten entre sí.
* **Reconocimiento Continuo con Resultados Provisionales:** Configura `continuous = true` e `interimResults = true` para mostrar la transcripción en tiempo real mientras el usuario habla, diferenciando texto consolidado (`fixedText`) de texto provisional (`provisionaltext`).
* **Comandos de Control por Voz:** Interpreta frases clave habladas (`"borrar todo"`, `"punto y aparte"`, `"punto y final"`) para editar, formatear o finalizar el dictado sin tocar el teclado.
* **Selección Dinámica de Voces:** Carga las voces instaladas en el sistema operativo (incluyendo carga asíncrona mediante `onvoiceschanged`) filtrando por idioma y nombre de voz favorita.

---

## 🌐 Compatibilidad de Navegadores
* **Síntesis de Voz (`window.speechSynthesis`):** Soportada en todos los navegadores modernos (Chrome, Edge, Firefox, Safari).
* **Reconocimiento de Voz (`SpeechRecognition` / `webkitSpeechRecognition`):** Soportado de forma nativa en **Google Chrome**, **Microsoft Edge** y **Safari**. La clase detecta automáticamente Firefox (`this.isFirefox`) y registra un error en consola si el motor no está disponible en el entorno.

---

## 📦 Instalación e Importación

Guarda el archivo como `SpeechAgent.js` e impórtalo como módulo ES6:

```javascript
import SpeechAgent from './ruta/hacia/SpeechAgent.js';
```

---

## 🎙 Comandos de Voz Integrados (Dictado)

Durante la escucha activa en el método `hear()`, el motor intercepta los siguientes comandos hablados en español (insensibles a mayúsculas/minúsculas):

| Comando Hablado | Tipo de Resultado | Acción que Ejecuta |
| :--- | :--- | :--- |
| **`"borrar todo"`** | Provisional o Final | Limpia todo el texto acumulado (`fixedText = ""`), notifica `onReturnText("")`, aborta la sesión actual (`recognition.abort()`) y reinicia el micrófono automáticamente tras `100 ms`. |
| **`"punto y aparte"`** | Final (`isFinal`) | Elimina la frase comando de la transcripción, añade un punto y salto de línea (`.\n`) y continúa escuchando. |
| **`"punto y final"`** | Final (`isFinal`) | Añade un punto final (`. `), envía el texto definitivo a `onReturnText()`, detiene el micrófono (`stopHearing()`) y ejecuta el callback `onFinish()`. |

---

## 📖 Referencia de la API

### `constructor({ inputLanguage = 'es-Es', outputLanguage = 'es-Es' } = {})`
Inicializa la instancia, configura los parámetros de voz y prepara el motor `SpeechRecognition`.

* **Parámetros (Objeto de configuración opcional):**
  * `inputLanguage` (`string`): Código BCP-47 del idioma para escuchar al usuario. Por defecto `'es-Es'`.
  * `outputLanguage` (`string`): Código BCP-47 del idioma para sintetizar voz. Por defecto `'es-Es'`.
* **Propiedades inicializadas:**
  * `this.rate` (`number`): Velocidad de lectura (por defecto `1`).
  * `this.pitch` (`number`): Tono de voz (por defecto `1`).
  * `this.voice` (`SpeechSynthesisVoice | null`): Objeto de voz seleccionado.
  * `this.messageQueue` (`Array<string>`): Cola FIFO de textos pendientes de locución.
  * `this.speaking` (`boolean`): Indica si el sintetizador está hablando actualmente.
  * `this.hearing` (`boolean`): Indica si el micrófono está escuchando actualmente.

### `setRecognitionLanguage(language = 'es-ES')`
Cambia dinámicamente el idioma del motor de reconocimiento de voz (`this.recognition.lang`).

* **Parámetros:** `language` (`string`) — Código de idioma (ej. `'es-ES'`, `'en-US'`, `'ca-ES'`).

---

### `setVoice(language = 'es-Es', favouriteVoice = '')`
Busca y asigna una voz del navegador que coincida con el idioma solicitado y, opcionalmente, con una subcadena del nombre de la voz (`favouriteVoice`). Se suscribe a `window.speechSynthesis.onvoiceschanged` para entornos donde las voces se cargan de forma asíncrona.

* **Parámetros:**
  * `language` (`string`): Filtro de idioma (ej. `'es'`, `'en-US'`).
  * `favouriteVoice` (`string`, opcional): Nombre parcial o completo de la voz preferida (ej. `'Google'`, `'Helena'`, `'Monica'`).

---

### `speak(text)`
Añade un texto a la cola de reproducción (`this.messageQueue`) e inicia la locución si no hay otra en curso. Elimina previamente los caracteres de punto (`.`) mediante expresión regular (`replace(/\./g, '')`) para evitar pausas artificiales durante la lectura.

* **Parámetros:**
  * `text` (`string`): Texto a leer en voz alta.

---

### `#processQueue()` *(Privado)*
Extrae secuencialmente el primer elemento de `this.messageQueue`, crea una instancia `SpeechSynthesisUtterance` con `lang`, `rate`, `pitch` y `voice`, y encadena la siguiente lectura en los eventos `onend` y `onerror`.

---

### `stopHearing()`
Detiene de forma controlada el reconocimiento de voz llamando a `this.recognition.stop()` si el motor está inicializado.

---

### `async hear(onReturnText, onStateChange, onFinish)`
Actúa como interruptor (*toggle*) de escucha: si `this.hearing` es `false`, inicia la captura de audio; si ya está escuchando (`true`), la detiene.

* **Parámetros (Callbacks):**
  * `onReturnText(text: string)`: Se invoca continuamente con la concatenación del texto consolidado más el texto provisional (`fixedText + provisionaltext`).
  * `onStateChange(isHearing: boolean)`: Se dispara en los eventos `onstart` (`true`) y `onend` (`false`) para actualizar la interfaz de usuario (ej. icono del micrófono).
  * `onFinish()`: Se ejecuta exclusivamente cuando el usuario pronuncia el comando `"punto y final"`.

---

## 🚀 Ejemplo de Uso Completo

```javascript
import SpeechAgent from './SpeechAgent.js';

// 1. Instanciar el agente en español
const speech = new SpeechAgent({
  inputLanguage: 'es-ES',
  outputLanguage: 'es-ES'
});

// 2. Seleccionar una voz preferida
speech.setVoice('es', 'Google');

// 3. Iniciar dictado por voz (toggle)
const btnMic = document.getElementById('btn-mic');
const outputBox = document.getElementById('transcription');

btnMic.addEventListener('click', () => {
  speech.hear(
    (textoActual) => {
      outputBox.value = textoActual;
    },
    (escuchando) => {
      btnMic.textContent = escuchando ? '🔴 Escuchando...' : '🎙 Hablar';
    },
    () => {
      console.log('Dictado finalizado por comando de voz.');
      speech.speak('He recibido tu mensaje: ' + outputBox.value);
    }
  );
});
```

---

## 🔄 Diagramas de Secuencia (Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor User as Usuario
    participant UI as Interfaz Web
    participant Agent as SpeechAgent
    participant STT as SpeechRecognition API
    participant TTS as SpeechSynthesis API

    Note over User, TTS: Flujo 1: Reconocimiento de Voz y Comandos (hear)
    User->>UI: Pulsa botón micrófono
    UI->>Agent: hear(onReturnText, onStateChange, onFinish)
    Agent->>STT: recognition.start()
    STT-->>Agent: onstart -> hearing = true
    Agent-->>UI: onStateChange(true)
    User->>STT: Habla ("Hola mundo punto y final")
    STT-->>Agent: onresult (isFinal: true)
    Agent-->>UI: onReturnText("Hola mundo. ")
    Agent->>STT: stopHearing()
    Agent-->>UI: onFinish()

    Note over User, TTS: Flujo 2: Síntesis de Voz en Cola (speak)
    UI->>Agent: speak("Mensaje 1")
    UI->>Agent: speak("Mensaje 2")
    Agent->>Agent: Encola en messageQueue[]
    Agent->>TTS: speak(Utterance "Mensaje 1")
    TTS-->>Agent: onend
    Agent->>TTS: speak(Utterance "Mensaje 2")
    TTS-->>Agent: onend -> speaking = false
```
