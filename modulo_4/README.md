# MÓDULO 4: Networking y Conectividad IoT

**Duración estimada**: 6 horas
**Objetivo**: Implementar comunicación en red para sistemas IoT mediante protocolos modernos (MQTT, HTTP/REST, WebSockets) y configurar servicios de red avanzados (servidor web, WiFi AP, VPN)

---

## Estructura del Módulo

### TEMA 4.1: Protocolos de Comunicación IoT

#### [4.1.1 - Protocolo MQTT](4.1.1-mqtt.md)
**Tiempo**: 35 minutos | **Nivel**: Intermedio

Implementación de MQTT para comunicación Pub/Sub en arquitecturas IoT distribuidas.

- Retained messages y Last Will

- Integración BME280 + MQTT



#### [4.1.2 - HTTP/REST APIs con Flask](4.1.2-rest-api.md)
**Tiempo**: 40 minutos | **Nivel**: Práctico

Creación de APIs REST para exposición de datos de sensores y control de actuadores vía HTTP.
**Conceptos clave**:
- REST vs SOAP (stateless, métodos HTTP)
- Métodos: GET (lectura), POST (creación), PUT (actualización), DELETE
- Flask routing y decoradores (@app.route)
- CORS para acceso desde navegador

**Proyectos**:
- API de sensores virtuales
- API con sensor BME280 real
- Control de GPIO vía POST endpoints
- Dashboard HTML con fetch() API
- Autenticación básica con API keys

**Entregables**:
- API REST completa con endpoints CRUD
- Cliente HTML consumiendo API
- Servicio systemd para producción
- Documentación de endpoints

---

#### [4.1.3 - WebSockets para Comunicación en Tiempo Real](4.1.3-websockets.md)

WebSockets para actualizaciones en tiempo real sin polling, ideal para dashboards y control bidireccional.

**Conceptos clave**:

**Proyectos**:

**Entregables**:
- Autenticación de conexiones
---

### TEMA 4.2: Servicios de Red Avanzados

#### [4.2.1 - Servidor Web Local (Nginx)](4.2.1-nginx.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Nginx como servidor web de bajo consumo, reverse proxy y streaming server para SBC.

**Conceptos clave**:
- Configuración de virtual hosts
- Reverse proxy para Flask/Node.js
- SSL/TLS con certificados autofirmados
- Autenticación básica con htpasswd

**Proyectos**:
- Sitio estático para dashboard
- Reverse proxy Flask API + archivos estáticos
- Streaming de cámara con Motion JPEG
- Múltiples dominios en un solo Nano Pi

**Entregables**:
- Nginx sirviendo dashboard HTML/CSS/JS
---
#### [4.2.2 - Punto de Acceso WiFi (Access Point)](4.2.2-wifi-ap.md)
**Tiempo**: 40 minutos | **Nivel**: Intermedio

Configuración del Nano Pi como punto de acceso WiFi para redes IoT aisladas o configuración inicial sin router.

**Conceptos clave**:
- hostapd (daemon de Access Point)
- dnsmasq (DHCP + DNS server)
- IP forwarding y NAT con iptables
- Captive portal con Nodogsplash
- Dual mode (cliente + AP simultáneo)
- Portal cautivo personalizado

**Entregables**:
- Access Point funcional con rango DHCP configurado
- NAT para compartir conexión
- Portal de bienvenida personalizado
- Script de auto-configuración

---

#### [4.2.3 - VPN y Acceso Remoto Seguro (WireGuard)](4.2.3-vpn.md)
**Tiempo**: 45 minutos | **Nivel**: Avanzado

WireGuard para acceso remoto seguro al Nano Pi y dispositivos LAN desde internet.
- Criptografía de clave pública (par de claves)
- Interfaces virtuales (wg0)
- Split tunnel vs full tunnel

**Proyectos**:
- Servidor WireGuard en Nano Pi
- Clientes Linux, Windows, móvil
- Acceso a LAN completa vía VPN
- QR code para configuración móvil

**Entregables**:
- VPN funcional con 2+ clientes
- Port forwarding configurado en router
- DDNS con DuckDNS
- Monitoreo de clientes conectados

### Estado de Generación de Contenido

  - ✅ 4.1.1 - Protocolo MQTT
  - ✅ 4.1.2 - HTTP/REST APIs con Flask
  - ✅ 4.1.3 - WebSockets para Comunicación en Tiempo Real

