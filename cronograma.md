# CRONOGRAMA DETALLADO: NANO PI - COMPUTACIÓN DE BAJO COSTO

## RESUMEN TEMPORAL

- **Duración Total**: 12 Semanas
- **Carga Semanal Sugerida**: 4 horas (3h contenido + 1h práctica autónoma)
- **Carga Total**: 48 horas
- **Modalidad**: Híbrida (teoría asíncrona + laboratorios síncronos/presenciales)
- **Fecha inicio sugerida**: Flexible según cohorte
- **Prerequisitos**: Validación diagnóstica obligatoria antes de Semana 1

## FORMATO DE SESIONES

### Estructura semanal estándar

**Sesión Asíncrona** (2 horas):

- Lectura de material teórico
- Videos demostrativos
- Ejercicios de comprensión autocorregibles

**Laboratorio Síncrono** (2 horas):

- Práctica guiada con hardware
- Resolución de dudas en tiempo real
- Checkpoints de progreso

## CALENDARIO SEMANAL

---

### SEMANA 0: Preparación y Diagnóstico

**Duración**: 2 horas (pre-inicio)
**Módulo**: 0 - Diagnóstico y Nivelación

**Objetivos**:

- Validar prerrequisitos técnicos
- Configurar entorno de desarrollo
- Recibir kit de hardware

**Actividades**:

- ✅ **Evaluación diagnóstica** (60 min)
  - Linux terminal básico
  - Python fundamentals
  - Conceptos de redes
  - Electrónica básica

- 🔧 **Setup inicial** (60 min)
  - Instalación de software (SSH client, editor, MQTT Explorer)
  - Verificación de componentes del kit
  - Primer arranque del Nano Pi con imagen base
  - Conexión SSH exitosa

**Entregables**:

- Evaluación diagnóstica completada (≥70% aprobado)
- Screenshot de conexión SSH funcional

**Recursos**:

- Guía de setup del entorno
- Checklist de verificación de hardware
- Canal de soporte técnico activo

---

### SEMANA 1: Fundamentos de SBC

**Duración**: 4 horas
**Módulo**: 1 - Introducción a Single Board Computers

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 1.1: Panorama de SBC** (60 min)

- Lectura: Evolución de SBC y ecosistema Nano Pi
- Video: Comparativa técnica entre Raspberry Pi, Orange Pi, Nano Pi
- Ejercicio: Completar matriz comparativa de 5 SBCs según caso de uso

**Tema 1.2: Arquitectura de Hardware** (60 min)

- Lectura: Arquitectura ARM y componentes del Nano Pi
- Video: Tour virtual del hardware (pinout interactivo)
- Ejercicio: Identificar pines en diagrama (GPIO, I2C, SPI, UART, alimentación)

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 1**: Exploración física del Nano Pi (60 min)
  - Identificación de componentes en placa
  - Medición de voltajes con multímetro
  - Cálculo de consumo energético en diferentes modos

- 🔬 **Lab 2**: Benchmarking de almacenamiento (60 min)
  - Comparación microSD vs eMMC (si disponible)
  - Tests de velocidad (dd, hdparm)
  - Análisis de resultados

**Entregables**:

- Matriz comparativa de SBCs
- Reporte de benchmarks con gráficos

**Checkpoint**: ¿Puedes explicar las diferencias entre Cortex-A53 y Cortex-A72? ¿Cuándo usarías SPI vs I2C?

---

### SEMANA 2: Sistema Operativo Linux Embebido (Parte 1)

**Duración**: 4 horas
**Módulo**: 2 - Sistema Operativo Linux Embebido

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 2.1: Distribuciones para Nano Pi** (90 min)

- Lectura: Comparativa FriendlyCore vs Armbian vs Ubuntu Core
- Video: Proceso de instalación paso a paso
- Ejercicio: Responder cuestionario de selección de distribución

**Tema 2.1: Configuración de Red** (30 min)

- Lectura: Configuración de red estática y WiFi
- Ejemplos: Archivos de configuración netplan/interfaces

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 3**: Instalación y primer arranque (90 min)
  - Flasheo de imagen en microSD
  - Configuración inicial (usuario, hostname, timezone)
  - Configuración de red (estática + WiFi)
  - Actualización del sistema

