# MÓDULO 6: Visión Artificial y Multimedia

**Duración estimada**: 6 horas
**Objetivo**: Implementar sistemas de visión por computadora y procesamiento multimedia en Single Board Computers con recursos limitados

---

## Estructura del Módulo

### TEMA 6.1: Fundamentos de OpenCV en ARM

#### [6.1.1 - OpenCV: Instalación y Fundamentos](6.1.1-opencv.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Instalación optimizada de OpenCV en arquitectura ARM y operaciones fundamentales con imágenes.

**Conceptos clave**:
- Instalación via pip vs compilación desde fuente
- Estructura de imágenes (arrays NumPy, canales BGR)
- Operaciones básicas: resize, rotate, crop
- Filtros: blur, sharpen, edge detection
- Dibujo y anotaciones

**Entregables**:
- OpenCV funcional en Nano Pi
- Scripts de prueba de rendimiento
- Librería de funciones de utilidad

---

#### [6.1.2 - Cámaras USB y CSI](6.1.2-camaras.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Configuración y uso de diferentes tipos de cámaras para proyectos de visión.

**Conceptos clave**:
- Cámaras USB (UVC) con VideoCapture
- Cámaras CSI via GStreamer
- Cámaras IP (RTSP streams)
- Ajustes de resolución, FPS, exposición
- Captura de timelapse

**Entregables**:
- Clase CameraManager unificada
- Script de timelapse funcional
- Configuración optimizada por tipo de cámara

---

### TEMA 6.2: Procesamiento y Detección

#### [6.2.1 - Procesamiento de Imágenes en Tiempo Real](6.2.1-procesamiento-imagenes.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Técnicas de procesamiento en tiempo real para análisis de video.

**Conceptos clave**:
- Detección de movimiento (frame differencing)
- Detección de color (HSV masking)
- Seguimiento de objetos (centroid tracking)
- Lectura de códigos QR/barras
- Detección facial (Haar Cascades)

**Proyectos**:
- Alarma de movimiento
- Seguidor de objetos por color
- Lector de QR en tiempo real
- Contador de rostros

**Entregables**:
- Sistema de detección de movimiento funcional
- Tracker de objetos implementado
- Benchmark de rendimiento

---

#### [6.2.2 - Detección de Objetos con Machine Learning](6.2.2-deteccion-objetos.md)
**Tiempo**: 50 minutos | **Nivel**: Avanzado

Modelos de ML optimizados para detección de objetos en SBC.

**Conceptos clave**:
- OpenCV DNN con YOLO
- TensorFlow Lite (cuantizado)
- HOG para detección de personas
- Procesamiento asíncrono
- Optimización de rendimiento

**Proyectos**:
- Detector YOLO v4-tiny
- Contador de personas
- Sistema de detección asíncrono

**Entregables**:
- Pipeline de detección funcional
- Benchmark comparativo de modelos
- Sistema optimizado para <100ms latencia

---

### TEMA 6.3: Streaming y Proyectos

#### [6.3.1 - Streaming de Video](6.3.1-streaming-video.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Implementación de streaming de video para monitoreo remoto.

**Conceptos clave**:
- MJPEG sobre HTTP con Flask
- Streaming con procesamiento en vivo
- Multi-cámara simultánea
- Grabación con streaming
- RTSP con FFmpeg

**Proyectos**:
- Servidor MJPEG básico
- Dashboard con filtros en vivo
- Sistema multi-cámara
- DVR con streaming

**Entregables**:
- Servidor de streaming funcional
- Sistema de grabación activado por movimiento
- Nginx reverse proxy configurado

---

#### [6.3.2 - Proyectos Multimedia Completos](6.3.2-proyectos-multimedia.md)
**Tiempo**: 45 minutos | **Nivel**: Avanzado

Proyectos integradores que combinan múltiples técnicas del módulo.

**Proyectos completos**:
1. **Sistema de Vigilancia Inteligente**: Detección de movimiento + personas + alertas + grabación rotativa
2. **Timbre Inteligente**: Reconocimiento facial LBPH + registro de visitantes
3. **Lector de Medidores**: OCR con Tesseract + preprocesamiento
4. **Monitor de Plantas**: Análisis de color para salud de plantas

**Entregables**:
- Sistema de vigilancia funcional
- Base de datos de rostros
- Pipeline de OCR optimizado

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 6.1 - Fundamentos OpenCV**: 100% completo (2/2 subtemas)
  - ✅ 6.1.1 - OpenCV Instalación y Fundamentos
  - ✅ 6.1.2 - Cámaras USB y CSI

- ✅ **Tema 6.2 - Procesamiento y Detección**: 100% completo (2/2 subtemas)
  - ✅ 6.2.1 - Procesamiento en Tiempo Real
  - ✅ 6.2.2 - Detección de Objetos con ML

- ✅ **Tema 6.3 - Streaming y Proyectos**: 100% completo (2/2 subtemas)
  - ✅ 6.3.1 - Streaming de Video
  - ✅ 6.3.2 - Proyectos Multimedia Completos

**🎉 MÓDULO 6 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Proyectos |
|---------|----------|---------------|-----------|
| 6.1.1 OpenCV | ~3,400 | 195 | Editor, Contador, Overlay |
| 6.1.2 Cámaras | ~3,200 | 185 | CameraManager, Timelapse |
| 6.2.1 Procesamiento | ~3,500 | 245 | Movimiento, Color, QR |
| 6.2.2 Detección ML | ~3,300 | 230 | YOLO, TFLite, Personas |
| 6.3.1 Streaming | ~3,100 | 210 | MJPEG, Multi-cam, DVR |
| 6.3.2 Proyectos | ~3,000 | 280 | Vigilancia, Facial, OCR |
| **Total** | **~19,500** | **1,345** | **20+** |

