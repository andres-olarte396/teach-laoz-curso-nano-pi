# MÓDULO 7: Automatización y Control

**Duración estimada**: 5 horas
**Objetivo**: Implementar sistemas de automatización del hogar completos utilizando Home Assistant, Node-RED y sensores DIY

---

## Estructura del Módulo

### TEMA 7.1: Home Assistant

#### [7.1.1 - Instalación y Configuración](7.1.1-home-assistant.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Instalación de Home Assistant en Nano Pi y configuración inicial del sistema.

**Conceptos clave**:

**Entregables**:

---
**Tiempo**: 45 minutos | **Nivel**: Intermedio
Conexión de sensores y actuadores DIY con Home Assistant.

**Conceptos clave**:
- Integración MQTT (Mosquitto)
- REST API sensors
- ESPHome para ESP32/ESP8266
- Zigbee2MQTT
- Template sensors
**Proyectos**:
- Publicador MQTT desde Python
- API REST para sensores

**Entregables**:
- Múltiples sensores integrados
- Comunicación bidireccional funcional

---

**Conceptos clave**:
- Tipos de triggers (state, numeric, time, event)
- Condiciones simples y compuestas
- Acciones (services, delays, choose, repeat)
- Templates en automatizaciones
- Modos de ejecución

**Proyectos**:
- Luz con movimiento inteligente
- Alerta de temperatura
- Simulación de presencia
- Rutina de buenos días

**Entregables**:
- 5+ automatizaciones funcionales
- Lógica condicional compleja

---

#### [7.2.2 - Escenas y Scripts](7.2.2-escenas-scripts.md)
**Tiempo**: 35 minutos | **Nivel**: Intermedio

Creación de escenas predefinidas y scripts reutilizables.

**Conceptos clave**:
- Escenas (estados de entidades)
- Scripts con parámetros
- Input helpers (boolean, select, number)
- Snapshots dinámicos
- Dashboard con controles

**Proyectos**:
- Escenas: Película, Cena, Dormir
- Script de clima inteligente
- Control de modos del hogar

**Entregables**:
- Escenas para diferentes actividades
- Scripts parametrizados reutilizables

---

### TEMA 7.3: Herramientas Avanzadas

#### [7.3.1 - Node-RED](7.3.1-node-red.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Automatizaciones visuales con Node-RED.

**Conceptos clave**:
- Instalación y nodos básicos
- Integración MQTT
- Conexión con Home Assistant
- Dashboard de Node-RED
- Subflows reutilizables

**Proyectos**:
- Flujo de monitoreo de temperatura
- Dashboard visual
- Webhook para alertas

**Entregables**:
- Node-RED conectado a HA
- Flujos de automatización visual

---

#### [7.3.2 - Proyectos Integradores](7.3.2-proyectos-integradores.md)
**Tiempo**: 50 minutos | **Nivel**: Avanzado

Proyectos completos que integran múltiples sistemas.

**Proyectos completos**:
1. **Sistema de Seguridad**: Alarma, sensores, sirena, notificaciones
2. **Control de Clima**: Termostato inteligente, zonas, programación
3. **Sistema de Riego**: Sensores de humedad, válvulas, programación
4. **Dashboard Centralizado**: Vista completa del hogar

**Entregables**:
- Sistema de seguridad funcional
- Control de clima automatizado
- Dashboard profesional

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 7.1 - Home Assistant**: 100% completo (2/2 subtemas)
  - ✅ 7.1.1 - Instalación y Configuración
  - ✅ 7.1.2 - Integraciones

- ✅ **Tema 7.2 - Automatizaciones**: 100% completo (2/2 subtemas)
  - ✅ 7.2.1 - Automatizaciones Avanzadas
  - ✅ 7.2.2 - Escenas y Scripts

- ✅ **Tema 7.3 - Herramientas Avanzadas**: 100% completo (2/2 subtemas)
  - ✅ 7.3.1 - Node-RED
  - ✅ 7.3.2 - Proyectos Integradores

**🎉 MÓDULO 7 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Proyectos |
|---------|----------|---------------|-----------|
| 7.1.1 Home Assistant | ~3,100 | 145 | Dashboard, Backup |
| 7.1.2 Integraciones | ~3,200 | 185 | MQTT, REST, GPIO |
| 7.2.1 Automatizaciones | ~3,400 | 210 | Movimiento, Clima |
| 7.2.2 Escenas | ~2,800 | 165 | Escenas, Scripts |
| 7.3.1 Node-RED | ~3,000 | 140 | Flujos, Dashboard |
| 7.3.2 Proyectos | ~3,300 | 195 | Seguridad, Riego |
| **Total** | **~18,800** | **1,040** | **15+** |

