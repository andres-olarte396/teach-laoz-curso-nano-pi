# ARQUITECTURA CURRICULAR: NANO PI - COMPUTACIÓN DE BAJO COSTO

## METADATA

- **Complejidad**: Intermedia
- **Duración estimada**: 40 horas totales
- **Audiencia objetivo**: Estudiantes de ingeniería, makers y desarrolladores interesados en computación embebida
- **Prerrequisitos obligatorios**:
  1. Conocimientos básicos de Linux (terminal, sistema de archivos)
  2. Programación básica en Python o lenguaje similar
  3. Conceptos fundamentales de redes (IP, protocolos básicos)
  4. Nociones básicas de electrónica (voltaje, corriente, resistencia)
- **Fecha de diseño**: 2026-01-26

## MAPA CONCEPTUAL

```mermaid
graph TD
    A[Fundamentos SBC] --> B[Hardware Nano Pi]
    B --> C[Sistema Operativo]
    C --> D[GPIO y Periféricos]
    C --> E[Networking]
    D --> F[Sensores y Actuadores]
    E --> G[Servicios y Aplicaciones]
    F --> H[Proyecto Integrador]
    G --> H
    B --> I[Optimización y Performance]
    I --> H
```

## OBJETIVOS GENERALES DEL CURSO

1. **Implementar** sistemas embebidos funcionales utilizando Nano Pi, integrando hardware, software y conectividad de red.
2. **Configurar** y optimizar sistemas operativos Linux embebido para aplicaciones de bajo consumo y alta disponibilidad.
3. **Diseñar** soluciones IoT completas que incluyan adquisición de datos mediante sensores, procesamiento local y comunicación remota.
4. **Diagnosticar** y resolver problemas comunes en sistemas de computación de bajo costo relacionados con hardware, software y conectividad.
5. **Evaluar** trade-offs entre diferentes arquitecturas SBC para seleccionar la plataforma óptima según requisitos específicos de proyecto.

## ESTRUCTURA MODULAR

### MÓDULO 0: Diagnóstico y Nivelación

**Duración**: 2 horas
**Objetivo**: Validar prerrequisitos y nivelar conocimientos base en Linux y electrónica básica

#### Ruta Básica

- **Concepto 0.1**: Comandos esenciales de terminal Linux
  - Objetivo específico: Ejecutar operaciones básicas en terminal (navegación, manipulación de archivos, permisos)
  - Tiempo estimado: 30 minutos
  - Tipo: Práctico

- **Concepto 0.2**: Conceptos de circuitos básicos
  - Objetivo específico: Calcular voltaje y corriente en circuitos simples aplicando Ley de Ohm
  - Tiempo estimado: 30 minutos
  - Tipo: Teórico/Práctico

- **Concepto 0.3**: Programación Python básica
  - Objetivo específico: Escribir scripts simples con estructuras de control y funciones
  - Tiempo estimado: 45 minutos
  - Tipo: Práctico

- **Concepto 0.4**: Fundamentos de redes TCP/IP
  - Objetivo específico: Identificar direcciones IP, máscaras de red y gateway en una configuración de red
  - Tiempo estimado: 15 minutos
  - Tipo: Teórico

#### Ruta Intermedia

- Revisión rápida de conceptos (30 minutos total)
- Evaluación diagnóstica inmediata

#### Ruta Avanzada

- Evaluación diagnóstica directa (puede omitir el módulo si aprueba)

---

### MÓDULO 1: Introducción a Single Board Computers

**Duración**: 4 horas
**Objetivo**: Comprender la arquitectura y ecosistema de SBC, identificando ventajas, limitaciones y casos de uso apropiados

#### TEMA 1.1: Panorama de SBC en el Mercado

**Objetivo del Tema**: Comparar diferentes familias de SBC para seleccionar la plataforma apropiada según requisitos

- **Subtema 1.1.1**: Evolución de SBC (Raspberry Pi, Orange Pi, Nano Pi)
  - Objetivo: Explicar la evolución histórica y posicionamiento de mercado de principales SBC
  - Tipo: Teoría
  - Requiere Código: No

