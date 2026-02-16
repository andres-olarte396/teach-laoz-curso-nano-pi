# Construí un sistema de datos IoT completo en un mini-ordenador: 4 lecciones que no esperaba aprender

## 1. Introducción: El Viaje Inesperado de los Datos de Sensores

La idea de recopilar datos de sensores para un proyecto de **"casa inteligente"** es emocionante y parece sencilla al principio. Sin embargo, el verdadero aprendizaje no proviene de las lecturas de temperatura o humedad en sí, sino de los desafíos y descubrimientos sorprendentes que surgen al construir el sistema para manejarlos.

A continuación, comparto las lecciones más contraintuitivas de este proceso.

---

## 💾 Lección 1: Tu base de datos ideal no es una, son dos

La primera revelación fue que intentar forzar una única base de datos para todas las tareas es ineficiente. La estrategia más robusta y de bajo consumo para un dispositivo IoT implica una **arquitectura dual**, utilizando **SQLite** e **InfluxDB** para propósitos completamente diferentes.

### El Cerebro Administrativo: SQLite

**SQLite** funciona como el cerebro administrativo del sistema. Es una base de datos sin servidor contenida en un solo archivo, con un consumo de recursos mínimo. Esto la hace perfecta para operar en ordenadores de placa única (SBC), almacenando datos que no cambian con alta frecuencia, como:

- La configuración del sistema.
- Los logs de eventos.
- Los metadatos de los dispositivos.

### El Motor de Alto Rendimiento: InfluxDB

**InfluxDB**, por otro lado, es el motor de alto rendimiento para los datos de los sensores. Está específicamente optimizada para _series temporales_, lo que significa que maneja la escritura masiva de métricas con marca de tiempo de manera excepcionalmente eficiente. Además, ofrece compresión de datos nativa, típicamente con una relación de **10:1**, y permite configurar políticas de retención automáticas para descartar datos antiguos sin intervención manual.

### Comparativa: División de Responsabilidades

Esta arquitectura dual es poderosa porque permite que cada herramienta se especialice en lo que mejor sabe hacer.

| Dimensión               | SQLite                  | InfluxDB                             |
| :---------------------- | :---------------------- | :----------------------------------- |
| **Tipo**                | Relacional (SQL)        | Time-Series                          |
| **Ideal para**          | Config, logs, metadatos | Métricas IoT, sensores               |
| **Agregaciones**        | Manual (`GROUP BY`)     | Nativo (`mean`, `max`, `derivative`) |
| **Compresión**          | Ninguna                 | Alta (10:1 típico)                   |
| **Retención**           | Manual (`DELETE`)       | Políticas de retención automáticas   |
| **RAM**                 | ~5 MB                   | ~100-500 MB                          |
| **Integración Grafana** | Plugin                  | Nativo                               |

**SQLite** proporciona estabilidad y bajo consumo para los datos estructurales, mientras que **InfluxDB** ofrece la velocidad y eficiencia necesarias para el flujo constante de datos de sensores, creando un sistema general más robusto y optimizado.

---

## 📉 Lección 2: Los datos crudos de tus sensores son prácticamente inútiles

Uno asume que un sensor entrega una lectura limpia y lista para usar, pero la realidad es muy diferente. Los datos crudos de los sensores están llenos de imperfecciones que los hacen poco confiables para la toma de decisiones si no se tratan adecuadamente.

### Los Enemigos de la Precisión

Los problemas más comunes que afectan a los datos de los sensores son:

- **Ruido**: Fluctuaciones aleatorias, a menudo causadas por interferencia electromagnética.
- **Outliers**: Lecturas puntuales completamente erróneas o picos anómalos.
- **Deriva**: Cambios graduales en la precisión del sensor a lo largo del tiempo.
- **Aliasing**: Muestreo insuficiente de la señal.

### La Solución: Procesamiento de Señales

