# PENSUM DE COMPETENCIAS: NANO PI - COMPUTACIÓN DE BAJO COSTO

## PERFIL DE EGRESO

Al finalizar este curso, el estudiante será capaz de:

1. **Diseñar e implementar** sistemas embebidos completos basados en Nano Pi, integrando sensores, actuadores y comunicación de red para resolver problemas reales del ámbito IoT e industria 4.0.

2. **Configurar y optimizar** sistemas operativos Linux embebido, aplicando técnicas de hardening, gestión eficiente de recursos y troubleshooting avanzado para garantizar operación confiable en entornos de producción.

3. **Desarrollar aplicaciones** de adquisición, procesamiento y análisis de datos en tiempo real, utilizando protocolos de comunicación industrial (I2C, SPI, UART) y estándares IoT (MQTT, REST).

4. **Evaluar críticamente** alternativas tecnológicas de hardware y software en el ecosistema de Single Board Computers, seleccionando la solución óptima considerando restricciones de costo, consumo energético, performance y escalabilidad.

5. **Implementar soluciones** de visión artificial básica y procesamiento multimedia en sistemas de recursos limitados, optimizando algoritmos para ejecución eficiente en arquitecturas ARM.

6. **Aplicar metodologías** de debugging sistemático, profiling de performance y análisis de consumo energético para identificar y resolver problemas en sistemas embebidos complejos.

7. **Documentar técnicamente** proyectos de ingeniería siguiendo estándares profesionales, incluyendo especificaciones de hardware, diagramas de arquitectura, APIs y guías de despliegue.

8. **Integrar** servicios cloud y plataformas IoT comerciales con dispositivos edge, implementando pipelines de datos bidireccionales con consideraciones de seguridad y eficiencia.

## COMPETENCIAS TRANSVERSALES

- **Pensamiento sistémico**: Capacidad de analizar problemas desde perspectiva holística integrando hardware, software, redes y restricciones físicas.
- **Aprendizaje autónomo**: Habilidad para consultar documentación técnica, datasheets y recursos comunitarios para resolver problemas no cubiertos explícitamente.
- **Resolución de problemas**: Aplicación de metodología estructurada de troubleshooting en contextos de información incompleta y múltiples variables.
- **Gestión de proyectos**: Planificación, ejecución y entrega de proyectos técnicos con restricciones de tiempo y recursos limitados.

## MATRIZ DE COMPETENCIAS POR MÓDULO

| Módulo       | Competencia Específica (Saber Hacer)                                                                                                       | Resultado de Aprendizaje (Evidencia)                                                                                                                                                                                | Nivel Bloom         |
| :----------- | :----------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------ |
| **Módulo 0** | Operar terminal Linux y aplicar conceptos básicos de electrónica y redes en contexto de sistemas embebidos                                 | Evaluación diagnóstica aprobada con ≥70%. Scripts funcionales de automatización básica.                                                                                                                             | Recordar/Comprender |
| **Módulo 1** | Analizar especificaciones técnicas de SBC para seleccionar plataforma apropiada según requisitos de proyecto                               | Matriz comparativa de al menos 5 SBC con justificación técnica de selección para 3 casos de uso diferentes.                                                                                                         | Comprender/Analizar |
| **Módulo 2** | Instalar, configurar y optimizar distribución Linux embebido aplicando técnicas de hardening y optimización de recursos                    | Sistema operativo funcional con: servicios optimizados, red configurada, SSH hardened, backups automatizados. Reporte de benchmarks comparativos.                                                                   | Aplicar/Analizar    |
| **Módulo 3** | Programar interfaces de hardware utilizando GPIO y protocolos de comunicación digital (I2C, SPI, UART) para integrar sensores y actuadores | Conjunto de scripts Python funcionales que demuestren: lectura de 3+ sensores diferentes, control de actuadores, manejo de interrupciones, comunicación por múltiples protocolos.                                   | Aplicar/Crear       |
| **Módulo 4** | Implementar arquitecturas de comunicación IoT utilizando protocolos estándar y configurar servicios de red avanzados                       | API REST funcional con documentación. Cliente/servidor MQTT operativo. Dashboard web accesible remotamente. Access Point WiFi configurado.                                                                          | Aplicar/Evaluar     |
| **Módulo 5** | Diseñar pipelines de adquisición y análisis de datos con almacenamiento persistente y sincronización cloud                                 | Base de datos con ≥1000 registros de sensores. Sistema de logging con rotación. Dashboard de visualización en Grafana. Integración funcional con plataforma cloud.                                                  | Aplicar/Analizar    |
| **Módulo 6** | Capturar y procesar imágenes aplicando técnicas de visión artificial básica en sistemas embebidos                                          | Aplicación de captura de video. Implementación funcional de detección de movimiento. Sistema de lectura de códigos QR en tiempo real.                                                                               | Aplicar             |
| **Módulo 7** | Diagnosticar y optimizar sistemas embebidos aplicando técnicas de profiling, monitoreo y troubleshooting sistemático                       | Reporte de análisis de performance identificando cuellos de botella. Documentación de resolución de al menos 3 problemas complejos con metodología estructurada.                                                    | Analizar/Evaluar    |
| **Módulo 8** | Integrar conocimientos multidisciplinarios en desarrollo de proyecto IoT completo desde concepción hasta despliegue                        | **Proyecto Integrador**: Estación meteorológica IoT funcional con todos los componentes especificados. Código fuente documentado. Diagramas técnicos. Video demostrativo. Análisis de viabilidad técnico-económica. | Crear/Evaluar       |

