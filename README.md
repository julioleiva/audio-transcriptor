# 🎵 M4A Audio Transcriptor

Un transcriptor de audio avanzado que convierte archivos M4A a texto usando múltiples servicios de reconocimiento de voz.

## ✨ Características

- 🔄 **Conversión automática**: Convierte M4A a WAV para mejor compatibilidad
- 🤖 **Múltiples motores de transcripción**:
  - Google Speech Recognition (gratuito con límites)
  - OpenAI Whisper (más preciso, funciona offline)
- ⚡ **Manejo de archivos largos**: División automática en chunks
- 🌍 **Soporte multiidioma**: Español, Inglés, Francés, etc.
- 📁 **Procesamiento por lotes**: Transcribe múltiples archivos
- 💾 **Exportación flexible**: TXT, JSON, SRT (subtítulos)

## 🚀 Instalación

### 1. Clonar o descargar el proyecto

```bash
cd /Users/julio.leiva/Documents/WORKSPACE/m4a-audio-transcriptor
```

### 2. Instalar dependencias de Python

```bash
pip install -r requirements.txt
```

### 3. Instalar FFmpeg (requerido)

**macOS:**
```bash
brew install ffmpeg
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install ffmpeg
```

**Windows:**
- Descargar desde [https://ffmpeg.org/download.html](https://ffmpeg.org/download.html)
- Agregar al PATH del sistema

## 📖 Uso

### Uso básico desde línea de comandos

```bash
# Transcripción básica con Google
python main.py audio_samples/mi_audio.m4a

# Usar Whisper (más preciso)
python main.py audio_samples/mi_audio.m4a --method whisper

# Especificar idioma
python main.py audio_samples/mi_audio.m4a --language en-US

# Procesar múltiples archivos
python main.py audio_samples/*.m4a --batch

# Exportar como subtítulos SRT
python main.py audio_samples/mi_audio.m4a --output-format srt
```

### Uso programático

```python
from src.transcriptor import AudioTranscriptor

transcriptor = AudioTranscriptor()
resultado = transcriptor.transcribe_m4a_file(
    "audio_samples/mi_audio.m4a", 
    method="whisper",
    language="es-ES"
)
print(resultado)
```

### Interfaz gráfica (GUI)

```bash
python gui.py
```

## 🛠 Configuración

Edita `config/settings.json` para personalizar:

- Calidad de audio predeterminada
- Duración máxima de chunks
- Idiomas disponibles
- Rutas de salida

## 📁 Estructura del Proyecto

```
m4a-audio-transcriptor/
├── README.md
├── requirements.txt
├── main.py                    # CLI principal
├── gui.py                     # Interfaz gráfica
├── src/
│   ├── __init__.py
│   ├── transcriptor.py        # Clase principal
│   ├── audio_processor.py     # Procesamiento de audio
│   ├── export_manager.py      # Exportación de resultados
│   └── utils.py              # Utilidades
├── config/
│   └── settings.json         # Configuración
├── tests/
│   ├── __init__.py
│   └── test_transcriptor.py  # Tests unitarios
├── audio_samples/            # Archivos de prueba
└── output/                   # Archivos de salida
```

## 🧪 Tests

```bash
# Ejecutar tests
python -m pytest tests/

# Con cobertura
python -m pytest tests/ --cov=src
```

## 📋 Formatos de salida

- **TXT**: Texto plano
- **JSON**: Estructura con metadata y timestamps
- **SRT**: Subtítulos para video

## 🔧 Solución de problemas

### Error: "No module named 'speech_recognition'"
```bash
pip install SpeechRecognition
```

### Error: FFmpeg no encontrado
Asegúrate de que FFmpeg esté instalado y en tu PATH.

### Problemas con archivos largos
El programa divide automáticamente archivos largos. Puedes ajustar el tamaño de chunks en la configuración.

## 🤝 Contribuciones

Las contribuciones son bienvenidas! Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para detalles.

## 🙏 Reconocimientos

- [OpenAI Whisper](https://github.com/openai/whisper) - Motor de transcripción
- [SpeechRecognition](https://github.com/Uberi/speech_recognition) - Librería de reconocimiento
- [pydub](https://github.com/jiaaro/pydub) - Procesamiento de audio

---

**Desarrollado por Julio Leiva** 🚀
# audio-transcriptor
