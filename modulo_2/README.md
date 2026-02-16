# MÓDULO 2: Sistema Operativo Linux Embebido

**Duración estimada**: 6 horas
**Objetivo**: Instalar, configurar y optimizar distribuciones Linux para Nano Pi, implementando seguridad básica y estrategias de mantenimiento

---

## Estructura del Módulo

### TEMA 2.1: Distribuciones para Nano Pi

#### [2.1.1 - Distribuciones Linux](2.1.1-distribuciones-linux.md)
**Tiempo**: 30 minutos | **Nivel**: Básico/Intermedio

Comparación sistemática de FriendlyCore, Armbian y Ubuntu Core evaluando soporte de hardware, consumo de recursos, ecosistema de software y frecuencia de actualizaciones.

**Conceptos clave**:
- Criterios de evaluación de distribuciones
- FriendlyCore (oficial FriendlyELEC)
- Armbian (comunidad, 150+ boards)
- Ubuntu Core (IoT transaccional)
- Casos de uso por tipo de proyecto

**Herramientas**:
- Benchmark de recursos (RAM, servicios, boot time)
- Matriz de decisión por caso de uso

**Entregables**:
- Selección fundamentada de distro para proyecto personal
- Tabla comparativa de recursos consumidos

---

#### [2.1.2 - Instalación y Primer Arranque](2.1.2-instalacion-arranque.md)
**Tiempo**: 40 minutos | **Nivel**: Práctico/Intermedio

Proceso completo desde flashear imagen hasta verificación post-boot, incluyendo troubleshooting de problemas comunes y configuraciones iniciales críticas.

**Conceptos clave**:
- Descarga y verificación de integridad (SHA256)
- Flasheo con balenaEtcher y dd
- Secuencia de boot y diagnóstico de LEDs
- Primer login y cambio de passwords
- Expansión de filesystem
- Verificación de hardware funcional

**Herramientas**:
- balenaEtcher, dd, nmap
- Script verify-boot.sh automatizado

**Entregables**:
- Sistema funcional con hardware verificado
- Backup de imagen post-configuración

---

#### [2.1.3 - Configuración de Red](2.1.3-configuracion-red.md)
**Tiempo**: 35 minutos | **Nivel**: Práctico/Intermedio

Configuración de Ethernet y WiFi con IP estática o DHCP, mDNS para resolución de nombres, y setup dual-stack con failover automático.

**Conceptos clave**:
- DHCP vs IP estática (cuándo usar cada una)
- Reserva DHCP en router
- Netplan vs NetworkManager
- Configuración de WiFi con wpa_supplicant
- mDNS con Avahi (hostname.local)
- Dual stack Ethernet + WiFi con métricas de ruta

**Herramientas**:
- netplan, nmcli, nmtui
- Avahi, wpa_passphrase
- Scripts de configuración automatizada

**Entregables**:
- Red configurada con IP predecible
- Acceso vía mDNS funcional
- Failover Ethernet→WiFi probado

---

### TEMA 2.2: Optimización del Sistema

#### [2.2.1 - Gestión de Servicios con systemd](2.2.1-systemd.md)
**Tiempo**: 35 minutos | **Nivel**: Intermedio

Control de servicios del sistema, creación de unit files personalizados, análisis de boot time y optimización de recursos mediante desactivación de servicios innecesarios.

**Conceptos clave**:
- Comandos esenciales de systemctl
- Unit files (.service) y sus parámetros
- Restart automático de servicios críticos
- systemd-analyze para boot profiling
- Servicios seguros para desactivar en IoT

**Herramientas**:
- systemctl, journalctl
- systemd-analyze (blame, critical-chain, plot)

**Entregables**:
- Servicio custom funcional con auto-restart
- 50-80 MB RAM liberada (NEO 512 MB)

---

#### [2.2.2 - Overclocking y Undervolting](2.2.2-overclocking.md)
**Tiempo**: 25 minutos | **Nivel**: Avanzado

Ajuste de frecuencias de CPU y voltajes para optimizar rendimiento o reducir consumo energético, configuración de CPU governors y stress testing.

**Conceptos clave**:
- CPU frequency governors (performance, powersave, ondemand)
- Overclocking seguro (+14-28% en H3)
- Undervolting para proyectos con batería
- Device tree overlays
- Thermal throttling

**Herramientas**:
- armbian-config, cpufreq utils
- stress, sysbench
- Scripts de monitoreo térmico

**Entregables**:
- Benchmark stock vs OC
- Configuración optimizada para caso de uso
- 24h stress test exitoso

---

#### [2.2.3 - Sistemas de Archivos y Optimización I/O](2.2.3-filesystem-io.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio/Avanzado

