# MÓDULO 3: Programación de GPIO y Periféricos

**Duración estimada**: 8 horas
**Objetivo**: Controlar hardware externo mediante GPIO utilizando diferentes protocolos de comunicación (I2C, SPI, UART, PWM)

---

## Estructura del Módulo

### TEMA 3.1: GPIO Digital (Entrada/Salida)

#### [3.1.1 - Control de GPIO con Python](3.1.1-control-gpio-python.md)
**Tiempo**: 40 minutos | **Nivel**: Práctico/Intermedio

Implementación de control GPIO usando gpiod (biblioteca moderna recomendada) y python-periphery como alternativa.

**Conceptos clave**:
- Evolución de librerías GPIO (WiringPi → gpiod)
- Mapeo de pines físicos a GPIO lines
- Configuración Input/Output con pull-up/down
- Eventos y espera eficiente (vs polling)

**Código ejecutable**:
- Blink LED, lectura de botón
- Eventos de GPIO (edge detection)
- Script de mapeo automático de pines

**Entregables**:
- LED parpadeante funcional
- Botón con detección de eventos
- Script personalizado de control GPIO

---

#### [3.1.2 - Manejo de LEDs, Botones y Relés](3.1.2-leds-botones-reles.md)
**Tiempo**: 35 minutos | **Nivel**: Práctico

Circuitos prácticos con cálculos de corriente, control de relés para cargas AC/DC, y proyectos completos.

**Conceptos clave**:
- Cálculo de resistencias limitadoras (Ley de Ohm)
- Pull-up vs pull-down en botones
- Control de relés con transistores (NPN)
- Debouncing hardware y software

**Proyectos**:
- Semáforo RGB (3 LEDs)
- Contador con botón (debounce)
- Sistema de alarma con PIR

**Entregables**:
- Circuito de relé funcional con protección
- Sistema completo de alarma

---

#### [3.1.3 - Interrupciones y Callbacks](3.1.3-interrupciones.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio

Manejo de eventos asíncronos mediante interrupciones de hardware para optimizar uso de CPU.

**Conceptos clave**:
- Polling vs interrupciones (comparación)
- Eventos: RISING, FALLING, BOTH_EDGES
- Threading para callbacks
- Select/Poll con múltiples GPIOs

**Proyectos**:
- Encoder rotativo (2 pines, direcciones)
- Multi-input (4 botones, eventos independientes)

**Entregables**:
- Sistema de eventos con 0% CPU en espera
- Encoder funcional con detección de dirección

---

### TEMA 3.2: Comunicación I2C

#### [3.2.1 - Protocolo I2C](3.2.1-protocolo-i2c.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio

Funcionamiento del bus I2C, direccionamiento, y configuración en Nano Pi.

- i2cdetect y herramientas de debug


**Entregables**:


#### [3.2.2 - Integración de Sensores I2C](3.2.2-sensores-i2c.md)
**Tiempo**: 35 minutos | **Nivel**: Práctico

Proyectos completos con BME280 (clima), MPU6050 (IMU) y ADS1115 (ADC I2C).
**Proyectos**:
- Estación meteorológica con datalogger
- Monitor de movimiento con acelerómetro
- Multi-sensor dashboard
**Entregables**:
- Logger automático cada 60s
- Detección de movimiento funcional

---


#### [3.3.1 - Protocolo SPI](3.3.1-protocolo-spi.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio

SPI para comunicación de alta velocidad con ADCs, displays y memoria.

**Conceptos clave**:
- 4 pines: MOSI, MISO, SCK, CS
- Velocidades típicas: 1-50 MHz
- MCP3008: ADC de 10-bit, 8 canales

**Proyectos**:
- Joystick analógico (2 ejes + botón)
- Logger de 8 canales simultáneos

**Entregables**:
- Lectura de potenciómetro con MCP3008
- Joystick con detección de direcciones

---
#### [3.3.2 - Comunicación UART y GPS](3.3.2-uart-gps.md)
**Tiempo**: 30 minutos | **Nivel**: Práctico
 ## Archivos

 - [3.1.1-control-gpio-python.md](3.1.1-control-gpio-python.md)
 - [3.1.2-leds-botones-reles.md](3.1.2-leds-botones-reles.md)
 - [3.1.3-interrupciones.md](3.1.3-interrupciones.md)
 - [3.2.1-protocolo-i2c.md](3.2.1-protocolo-i2c.md)
 - [3.2.2-sensores-i2c.md](3.2.2-sensores-i2c.md)
 - [3.3.1-protocolo-spi.md](3.3.1-protocolo-spi.md)
 - [3.3.2-uart-gps.md](3.3.2-uart-gps.md)
 - [3.4.1-pwm.md](3.4.1-pwm.md)
 - [3.4.2-adc-externos.md](3.4.2-adc-externos.md)
 - [5 Lecciones Crudas de GPIO que Transformarán tu Forma de Programar Hardware.md](5%20Lecciones%20Crudas%20de%20GPIO%20que%20Transformar%C3%A1n%20tu%20Forma%20de%20Programar%20Hardware.md)
 - [README.md](README.md)