- 🧪 **Lab 4**: Exploración del sistema (30 min)
  - Comandos de diagnóstico (uname, lscpu, free, df)
  - Inspección de servicios activos (systemctl list-units)
  - Documentar configuración baseline

**Entregables**:

- Sistema operativo funcional y actualizado
- Documento de configuración de red

**Checkpoint**: Sistema debe ser accesible vía SSH por IP estática y tener conectividad a Internet.

---

### SEMANA 3: Sistema Operativo Linux Embebido (Parte 2)

**Duración**: 4 horas
**Módulo**: 2 - Sistema Operativo Linux Embebido (continuación)

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 2.2: Optimización del Sistema** (90 min)

- Lectura: Gestión de servicios con systemd
- Video: Overclocking/undervolting seguro
- Ejercicio: Identificar servicios no esenciales en listado

**Tema 2.3: Seguridad Básica** (30 min)

- Lectura: Hardening SSH y configuración UFW
- Ejemplos: Configuración de autenticación por clave pública

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 5**: Optimización del sistema (60 min)
  - Deshabilitar servicios innecesarios
  - Configurar log rotation
  - (Opcional) Ajustar frecuencias de CPU

- 🔬 **Lab 6**: Hardening de seguridad (60 min)
  - Configurar autenticación SSH con clave pública
  - Deshabilitar password login
  - Configurar firewall UFW (reglas básicas)
  - Setup de backups automatizados con cron

**Entregables**:

- Reporte de optimización (before/after de uso de recursos)
- Configuración de seguridad documentada

**Checkpoint**: Sistema debe tener <200MB RAM usada en idle, SSH solo por clave, firewall activo.

---

### SEMANA 4: GPIO Digital

**Duración**: 4 horas
**Módulo**: 3 - Programación de GPIO y Periféricos (Parte 1)

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 3.1: GPIO Digital** (120 min)

- Lectura: Control de GPIO con Python (WiringPi/gpiod)
- Video: Circuitos básicos (LED, botón, relé)
- Código de ejemplo: Blink LED, lectura de botón
- Video: Interrupciones y callbacks
- Ejercicio: Quiz sobre configuración INPUT/OUTPUT, pull-up/pull-down

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 7**: Control de LED y botón (60 min)
  - Circuito: LED con resistencia
  - Script: Blink LED a diferentes frecuencias
  - Circuito: Botón con pull-up
  - Script: Toggle LED con botón (polling)

- 🔬 **Lab 8**: Interrupciones y control PWM (60 min)
  - Script: Toggle LED con botón (interrupciones)
  - Circuito: LED RGB
  - Script: Control de brillo con PWM
  - Circuito: Relé controlando carga externa (lámpara/ventilador)

**Entregables**:

- Código comentado de todos los labs
- Video corto demostrando circuitos funcionando

**Checkpoint**: Demostrar control de LED RGB cambiando colores vía PWM.

---

### SEMANA 5: Comunicación I2C, SPI y UART

**Duración**: 4 horas
**Módulo**: 3 - Programación de GPIO y Periféricos (Parte 2)

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 3.2: Comunicación I2C** (60 min)

- Lectura: Protocolo I2C (SDA, SCL, direcciones)
- Video: Conexión de sensor BME280
- Código de ejemplo: Lectura de temperatura/humedad

**Tema 3.3: SPI y UART** (60 min)

- Lectura: Protocolos SPI y UART
- Video: Configuración de UART para GPS
- Código de ejemplo: Lectura de ADC MCP3008 por SPI

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 9**: Sensores I2C (60 min)
  - Circuito: BME280 (temperatura/humedad/presión)
  - Script: Lectura y display de datos cada 2 segundos
  - Troubleshooting: Uso de i2cdetect

- 🔬 **Lab 10**: ADC y comunicación serial (60 min)
  - Circuito: MCP3008 vía SPI + potenciómetro analógico
  - Script: Lectura de valor analógico
  - (Opcional) UART: Lectura de módulo GPS NMEA

**Entregables**:

- Script de monitoreo multi-sensor
- Logs de datos capturados (CSV con timestamps)

**Checkpoint**: Sistema debe leer al menos 2 sensores simultáneamente y loggear datos.

---

### SEMANA 6: Networking y Protocolos IoT