---

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    DISPOSITIVOS                             │
│  Sensores  │  Actuadores  │  Cámaras  │  ESP32/Zigbee      │
└──────────────────────────┬──────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
     ┌─────────────┐           ┌─────────────┐
     │  Mosquitto  │◄─────────▶│  Zigbee2MQTT│
     │   (MQTT)    │           │             │
     └──────┬──────┘           └─────────────┘
            │
            ▼
     ┌─────────────┐           ┌─────────────┐
     │    Home     │◄─────────▶│   Node-RED  │
     │  Assistant  │           │             │
     └──────┬──────┘           └─────────────┘
            │
            ▼
     ┌─────────────┐
     │  Dashboard  │
     │  (Lovelace) │
     └─────────────┘
```

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 7.1

Al finalizar el Tema 7.1, debes ser capaz de:

1. **Instalar** Home Assistant en Nano Pi
2. **Configurar** integraciones MQTT y REST
3. **Crear** sensores personalizados
4. **Diseñar** dashboard básico

**Evaluación práctica**:
- HA funcional con 3+ sensores
- Dashboard mostrando datos en tiempo real
- Backup automatizado configurado

---

### Checkpoint del Tema 7.2

Al finalizar el Tema 7.2, debes ser capaz de:

1. **Crear** automatizaciones con triggers complejos
2. **Implementar** lógica condicional
3. **Diseñar** escenas para diferentes situaciones
4. **Desarrollar** scripts parametrizados

**Evaluación práctica**:
- 5+ automatizaciones funcionando
- Escenas para día/noche/película
- Script con parámetros de entrada

---

### Checkpoint del Tema 7.3

Al finalizar el Tema 7.3, debes ser capaz de:

1. **Configurar** Node-RED conectado a HA
2. **Crear** flujos visuales de automatización
3. **Integrar** múltiples sistemas
4. **Diseñar** soluciones completas

**Evaluación práctica**:
- Node-RED con flujos funcionales
- Proyecto integrador completo
- Dashboard profesional

---

## Stack Tecnológico

| Componente | Tecnología | Puerto |
|------------|------------|--------|
| Hub de Automatización | Home Assistant | 8123 |
| Broker MQTT | Mosquitto | 1883 |
| Flujos Visuales | Node-RED | 1880 |
| Base de Datos | SQLite (HA) | - |
| Zigbee Gateway | Zigbee2MQTT | 8080 |

---

## Recursos Adicionales

### Documentación Oficial
- **Home Assistant**: https://www.home-assistant.io/docs/
- **Node-RED**: https://nodered.org/docs/
- **Mosquitto**: https://mosquitto.org/documentation/
- **ESPHome**: https://esphome.io/

### Comunidades
- **HA Community**: https://community.home-assistant.io/
- **Node-RED Forum**: https://discourse.nodered.org/
- **Reddit r/homeassistant**: https://reddit.com/r/homeassistant

### Blueprints y Templates
- **HA Blueprints**: https://community.home-assistant.io/c/blueprints-exchange/
- **Node-RED Flows**: https://flows.nodered.org/

---

## Troubleshooting Común

### Home Assistant no inicia
```bash
# Ver logs
docker logs homeassistant

# Verificar config
docker exec homeassistant hass --script check_config
```

### MQTT no conecta
```bash
# Probar broker
mosquitto_sub -h localhost -t "#" -v

# Verificar servicio
sudo systemctl status mosquitto
```

### Node-RED no ve Home Assistant
```
- Verificar token de acceso válido
- URL: http://localhost:8123 (no https)
- Reiniciar Node-RED
```

### Automatización no se ejecuta
```yaml
# Habilitar debug
logger:
  logs:
    homeassistant.components.automation: debug
```

---

## Próximos Pasos

Una vez completado el Módulo 7, continúa con:

1. **Módulo 8**: Proyecto Final
   - Diseño de sistema completo
   - Documentación
   - Despliegue en producción
   - Mantenimiento

2. **Extensiones sugeridas**:
   - Integración con asistentes de voz (Alexa, Google)
   - Monitoreo de energía
   - Sistema de presencia avanzado

---

**Última actualización**: 2026-01-28
**Versión del contenido**: 1.0
