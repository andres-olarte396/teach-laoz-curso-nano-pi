# MÓDULO 1: Introducción a Single Board Computers
---

## Referencias y Recursos Recomendados

- [5 Lecciones Sorprendentes sobre la Revolución Silenciosa de las Mini-Computadoras](5%20Lecciones%20Sorprendentes%20sobre%20las%20minicomputadoras.md)
- ![Guía Práctica: Cómo Elegir el SBC Adecuado](../img/guia-elegir-sbc.png)
- [Ingeniería con Nano Pi: De la Arquitectura a la Implementación (PDF)](Ingeniería_con_Nano_Pi_De_la_Arquitectura_a_la_Implementación.pdf)

> La infografía "Guía Práctica: Cómo Elegir el SBC Adecuado" se encuentra en la carpeta de imágenes o recursos visuales del curso. El PDF proporciona una visión profunda desde la arquitectura hasta la implementación práctica con Nano Pi.

**Duración estimada**: 4 horas
**Objetivo**: Comprender la arquitectura y ecosistema de SBC, identificando ventajas, limitaciones y casos de uso apropiados

---

## Estructura del Módulo

### TEMA 1.1: Panorama de SBC en el Mercado

#### [1.1.1 - Evolución de SBC](1.1.1-evolucion-sbc.md)

**Tiempo**: 20 minutos | **Nivel**: Básico

Explora la historia de los Single Board Computers desde BeagleBoard (2008) hasta los modelos actuales, entendiendo cómo el precio, el rendimiento y el ecosistema han evolucionado para democratizar la computación embebida.

**Conceptos clave**:

- Era pre-SBC y la brecha de mercado
- Revolución Raspberry Pi (2012)
- Diversificación del mercado
- Tendencias actuales (NPUs, RISC-V, eficiencia energética)

**Entregables**:

- Comprensión de la evolución histórica
- Identificación de hitos tecnológicos clave

---

#### [1.1.2 - Comparativa Técnica de SBC](1.1.2-comparativa-tecnica.md)

**Tiempo**: 25 minutos | **Nivel**: Intermedio

Framework sistemático para comparar SBC evaluando 10 dimensiones críticas: CPU, RAM, almacenamiento, conectividad, I/O, multimedia, consumo, software, factor de forma y TCO.

**Conceptos clave**:

- Análisis de SoC (arquitectura, frecuencia, big.LITTLE)
- Métricas de memoria (LPDDR4 vs DDR3)
- Tecnologías de almacenamiento (SD, eMMC, USB boot)
- Conectividad (Ethernet, WiFi, Bluetooth)
- GPIO y buses (I2C, SPI, UART, PWM)
- Consumo energético y TCO

**Herramientas**:

- Checklist de selección de SBC
- Matriz de decisión por caso de uso
- Comandos de benchmarking

**Entregables**:

- Matriz comparativa de al menos 5 SBC
- Justificación técnica de selección para 3 casos de uso

---

#### [1.1.3 - Ecosistema Nano Pi](1.1.3-ecosistema-nanopi.md)

**Tiempo**: 25 minutos | **Nivel**: Intermedio

Análisis profundo del ecosistema Nano Pi de FriendlyELEC: modelos (NEO, R, M series), diferencias técnicas, compatibilidad de accesorios, y selección del modelo óptimo según requisitos específicos.

**Conceptos clave**:

- Filosofía de diseño de FriendlyELEC
- Familia NEO (ultra-compactos para IoT)
- Familia R (routers y networking)
- Familia M (multipropósito/desktop)
- Compatibilidad de pinout y accesorios
- Estado de soporte de software (Armbian vs FriendlyCore)

**Comparativas**:

- NanoPi NEO vs NEO2 vs NEO3
- NanoPi R2S vs R4S (routers)
- NanoPi M4 vs Raspberry Pi 4
- NanoPi M6 (flagship 2023)

**Entregables**:

- Checklist de selección de modelo Nano Pi
- Identificación de modelo apropiado para proyecto personal

---

### TEMA 1.2: Arquitectura de Hardware del Nano Pi

#### [1.2.1 - Arquitectura ARM](1.2.1-arquitectura-arm.md)

**Tiempo**: 30 minutos | **Nivel**: Intermedio

Profundización en las arquitecturas ARM utilizadas en Nano Pi (Allwinner H3/H5, Rockchip RK3399/RK3588), comparando Cortex-A7, A53, A72, A76.