- **Subtema 1.1.2**: Comparativa técnica: CPU, GPU, RAM, conectividad
  - Objetivo: Analizar especificaciones técnicas para identificar mejor SBC según caso de uso
  - Tipo: Teoría/Práctica
  - Requiere Código: No

- **Subtema 1.1.3**: Ecosistema Nano Pi (modelos NEO, DUO, Fire, M4)
  - Objetivo: Diferenciar modelos de Nano Pi según capacidades y aplicaciones objetivo
  - Tipo: Teoría
  - Requiere Código: No

#### TEMA 1.2: Arquitectura de Hardware del Nano Pi

**Objetivo del Tema**: Identificar componentes de hardware y sus capacidades técnicas

- **Subtema 1.2.1**: Arquitectura ARM (Allwinner H3/H5, RK3399)
  - Objetivo: Explicar diferencias entre arquitecturas ARM utilizadas en Nano Pi
  - Tipo: Teoría
  - Requiere Código: No

- **Subtema 1.2.2**: Pinout y conectividad física (GPIO, UART, I2C, SPI)
  - Objetivo: Identificar pines de propósito general y protocolos de comunicación disponibles
  - Tipo: Teoría/Práctica
  - Requiere Código: No

- **Subtema 1.2.3**: Alimentación y gestión térmica
  - Objetivo: Calcular requerimientos de energía y diseñar solución de enfriamiento adecuada
  - Tipo: Práctica
  - Requiere Código: No

- **Subtema 1.2.4**: Almacenamiento (microSD, eMMC, SSD vía USB)
  - Objetivo: Configurar diferentes opciones de almacenamiento evaluando trade-offs de velocidad/costo
  - Tipo: Práctica
  - Requiere Código: Sí (scripts de benchmarking)

---

### MÓDULO 2: Sistema Operativo Linux Embebido

**Duración**: 6 horas
**Objetivo**: Instalar, configurar y optimizar distribuciones Linux para Nano Pi según requisitos de aplicación

#### TEMA 2.1: Distribuciones para Nano Pi

**Objetivo del Tema**: Seleccionar y preparar la distribución Linux óptima para el proyecto

- **Subtema 2.1.1**: FriendlyCore, Armbian, Ubuntu Core
  - Objetivo: Comparar distribuciones según recursos, soporte y facilidad de uso
  - Tipo: Teoría
  - Requiere Código: No

- **Subtema 2.1.2**: Instalación y primer arranque
  - Objetivo: Instalar sistema operativo en Nano Pi y realizar configuración inicial
  - Tipo: Práctica
  - Requiere Código: Sí (scripts de configuración)

- **Subtema 2.1.3**: Configuración de red (estática/DHCP, WiFi)
  - Objetivo: Configurar conectividad de red cableada e inalámbrica
  - Tipo: Práctica
  - Requiere Código: Sí (archivos de configuración)

#### TEMA 2.2: Optimización del Sistema

**Objetivo del Tema**: Optimizar el sistema operativo para minimizar consumo de recursos

- **Subtema 2.2.1**: Gestión de servicios con systemd
  - Objetivo: Habilitar/deshabilitar servicios para reducir uso de memoria y CPU
  - Tipo: Práctica
  - Requiere Código: Sí (unit files)

- **Subtema 2.2.2**: Overclocking y undervolting
  - Objetivo: Ajustar frecuencias de CPU y voltajes para optimizar performance/consumo
  - Tipo: Práctica
  - Requiere Código: Sí (configuración device tree)

- **Subtema 2.2.3**: Sistemas de archivos y optimización I/O
  - Objetivo: Configurar sistema de archivos apropiado (ext4, f2fs) minimizando writes en SD
  - Tipo: Práctica
  - Requiere Código: Sí (scripts de montaje)

#### TEMA 2.3: Seguridad Básica

**Objetivo del Tema**: Implementar medidas de seguridad esenciales para sistemas expuestos

- **Subtema 2.3.1**: Hardening SSH y firewall (UFW)
  - Objetivo: Configurar acceso SSH seguro y reglas de firewall básicas
  - Tipo: Práctica
  - Requiere Código: Sí (configuración)

