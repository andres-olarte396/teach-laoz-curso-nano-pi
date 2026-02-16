# MÓDULO 5: Adquisición y Procesamiento de Datos

**Duración estimada**: 5 horas
**Objetivo**: Implementar sistemas completos de almacenamiento, procesamiento y visualización de datos de sensores IoT

---

## Estructura del Módulo

### TEMA 5.1: Almacenamiento de Datos

#### [5.1.1 - SQLite: Base de Datos Embebida](5.1.1-sqlite.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Base de datos relacional ligera sin servidor, ideal para almacenamiento local en SBC.

**Conceptos clave**:

**Proyectos**:

**Entregables**:


#### [5.1.2 - InfluxDB: Time-Series Database](5.1.2-influxdb.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Base de datos especializada en series temporales con compresión nativa y retención automática.
**Proyectos**:
- Logger de sensores con InfluxDB
- Consultas de agregación temporal
- Multi-bucket con diferentes retenciones
- API REST con InfluxDB

**Entregables**:
- InfluxDB configurado con buckets apropiados
- Logger continuo escribiendo datos
- Consultas Flux para estadísticas

---

### TEMA 5.2: Procesamiento de Datos

#### [5.2.1 - Procesamiento Digital de Señales](5.2.1-procesamiento-senales.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio-Avanzado

Técnicas de filtrado y procesamiento para obtener datos limpios de sensores ruidosos.

**Conceptos clave**:
- Tipos de ruido (gaussiano, outliers, deriva)
- Filtro de media móvil
- Filtro exponencial (EMA)
- Filtro de mediana (eliminar outliers)
- Filtro de Kalman (predicción + corrección)
- Filtro Butterworth (paso bajo)

**Proyectos**:
- Clase unificada de filtros
- Pipeline de procesamiento
- Logger con filtrado integrado
- Comparación de filtros

**Entregables**:
- Librería de filtros reutilizable
- Pipeline configurables para diferentes sensores
- Documentación de cuándo usar cada filtro

---

#### [5.2.2 - Análisis Estadístico de Datos](5.2.2-analisis-datos.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Análisis estadístico para extraer información útil y detectar anomalías.

**Conceptos clave**:
- Estadísticas descriptivas (media, std, percentiles)
- Detección de anomalías (Z-score, IQR)
- Análisis de tendencias (regresión lineal)
- Correlación entre sensores
- Detección de periodicidad (FFT)

**Proyectos**:
- Sistema de detección de anomalías
- Analizador de tendencias
- Generador de reportes estadísticos
- Integración con SQLite/InfluxDB

**Entregables**:
- Sistema de alertas por anomalías
- Reporte estadístico automático
- Análisis de correlación multi-sensor

---

### TEMA 5.3: Visualización de Datos

#### [5.3.1 - Visualización con Grafana](5.3.1-grafana.md)
**Tiempo**: 45 minutos | **Nivel**: Intermedio

Plataforma de visualización profesional para métricas y series temporales.

**Conceptos clave**:
- Instalación y configuración en SBC
- Conexión con InfluxDB (Flux queries)
- Paneles: Time series, Gauge, Stat, Table
- Variables de dashboard
- Sistema de alertas integrado

**Proyectos**:
- Dashboard de casa inteligente
- Panel de múltiples sensores
- Alertas por temperatura/humedad
- Nginx reverse proxy para Grafana

**Entregables**:
- Grafana funcional conectado a InfluxDB
- Dashboard completo de sensores
- Alertas configuradas con notificaciones

---

#### [5.3.2 - Dashboards Avanzados](5.3.2-dashboards-avanzados.md)
**Tiempo**: 40 minutos | **Nivel**: Avanzado

Técnicas avanzadas para dashboards profesionales y personalización.

**Conceptos clave**:
- Transformaciones de datos (join, cálculos)
- Paneles HTML/CSS personalizados
- Canvas para diagramas visuales
- Geomap para ubicaciones
- Modo kiosk y embedding
- API de Grafana