**Conceptos clave**:

- Diferencias entre ARMv7 (32-bit) y ARMv8 (64-bit)
- Arquitecturas In-Order vs Out-of-Order
- big.LITTLE (Cortex-A53 + A72/A76)
- NEON SIMD y aceleración vectorial
- Benchmarking de rendimiento por núcleo

**Entregables**:

- Comprensión de trade-offs de cada arquitectura
- Selección de modelo según carga de trabajo (single-thread vs multi-thread)

---

#### [1.2.2 - Pinout y Conectividad Física](1.2.2-pinout-conectividad.md)

**Tiempo**: 35 minutos | **Nivel**: Práctico

Identificación de pines GPIO, protocolos de comunicación (I2C, SPI, UART), y diseño de circuitos de interfaz con periféricos.

**Conceptos clave**:

- Pinout de NEO (24-pin) y M4 (40-pin compatible RPi)
- Especificaciones eléctricas (3.3V logic, corriente máxima)
- Configuración de GPIO (input/output, pull-up/down)
- Buses I2C, SPI, UART, PWM
- Level shifters y protección de circuitos

**Herramientas**:

- Biblioteca gpiod (Python)
- i2c-tools, spidev
- Ejemplos ejecutables con sensores reales (BMP280, MCP3008, GPS)

**Entregables**:

- Control de LED, lectura de botones, sensores I2C/SPI
- Diseño de circuito de protección básico

---

#### [1.2.3 - Alimentación y Gestión Térmica](1.2.3-alimentacion-termica.md)

**Tiempo**: 25 minutos | **Nivel**: Práctico

Cálculo de requerimientos de energía, selección de fuente adecuada, y diseño de soluciones de enfriamiento (pasivo vs activo).

**Conceptos clave**:

- Consumo por modelo (idle, carga, picos)
- Calidad de fuente de alimentación (ripple, regulación)
- Conectores (Micro-USB, USB-C, Barrel Jack, PoE)
- Disipación térmica (heatsinks, ventiladores)
- Throttling térmico y su impacto en rendimiento
- Control de ventiladores por PWM

**Herramientas**:

- Monitoreo de temperatura y frecuencia
- Scripts de control térmico automático
- Cálculo de dimensionamiento de fuente

**Entregables**:

- Selección de fuente apropiada para configuración específica
- Solución de enfriamiento dimensionada correctamente

---

#### [1.2.4 - Almacenamiento](1.2.4-almacenamiento.md)

**Tiempo**: 30 minutos | **Nivel**: Práctico

Configuración de diferentes opciones de almacenamiento (microSD, eMMC, SSD vía USB/NVMe), benchmarking de rendimiento, y optimización de vida útil.

**Conceptos clave**:

- Tipos de almacenamiento (microSD clases A1/A2, eMMC, NVMe)
- Velocidades secuenciales vs IOPS random
- Ciclos P/E (Program/Erase) y durabilidad
- Sistemas de archivos (ext4, F2FS, Btrfs)
- Optimización de vida útil (tmpfs, noatime, overlayfs)
- Boot desde NVMe en M4V2

**Herramientas**:

- hdparm, fio (benchmarking)
- Configuración de tmpfs y flush periódico
- Comparativas de rendimiento real

**Entregables**:

- Benchmark de storage disponible
- Configuración optimizada para caso de uso específico
- Cálculo de vida útil proyectada

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 1.1 - Panorama de SBC**: 100% completo (3/3 subtemas)
  - ✅ 1.1.1 - Evolución de SBC
  - ✅ 1.1.2 - Comparativa Técnica
  - ✅ 1.1.3 - Ecosistema Nano Pi

- ✅ **Tema 1.2 - Arquitectura de Hardware**: 100% completo (4/4 subtemas)
  - ✅ 1.2.1 - Arquitectura ARM
  - ✅ 1.2.2 - Pinout y Conectividad Física
  - ✅ 1.2.3 - Alimentación y Gestión Térmica
  - ✅ 1.2.4 - Almacenamiento