- **Subtema 2.3.2**: Actualizaciones automáticas y backups
  - Objetivo: Automatizar proceso de actualización y respaldo de configuraciones críticas
  - Tipo: Práctica
  - Requiere Código: Sí (scripts cron)

---

### MÓDULO 3: Programación de GPIO y Periféricos

**Duración**: 8 horas
**Objetivo**: Controlar hardware externo mediante GPIO utilizando diferentes protocolos de comunicación

#### TEMA 3.1: GPIO Digital (Entrada/Salida)

**Objetivo del Tema**: Leer sensores digitales y controlar actuadores mediante GPIO

- **Subtema 3.1.1**: Control de GPIO con Python (biblioteca WiringPi/gpiod)
  - Objetivo: Implementar scripts Python para leer/escribir pines GPIO
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 3.1.2**: Manejo de LEDs, botones y relés
  - Objetivo: Construir circuitos básicos de entrada/salida digital con control programático
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 3.1.3**: Interrupciones y callbacks
  - Objetivo: Implementar manejo de eventos asíncronos mediante interrupciones de hardware
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 3.2: Comunicación I2C

**Objetivo del Tema**: Integrar sensores I2C y leer datos estructurados

- **Subtema 3.2.1**: Protocolo I2C (maestro-esclavo, direcciones)
  - Objetivo: Explicar funcionamiento del bus I2C y comunicación multi-dispositivo
  - Tipo: Teoría
  - Requiere Código: No

- **Subtema 3.2.2**: Integración de sensores I2C (BME280, MPU6050)
  - Objetivo: Conectar y leer datos de sensores I2C populares
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 3.3: Comunicación SPI y UART

**Objetivo del Tema**: Utilizar protocolos SPI y UART para comunicación de alta velocidad

- **Subtema 3.3.1**: Protocolo SPI (configuración, modos)
  - Objetivo: Configurar comunicación SPI con dispositivos externos
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 3.3.2**: Comunicación serial UART (GPS, módems)
  - Objetivo: Leer datos de dispositivos seriales y parsear protocolos NMEA
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 3.4: PWM y Control Analógico

**Objetivo del Tema**: Generar señales PWM para control de servos y motores

- **Subtema 3.4.1**: Generación de PWM por software y hardware
  - Objetivo: Controlar servomotores y motores DC mediante PWM
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 3.4.2**: Lectura analógica con ADC externos (MCP3008)
  - Objetivo: Integrar convertidor ADC vía SPI para lectura de sensores analógicos
  - Tipo: Práctica
  - Requiere Código: Sí

---

### MÓDULO 4: Networking y Conectividad IoT

**Duración**: 6 horas
**Objetivo**: Implementar comunicación de red y protocolos IoT para integración en sistemas distribuidos

#### TEMA 4.1: Protocolos de Aplicación IoT

**Objetivo del Tema**: Implementar comunicación mediante protocolos ligeros optimizados para IoT

- **Subtema 4.1.1**: MQTT (broker, topics, QoS)
  - Objetivo: Publicar y suscribirse a topics MQTT para mensajería asíncrona
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 4.1.2**: HTTP/REST APIs con Flask
  - Objetivo: Crear API REST simple para exponer datos de sensores
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 4.1.3**: WebSockets para comunicación en tiempo real
  - Objetivo: Implementar servidor WebSocket para streaming de datos
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 4.2: Servicios de Red Avanzados

**Objetivo del Tema**: Configurar servicios de red para aplicaciones específicas

- **Subtema 4.2.1**: Servidor web local (Nginx, streaming de cámara)
  - Objetivo: Configurar servidor web para interfaz de control y streaming multimedia
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 4.2.2**: Punto de acceso WiFi (hostapd)
  - Objetivo: Configurar Nano Pi como access point para redes aisladas
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 4.2.3**: VPN y acceso remoto seguro
  - Objetivo: Configurar WireGuard para acceso remoto seguro al dispositivo
  - Tipo: Práctica
  - Requiere Código: Sí

---

### MÓDULO 5: Adquisición y Procesamiento de Datos

**Duración**: 6 horas
**Objetivo**: Implementar pipelines de adquisición, almacenamiento y análisis de datos de sensores