---

## Arquitectura de Sistema de Visión

```
┌─────────────────────────────────────────────────────────────┐
│                       CÁMARAS                               │
│   USB (UVC)  │  CSI (MIPI)  │  IP (RTSP)                   │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                   CAPTURA (Thread)                          │
│   • Buffer circular  • Resolución adaptativa  • FPS control │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  PROCESAMIENTO                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │Movimiento│  │  Color   │  │   ML     │  │   QR     │   │
│  │Detection │  │ Tracking │  │Detection │  │  Reader  │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    ACCIONES                                 │
│  Streaming │ Grabación │ Alertas │ Análisis │ Control      │
│   (MJPEG)  │  (MP4)    │(Telegram)│ (Stats) │  (GPIO)      │
└─────────────────────────────────────────────────────────────┘
```

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 6.1

Al finalizar el Tema 6.1, debes ser capaz de:

1. **Instalar** OpenCV optimizado para ARM
2. **Capturar** video de cámaras USB, CSI e IP
3. **Aplicar** operaciones básicas de imagen
4. **Medir** rendimiento y FPS real

**Evaluación práctica**:
- Captura de cámara funcionando a 30+ FPS
- Script de timelapse operativo
- Benchmark documentado

---

### Checkpoint del Tema 6.2

Al finalizar el Tema 6.2, debes ser capaz de:

1. **Implementar** detección de movimiento
2. **Trackear** objetos por color
3. **Usar** modelos ML para detección
4. **Optimizar** rendimiento en tiempo real

**Evaluación práctica**:
- Sistema de alarma por movimiento
- Detector de personas funcionando
- Latencia de procesamiento <100ms

---

### Checkpoint del Tema 6.3

Al finalizar el Tema 6.3, debes ser capaz de:

1. **Configurar** servidor de streaming MJPEG
2. **Implementar** grabación activada por eventos
3. **Integrar** múltiples técnicas en proyectos
4. **Desplegar** sistemas en producción

**Evaluación práctica**:
- Stream accesible vía web
- Sistema de vigilancia completo
- Reconocimiento facial básico funcionando

---

## Rendimiento Esperado

| Tarea | Resolución | FPS esperado | RAM |
|-------|------------|--------------|-----|
| Captura simple | 640x480 | 30+ | ~50 MB |
| Detección movimiento | 640x480 | 25-30 | ~80 MB |
| Detección color | 640x480 | 20-25 | ~100 MB |
| Haar Cascades | 640x480 | 10-15 | ~150 MB |
| YOLO v4-tiny | 416x416 | 2-5 | ~300 MB |
| TFLite MobileNet | 300x300 | 5-10 | ~200 MB |

---

## Hardware Recomendado

### Cámaras Compatibles

| Modelo | Tipo | Resolución | FPS | Precio |
|--------|------|------------|-----|--------|
| Logitech C270 | USB | 720p | 30 | ~$25 |
| Logitech C920 | USB | 1080p | 30 | ~$70 |
| OV5640 | CSI | 1080p | 30 | ~$15 |
| Raspberry Pi Cam v2 | CSI | 1080p | 30 | ~$25 |

### Requerimientos Mínimos

- **RAM**: 1GB (2GB recomendado para ML)
- **Almacenamiento**: 8GB+ para grabaciones
- **CPU**: Quad-core ARM (H5, RK3399)

---

## Troubleshooting Común

### Cámara no detectada
```bash
# Verificar dispositivos
ls -la /dev/video*
v4l2-ctl --list-devices

# Permisos
sudo usermod -a -G video $USER
```

### FPS muy bajo
```python
# Reducir resolución
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 320)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 240)

# Usar MJPEG si disponible
cap.set(cv2.CAP_PROP_FOURCC, cv2.VideoWriter_fourcc('M','J','P','G'))
```

### Error de memoria con ML
```python
# Usar modelo más ligero
# TFLite en lugar de TensorFlow completo
# YOLO-tiny en lugar de YOLO completo
# Procesar cada N frames
```

### Streaming lento
```python
# Reducir calidad JPEG
cv2.imencode('.jpg', frame, [cv2.IMWRITE_JPEG_QUALITY, 50])

# Reducir resolución para stream
frame_small = cv2.resize(frame, (320, 240))
```

---

## Recursos Adicionales

### Documentación
- **OpenCV**: https://docs.opencv.org/
- **TensorFlow Lite**: https://www.tensorflow.org/lite
- **Tesseract OCR**: https://tesseract-ocr.github.io/

### Modelos Pre-entrenados
- **YOLO**: https://github.com/AlexeyAB/darknet
- **TFLite Models**: https://tfhub.dev/
- **OpenCV Models**: https://github.com/opencv/opencv_zoo

### Comunidades
- **PyImageSearch**: https://pyimagesearch.com/
- **LearnOpenCV**: https://learnopencv.com/

---

## Próximos Pasos

Una vez completado el Módulo 6, continúa con:

1. **Módulo 7**: Automatización y Control
   - Home Assistant integration
   - Automatizaciones complejas
   - Control de múltiples dispositivos

2. **Módulo 8**: Proyectos Finales
   - Proyecto integrador completo
   - Despliegue en producción
   - Documentación y mantenimiento

---

**Última actualización**: 2026-01-28
**Versión del contenido**: 1.0