**Proyectos**:
- Dashboard con tabs y navegación
- Panel de estado personalizado
- Integración con Home Assistant
- Backup automático de dashboards

**Entregables**:
- Dashboard estilo producción
- Sistema de backup de configuración
- Documentación de mejores prácticas

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 5.1 - Almacenamiento de Datos**: 100% completo (2/2 subtemas)
  - ✅ 5.1.1 - SQLite
  - ✅ 5.1.2 - InfluxDB

- ✅ **Tema 5.2 - Procesamiento de Datos**: 100% completo (2/2 subtemas)
  - ✅ 5.2.1 - Procesamiento Digital de Señales
  - ✅ 5.2.2 - Análisis Estadístico

- ✅ **Tema 5.3 - Visualización de Datos**: 100% completo (2/2 subtemas)
  - ✅ 5.3.1 - Grafana
  - ✅ 5.3.2 - Dashboards Avanzados

**🎉 MÓDULO 5 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Tablas | Proyectos |
|---------|----------|---------------|--------|-----------|
| 5.1.1 SQLite | ~3,200 | 180 | 0 | Logger, API, Mantenimiento |
| 5.1.2 InfluxDB | ~3,400 | 195 | 1 | Logger, Queries, Retención |
| 5.2.1 Procesamiento | ~3,500 | 220 | 0 | Filtros, Pipeline |
| 5.2.2 Análisis | ~3,200 | 185 | 0 | Anomalías, Tendencias |
| 5.3.1 Grafana | ~3,100 | 145 | 0 | Dashboard, Alertas |
| 5.3.2 Dashboards | ~3,000 | 120 | 0 | Canvas, Kiosk, API |
| **Total** | **~19,400** | **1,045** | **1** | **18** |

---

## Arquitectura del Sistema de Datos

```
┌─────────────────────────────────────────────────────────────┐
│                      SENSORES                               │
│  BME280 │ DHT22 │ MCP3008 │ GPS │ Cámara                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              PROCESAMIENTO (Nano Pi)                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Filtrado   │→ │  Análisis    │→ │  Alertas     │      │
│  │ (EMA, Kalman)│  │ (Anomalías)  │  │ (Threshold)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              ALMACENAMIENTO                                 │
│  ┌──────────────┐           ┌──────────────┐               │
│  │   SQLite     │           │  InfluxDB    │               │
│  │ (Config,Logs)│           │ (Time-series)│               │
│  └──────────────┘           └──────────────┘               │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              VISUALIZACIÓN                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Grafana    │  │  API REST    │  │  WebSocket   │      │
│  │ (Dashboards) │  │   (JSON)     │  │ (Real-time)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 5.1

Al finalizar el Tema 5.1, debes ser capaz de:

1. **Diseñar** esquema de base de datos para sensores IoT
2. **Implementar** CRUD operations en SQLite y escrituras en InfluxDB
3. **Configurar** políticas de retención apropiadas
4. **Optimizar** queries para rendimiento en SBC

**Evaluación práctica**:
- Sistema con SQLite para config + InfluxDB para métricas
- Logger que escribe a ambas bases de datos
- Consultas que retornan estadísticas horarias/diarias

---

### Checkpoint del Tema 5.2

Al finalizar el Tema 5.2, debes ser capaz de:

1. **Seleccionar** filtro apropiado según tipo de ruido
2. **Implementar** pipeline de procesamiento configurable
3. **Detectar** anomalías usando múltiples métodos
4. **Analizar** tendencias y correlaciones

**Evaluación práctica**:
- Pipeline que filtra datos de 3 sensores diferentes
- Sistema de alertas por anomalías (Z-score + IQR)
- Reporte automático con estadísticas del día

---

### Checkpoint del Tema 5.3

Al finalizar el Tema 5.3, debes ser capaz de:

1. **Configurar** Grafana conectado a InfluxDB
2. **Crear** dashboards con múltiples tipos de paneles
3. **Configurar** alertas con notificaciones
4. **Optimizar** rendimiento para SBC

**Evaluación práctica**:
- Dashboard completo de casa inteligente
- Alertas funcionando con Telegram/Email
- Dashboard accesible vía Nginx con HTTPS

---

## Laboratorios Prácticos

### Laboratorio 1: Sistema de Monitoreo Completo
**Duración**: 4 horas

**Arquitectura**:
```
3 sensores → Filtrado → InfluxDB → Grafana Dashboard
                ↓
            Anomalías → Alertas → Telegram