#### TEMA 5.1: Estrategias de Almacenamiento

**Objetivo del Tema**: Diseñar sistema de almacenamiento apropiado según volumen y persistencia requerida

- **Subtema 5.1.1**: Bases de datos ligeras (SQLite, InfluxDB)
  - Objetivo: Almacenar series temporales de datos en base de datos local
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 5.1.2**: Logging estructurado y rotación
  - Objetivo: Implementar sistema de logs con rotación automática para prevenir saturación
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 5.1.3**: Sincronización con servicios en la nube
  - Objetivo: Enviar datos periódicamente a plataformas cloud (AWS IoT, ThingSpeak)
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 5.2: Procesamiento y Análisis

**Objetivo del Tema**: Aplicar técnicas de procesamiento de señales y análisis estadístico básico

- **Subtema 5.2.1**: Filtrado y suavizado de señales
  - Objetivo: Aplicar filtros digitales para reducir ruido en lecturas de sensores
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 5.2.2**: Detección de eventos y alertas
  - Objetivo: Implementar sistema de alertas basado en umbrales y tendencias
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 5.2.3**: Visualización de datos con Grafana
  - Objetivo: Configurar dashboards de visualización conectados a base de datos local
  - Tipo: Práctica
  - Requiere Código: Sí

---

### MÓDULO 6: Multimedia y Cámara

**Duración**: 4 horas
**Objetivo**: Capturar y procesar imágenes y video para aplicaciones de visión artificial básica

#### TEMA 6.1: Captura de Imagen y Video

**Objetivo del Tema**: Configurar y utilizar cámaras CSI y USB

- **Subtema 6.1.1**: Configuración de cámara CSI
  - Objetivo: Habilitar y calibrar módulo de cámara CSI
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 6.1.2**: Captura con OpenCV
  - Objetivo: Capturar frames de video y procesarlos con OpenCV
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 6.2: Procesamiento de Imágenes Básico

**Objetivo del Tema**: Aplicar operaciones básicas de visión artificial

- **Subtema 6.2.1**: Detección de movimiento
  - Objetivo: Implementar algoritmo de detección de movimiento por diferencia de frames
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 6.2.2**: Reconocimiento de códigos QR/barras
  - Objetivo: Detectar y decodificar códigos QR en tiempo real
  - Tipo: Práctica
  - Requiere Código: Sí

---

### MÓDULO 7: Optimización y Troubleshooting

**Duración**: 4 horas
**Objetivo**: Diagnosticar problemas comunes y optimizar rendimiento del sistema

#### TEMA 7.1: Monitoreo de Recursos

**Objetivo del Tema**: Identificar cuellos de botella y uso ineficiente de recursos

- **Subtema 7.1.1**: Herramientas de monitoreo (htop, iotop, iftop)
  - Objetivo: Analizar uso de CPU, memoria, I/O y red en tiempo real
  - Tipo: Práctica
  - Requiere Código: No

- **Subtema 7.1.2**: Profiling de aplicaciones Python
  - Objetivo: Identificar funciones lentas utilizando profilers
  - Tipo: Práctica
  - Requiere Código: Sí

#### TEMA 7.2: Troubleshooting Común

**Objetivo del Tema**: Resolver problemas típicos de hardware y software

- **Subtema 7.2.1**: Problemas de alimentación y corrupción de SD
  - Objetivo: Diagnosticar y prevenir problemas relacionados con alimentación inadecuada
  - Tipo: Teoría/Práctica
  - Requiere Código: No

- **Subtema 7.2.2**: Debugging de GPIO y buses de comunicación
  - Objetivo: Utilizar osciloscopio lógico y herramientas de debug para verificar comunicación
  - Tipo: Práctica
  - Requiere Código: Sí

- **Subtema 7.2.3**: Recuperación de sistema y modo rescue
  - Objetivo: Acceder a sistema no booteable y recuperar configuración
  - Tipo: Práctica
  - Requiere Código: No

---

### MÓDULO 8: Proyecto Integrador Final

**Duración**: 8 horas
**Objetivo**: Sintetizar todos los conceptos en un proyecto IoT completo y funcional

#### Especificaciones del proyecto

