# Sismógrafo IoT

Sistema de monitoreo sísmico con alertas en tiempo real, basado en ESP32 y Raspberry Pi, con un dashboard web.

![Dashboard del Sismógrafo IoT]
<img width="1187" height="737" alt="image" src="https://github.com/user-attachments/assets/8f157cdb-5755-48ae-9625-a323f88fe09f" />


## Descripción

Un ESP32 con un acelerómetro MPU-6050 mide las vibraciones, las clasifica en tres niveles de severidad y activa alarmas locales (LED, buzzer y pantalla OLED). Los datos viajan por MQTT a una Raspberry Pi, que los guarda en PostgreSQL y los muestra en un dashboard web. Desde el dashboard se ven las lecturas en tiempo real, se revisa el historial de eventos, se confirman las alarmas y se ajustan los umbrales del dispositivo a distancia. También tiene un modo demo que simula sismos sin necesidad de la placa.

Proyecto académico desarrollado en equipo por el Grupo N°5.

## Mi contribución

Desarrollé el dashboard web, tanto el frontend como el backend:

- **Frontend** (`frontend/`): la interfaz en HTML, CSS y JavaScript sin frameworks, con el inicio de sesión, el sismograma en vivo, el historial, el estado del dispositivo y los controles remotos.
- **Backend** (`api_server.py`, `seguridad.py`, `exportar.py`): la API REST con autenticación JWT, la consulta a PostgreSQL, el envío de comandos al ESP32 por MQTT y la exportación a CSV.

<img width="1025" height="645" alt="image" src="https://github.com/user-attachments/assets/60a8af88-884a-49b1-b602-ed9879b7934d" />


## Tecnologías

- **Dispositivo:** ESP32, MicroPython, MPU-6050, OLED SSD1306
- **Mensajería:** MQTT (Mosquitto)
- **Backend:** Python 3, PostgreSQL, JWT, PBKDF2
- **Frontend:** HTML, CSS, JavaScript
- **Infraestructura:** Raspberry Pi, Apache (proxy inverso), systemd

## Arquitectura

```
ESP32 + sensor  --MQTT-->  Raspberry Pi: Mosquitto -> receptor -> PostgreSQL
                                                                     |
Navegador  ---->  Apache  ---->  API (Python)  <---------------------+
```

## Documentación

La instalación, la API, el protocolo MQTT, el hardware y las pruebas están en [docs/TECNICO.md](docs/TECNICO.md).

## Licencia

MIT. Consulta el archivo [LICENSE](LICENSE).