- ✅ **Tema 4.2 - Servicios de Red Avanzados**: 100% completo (3/3 subtemas)
  - ✅ 4.2.1 - Servidor Web Local (Nginx)
  - ✅ 4.2.2 - Punto de Acceso WiFi (Access Point)
  - ✅ 4.2.3 - VPN y Acceso Remoto Seguro (WireGuard)

**🎉 MÓDULO 4 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Tablas | Proyectos completos |
|---------|----------|---------------|--------|---------------------|
| 4.1.1 | ~3,200 | 135 | 2 | Dashboard MQTT multi-sensor |
| 4.1.2 | ~3,000 | 140 | 1 | API REST + HTML dashboard |
| 4.1.3 | ~3,400 | 165 | 1 | WebSocket bidireccional |
| 4.2.1 | ~3,300 | 95 | 1 | Nginx reverse proxy + SSL |
| 4.2.2 | ~3,200 | 110 | 0 | Hotspot WiFi + captive portal |
| **Total** | **~19,600** | **770** | **6** | **15** |

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 4.1

Al finalizar el Tema 4.1, debes ser capaz de:

1. **Implementar** sistema MQTT con broker y múltiples clientes
2. **Diseñar** API REST con endpoints CRUD completos
3. **Configurar** WebSocket para actualizaciones en tiempo real
4. **Comparar** MQTT vs REST vs WebSocket (cuándo usar cada uno)
**Evaluación práctica**:
- Sistema IoT con 3 sensores publicando a MQTT
- API REST con autenticación funcional
- Dashboard WebSocket con latencia <500ms
- Explicar ventajas de cada protocolo con ejemplos

---

### Checkpoint del Tema 4.2

Al finalizar el Tema 4.2, debes ser capaz de:

1. **Configurar** Nginx como reverse proxy para múltiples servicios
2. **Crear** punto de acceso WiFi funcional con DHCP
4. **Troubleshooting** de problemas de red (DNS, NAT, firewall)

**Evaluación práctica**:
- Nginx sirviendo dashboard + proxy API en puerto 80/443
- Hotspot WiFi con portal cautivo personalizado
- VPN funcional con acceso a LAN desde internet
- Monitorear tráfico de red con herramientas CLI

---

## Laboratorios Prácticos

### Laboratorio 1: Sistema IoT Completo con MQTT
**Duración**: 3 horas

**Objetivos**:
1. Broker Mosquitto con autenticación
2. 3 sensores (temp, humedad, movimiento) publicando cada 5s
4. Alertas automáticas (email/Telegram) cuando temp >30°C

**Hardware**:
- BME280 (temp/humedad)
- PIR (movimiento)
- Relay (actuador)

**Entregable**: Sistema IoT funcional con persistencia de datos

---

### Laboratorio 2: Dashboard Web Profesional
**Duración**: 4 horas

**Objetivos**:
1. Nginx con HTTPS y autenticación
2. API REST Flask con endpoints completos
3. Frontend con WebSocket en tiempo real
4. Gráficos históricos (24h) con Chart.js
5. Control de 4 relés desde web

**Stack**:
- Nginx (reverse proxy + SSL)
- Flask (backend API)
- SQLite (histórico)

**Entregable**: Dashboard accesible desde internet con VPN

---

### Laboratorio 3: Red IoT Aislada con VPN
**Duración**: 2 horas

**Objetivos**:
1. Nano Pi como Access Point WiFi
2. Dispositivos IoT conectados al AP
3. VPN WireGuard para acceso remoto
4. Dashboard web solo accesible vía VPN
5. Logs de conexiones y tráfico

**Topología**:
```
Internet ← Router ← Nano Pi (VPN + AP) ← Dispositivos IoT
                         ↑
                    Cliente VPN (remoto)
```

**Entregable**: Red IoT aislada accesible solo vía VPN

---

## Arquitecturas de Referencia

### Arquitectura 1: IoT Local (Sin Internet)

```
Sensores → MQTT Broker (Nano Pi) → Dashboard Web (Nginx)
            ↓
        SQLite (histórico)
```

**Ventajas**: No depende de cloud, baja latencia
**Desventajas**: No accesible remotamente (sin VPN)

---

### Arquitectura 2: IoT Híbrido (Local + Cloud)

```
Sensores → Nano Pi → MQTT Local → Dashboard
            ↓
        MQTT Bridge → Cloud MQTT (AWS IoT, HiveMQ)
                          ↓
                    App móvil (global)
```