**Alcance**: Desarrollar una estación meteorológica IoT que:

- Lea múltiples sensores (temperatura, humedad, presión, luz)
- Almacene datos localmente en base de datos temporal
- Exponga API REST para consulta de datos
- Publique datos a broker MQTT remoto
- Incluya dashboard web de visualización
- Capture imagen de condiciones ambientales cada hora
- Envíe alertas si se superan umbrales configurables

**Entregables**:

1. Código fuente completo (Python, configuraciones)
2. Diagrama de conexiones hardware (fritzing o similar)
3. Documentación de API
4. Video demostrativo de 3-5 minutos
5. Análisis de consumo energético y costos

**Criterios de evaluación**:

- Funcionalidad completa (40%): Todos los componentes operativos
- Calidad de código (20%): Estructura, comentarios, manejo de errores
- Documentación (15%): Claridad y completitud
- Optimización (15%): Uso eficiente de recursos
- Creatividad (10%): Características adicionales o mejoras

#### Diferenciación por nivel

**Básico**:

- Plantilla de código base proporcionada
- Guía paso a paso con checkpoints
- Sensores específicos predefinidos (DHT22, BMP280)
- Dashboard simple pre-construido

**Intermedio**:

- Especificación de requisitos claros
- Libertad en selección de sensores y tecnologías
- Implementación autónoma con soporte bajo demanda
- Dashboard personalizado

**Avanzado**:

- Requisitos de alto nivel sin especificación detallada
- Debe incluir al menos una funcionalidad de ML/IA (predicción, clasificación)
- Optimización extrema (consumo <500mW promedio)
- Despliegue en contenedor Docker
- Documentación tipo paper técnico

---

## RECURSOS TÉCNICOS REQUERIDOS

### Para el estudiante

**Herramientas de desarrollo**:

- Editor de código (VSCode, Vim)
- Cliente SSH (PuTTY, OpenSSH)
- Terminal emulator
- Cliente MQTT (MQTT Explorer)
- Navegador web moderno

**Librerías/frameworks**:

- Python 3.8+
- WiringPi o python3-gpiod
- Flask 2.x
- paho-mqtt 1.6+
- OpenCV 4.x
- SQLite3 / InfluxDB 2.x
- pandas, numpy, matplotlib

**Hardware mínimo**:

- Nano Pi (NEO, NEO2, o M4 recomendado)
- MicroSD 16GB clase 10 mínimo
- Fuente 5V 2A con cable micro-USB de calidad
- Breadboard y jumpers
- Kit básico de sensores:
  - DHT22 (temperatura/humedad)
  - BMP280 (presión)
  - Fotoresistor LDR
  - LED RGB
  - Botón pulsador
  - Relé 5V
- Resistencias (220Ω, 10kΩ)
- Multímetro básico

**Datasets/recursos**:

- Imágenes de referencia para CV
- Datasheets de sensores (proporcionados)

### Para el instructor/plataforma

**Sistema de evaluación automática**:

- Tests unitarios para funciones críticas
- Validación de formato de datos
- Verificación de conectividad API

**Generación de casos de prueba**:

- Sí, alta complejidad para GPIO y protocolos

**Visualizaciones interactivas**:

- Diagrama interactivo de pinout
- Simulador de señales I2C/SPI
- Visualizador de formas de onda PWM
- Dashboard de métricas de sistema en tiempo real

---

## PLAN DE ACTUALIZACIÓN

**Vigencia estimada**: 18-24 meses

**Puntos de obsolescencia**:

- Nuevos modelos de Nano Pi con SoCs diferentes
- Cambios en kernels Linux (device tree overlays)
- Deprecación de bibliotecas Python (WiringPi)
- Evolución de protocolos IoT (MQTT 5.0)

**Estrategia de mantenimiento**:

- Revisión semestral de compatibilidad con nuevos modelos
- Actualización anual de versiones de software
- Incorporación de feedback de estudiantes cada cohorte

---

## MATRIZ DE TRAZABILIDAD