**Duración**: 4 horas
**Módulo**: 4 - Networking y Conectividad IoT

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 4.1: Protocolos IoT** (120 min)

- Lectura: MQTT (broker, topics, QoS)
- Video: Setup de broker Mosquitto local
- Código de ejemplo: Publisher y subscriber en Python
- Lectura: HTTP/REST APIs con Flask
- Código de ejemplo: API simple para exponer datos de sensor

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 11**: MQTT Publisher/Subscriber (60 min)
  - Instalar Mosquitto broker
  - Script: Publicar datos de sensor a topic
  - Script: Subscriber que almacena datos en archivo
  - Test con cliente MQTT Explorer

- 🔬 **Lab 12**: API REST con Flask (60 min)
  - Crear API con endpoints:
    - GET /sensors (lista sensores disponibles)
    - GET /sensor/<id>/latest (última lectura)
    - GET /sensor/<id>/history (últimas N lecturas)
  - Documentar API con ejemplos curl

**Entregables**:

- Sistema MQTT funcional (broker + publisher + subscriber)
- API REST documentada y accesible remotamente

**Checkpoint**: Demostrar publicación MQTT y consulta de API desde otra máquina.

---

### SEMANA 7: Servicios de Red y Almacenamiento de Datos

**Duración**: 4 horas
**Módulos**: 4 (continuación) + 5

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 4.2: Servicios de Red Avanzados** (60 min)

- Lectura: Configuración de Nginx como proxy reverso
- (Opcional) Lectura: Configuración de Access Point con hostapd

**Tema 5.1: Estrategias de Almacenamiento** (60 min)

- Lectura: SQLite para series temporales
- Video: Diseño de esquema de base de datos
- Código de ejemplo: Inserción y consulta de datos de sensores

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 13**: Base de datos SQLite (90 min)
  - Diseñar esquema para datos de sensores
  - Script: Pipeline de adquisición → SQLite
  - Queries: Consultas agregadas (promedios, máx/mín por hora)
  - (Opcional) Migración a InfluxDB

- 🔬 **Lab 14**: Dashboard web básico (30 min)
  - HTML simple con JavaScript
  - Actualización en tiempo real vía API
  - Gráficos básicos (Chart.js)

**Entregables**:

- Base de datos con ≥500 registros
- Dashboard web funcional

**Checkpoint**: Dashboard debe mostrar datos en tiempo real y gráficos históricos.

---

### SEMANA 8: Procesamiento de Datos y Alertas

**Duración**: 4 horas
**Módulo**: 5 - Adquisición y Procesamiento de Datos

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 5.2: Procesamiento y Análisis** (120 min)

- Lectura: Filtrado digital de señales (media móvil, filtro Kalman simple)
- Código de ejemplo: Aplicar filtro a lecturas ruidosas
- Lectura: Detección de eventos y sistema de alertas
- Video: Integración con servicios de notificación (email, Telegram)

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 15**: Filtrado de señales (60 min)
  - Implementar filtro de media móvil
  - Comparar señal cruda vs filtrada (gráficos)
  - Detectar y eliminar outliers

- 🔬 **Lab 16**: Sistema de alertas (60 min)
  - Definir umbrales (temperatura >30°C, humedad <20%)
  - Script de monitoreo continuo
  - Envío de notificación (email, webhook, Telegram bot)
  - Logging de eventos de alerta

**Entregables**:

- Análisis comparativo de señales (con gráficos)
- Sistema de alertas funcional con evidencia de notificación

**Checkpoint**: Sistema debe generar alerta real cuando se supera umbral configurado.

---

### SEMANA 9: Multimedia y Visión Artificial

**Duración**: 4 horas
**Módulo**: 6 - Multimedia y Cámara

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 6.1 y 6.2: Captura y Procesamiento** (120 min)

- Lectura: Configuración de cámara USB/CSI
- Video: Captura de frames con OpenCV
- Código de ejemplo: Detección de movimiento por diferencia de frames
- Código de ejemplo: Lectura de códigos QR con pyzbar

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 17**: Captura de imagen y video (60 min)
  - Configurar cámara (USB o CSI según disponibilidad)
  - Script: Captura de frames en loop
  - Script: Grabación de video a archivo
  - Ajuste de parámetros (resolución, FPS)