Optimización de ext4 con mount options, migración a F2FS, OverlayFS para read-only root, y estrategias para maximizar vida útil de almacenamiento flash.

**Conceptos clave**:
- Mount options (noatime, nodiratime, commit)
- Desactivación de swap en microSD
- tmpfs para directorios temporales
- F2FS (Flash-Friendly File System)
- OverlayFS para sistemas inmutables
- Cálculo de vida útil de SD/eMMC

**Herramientas**:
- fio, iostat, iotop
- fstab, f2fs-tools
- Scripts de flush periódico

**Entregables**:
- Filesystem optimizado (3-5× vida útil SD)
- Benchmark de I/O (IOPS)
- tmpfs logging implementado

---

### TEMA 2.3: Seguridad Básica

#### [2.3.1 - Hardening SSH y Firewall](2.3.1-ssh-firewall.md)
**Tiempo**: 30 minutos | **Nivel**: Intermedio

Configuración segura de SSH (key authentication, puerto custom, fail2ban) y firewall UFW para proteger servicios expuestos.

**Conceptos clave**:
- Cambio de puerto SSH default
- Desactivación de root login
- Autenticación por llave SSH (ed25519)
- Fail2Ban (protección contra brute-force)
- UFW (Uncomplicated Firewall)
- Reglas de firewall por default deny

**Herramientas**:
- ssh-keygen, ssh-copy-id
- fail2ban
- ufw, nmap

**Entregables**:
- SSH hardened (solo key auth)
- Firewall activo con reglas restrictivas
- Fail2Ban bloqueando ataques

---

#### [2.3.2 - Actualizaciones Automáticas y Backups](2.3.2-updates-backups.md)
**Tiempo**: 25 minutos | **Nivel**: Intermedio

Estrategias de actualización automática (unattended-upgrades), backups completos y selectivos, y restauración de desastres.

**Conceptos clave**:
- unattended-upgrades (security updates)
- Scripts custom de actualización
- Backup completo de SD (dd)
- Backup de configuraciones (rsync)
- Backup a cloud (rclone)
- Estrategias de rotación de backups

**Herramientas**:
- unattended-upgrades
- dd, rsync, rclone
- tar, gzip

**Entregables**:
- Updates de seguridad automáticos
- Backup semanal automatizado
- Test de restauración exitoso

---

## Progreso del Módulo

### Estado de Generación de Contenido

- ✅ **Tema 2.1 - Distribuciones para Nano Pi**: 100% completo (3/3 subtemas)
  - ✅ 2.1.1 - Distribuciones Linux
  - ✅ 2.1.2 - Instalación y Primer Arranque
  - ✅ 2.1.3 - Configuración de Red

- ✅ **Tema 2.2 - Optimización del Sistema**: 100% completo (3/3 subtemas)
  - ✅ 2.2.1 - Gestión de Servicios con systemd
  - ✅ 2.2.2 - Overclocking y Undervolting
  - ✅ 2.2.3 - Sistemas de Archivos y Optimización I/O

- ✅ **Tema 2.3 - Seguridad Básica**: 100% completo (2/2 subtemas)
  - ✅ 2.3.1 - Hardening SSH y Firewall
  - ✅ 2.3.2 - Actualizaciones Automáticas y Backups

**🎉 MÓDULO 2 COMPLETADO AL 100%**

### Métricas del Contenido Generado

| Subtema | Palabras | Líneas código | Tablas | Ejemplos prácticos |
|---------|----------|---------------|--------|-------------------|
| 2.1.1 | ~6,000 | 40 | 8 | 6 comparativas + script |
| 2.1.2 | ~6,500 | 60 | 5 | 8 procedimientos |
| 2.1.3 | ~4,800 | 75 | 4 | 7 configuraciones |
| 2.2.1 | ~3,500 | 45 | 1 | 4 servicios custom |
| 2.2.2 | ~3,200 | 30 | 3 | 5 configs OC/UV |
| 2.2.3 | ~4,200 | 50 | 4 | 6 optimizaciones |
| 2.3.1 | ~4,000 | 55 | 2 | 7 hardening steps |
| 2.3.2 | ~3,600 | 50 | 1 | 6 estrategias backup |
| **Total** | **~35,800** | **405** | **28** | **49** |

---

## Evaluaciones y Checkpoints

### Checkpoint del Tema 2.1

Al finalizar el Tema 2.1, debes ser capaz de:

1. **Comparar** distribuciones Linux usando criterios objetivos (RAM, soporte HW, updates)
2. **Instalar** una distribución correctamente verificando integridad de imagen
3. **Configurar** red (Ethernet/WiFi) con IP predecible y mDNS funcional
4. **Troubleshooting** de problemas de boot y conectividad

**Evaluación formativa**:
- ¿Cuándo elegirías FriendlyCore sobre Armbian?
- ¿Qué diferencia hay entre IP estática y reserva DHCP?
- ¿Cómo verificarías que una imagen descargada no está corrupta?
- ¿Qué ventaja tiene mDNS sobre IP fija?

---

### Checkpoint del Tema 2.2

Al finalizar el Tema 2.2, debes ser capaz de:

1. **Crear** servicios systemd personalizados con auto-restart
2. **Optimizar** boot time desactivando servicios innecesarios
3. **Configurar** overclocking/undervolting según caso de uso
4. **Extender** vida útil de almacenamiento flash con mount options y tmpfs

**Evaluación práctica**:
- Crea un servicio que reinicie automáticamente si falla
- Libera ≥50 MB RAM desactivando servicios
- Configura filesystem con noatime y tmpfs logging
- Explica cuándo usarías F2FS en lugar de ext4

---

### Checkpoint del Tema 2.3

Al finalizar el Tema 2.3, debes ser capaz de:

1. **Hardening** de SSH con key authentication y fail2ban
2. **Configurar** firewall restrictivo (default deny + whitelist)
3. **Implementar** actualizaciones automáticas de seguridad
4. **Diseñar** estrategia de backup con rotación y off-site storage

**Evaluación de seguridad**:
- ¿Por qué desactivar password authentication SSH?
- ¿Qué puerto(s) debe permitir UFW para servidor web HTTPS?
- ¿Con qué frecuencia deberías actualizar backups en producción?
- ¿Cómo restaurarías sistema si SD falla completamente?

---

## Recursos Adicionales

### Documentación oficial
- **Armbian Docs**: https://docs.armbian.com/
- **FriendlyELEC Wiki**: https://wiki.friendlyelec.com/
- **systemd Documentation**: https://www.freedesktop.org/software/systemd/man/
- **UFW Documentation**: https://help.ubuntu.com/community/UFW

### Herramientas recomendadas
- **balenaEtcher**: https://www.balena.io/etcher/
- **Fail2Ban Wiki**: https://www.fail2ban.org/
- **rclone**: https://rclone.org/

### Comunidades
- **Armbian Forum**: https://forum.armbian.com/
- **r/linuxadmin**: https://reddit.com/r/linuxadmin
- **r/selfhosted**: https://reddit.com/r/selfhosted (backups, updates)

---

## Laboratorios Prácticos

### Laboratorio 1: Setup Completo
**Duración**: 2 horas
**Objetivo**: Desde SD vacía hasta sistema hardened y optimizado

Pasos:
1. Flashear Armbian Minimal
2. Configurar IP estática + mDNS
3. Crear servicio custom de monitoreo
4. Hardening SSH + UFW
5. Configurar backups automáticos

**Entregable**: Sistema listo para producción

---

### Laboratorio 2: Disaster Recovery
**Duración**: 1 hora
**Objetivo**: Simular falla de SD y recuperar

Pasos:
1. Crear backup completo (dd)
2. "Romper" sistema (borrar archivos críticos)
3. Intentar boot (debe fallar)
4. Restaurar desde backup
5. Verificar funcionamiento

**Entregable**: Procedimiento documentado de recuperación

---

### Laboratorio 3: Optimización Extrema
**Duración**: 1.5 horas
**Objetivo**: Maximizar RAM libre y vida de SD

Pasos:
1. Baseline: medir RAM y writes/sec
2. Desactivar servicios innecesarios
3. Configurar tmpfs logging
4. Mount options optimizadas
5. Re-medir y calcular mejora

**Entregable**: >150 MB RAM libre en NEO (512 MB), <5 writes/sec

---

## Próximos Pasos

Una vez completado el Módulo 2, continúa con:

1. **Módulo 3**: Programación de GPIO y Periféricos
   - Control de hardware externo
   - Sensores I2C (BME280, MPU6050)
   - Comunicación SPI y UART
   - PWM para servos y motores

2. **Módulo 4**: Networking y Conectividad IoT
   - Protocolos MQTT, HTTP/REST
   - WebSockets para tiempo real
   - VPN y acceso remoto

3. **Proyecto Integrador 1**: Sistema de monitoreo completo
   - Sensores + almacenamiento + visualización
   - Integra Módulos 1, 2 y 3

---

**Última actualización**: 2026-01-27
**Versión del contenido**: 1.0
**Próxima revisión**: Post-primera cohorte