**Ventajas**: Redundancia, acceso global
**Desventajas**: Dependencia de internet

---

### Arquitectura 3: Edge Computing con VPN

```
Internet ← Router ← Nano Pi (Edge Gateway)
                        ↓
                   VPN WireGuard
                        ↓
            Dispositivos IoT (WiFi AP)
                        ↓
            Procesamiento local (ML, filtrado)
                        ↓
            Solo alertas → Cloud
```

**Ventajas**: Privacidad, bajo uso de ancho de banda
**Desventajas**: Configuración compleja

---

## Recursos Adicionales

### Documentación Técnica
- **MQTT.org**: https://mqtt.org/
- **Flask Documentation**: https://flask.palletsprojects.com/
- **Socket.IO**: https://socket.io/docs/
- **Nginx**: https://nginx.org/en/docs/
- **WireGuard**: https://www.wireguard.com/

### Herramientas de Testing
- **MQTT Explorer** (GUI): http://mqtt-explorer.com/
- **Postman** (API testing): https://www.postman.com/
- **curl** (CLI HTTP client)
- **mqtt-cli** (CLI MQTT client)

### Comunidades
- **r/selfhosted**: https://reddit.com/r/selfhosted
- **Home Assistant Community**: https://community.home-assistant.io/
- **MQTT Community**: https://groups.google.com/g/mqtt

---

## Comparación de Protocolos IoT

| Protocolo | Latencia | Overhead | Bidireccional | Caso de Uso |
|-----------|----------|----------|---------------|-------------|
| **MQTT** | Baja (~50ms) | Bajo | Sí (Pub/Sub) | Sensores múltiples → Dashboard |
| **HTTP/REST** | Media (~100ms) | Alto | No (request/resp) | APIs públicas, CRUD |
| **WebSocket** | Muy baja (~10ms) | Bajo | Sí (full-duplex) | Control en tiempo real |
| **CoAP** | Muy baja | Muy bajo | Sí | Dispositivos ultra low-power |

---

## Troubleshooting Común

### MQTT: Clientes no conectan
```bash
# Verificar broker corriendo
sudo systemctl status mosquitto

# Ver logs
sudo tail -f /var/log/mosquitto/mosquitto.log

# Probar conexión local
mosquitto_sub -h localhost -t '#' -v
```

### REST API: 502 Bad Gateway
```bash
# Flask no está corriendo
sudo systemctl status flask-api

# Puerto incorrecto
sudo netstat -tuln | grep 5000
```

### WebSocket: Desconexiones frecuentes
- Aumentar timeouts en Nginx (proxy_read_timeout)
- Implementar reconnection en cliente JavaScript
- Verificar firewall no bloquee WebSocket upgrade

### Nginx: 403 Forbidden
```bash
# Permisos incorrectos
sudo chmod -R 755 /var/www/html
sudo chown -R www-data:www-data /var/www/html
```

### WiFi AP: Clientes conectan pero sin internet
```bash
# Verificar IP forwarding
cat /proc/sys/net/ipv4/ip_forward  # debe ser 1

# Verificar NAT
sudo iptables -t nat -L -v -n
```

### VPN: Handshake no completa
```bash
# Verificar port forwarding en router
# Verificar firewall
sudo ufw allow 51820/udp

# Ver logs WireGuard
sudo journalctl -u wg-quick@wg0 -f
```

---

## Próximos Pasos

Una vez completado el Módulo 4, continúa con:

1. **Módulo 5**: Adquisición y Procesamiento de Datos
   - Bases de datos ligeras (SQLite, InfluxDB)
   - Time-series data y agregaciones
   - Procesamiento de señales (filtrado digital)
   - Visualización con Grafana

2. **Módulo 6**: Visión Artificial y Sensores Avanzados
   - OpenCV en ARM
   - Cámaras CSI/USB
   - Detección de objetos
   - OCR y reconocimiento facial

3. **Proyecto Integrador Final**:
   - Sistema IoT completo multi-capa
   - Sensores (Módulo 3) + Networking (Módulo 4) + DB (Módulo 5)
   - Dashboard profesional con históricos
   - Acceso remoto seguro vía VPN
   - Alertas automáticas

---

**Última actualización**: 2026-01-28
**Versión del contenido**: 1.0
**Próxima revisión**: Post-primera cohorte