UART para comunicación serial point-to-point, módulo GPS NEO-6M con parsing NMEA.

**Conceptos clave**:
- TX/RX cruzados (importante)
- Baudrates: 9600, 115200
- Protocolo NMEA (GPS)
- Parsing con pynmea2

**Proyectos**:
- GPS logger con CSV
- Visualización de ruta GPS
- Chat Bluetooth vía UART

**Entregables**:
- GPS funcional con coordenadas
- Log de ruta a archivo
- Gráfico de trayectoria

---

### TEMA 3.4: PWM y Control Analógico

#### [3.4.1 - PWM para Servos y Motores](3.4.1-pwm.md)
**Tiempo**: 35 minutos | **Nivel**: Práctico

Generación de señales PWM para control de servomotores, motores DC y dimming.

**Conceptos clave**:
- PWM hardware vs software
- Servo: 50 Hz, 1-2ms pulse
- Motor DC con L298N (velocidad)
- Duty cycle y frecuencia

**Proyectos**:
- Servo barrido 0-180°
- Pan-Tilt con 2 servos
- Motor DC con control de velocidad

**Entregables**:
- Servo controlado con precisión
- Motor DC con velocidad variable
- LED dimmer funcional

---

#### [3.4.2 - ADC Externos](3.4.2-adc-externos.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio

Lectura analógica precisa con ADCs externos (MCP3008 SPI, ADS1115 I2C).

**Conceptos clave**:
- MCP3008: 10-bit, 200 ksps (SPI)
- ADS1115: 16-bit, ganancia programable (I2C)
- Modo diferencial para señales pequeñas
- Comparador integrado (alarmas)

**Proyectos**:
- Voltímetro de precisión (16-bit)
- Termistor NTC para temperatura
- Multi-canal datalogger

**Entregables**:
- Lectura analógica con 4 decimales
- Temperatura desde termistor
- Logger de 4 canales simultáneos

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 3.1 - GPIO Digital**: 100% completo (3/3 subtemas)
  - ✅ 3.1.1 - Control de GPIO con Python
  - ✅ 3.1.2 - Manejo de LEDs, Botones y Relés
  - ✅ 3.1.3 - Interrupciones y Callbacks

- ✅ **Tema 3.2 - Comunicación I2C**: 100% completo (2/2 subtemas)
  - ✅ 3.2.1 - Protocolo I2C
  - ✅ 3.2.2 - Integración de Sensores I2C

- ✅ **Tema 3.3 - Comunicación SPI y UART**: 100% completo (2/2 subtemas)
  - ✅ 3.3.1 - Protocolo SPI
  - ✅ 3.3.2 - Comunicación UART y GPS

- ✅ **Tema 3.4 - PWM y Control Analógico**: 100% completo (2/2 subtemas)
  - ✅ 3.4.1 - PWM para Servos y Motores
  - ✅ 3.4.2 - ADC Externos

**🎉 MÓDULO 3 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Tablas | Proyectos completos |
|---------|----------|---------------|--------|---------------------|
| 3.1.1 | ~5,500 | 150 | 4 | 3 ejemplos GPIO |
| 3.1.2 | ~3,500 | 120 | 2 | Sistema alarma |
| 3.1.3 | ~3,200 | 110 | 1 | Encoder rotativo |
| 3.2.1 | ~3,400 | 90 | 1 | BMP280 + OLED |
| 3.2.2 | ~3,000 | 100 | 0 | Estación meteorológica |
| 3.3.1 | ~3,000 | 85 | 2 | Joystick |
| 3.3.2 | ~3,200 | 95 | 0 | GPS logger |
| 3.4.1 | ~3,500 | 105 | 1 | Servo + Motor DC |
| 3.4.2 | ~3,400 | 110 | 3 | Voltímetro 16-bit |
| **Total** | **~31,700** | **965** | **14** | **18** |

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 3.1

Al finalizar el Tema 3.1, debes ser capaz de:

1. **Configurar** GPIO como entrada/salida con pull-up/pull-down
2. **Implementar** detección de eventos sin polling (interrupciones)
3. **Diseñar** circuitos con LEDs, botones y relés con protección
4. **Calcular** resistencias limitadoras y corrientes

**Evaluación práctica**:
- Crea sistema de alarma con PIR + LED + buzzer
- Implementa debounce correcto (sin rebotes)
- Explica cuándo usar pull-up vs pull-down
- Diseña circuito de relé para carga 220V AC

---

### Checkpoint del Tema 3.2

Al finalizar el Tema 3.2, debes ser capaz de:

1. **Escanear** bus I2C y detectar dispositivos
2. **Integrar** sensores I2C (BME280, MPU6050)
3. **Implementar** datalogger con timestamp
4. **Troubleshooting** de problemas I2C (pull-ups, direcciones)

**Evaluación práctica**:
- Estación meteorológica funcional con log a archivo
- Dashboard multi-sensor en tiempo real
- Display OLED muestra temperatura + humedad
- Detecta movimiento con MPU6050 (>2 m/s²)

---

### Checkpoint del Tema 3.3

Al finalizar el Tema 3.3, debes ser capaz de:

1. **Configurar** SPI para MCP3008 (velocidad, modo)
2. **Parsear** datos GPS NMEA
3. **Implementar** comunicación bidireccional UART
4. **Comparar** I2C vs SPI (cuándo usar cada uno)

**Evaluación práctica**:
- Joystick analógico funcional (8 direcciones)
- GPS logger con coordenadas a CSV
- Visualiza ruta GPS en mapa
- Explica diferencia MCP3008 vs ADS1115

---

### Checkpoint del Tema 3.4

Al finalizar el Tema 3.4, debes ser capaz de:

1. **Generar** PWM para servo (50 Hz, 0-180°)
2. **Controlar** velocidad de motor DC con L298N
3. **Leer** voltaje con 4 decimales (ADS1115)
4. **Calcular** temperatura desde termistor

**Evaluación práctica**:
- Pan-Tilt con 2 servos (escaneo automático)
- Motor DC con velocidad variable (0-100%)
- Voltímetro 0-4V con precisión 0.0001V
- Sensor de temperatura NTC funcional

---

## Laboratorios Prácticos

### Laboratorio 1: Sistema de Riego Automático
**Duración**: 3 horas

**Hardware**:
- Sensor humedad suelo (analógico vía MCP3008)
- Bomba de agua (relé + transistor)
- Display OLED I2C (status)
- Botón (manual override)

**Objetivos**:
1. Leer humedad cada 10 segundos
2. Si humedad <30%, activar bomba 5 segundos
3. Mostrar en OLED: humedad actual + estado bomba
4. Botón activa riego manual

**Entregable**: Sistema funcional con log a CSV

---

### Laboratorio 2: Robot Seguidor de Línea
**Duración**: 4 horas

**Hardware**:
- 2 motores DC + L298N
- 2 sensores infrarrojos (línea)
- Servo para sensor ultrasónico
- IMU MPU6050 (estabilidad)

**Objetivos**:
1. Detectar línea con IR
2. Control PWM para motores (giro suave)
3. Evitar obstáculos con ultrasónico en servo
4. IMU detecta colisiones (aceleración >5 m/s²)

**Entregable**: Robot sigue línea negra en piso blanco

---

### Laboratorio 3: Estación Ambiental Completa
**Duración**: 2 horas

**Hardware**:
- BME280 (temp/humedad/presión)
- ADS1115 + LDR (luz)
- GPS NEO-6M (ubicación)
- Display OLED

**Objetivos**:
1. Leer todos los sensores cada 60s
2. Guardar a CSV con timestamp + GPS
3. Display muestra: temp, humedad, luz
4. Calcular tendencia de presión (predicción clima)

**Entregable**: Datalogger 24h continuo sin fallos

---

## Recursos Adicionales

### Documentación técnica
- **gpiod Documentation**: https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/
- **python-periphery**: https://python-periphery.readthedocs.io/
- **Adafruit Libraries**: https://circuitpython.org/libraries

### Datasheets
- **BMP280**: https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp280-ds001.pdf
- **MPU6050**: https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/
- **MCP3008**: https://ww1.microchip.com/downloads/en/DeviceDoc/21295d.pdf
- **ADS1115**: https://www.ti.com/lit/ds/symlink/ads1115.pdf

### Comunidades y tutoriales
- **r/embedded**: https://reddit.com/r/embedded
- **EEVblog Forum**: https://www.eevblog.com/forum/
- **Adafruit Learn**: https://learn.adafruit.com/

---

## Próximos Pasos

Una vez completado el Módulo 3, continúa con:

1. **Módulo 4**: Networking y Conectividad IoT
   - Protocolos MQTT, HTTP/REST
   - WebSockets para tiempo real
   - VPN y acceso remoto seguro

2. **Módulo 5**: Adquisición y Procesamiento de Datos
   - Bases de datos ligeras (SQLite, InfluxDB)
   - Filtrado digital de señales
   - Visualización con Grafana

3. **Proyecto Integrador**: Sistema IoT completo
   - Sensores múltiples (GPIO + I2C + SPI)
   - Almacenamiento local + cloud
   - Dashboard web tiempo real
   - Alertas automáticas

---

**Última actualización**: 2026-01-28
**Versión del contenido**: 1.0
**Próxima revisión**: Post-primera cohorte