| Módulo    | Conceptos         | Objetivos Bloom     | Evaluaciones    | Tiempo (h) |
| :-------- | :---------------- | :------------------ | :-------------- | :--------- |
| 0         | Nivelación        | Recordar/Comprender | Diagnóstica     | 2          |
| 1         | SBC/Arquitectura  | Comprender/Analizar | Formativa       | 4          |
| 2         | Sistema Operativo | Aplicar/Analizar    | Formativa       | 6          |
| 3         | GPIO/Periféricos  | Aplicar/Crear       | Formativa + Lab | 8          |
| 4         | Networking IoT    | Aplicar/Evaluar     | Formativa + Lab | 6          |
| 5         | Datos             | Aplicar/Analizar    | Formativa + Lab | 6          |
| 6         | Multimedia        | Aplicar             | Lab             | 4          |
| 7         | Optimización      | Analizar/Evaluar    | Formativa       | 4          |
| 8         | Proyecto Final    | Crear/Evaluar       | Sumativa        | 8          |
| **TOTAL** | **45**            | **-**               | **9**           | **48**     |

_Nota: Duración real estimada 48h considerando factor de compensación cognitiva 1.2_

---

## ALERTAS Y CONSIDERACIONES

### Cuellos de botella identificados

1. **Módulo 3 (GPIO)**: Alta tasa de frustración por problemas de hardware (conexiones incorrectas, componentes dañados)
   - Requiere soporte técnico intensivo
   - Alto riesgo de abandono si no hay troubleshooting efectivo

2. **Módulo 4 (Networking)**: Complejidad de debugging en protocolos de red
   - Estudiantes sin experiencia en networking pueden bloquearse
   - Necesario material complementario de diagnóstico

3. **Módulo 8 (Proyecto Final)**: Gestión de tiempo y alcance
   - Riesgo de sobre-ingeniería o parálisis por análisis
   - Importante establecer checkpoints intermedios obligatorios

### Estrategias de mitigación

1. **Para Módulo 3**:
   - Proveer checklist de verificación de conexiones
   - Videos detallados de montaje físico
   - Kit de componentes pre-testeados
   - Sesiones de Q&A sincrónicas durante labs

2. **Para Módulo 4**:
   - Documentación de troubleshooting de red específica para Nano Pi
   - Herramientas de diagnóstico pre-instaladas en imagen
   - Ejemplos funcionales completos como referencia

3. **Para Módulo 8**:
   - Definición clara de MVP (Minimum Viable Product)
   - Checkpoints semanales obligatorios
   - Rubrica detallada publicada desde inicio
   - Mentoría 1-on-1 opcional

### Flexibilidad del plan

**Módulos opcionales** (pueden omitirse según restricciones de tiempo):

- Módulo 6 (Multimedia): Puede eliminarse si no hay interés en CV
- Subtemas de optimización avanzada en Módulo 2

**Módulos intercambiables**:

- Módulo 4 y 5 pueden invertirse según interés de la cohorte

**Expansiones posibles**:

- Módulo adicional de Machine Learning en el edge (TensorFlow Lite)
- Módulo de integración con servicios cloud específicos (AWS IoT Core)
- Módulo de energías renovables y gestión de baterías

---

## ESTRUCTURA CURRICULAR (JSON)