## MAPEO A MARCOS DE COMPETENCIAS INTERNACIONALES

### IEEE Computer Society - Embedded Systems Competencies

Este curso cubre las siguientes competencias del modelo IEEE:

- **ES-1**: Embedded Systems Fundamentals ✓
- **ES-2**: Hardware/Software Interface ✓
- **ES-3**: Real-time Operating Systems ✓ (parcial - Linux no-RT)
- **ES-4**: Embedded Networking ✓
- **ES-5**: Sensors and Actuators ✓
- **ES-6**: Low-power Design ✓ (optimización de consumo)

### European e-Competence Framework (e-CF)

Competencias desarrolladas según e-CF 3.0:

| Área          | Competencia                                 | Nivel alcanzado      |
| :------------ | :------------------------------------------ | :------------------- |
| **A. Plan**   | A.5 - Architecture Design                   | Nivel 2 - Contribute |
| **B. Build**  | B.1 - Application Development               | Nivel 3 - Enable     |
| **B. Build**  | B.3 - Testing                               | Nivel 2 - Contribute |
| **C. Run**    | C.3 - Service Delivery                      | Nivel 2 - Contribute |
| **D. Enable** | D.10 - Information and Knowledge Management | Nivel 2 - Contribute |
| **E. Manage** | E.5 - Process Improvement                   | Nivel 2 - Contribute |

## COMPETENCIAS ESPECÍFICAS POR ÁREA TEMÁTICA

### 1. Hardware y Arquitectura

**Competencias**:

- Interpretar diagramas de pinout y datasheets técnicos
- Calcular requerimientos de alimentación y disipación térmica
- Diseñar circuitos de interfaz entre SBC y periféricos
- Seleccionar componentes según especificaciones eléctricas

**Evidencias**:

- Diagrama de conexiones completo del proyecto final
- Cálculos de consumo energético validados experimentalmente
- Selección justificada de componentes con análisis de alternativas

### 2. Sistemas Operativos Embebidos

**Competencias**:

- Configurar bootloader y device tree
- Gestionar servicios del sistema con systemd
- Implementar estrategias de actualización segura
- Optimizar uso de recursos (CPU, RAM, I/O)

**Evidencias**:

- Sistema operativo personalizado funcional
- Benchmarks de performance pre/post optimización
- Configuración de servicios documentada

### 3. Programación de Sistemas

**Competencias**:

- Desarrollar aplicaciones Python robustas con manejo de excepciones
- Implementar comunicación multi-protocolo (I2C, SPI, UART)
- Gestionar concurrencia con threads y async/await
- Aplicar patrones de diseño apropiados para sistemas embebidos

**Evidencias**:

- Código fuente siguiendo PEP 8 y mejores prácticas
- Tests unitarios con cobertura ≥60%
- Documentación de API generada automáticamente

### 4. Redes y Comunicaciones

**Competencias**:

- Configurar interfaces de red (Ethernet, WiFi)
- Implementar clientes/servidores de protocolos IoT
- Asegurar comunicaciones con TLS/SSL
- Diagnosticar problemas de conectividad

**Evidencias**:

- Servicios de red operativos y accesibles remotamente
- Certificados SSL configurados correctamente
- Análisis de tráfico con Wireshark/tcpdump

### 5. Gestión de Datos

**Competencias**:

- Diseñar esquemas de bases de datos apropiados
- Implementar estrategias de persistencia eficiente
- Aplicar técnicas de procesamiento de señales digitales
- Visualizar datos con herramientas profesionales

**Evidencias**:

- Base de datos normalizada funcionando en producción
- Pipeline de procesamiento de datos documentado
- Dashboard interactivo con métricas relevantes

### 6. Visión Artificial

**Competencias**:

- Capturar y preprocesar imágenes
- Aplicar algoritmos de detección básicos
- Optimizar procesamiento para tiempo real

**Evidencias**:

- Aplicación de CV funcionando a ≥10 FPS
- Documentación de algoritmos implementados

### 7. DevOps para Embebidos

**Competencias**:

- Versionar código con Git
- Automatizar despliegue de aplicaciones
- Implementar logging y monitoreo
- Documentar procedimientos operativos

**Evidencias**:

- Repositorio Git con historial coherente
- Scripts de deployment automatizado
- Runbooks de operación documentados