```

**Entregables**:
- Logger multi-sensor con filtrado
- InfluxDB con retención 30 días
- Dashboard Grafana con 6+ paneles
- Alertas funcionando

---

### Laboratorio 2: Sistema de Análisis Predictivo
**Duración**: 3 horas

**Objetivos**:
- Detectar tendencias a largo plazo
- Predecir valores futuros (regresión)
- Identificar patrones estacionales
- Generar reportes automáticos

**Entregables**:
- Análisis de 7 días de datos históricos
- Predicción de próximas 24 horas
- Reporte PDF con estadísticas y gráficos

---

## Comparación de Bases de Datos

| Característica | SQLite | InfluxDB |
|----------------|--------|----------|
| **Tipo** | Relacional | Time-series |
| **Ideal para** | Config, logs, metadata | Métricas, sensores |
| **RAM** | ~5 MB | ~100-500 MB |
| **Compresión** | No | Sí (10:1) |
| **Retención** | Manual | Automática |
| **Agregaciones** | SQL manual | Nativo (mean, max) |
| **Grafana** | Plugin | Nativo |

---

## Stack Recomendado para IoT

```
Producción:
- SQLite: Configuración, usuarios, logs de eventos
- InfluxDB: Todas las métricas de sensores
- Grafana: Dashboards y alertas
- Nginx: Reverse proxy con SSL

Desarrollo/Testing:
- SQLite: Todo (más simple)
- Matplotlib: Gráficos rápidos
- Flask: API simple
```

---

## Troubleshooting Común

### SQLite: "database is locked"
```python
# Solución: Aumentar timeout
conn = sqlite3.connect('db.sqlite', timeout=30)
# O usar WAL mode
conn.execute("PRAGMA journal_mode=WAL")
```

### InfluxDB: Alto uso de memoria
```toml
# /etc/influxdb/config.toml
[storage]
  cache-max-memory-size = "256mb"
```

### Grafana: Queries lentas
```flux
# Siempre usar aggregateWindow para reducir puntos
|> aggregateWindow(every: 5m, fn: mean)
```

### Filtros: Señal muy suavizada
```python
# Reducir ventana o aumentar alpha
filtro = FiltroExponencial(alpha=0.5)  # Más reactivo
```

---

## Recursos Adicionales

### Documentación Oficial
- **SQLite**: https://www.sqlite.org/docs.html
- **InfluxDB**: https://docs.influxdata.com/
- **Grafana**: https://grafana.com/docs/
- **NumPy/SciPy**: https://numpy.org/doc/

### Herramientas
- **DB Browser for SQLite**: https://sqlitebrowser.org/
- **InfluxDB CLI**: `influx` command
- **Grafana Explore**: Probar queries interactivamente

---

## Próximos Pasos

Una vez completado el Módulo 5, continúa con:

1. **Módulo 6**: Visión Artificial y Multimedia
   - OpenCV en ARM
   - Streaming de video
   - Detección de objetos
   - Procesamiento de imágenes

2. **Proyecto Integrador**:
   - Sistema IoT completo
   - Sensores + Almacenamiento + Visualización
   - Dashboard profesional con alertas
   - Acceso remoto seguro

---

**Última actualización**: 2026-01-28
**Versión del contenido**: 1.0