```json
[
  {
    "modulo_id": 0,
    "titulo": "Diagnóstico y Nivelación",
    "temas": [
      {
        "tema_id": "0.1",
        "titulo": "Comandos Linux Esenciales",
        "subtemas": [
          {
            "subtema_id": "0.1.1",
            "titulo": "Navegación y manipulación de archivos"
          },
          { "subtema_id": "0.1.2", "titulo": "Permisos y usuarios" }
        ]
      },
      {
        "tema_id": "0.2",
        "titulo": "Conceptos de Circuitos Básicos",
        "subtemas": [
          { "subtema_id": "0.2.1", "titulo": "Ley de Ohm y circuitos simples" },
          { "subtema_id": "0.2.2", "titulo": "Componentes pasivos básicos" }
        ]
      },
      {
        "tema_id": "0.3",
        "titulo": "Programación Python Básica",
        "subtemas": [
          { "subtema_id": "0.3.1", "titulo": "Estructuras de control" },
          { "subtema_id": "0.3.2", "titulo": "Funciones y módulos" }
        ]
      },
      {
        "tema_id": "0.4",
        "titulo": "Fundamentos de Redes TCP/IP",
        "subtemas": [
          { "subtema_id": "0.4.1", "titulo": "Direccionamiento IP" },
          { "subtema_id": "0.4.2", "titulo": "Protocolos básicos" }
        ]
      }
    ]
  },
  {
    "modulo_id": 1,
    "titulo": "Introducción a Single Board Computers",
    "temas": [
      {
        "tema_id": "1.1",
        "titulo": "Panorama de SBC en el Mercado",
        "subtemas": [
          { "subtema_id": "1.1.1", "titulo": "Evolución de SBC" },
          { "subtema_id": "1.1.2", "titulo": "Comparativa técnica" },
          { "subtema_id": "1.1.3", "titulo": "Ecosistema Nano Pi" }
        ]
      },
      {
        "tema_id": "1.2",
        "titulo": "Arquitectura de Hardware del Nano Pi",
        "subtemas": [
          { "subtema_id": "1.2.1", "titulo": "Arquitectura ARM" },
          { "subtema_id": "1.2.2", "titulo": "Pinout y conectividad física" },
          { "subtema_id": "1.2.3", "titulo": "Alimentación y gestión térmica" },
          { "subtema_id": "1.2.4", "titulo": "Almacenamiento" }
        ]
      }
    ]
  },
  {
    "modulo_id": 2,
    "titulo": "Sistema Operativo Linux Embebido",
    "temas": [
      {
        "tema_id": "2.1",
        "titulo": "Distribuciones para Nano Pi",
        "subtemas": [
          {
            "subtema_id": "2.1.1",
            "titulo": "FriendlyCore, Armbian, Ubuntu Core"
          },
          { "subtema_id": "2.1.2", "titulo": "Instalación y primer arranque" },
          { "subtema_id": "2.1.3", "titulo": "Configuración de red" }
        ]
      },
      {
        "tema_id": "2.2",
        "titulo": "Optimización del Sistema",
        "subtemas": [
          {
            "subtema_id": "2.2.1",
            "titulo": "Gestión de servicios con systemd"
          },
          { "subtema_id": "2.2.2", "titulo": "Overclocking y undervolting" },
          {
            "subtema_id": "2.2.3",
            "titulo": "Sistemas de archivos y optimización I/O"
          }
        ]
      },
      {
        "tema_id": "2.3",
        "titulo": "Seguridad Básica",
        "subtemas": [
          { "subtema_id": "2.3.1", "titulo": "Hardening SSH y firewall" },
          {
            "subtema_id": "2.3.2",
            "titulo": "Actualizaciones automáticas y backups"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 3,
    "titulo": "Programación de GPIO y Periféricos",
    "temas": [
      {
        "tema_id": "3.1",
        "titulo": "GPIO Digital",
        "subtemas": [
          { "subtema_id": "3.1.1", "titulo": "Control de GPIO con Python" },
          {
            "subtema_id": "3.1.2",
            "titulo": "Manejo de LEDs, botones y relés"
          },
          { "subtema_id": "3.1.3", "titulo": "Interrupciones y callbacks" }
        ]
      },
      {
        "tema_id": "3.2",
        "titulo": "Comunicación I2C",
        "subtemas": [
          { "subtema_id": "3.2.1", "titulo": "Protocolo I2C" },
          { "subtema_id": "3.2.2", "titulo": "Integración de sensores I2C" }
        ]
      },
      {
        "tema_id": "3.3",
        "titulo": "Comunicación SPI y UART",
        "subtemas": [
          { "subtema_id": "3.3.1", "titulo": "Protocolo SPI" },
          { "subtema_id": "3.3.2", "titulo": "Comunicación serial UART" }
        ]
      },
      {
        "tema_id": "3.4",
        "titulo": "PWM y Control Analógico",
        "subtemas": [
          { "subtema_id": "3.4.1", "titulo": "Generación de PWM" },
          {
            "subtema_id": "3.4.2",
            "titulo": "Lectura analógica con ADC externos"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 4,
    "titulo": "Networking y Conectividad IoT",
    "temas": [
      {
        "tema_id": "4.1",
        "titulo": "Protocolos de Aplicación IoT",
        "subtemas": [
          { "subtema_id": "4.1.1", "titulo": "MQTT" },
          { "subtema_id": "4.1.2", "titulo": "HTTP/REST APIs con Flask" },
          { "subtema_id": "4.1.3", "titulo": "WebSockets" }
        ]
      },
      {
        "tema_id": "4.2",
        "titulo": "Servicios de Red Avanzados",
        "subtemas": [
          { "subtema_id": "4.2.1", "titulo": "Servidor web local" },
          { "subtema_id": "4.2.2", "titulo": "Punto de acceso WiFi" },
          { "subtema_id": "4.2.3", "titulo": "VPN y acceso remoto seguro" }
        ]
      }
    ]
  },
  {
    "modulo_id": 5,
    "titulo": "Adquisición y Procesamiento de Datos",
    "temas": [
      {
        "tema_id": "5.1",
        "titulo": "Estrategias de Almacenamiento",
        "subtemas": [
          { "subtema_id": "5.1.1", "titulo": "Bases de datos ligeras" },
          {
            "subtema_id": "5.1.2",
            "titulo": "Logging estructurado y rotación"
          },
          {
            "subtema_id": "5.1.3",
            "titulo": "Sincronización con servicios en la nube"
          }
        ]
      },
      {
        "tema_id": "5.2",
        "titulo": "Procesamiento y Análisis",
        "subtemas": [
          {
            "subtema_id": "5.2.1",
            "titulo": "Filtrado y suavizado de señales"
          },
          { "subtema_id": "5.2.2", "titulo": "Detección de eventos y alertas" },
          {
            "subtema_id": "5.2.3",
            "titulo": "Visualización de datos con Grafana"
          }
        ]
      }
    ]
  },
  {
    "modulo_id": 6,
    "titulo": "Multimedia y Cámara",
    "temas": [
      {
        "tema_id": "6.1",
        "titulo": "Captura de Imagen y Video",
        "subtemas": [
          { "subtema_id": "6.1.1", "titulo": "Configuración de cámara CSI" },
          { "subtema_id": "6.1.2", "titulo": "Captura con OpenCV" }
        ]
      },
      {
        "tema_id": "6.2",
        "titulo": "Procesamiento de Imágenes Básico",
        "subtemas": [
          { "subtema_id": "6.2.1", "titulo": "Detección de movimiento" },
          { "subtema_id": "6.2.2", "titulo": "Reconocimiento de códigos QR" }
        ]
      }
    ]
  },
  {
    "modulo_id": 7,
    "titulo": "Optimización y Troubleshooting",
    "temas": [
      {
        "tema_id": "7.1",
        "titulo": "Monitoreo de Recursos",
        "subtemas": [
          { "subtema_id": "7.1.1", "titulo": "Herramientas de monitoreo" },
          {
            "subtema_id": "7.1.2",
            "titulo": "Profiling de aplicaciones Python"
          }
        ]
      },
      {
        "tema_id": "7.2",
        "titulo": "Troubleshooting Común",
        "subtemas": [
          { "subtema_id": "7.2.1", "titulo": "Problemas de alimentación" },
          { "subtema_id": "7.2.2", "titulo": "Debugging de GPIO" },
          { "subtema_id": "7.2.3", "titulo": "Recuperación de sistema" }
        ]
      }
    ]
  },
  {
    "modulo_id": 8,
    "titulo": "Proyecto Integrador Final",
    "temas": [
      {
        "tema_id": "8.1",
        "titulo": "Estación Meteorológica IoT",
        "subtemas": [
          { "subtema_id": "8.1.1", "titulo": "Diseño del sistema" },
          { "subtema_id": "8.1.2", "titulo": "Implementación de sensores" },
          { "subtema_id": "8.1.3", "titulo": "Backend y API" },
          { "subtema_id": "8.1.4", "titulo": "Frontend y visualización" },
          { "subtema_id": "8.1.5", "titulo": "Integración y testing" },
          { "subtema_id": "8.1.6", "titulo": "Documentación y presentación" }
        ]
      }
    ]
  }
]
```