## RÚBRICAS DE EVALUACIÓN POR COMPETENCIA

### Competencia: Programación de GPIO y Periféricos (Módulo 3)

| Criterio              | Insuficiente (0-59)                      | Suficiente (60-74)                               | Notable (75-89)                                    | Excelente (90-100)                                         |
| :-------------------- | :--------------------------------------- | :----------------------------------------------- | :------------------------------------------------- | :--------------------------------------------------------- |
| **Funcionalidad**     | Código no ejecuta o falla constantemente | Funciona con casos básicos, falla con edge cases | Funciona correctamente en todos los casos normales | Robusto con validación de inputs y recuperación de errores |
| **Calidad de código** | Sin estructura, sin comentarios          | Estructura básica, comentarios mínimos           | Bien estructurado, comentado apropiadamente        | Patrones de diseño, documentación completa, tests          |
| **Eficiencia**        | Uso ineficiente de recursos, bloqueos    | Funcional pero ineficiente                       | Optimizado adecuadamente                           | Altamente optimizado, profiling demostrado                 |
| **Manejo de errores** | Sin manejo de excepciones                | Try/except básico                                | Manejo específico de excepciones                   | Sistema completo de logging y recuperación                 |

### Competencia: Implementación de Arquitecturas IoT (Módulo 4)

| Criterio              | Insuficiente (0-59)        | Suficiente (60-74)                   | Notable (75-89)                      | Excelente (90-100)                          |
| :-------------------- | :------------------------- | :----------------------------------- | :----------------------------------- | :------------------------------------------ |
| **Arquitectura**      | Sin separación de concerns | Arquitectura básica cliente-servidor | Arquitectura multicapa bien definida | Microservicios, escalable, documentada      |
| **Protocolos**        | Implementación incorrecta  | Protocolo básico funcional           | Múltiples protocolos correctamente   | Optimización de QoS, reconnection, etc.     |
| **Seguridad**         | Sin medidas de seguridad   | Autenticación básica                 | TLS + autenticación robusta          | Certificados, secrets management, auditoría |
| **Documentación API** | Sin documentación          | Comentarios en código                | README con endpoints                 | OpenAPI/Swagger completo                    |

### Competencia: Proyecto Integrador (Módulo 8)

| Criterio            | Peso | Insuficiente (0-59)           | Suficiente (60-74)              | Notable (75-89)               | Excelente (90-100)               |
| :------------------ | :--- | :---------------------------- | :------------------------------ | :---------------------------- | :------------------------------- |
| **Funcionalidad**   | 40%  | <50% de features funcionan    | 50-74% features                 | 75-89% features               | 100% features + extras           |
| **Calidad técnica** | 20%  | Código mal estructurado       | Funcional pero mejorable        | Buenas prácticas aplicadas    | Código producción-ready          |
| **Documentación**   | 15%  | Documentación inexistente     | README básico                   | Doc completa de código        | Doc + runbooks + diagrams        |
| **Optimización**    | 15%  | Sin consideración de recursos | Funciona con recursos adecuados | Optimizado en áreas críticas  | Profiling + optimización extrema |
| **Creatividad**     | 10%  | Implementación mínima         | Cumple requisitos exactos       | Alguna feature adicional útil | Innovación significativa         |

## PLAN DE DESARROLLO PROFESIONAL POST-CURSO

Los egresados de este curso estarán preparados para:

### Roles laborales

- **Desarrollador IoT Junior/Mid**: Implementación de soluciones edge computing
- **Ingeniero de Sistemas Embebidos**: Desarrollo de productos basados en Linux embebido
- **Maker/Emprendedor Tech**: Prototipado rápido de productos hardware/software
- **Ingeniero de Automatización**: Integración de sensores y control en industria 4.0

### Certificaciones recomendadas siguientes

- **Linux Foundation**: Linux Foundation Certified Engineer (LFCE)
- **Raspberry Pi Foundation**: Certified Educator (adaptable a Nano Pi)
- **AWS**: AWS IoT Core Specialty
- **Coursera/edX**: Especializaciones en Embedded Systems o IoT de universidades top

### Proyectos sugeridos de profundización

1. Sistema de domótica completo con múltiples Nano Pi en mesh network
2. Estación de monitoreo ambiental con ML en el edge (TensorFlow Lite)
3. Robot autónomo con visión artificial y navegación
4. Gateway IoT industrial con protocolos OPC-UA/Modbus
5. Sistema de agricultura de precisión con drones y sensores terrestres

### Comunidades y recursos

- **Foros**: FriendlyARM Forum, Armbian Community
- **GitHub**: Awesome Embedded Linux, Awesome IoT
- **Conferencias**: Embedded Linux Conference, IoT Solutions World Congress
- **Publicaciones**: Embedded.com, Hackster.io, Hackaday

---

**Última actualización**: 2026-01-26
**Próxima revisión**: 2026-07-26
