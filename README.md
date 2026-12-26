# Sismógrafo IoT

Sistema de monitoreo sísmico con alertas en tiempo real, basado en ESP32 y Raspberry Pi, con un dashboard web.

El dispositivo ESP32 mide la aceleración con un sensor MPU-6050, procesa la señal en ventanas de un segundo y clasifica la vibración en niveles de severidad. Cuando detecta un evento, activa alarmas locales (LED RGB, buzzer y pantalla OLED) y publica los datos por MQTT. Una Raspberry Pi recibe los mensajes, los guarda en PostgreSQL y los ofrece mediante una API autenticada a un dashboard web, donde se pueden ver las lecturas, revisar el historial de eventos, confirmar alarmas y ajustar los umbrales del dispositivo a distancia.

---

## Contenido

- [Arquitectura](#arquitectura)
- [Funcionalidades](#funcionalidades)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Hardware](#hardware)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [API](#api)
- [Protocolo MQTT](#protocolo-mqtt)
- [Pruebas](#pruebas)
- [Seguridad](#seguridad)
- [Documentación](#documentación)

---

## Arquitectura

```
+-------------------------+          MQTT (QoS 0/1)         +-----------------------------+
|        ESP32            | ------------------------------> |     Raspberry Pi            |
|  MPU-6050 (I2C)         |   lecturas, eventos, alarmas,   |                             |
|  Procesamiento 50 Hz    |   telemetría, estado, ACKs      |  Mosquitto (broker)         |
|  Gestión de alarmas     | <------------------------------ |        |                    |
|  OLED / LED RGB / buzzer|        comandos remotos         |  receptor_mqtt.py           |
+-------------------------+                                 |        |                    |
                                                            |  PostgreSQL                 |
                                                            |        |                    |
+-------------------------+     HTTPS / HTTP               |  api_server.py              |
|  Navegador (dashboard)  | ------------------------------> |  (127.0.0.1:8765)           |
|  HTML / CSS / JS        |   Apache /sismografo/  (proxy)  |        ^                    |
+-------------------------+                                 |  Apache (reverse proxy)     |
                                                            +-----------------------------+
```

El navegador nunca recibe las credenciales de PostgreSQL ni de MQTT. Toda la comunicación con la base de datos y con el broker pasa por la API, que solo escucha en la interfaz local y se publica a través de Apache.

## Funcionalidades

**Dispositivo (ESP32)**

- Adquisición de aceleración en tres ejes a 50 Hz con calibración automática en reposo.
- Filtrado de la señal (eliminación de la gravedad y reducción de ruido).
- Cálculo por ventana de 1 s de la intensidad pico y el valor RMS.
- Detección de eventos con duración mínima e histéresis, de modo que los golpes aislados no disparan alarmas.
- Tres niveles de severidad: aviso (leve), alerta (moderado) y crítico (fuerte).
- Modo noche: los eventos leves y moderados se registran sin alarma sonora.
- Enfriamiento entre alarmas y escalamiento automático si nadie confirma la alarma.
- Confirmación de la alarma con un botón físico o desde el dashboard.
- Pantalla OLED con la intensidad, el estado de la alarma, el modo y el indicador de Wi-Fi.
- Almacenamiento local de los mensajes pendientes, que se reenvían al recuperar la conexión.
- Escenarios simulados (reposo, golpe, leve, moderada, fuerte) que usan la misma interfaz que el sensor real.

**Servidor (Raspberry Pi)**

- Recepción de los mensajes MQTT y almacenamiento en PostgreSQL, descartando los mensajes duplicados.
- API REST con autenticación por token JWT.
- Envío de comandos al dispositivo: confirmar alarma, calibrar y cambiar la configuración.
- Exportación del historial a CSV, en la zona horaria `America/Panama`.
- Servicios systemd para el arranque automático.

**Dashboard web**

- Inicio de sesión de usuarios.
- Lecturas en tiempo real e intensidad actual.
- Historial de eventos y alarmas.
- Estado del dispositivo y su telemetría (memoria libre, RSSI, tiempo de actividad, mensajes pendientes).
- Ajuste remoto de los umbrales, la duración mínima y el modo noche.

## Tecnologías utilizadas

| Capa | Tecnología |
|---|---|
| Firmware | MicroPython sobre ESP32 |
| Mensajería | MQTT con el broker Eclipse Mosquitto |
| Backend | Python 3 (biblioteca estándar `http.server`, `paho-mqtt`, `psycopg2`) |
| Base de datos | PostgreSQL |
| Servidor web | Apache HTTP Server como proxy inverso |
| Frontend | HTML5, CSS3 y JavaScript sin frameworks |
| Autenticación | JWT (HS256) y contraseñas con PBKDF2-SHA256 |
| Despliegue | systemd y scripts Bash en Raspberry Pi OS |
| Herramientas | DBeaver (administración de la base de datos), ReportLab (documentación en PDF), PySerial (pruebas con la placa por USB) |

## Hardware

| Componente | Uso | Conexión en el ESP32 |
|---|---|---|
| ESP32 | Microcontrolador con Wi-Fi | — |
| MPU-6050 | Acelerómetro de tres ejes | I2C: SDA GPIO 32, SCL GPIO 33 |
| OLED SSD1306 128x64 | Pantalla de estado | I2C: SDA GPIO 21, SCL GPIO 22 |
| LED RGB | Indicador visual del nivel de alerta | PWM (pines configurables en `main.py`) |
| Buzzer | Alarma sonora | GPIO 15 |
| Pulsador | Confirmación de la alarma | GPIO 14 (pull-up) |
| Raspberry Pi | Broker, base de datos, API y servidor web | Red Wi-Fi local |

## Estructura del repositorio

```
.
├── esp32_firmware/           Firmware MicroPython del ESP32
│   ├── main.py               Bucle principal: sensor, alarmas, salidas y MQTT
│   ├── sensor.py             Lectura y calibración del MPU-6050
│   ├── procesamiento.py      Ventanas de 1 s: pico y RMS
│   ├── alarmas.py            Máquina de estados de eventos y alarmas
│   ├── pantalla.py           Driver y vista de la pantalla OLED
│   ├── red.py, wifi_modulo.py  Conexión Wi-Fi y MQTT
│   ├── escenarios.py         Vibraciones simuladas
│   └── config.example.py     Plantilla de configuración
├── receptor_mqtt.py          Suscriptor MQTT que guarda en PostgreSQL
├── api_server.py             API HTTP del dashboard
├── integracion_esp32.py      Validación de mensajes y comandos del ESP32
├── almacenamiento.py         Persistencia de lecturas, eventos y alarmas
├── database.py               Conexión a PostgreSQL
├── seguridad.py              Hash de contraseñas y tokens JWT
├── exportar.py               Exportación a CSV
├── pruebas.py                Pruebas básicas
├── frontend/                 Dashboard web
├── migrations/               Esquema SQL de PostgreSQL
├── deploy/                   Unidades systemd y configuración de Apache
├── scripts/                  Instalación, despliegue, verificación y pruebas
├── documentacion/            Contrato MQTT e integración ESP32 - Raspberry Pi
├── docs/                     Informe del proyecto y presentación
├── .env.postgresql.example   Plantilla de variables de la base de datos
└── requirements.txt          Dependencias de Python
```

## Requisitos

**Raspberry Pi**

- Raspberry Pi OS (o Debian / Ubuntu)
- Python 3.9 o superior
- PostgreSQL 13 o superior
- Mosquitto
- Apache 2 con los módulos `proxy` y `proxy_http`

**ESP32**

- Firmware MicroPython reciente
- Una herramienta para copiar archivos a la placa, como Thonny, `mpremote` o `ampy`

## Instalación

> Los scripts de `scripts/` y las unidades de `deploy/` usan la ruta `/home/tanjiro1/sismografo`. Si instalas el proyecto en otra ruta o con otro usuario, cámbiala en esos archivos antes de ejecutarlos.

### 1. Clonar el repositorio en la Raspberry Pi

```bash
git clone https://github.com/cdavau/sismografo-iot.git ~/sismografo
cd ~/sismografo
```

### 2. Instalar las dependencias

```bash
sudo apt install postgresql mosquitto mosquitto-clients apache2 python3-pip
pip install -r requirements.txt
```

### 3. Configurar la base de datos

```bash
sudo bash scripts/install_postgresql_local.sh
```

El script crea el usuario y la base de datos y genera el archivo `.env` con una contraseña aleatoria. La plantilla `.env.postgresql.example` muestra las variables que usa. Después, aplica el esquema:

```bash
source .env
for f in migrations/*.sql; do
  PGPASSWORD="$DB_PASSWORD" psql -h "$DB_HOST" -U "$DB_USER" -d "$DB_NAME" -f "$f"
done
```

Para crear el usuario administrador del dashboard:

```bash
sudo bash scripts/set_admin_credentials.sh
```

### 4. Desplegar la API, el receptor y el dashboard

```bash
sudo bash scripts/deploy_dashboard.sh
```

El script instala las unidades de `deploy/` (`sismografo.service`, `sismografo-api.service`) y la configuración de Apache (`apache-sismografo.conf`). Después, el dashboard queda disponible en:

```
http://<ip-de-la-raspberry>/sismografo/
```

### 5. Configurar y cargar el firmware del ESP32

```bash
cp esp32_firmware/config.example.py esp32_firmware/config.py
```

Edita `config.py` con el nombre y la clave de la red Wi-Fi, la IP de la Raspberry Pi y las credenciales MQTT del dispositivo. Luego copia el contenido de `esp32_firmware/` a la placa:

```bash
mpremote connect /dev/ttyUSB0 fs cp esp32_firmware/*.py :
mpremote connect /dev/ttyUSB0 reset
```

## API

Todas las rutas están bajo `/sismografo/api`. Salvo `/token`, todas requieren el encabezado `Authorization: Bearer <token>`.

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/token` | Inicia sesión (`username`, `password`) y devuelve un JWT |
| GET | `/lecturas?limit=75` | Lecturas recientes (máximo 500) |
| GET | `/eventos?limit=200` | Eventos recientes (máximo 200) |
| GET | `/alarmas?limit=50` | Alarmas con su identificador y estado |
| GET | `/telemetria` | Última telemetría y estado de conexión del dispositivo |
| GET | `/config` | Configuración actual |
| PUT | `/config` | Cambia los umbrales, la duración mínima o el modo noche |
| POST | `/alarmas/confirmar` | Confirma una alarma por `id_alarma` |
| POST | `/comando/calibrar` | Solicita una calibración remota |
| GET | `/exportar` | Descarga el historial en CSV |

## Protocolo MQTT

| Tópico | Dirección | QoS | Contenido |
|---|---|---|---|
| `sismografo/lecturas` | ESP32 → Raspberry | 1 | Aceleración, intensidad, pico y RMS cada segundo |
| `sismografo/eventos` | ESP32 → Raspberry | 1 | Inicio, actualización y fin de los eventos, con su severidad |
| `sismografo/alarmas` | ESP32 → Raspberry | 1 | Confirmación o escalamiento de las alarmas |
| `sismografo/telemetria` | ESP32 → Raspberry | 0 | Estado del dispositivo cada 10 s |
| `sismografo/estado/ESP32-001` | ESP32 → Raspberry | 1, retenido | `online` / `offline` (Last Will) |
| `sismografo/acks/ESP32-001` | ESP32 → Raspberry | 1 | Respuesta a cada comando |
| `sismografo/comandos/ESP32-001` | Raspberry → ESP32 | 1 | Comandos remotos |

La especificación completa de los campos está en [`documentacion/CONTRATO_MQTT.md`](documentacion/CONTRATO_MQTT.md).

## Pruebas

```bash
# Pruebas básicas
python3 pruebas.py

# Verificación de la integración entre la API, la base de datos y MQTT
python3 scripts/verify_integration.py

# Prueba de extremo a extremo que simula un ESP32
python3 scripts/prueba_e2e_esp32.py <ip-de-la-raspberry>

# Prueba con la placa real conectada por USB
python3 scripts/prueba_placa_real.py

# Revisión general del sistema
bash scripts/revision_sistema.sh
```

## Seguridad

- Las credenciales se guardan fuera del código: `.env` en la Raspberry Pi y `config.py` en el ESP32. Ninguno de los dos se sube al repositorio.
- Las contraseñas de los usuarios se guardan con PBKDF2-SHA256 (310 000 iteraciones).
- La API usa tokens JWT firmados y solo escucha en `127.0.0.1`.
- El broker MQTT requiere usuario y contraseña, y tiene una ACL por cliente: el ESP32 solo puede publicar sus propios tópicos y leer los comandos que van dirigidos a él.
- Los mensajes llevan un identificador único para evitar los duplicados al reenviar.

## Documentación

- [`INTEGRACION_DASHBOARD.md`](INTEGRACION_DASHBOARD.md): integración entre el dashboard y la API
- [`documentacion/CONTRATO_MQTT.md`](documentacion/CONTRATO_MQTT.md): contrato de mensajes MQTT
- [`documentacion/INTEGRACION_ESP32_RASPBERRY.md`](documentacion/INTEGRACION_ESP32_RASPBERRY.md): integración entre el ESP32 y la Raspberry Pi
- [`docs/Sismografo_IoT_proyecto_grupo_5.pdf`](docs/Sismografo_IoT_proyecto_grupo_5.pdf): informe del proyecto
- [`docs/Sismografo_con_alerta.pptx`](docs/Sismografo_con_alerta.pptx): presentación