Para obtener información fiable, es fundamental aplicar técnicas de procesamiento de señales. Esto implica usar filtros digitales para "limpiar" la señal antes de almacenarla o visualizarla.

1.  **Filtro de Mediana**: Es ideal para eliminar _outliers_ o picos erróneos, ya que calcula la mediana de una ventana de lecturas, ignorando los valores extremos.
2.  **Filtro de Media Móvil**: Una técnica simple y efectiva para suavizar el ruido general, calculando el promedio de las últimas N muestras.

> La verdadera inteligencia de un sistema IoT no reside solo en su capacidad para medir, sino en su habilidad para discernir la señal real del ruido inherente al mundo físico.

---

## 📊 Lección 3: Un buen dashboard no es un gráfico, es una historia interactiva

Al principio, pensaba que un dashboard era simplemente un conjunto de gráficos de líneas mostrando datos a lo largo del tiempo. Sin embargo, herramientas modernas como **Grafana** han transformado la visualización en algo mucho más potente. Grafana es la plataforma estándar para visualizar series temporales; es gratuita, de código abierto y funciona sorprendentemente bien en ordenadores de placa única.

Los dashboards modernos son mucho más que gráficos estáticos; son herramientas interactivas que cuentan una historia visual sobre los datos.

### Ejemplos de Visualización Avanzada

- 🎨 **El panel Canvas**: Permite crear diagramas visuales completamente personalizados e interactivos. Por ejemplo, se puede dibujar un plano de una casa y colocar métricas de temperatura en tiempo real directamente sobre cada habitación. Esto transforma datos abstractos en un contexto físico inmediato y comprensible.
- 🌍 **El panel Geomap**: Tiene la capacidad de mostrar datos de sensores directamente sobre un mapa geográfico real. Al vincular las métricas a coordenadas de latitud y longitud, se puede visualizar la distribución espacial de los sensores y sus lecturas, lo cual es invaluable para proyectos distribuidos geográficamente.

El objetivo final de una buena visualización no es solo mostrar números, sino **contar una historia clara y comprensible** sobre lo que está sucediendo en el entorno monitoreado.

---

## 💸 Lección 4: Puedes ejecutar una pila de datos profesional en un ordenador de 50 dólares

La lección más sorprendente fue descubrir que no se necesita una infraestructura costosa para construir un sistema de datos robusto y profesional. Toda la pila tecnológica descrita —almacenamiento dual, procesamiento de señales y visualización avanzada— puede ejecutarse de manera eficiente en un ordenador de placa única (SBC) de bajo costo y consumo energético.

### Eficiencia Comprobada

La evidencia que respalda esta afirmación se encuentra en la propia naturaleza de las herramientas elegidas:

- **SQLite** tiene un requisito de memoria documentado de solo **~500KB de RAM**, lo que lo hace insignificante en un SBC moderno.
- **InfluxDB** provee estrategias explícitas para dispositivos con recursos limitados, como agrupar escrituras en lotes para reducir las operaciones de E/S en disco (_disk I/O_) y ajustar la frecuencia de compactación de datos.
- **Grafana** se describe explícitamente como una herramienta que _"corre bien en SBC"_ y su documentación oficial incluye una sección de "Optimización para SBC" en su archivo de configuración.

Esto significa que la capacidad de construir sistemas de datos sofisticados se ha democratizado por completo. Aficionados, estudiantes y pequeñas empresas ahora pueden implementar soluciones de monitoreo y análisis que antes estaban reservadas para corporaciones con grandes presupuestos de TI.

---

## 🚀 Conclusión: Más Allá de los Números

Construir un sistema de datos IoT desde cero es un viaje que enseña mucho más que solo cómo manejar números. Revela verdades fundamentales sobre la arquitectura de software, la naturaleza imperfecta de los datos del mundo real y el poder de la visualización para contar historias.

Al final, la pregunta más importante que surge es:

> **¿Qué historias inesperadas podrían contarte tus propios datos si tuvieras las herramientas adecuadas para escucharlos?**