- 🔬 **Lab 18**: Detección de movimiento y QR (60 min)
  - Implementar detector de movimiento
  - Guardar frame cuando se detecta movimiento
  - Script: Lectura continua de códigos QR
  - Caso de uso: Sistema de entrada con código QR

**Entregables**:

- Video de captura funcionando
- Script de detección de movimiento con imágenes capturadas
- Demostración de lectura de QR

**Checkpoint**: Sistema debe detectar movimiento y capturar imagen automáticamente.

**Nota**: Módulo 6 es opcional. Si no hay interés en visión artificial, usar estas 4 horas para consolidación de módulos anteriores.

---

### SEMANA 10: Optimización y Troubleshooting

**Duración**: 4 horas
**Módulo**: 7 - Optimización y Troubleshooting

**Lunes-Miércoles (Asíncrono - 2h)**:

**Tema 7.1: Monitoreo de Recursos** (60 min)

- Lectura: Herramientas de monitoreo (htop, iotop, iftop)
- Video: Profiling de aplicaciones Python (cProfile, line_profiler)
- Ejercicio: Analizar output de profiler

**Tema 7.2: Troubleshooting Común** (60 min)

- Lectura: Problemas típicos (alimentación, corrupción SD, GPIO)
- Video: Uso de osciloscopio lógico para debug de I2C/SPI
- Casos de estudio: Resolución de problemas reales

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Lab 19**: Profiling y optimización (90 min)
  - Ejecutar profiler en scripts existentes
  - Identificar funciones lentas
  - Optimizar código (ej: caching, reducir polling)
  - Comparar performance antes/después

- 🧪 **Lab 20**: Troubleshooting guiado (30 min)
  - Escenarios simulados de fallos
  - Metodología de diagnóstico sistemático
  - Documentación de solución

**Entregables**:

- Reporte de profiling con mejoras implementadas
- Troubleshooting log de 3 problemas resueltos

**Checkpoint**: Código optimizado debe mostrar mejora medible (≥20% más rápido o menos recursos).

---

### SEMANAS 11-12: Proyecto Integrador Final

**Duración**: 8 horas (2 semanas)
**Módulo**: 8 - Proyecto Integrador Final

**Proyecto**: Estación Meteorológica IoT Completa

#### SEMANA 11: Desarrollo (4 horas)

**Lunes-Miércoles (Asíncrono - 2h)**:

- 📖 **Estudio del proyecto** (60 min)
  - Leer especificaciones completas
  - Revisar rúbrica de evaluación
  - Planificar arquitectura del sistema

- 🎯 **Checkpoint 1: Diseño** (60 min)
  - Diagrama de arquitectura (bloques)
  - Diagrama de conexiones hardware (Fritzing/similar)
  - Lista de componentes y pines utilizados
  - Diseño de base de datos

**Viernes (Lab Síncrono - 2h)**:

- 🔬 **Checkpoint 2: Hardware y adquisición** (120 min)
  - Montaje físico completo
  - Scripts de lectura de todos los sensores
  - Almacenamiento en base de datos
  - Validación de datos (tipos, rangos)

**Entregables parciales**:

- Documentos de diseño aprobados
- Hardware funcional capturando datos

#### SEMANA 12: Integración y Presentación (4 horas)

**Lunes-Miércoles (Asíncrono - 2h)**:

- 🔬 **Checkpoint 3: Comunicación y visualización** (120 min)
  - API REST completa
  - Publicación MQTT a broker externo
  - Dashboard web funcional
  - Captura de imagen horaria

**Viernes (Presentación Final - 2h)**:

- 🎤 **Checkpoint 4: Integración final y demo** (30 min por estudiante)
  - Demostración en vivo del sistema completo
  - Presentación de video demostrativo (3-5 min)
  - Entrega de documentación
  - Q&A con evaluadores

**Entregables finales**:

1. ✅ Código fuente completo (repositorio Git)
2. ✅ Diagrama de conexiones hardware
3. ✅ Documentación de API (formato Markdown o Swagger)
4. ✅ Video demostrativo (3-5 minutos)
5. ✅ Análisis de consumo energético y costos
6. ✅ README con instrucciones de deployment

**Rúbrica de evaluación**:

- Funcionalidad completa: 40% (todos los componentes operativos)
- Calidad de código: 20% (estructura, comentarios, manejo de errores)
- Documentación: 15% (claridad y completitud)
- Optimización: 15% (uso eficiente de recursos)
- Creatividad: 10% (características adicionales o mejoras)

---

## MODALIDADES ALTERNATIVAS

### Modalidad Intensiva (8 semanas)

Carga semanal: 6 horas (4h síncronas + 2h asíncronas)

| Semana | Módulos              |
| :----- | :------------------- |
| 0      | Diagnóstico          |
| 1      | Módulo 1 + 2.1       |
| 2      | Módulo 2.2-2.3 + 3.1 |
| 3      | Módulo 3.2-3.4       |
| 4      | Módulo 4 + 5.1       |
| 5      | Módulo 5.2 + 6       |
| 6      | Módulo 7             |
| 7-8    | Módulo 8 (Proyecto)  |

### Modalidad Extendida (16 semanas)

Carga semanal: 3 horas (ideal para auto-estudio)

Permite profundizar más en cada tema, con semanas adicionales para:

- Semana extra entre Módulo 3 y 4 para consolidación
- Semana de repaso antes del proyecto final
- Flexibilidad para expandir módulos opcionales

---

## RECURSOS Y SOPORTE

### Plataforma de aprendizaje

- **LMS**: Moodle/Canvas con contenido organizado por semana
- **Foro de discusión**: Activo 24/7 con soporte entre pares
- **Office hours**: 2 sesiones semanales de 1h (martes y jueves)
- **Canal de chat**: Discord/Slack para consultas rápidas

### Evaluación continua

| Tipo                | Cantidad | Peso |
| :------------------ | :------- | :--- |
| Labs semanales      | 10       | 40%  |
| Checkpoints módulos | 5        | 20%  |
| Proyecto final      | 1        | 40%  |

**Criterio de aprobación**: ≥70% en total, con mínimo 60% en proyecto final.

### Kit de hardware

**Entrega**: Semana 0 (o envío previo para cursos remotos)

**Contenido**:

- Nano Pi NEO/NEO2/M4 + fuente
- MicroSD 16GB pre-cargada con imagen base
- Breadboard + jumpers
- Kit de sensores (DHT22, BMP280, fotoresistor)
- Componentes electrónicos (LEDs, resistencias, botones, relé)
- Cámara USB (opcional para Módulo 6)
- Cable Ethernet (backup para configuración de red)

---

## POLÍTICAS DEL CURSO

### Asistencia a laboratorios

- Requerida: ≥80% de asistencia a labs síncronos
- Labs perdidos: Pueden recuperarse en horario especial (previa coordinación)
- Excepciones: Justificadas por escrito

### Entregables

- **Deadline**: Domingo 23:59 de cada semana
- **Formato**: Repositorio Git (GitHub/GitLab) con estructura estándar
- **Penalización por retraso**: -10% por día (máximo 3 días)

### Integridad académica

- Colaboración permitida: Discusión de conceptos, troubleshooting conjunto
- Colaboración prohibida: Copia de código, compartir soluciones completas
- Proyecto final: 100% individual

### Comunicación

- **Respuesta a emails**: Dentro de 48h laborables
- **Feedback de labs**: Dentro de 5 días de entrega
- **Anuncios importantes**: Vía LMS + email

---

## CERTIFICACIÓN

### Requisitos para certificado

- Calificación final ≥70%
- Asistencia ≥80% a laboratorios
- Proyecto final entregado y aprobado

### Certificado incluye

- Nombre del curso y duración (48 horas)
- Calificación final
- Competencias desarrolladas
- Firma digital del instructor
- Código QR de verificación

### Badge digital (opcional)

- Compatible con LinkedIn
- Incluye metadata de competencias
- Verificable vía blockchain

---

## MEJORA CONTINUA

### Mecanismos de feedback

- **Encuesta semanal**: Pulso rápido (3 preguntas, 2 min)
- **Evaluación mid-term**: Semana 6 (detallada)
- **Evaluación final**: Semana 12 (completa)

### Actualizaciones del curso

- Revisión de contenido: Cada cohorte
- Actualización de versiones de software: Semestral
- Incorporación de nuevos modelos de Nano Pi: Según disponibilidad

---

**Última actualización**: 2026-01-26
**Versión**: 1.0
**Próxima revisión**: Post-primera cohorte