**🎉 MÓDULO 1 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema   | Palabras    | Líneas código | Diagramas   | Ejemplos prácticos   |
| --------- | ----------- | ------------- | ----------- | -------------------- |
| 1.1.1     | ~3,200      | 5             | 1 tabla     | 3 casos reales       |
| 1.1.2     | ~4,100      | 15            | 6 tablas    | 5 benchmarks         |
| 1.1.3     | ~4,800      | 10            | 5 tablas    | 4 configuraciones    |
| 1.2.1     | ~5,000      | 25            | 8 tablas    | 6 benchmarks ARM     |
| 1.2.2     | ~5,500      | 80            | 4 diagramas | 8 circuitos + código |
| 1.2.3     | ~4,500      | 35            | 6 tablas    | 5 cálculos térmicos  |
| 1.2.4     | ~5,200      | 40            | 8 tablas    | 7 benchmarks storage |
| **Total** | **~37,300** | **210**       | **38**      | **38**               |

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 1.1

Al finalizar el Tema 1.1, debes ser capaz de:

1. **Explicar** la evolución histórica de SBC y el impacto de Raspberry Pi en el mercado
2. **Comparar** diferentes SBC utilizando un framework de 10 dimensiones
3. **Seleccionar** el modelo de Nano Pi apropiado para un proyecto específico
4. **Justificar** técnicamente la elección de un SBC sobre alternativas

**Evaluación formativa**:

- ¿Puedes explicar por qué Raspberry Pi fue disruptivo en 2012?
- ¿Cuáles son las diferencias entre Cortex-A53 y Cortex-A72?
- ¿Cuándo usarías NanoPi NEO en lugar de NanoPi M4?
- ¿Qué significa "Gigabit Ethernet via USB 2.0" y por qué es una limitación?

---

### Checkpoint del Tema 1.2

Al finalizar el Tema 1.2, debes ser capaz de:

1. **Identificar** las características de cada arquitectura ARM (A7, A53, A72, A76)
2. **Configurar** GPIO, I2C, SPI, UART con código ejecutable
3. **Calcular** requisitos de alimentación y dimensionar solución térmica
4. **Seleccionar** el tipo de almacenamiento apropiado según la aplicación
5. **Optimizar** la vida útil del almacenamiento mediante configuraciones específicas

**Evaluación práctica**:

- ¿Puedes explicar cuándo Out-of-Order execution es ventajoso?
- ¿Cómo conectarías un sensor de 5V a un GPIO de 3.3V sin dañarlo?
- ¿Qué fuente de alimentación necesita un NanoPi M4 + 3 servos SG90?
- ¿Cuándo usarías eMMC en lugar de microSD, y cuándo NVMe?
- ¿Cómo extenderías la vida de una microSD en un sistema de logging continuo?

---

## Recursos Adicionales

### Sitios web de referencia

- **FriendlyELEC Wiki**: https://wiki.friendlyelec.com/
- **Armbian Documentation**: https://docs.armbian.com/
- **CNX Software**: https://www.cnx-software.com/ (reviews de nuevos SBC)
- **Jeff Geerling's Blog**: https://www.jeffgeerling.com/ (reviews exhaustivos)

### Herramientas útiles

- **board-db.org**: Base de datos de especificaciones de SBC
- **openbenchmarking.org**: Benchmarks de SBC reales
- **armbian.com/download**: Estado de soporte de software

### Comunidades activas

- **Armbian Forums**: https://forum.armbian.com/
- **r/singleboardcomputers**: https://reddit.com/r/singleboardcomputers
- **r/FriendlyARM**: https://reddit.com/r/FriendlyARM

---

## Próximos Pasos

Una vez completado el Módulo 1, continúa con:

1. **Módulo 2**: Instalación y Configuración de Sistema Operativo
   - Descarga e instalación de Armbian/FriendlyCore
   - Configuración de red, SSH, usuarios
   - Hardening básico de seguridad

2. **Laboratorio 1**: Exploración física del Nano Pi
   - Identificación de componentes en PCB
   - Mediciones de voltaje con multímetro
   - Instalación de heatsink y verificación térmica

3. **Laboratorio 2**: Interfaces de hardware
   - Blink de LED, lectura de botón
   - Lectura de sensor I2C (BMP280)
   - Control de servo con PWM

4. **Laboratorio 3**: Benchmarking comparativo
   - Comparación microSD vs eMMC vs NVMe
   - Medición de consumo energético
   - Stress testing térmico

---

**Última actualización**: 2026-01-26
**Versión del contenido**: 1.1
**Próxima revisión**: Post-primera cohorte
