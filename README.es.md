# Integración de ZTE H186 para Home Assistant (HACS)

[![Sponsor en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Invítame a un café](https://img.shields.io/badge/%E2%98%95%20Inv%C3%ADtame%20a%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

<p align="center">

  <img src="images/icon.png" alt="ZTE H186 DSL Modem" width="240">
</p>

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/default)
[![GitHub Release](https://img.shields.io/github/v/release/Ebenhoeh80/zte-h186)](https://github.com/Ebenhoeh80/zte-h186/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Quality Scale: Gold](https://img.shields.io/badge/Quality%20Scale-Gold-ffd700.svg)](https://developers.home-assistant.io/docs/core/integration-quality-scale/)
[![Languages: en, de, fr, es](https://img.shields.io/badge/Languages-en%20%7C%20de%20%7C%20fr%20%7C%20es-brightgreen.svg)](#-internacionalización-i18n)

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Español**

Una integración personalizada asíncrona para el **módem DSL ZTE H186**. Lee telemetría de línea DSL en tiempo real (velocidades de sincronización, margen SNR, atenuación, contadores de errores CRC/FEC, perfil de transmisión y tiempo de actividad Showtime) directamente desde la interfaz web local del módem.

---

## 🚀 Características

- **Configuración mediante interfaz de usuario (Config Flow)**: Configuración rápida directamente desde la interfaz de Home Assistant (*Ajustes > Dispositivos y servicios > Añadir integración*). No requiere YAML.
- **Flujo de Reconfiguración**: Actualice la dirección IP, el nombre de host o la contraseña sin perder ID de entidades, paneles o historial.
- **Flujo de Opciones**: Intervalo de sondeo configurable de 15 a 600 segundos (predeterminado: 60 segundos).
- **Caché de sesión y eficiencia**: Mantiene activa la sesión autenticada y se recupera automáticamente tras expiraciones, sin cargar innecesariamente el módem.
- **Soporte completo de 4 idiomas (i18n)**: Se muestra automáticamente en inglés, alemán, francés o español según el idioma de su perfil de Home Assistant.
- **27 sensores completos**:
  - **Ancho de banda y sincronización**: Velocidad de sincronización de bajada y subida (Mbit/s), capacidad máxima alcanzable (Mbit/s), utilización de línea (%).
  - **Calidad de señal**: Margen de ruido (SNR en dB), atenuación de línea (dB), potencia de transmisión (dBm).
  - **Tramas y latencia**: Perfil DSL (ej. 17a, 35b Supervectoring), estándar de modulación (VDSL2), ruta de datos (Fast/Interleaved), profundidad y retardo de entrelazado (ms), protección contra ruido impulsivo (INP en símbolos).
  - **Tiempo de actividad y errores**: Duración de sincronización Showtime, errores CRC no corregidos de bajada y subida, errores de bit FEC corregidos de bajada y subida.
- **Sensores binarios**:
  - `dsl_link`: Estado de la conexión física DSL.
  - `line_noise_warning`: Alerta de ruido cuando el margen SNR cae por debajo de 6,0 dB.
- **Botón de acción**:
  - `refresh_stats`: Desencadena un sondeo inmediato del módem, manualmente o desde automatizaciones.
- **Diagnósticos completos**: Exporte registros de diagnóstico depurados (contraseñas redactadas automáticamente) con un solo clic desde la página del dispositivo.

---

## 📦 Instalación mediante HACS

### Método 1: repositorio personalizado de HACS (recomendado)

1. Abra **Home Assistant**.
2. Vaya a **HACS** > **Integraciones**.
3. Haga clic en el menú de tres puntos (⋮) en la esquina superior derecha y seleccione **Repositorios personalizados**.
4. Introduzca la URL del repositorio:
   ```text
   https://github.com/Ebenhoeh80/zte-h186
   ```
5. Seleccione la categoría **Integración** y haga clic en **Añadir**.
6. Busque **ZTE H186 DSL Modem** y haga clic en **Descargar**.
7. Reinicie Home Assistant.

### Método 2: instalación manual

1. Descargue el archivo de la última versión `zte_h186.zip`.
2. Copie la carpeta `custom_components/zte_h186` en su directorio de Home Assistant:
   ```text
   /config/custom_components/zte_h186
   ```
3. Reinicie Home Assistant.

---

## ⚙️ Configuración

1. En Home Assistant, vaya a **Ajustes** > **Dispositivos y servicios**.
2. Haga clic en **Añadir integración** en la esquina inferior derecha y busque **ZTE H186 DSL Modem**.
3. Introduzca los datos de conexión:
   - **Dirección IP o nombre de host**: `<MODEM-LAN-IP>` (la IP de administración local de su módem)
   - **Usuario**: `admin` (predeterminado)
   - **Contraseña**: la contraseña de administración web de su módem
4. Haga clic en **Enviar**. Home Assistant validará la conexión y creará automáticamente el dispositivo y todas las entidades.

> 💡 **Cableado y configuración de hardware**: Para una guía completa sobre el cableado de los puertos (WAN rojo, LAN amarillo, DSL gris), la desactivación del servidor DHCP interno del módem y la asignación de una IP de administración estática, consulte la [Guía de cableado y administración local](docs/es/HomeAssistant.md#cableado-de-hardware-y-administración-local-del-módem).

### Opciones

En el diálogo **Configurar** de la integración puede cambiar:

- **Intervalo de actualización (segundos)**: cada cuánto se consulta el módem, de 15 a 600 segundos (predeterminado: 60).
- **Liberar la sesión del módem después de cada actualización** (predeterminado: desactivado): el módem solo permite una sesión de administrador. Con esta opción activada, Home Assistant cierra la sesión en el módem después de cada actualización para que pueda abrir su interfaz web en cualquier momento. Cuesta unas seis solicitudes por actualización en lugar de una, así que use un intervalo de actualización de 120 segundos o más.

---

## 📊 Directorio de entidades

| Patrón de ID de entidad | Tipo | Unidad | Descripción |
|---|---|---|---|
| `sensor.zte_h186_downstream_sync` | Sensor | Mbit/s | Velocidad de sincronización de bajada actual |
| `sensor.zte_h186_upstream_sync` | Sensor | Mbit/s | Velocidad de sincronización de subida actual |
| `sensor.zte_h186_downstream_max` | Sensor | Mbit/s | Velocidad máxima de bajada alcanzable |
| `sensor.zte_h186_upstream_max` | Sensor | Mbit/s | Velocidad máxima de subida alcanzable |
| `sensor.zte_h186_downstream_capacity_ratio` | Sensor (Diag.) | % | Relación entre la sincronización de bajada y la capacidad |
| `sensor.zte_h186_downstream_snr` | Sensor | dB | Margen de ruido SNR de bajada |
| `sensor.zte_h186_upstream_snr` | Sensor | dB | Margen de ruido SNR de subida |
| `sensor.zte_h186_downstream_attenuation` | Sensor | dB | Atenuación de línea de bajada |
| `sensor.zte_h186_upstream_attenuation` | Sensor | dB | Atenuación de línea de subida |
| `sensor.zte_h186_downstream_power` | Sensor (Diag.) | dBm | Potencia de transmisión de bajada |
| `sensor.zte_h186_upstream_power` | Sensor (Diag.) | dBm | Potencia de transmisión de subida |
| `sensor.zte_h186_profile` | Sensor | - | Perfil de portadora DSL (ej. 17a, 35b) |
| `sensor.zte_h186_modulation` | Sensor | - | Estándar de modulación (ej. VDSL2) |
| `sensor.zte_h186_dsl_status` | Sensor (Enum) | - | Estado del enlace DSL: `connected`, `disconnected`, `initializing`, `idle`, `no_signal`, `disabled` (localizado) |
| `sensor.zte_h186_showtime` | Sensor (Diag.) | s | Tiempo de actividad continuo de Showtime |
| `sensor.zte_h186_downstream_crc` | Sensor (Diag.) | errores | Errores CRC de bajada no corregidos |
| `sensor.zte_h186_upstream_crc` | Sensor (Diag.) | errores | Errores CRC de subida no corregidos |
| `sensor.zte_h186_downstream_fec` | Sensor (Diag.) | errores | Errores FEC de bajada corregidos |
| `sensor.zte_h186_upstream_fec` | Sensor (Diag.) | errores | Errores FEC de subida corregidos |
| `binary_sensor.zte_h186_dsl_link` | Sensor binario | - | Conectividad física activa del enlace |
| `binary_sensor.zte_h186_line_noise_warning` | Sensor binario | - | Aviso activado cuando SNR < 6,0 dB |
| `button.zte_h186_refresh_stats` | Botón | - | Desencadena un sondeo de telemetría inmediato |

*Nota: las métricas técnicas de trama (`interleave_depth`, `interleave_delay`, `inp`, `data_path`, `link_encapsulation`) se agrupan en la categoría de diagnóstico para mantener limpio el panel predeterminado.*

---

## 🖥️ Dispositivos compatibles

Esta integración se ha desarrollado y verificado con el módem DSL **ZTE H186A** VDSL2/ADSL2+ (el modelo que suministra el proveedor alemán 1&1 y las variantes GENEXIS con el mismo firmware web de ZTE). Solo se comunica con la **interfaz web local** del módem; no interviene ninguna cuenta en la nube.

Probablemente funcione con otros módems DSL de ZTE que utilicen los mismos endpoints de firmware `getpage.lua` / `internet_dsl_interface_lua.lua` y el mismo handshake de inicio de sesión `_sessionTmpToken` + `SHA-256(password + challenge)`. Si confirma otro modelo, abra un issue para que pueda añadirse a la lista.

## 🔧 Funciones compatibles

- **Telemetría de línea DSL de solo lectura**: la integración solo *lee* las estadísticas de línea; nunca modifica la configuración del módem.
- 27 sensores, 2 sensores binarios y 1 botón de acción (consulte el [Directorio de entidades](#-directorio-de-entidades)).
- Flujo de reconfiguración (cambio de host o credenciales), flujo de opciones (intervalo de sondeo), flujo de reautenticación y diagnósticos descargables.

## 🔄 Actualización de datos

La integración usa **sondeo local**. Un `DataUpdateCoordinator` obtiene todas las estadísticas de línea en una única solicitud autenticada a intervalo fijo (predeterminado **60 s**, configurable de 15 a 600 s mediante el flujo de opciones). La sesión autenticada se guarda en caché y se restablece automáticamente tras un tiempo de espera de sesión en el módem, así que cada sondeo es una única solicitud ligera. El botón **Actualizar estadísticas DSL ahora** desencadena un sondeo inmediato bajo demanda.

Si un sondeo falla, las entidades pasan a `unavailable` y el fallo se registra una vez; un inicio de sesión rechazado se reintenta una vez en el siguiente sondeo (el módem solo permite una sesión de administrador, así que una sesión ocupada es la causa habitual); solo dos inicios de sesión rechazados seguidos activan el flujo de reautenticación de Home Assistant, en lugar de reintentar sin fin.

## 💡 Casos de uso y ejemplos de automatización

**Notificar cuando la línea DSL se cae:**
```yaml
automation:
  - alias: "Línea DSL perdida"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_dsl_link
        to: "off"
        for: "00:01:00"
    actions:
      - action: notify.mobile_app_phone
        data:
          title: "Línea DSL caída"
          message: "La línea DSL lleva desconectada más de un minuto."
```

**Avisar cuando empeora la calidad de la línea (margen SNR bajo):**
```yaml
automation:
  - alias: "Aviso de ruido DSL"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_line_noise_warning
        to: "on"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: >
            El margen SNR bajó de 6 dB (bajada {{ states('sensor.zte_h186_downstream_snr') }} dB).
```

Los sensores de largo plazo de `velocidad de sincronización`, `margen SNR` y `errores CRC/FEC` también se integran muy bien en tarjetas de historial y estadísticas para detectar un deterioro lento de la línea durante semanas.

## ⚠️ Limitaciones conocidas

- **Un módem por entrada de configuración.** El firmware web del H186 solo permite una única sesión web de administrador, así que ejecutar un segundo cliente (por ejemplo, un navegador con sesión abierta en el módem) al mismo tiempo puede invalidar la sesión de la integración hasta que el siguiente sondeo vuelva a autenticarse. Con la opción **Liberar la sesión del módem después de cada actualización** (véase Opciones), la integración cierra la sesión tras cada actualización, así que la interfaz web queda libre entre medias.
- **Bloqueo de inicio de sesión.** El firmware bloquea temporalmente la cuenta de administrador tras varios intentos fallidos (`DisplayLockTime`). Evite cambiar las credenciales repetidamente en poco tiempo.
- **Los campos solo se rellenan en Showtime.** Mientras la línea está caída o en entrenamiento, el módem omite la mayoría de las métricas; esos sensores muestran `unknown` hasta que la línea vuelve a estar activa.
- **Solo lectura.** Por diseño, esta integración no permite cambiar la configuración del módem.

## 🩺 Solución de problemas

| Síntoma | Causa probable / solución |
|---|---|
| La configuración falla con *"Invalid username or password"* | Compruebe la contraseña de administrador en la interfaz web del módem. Tenga en cuenta el bloqueo tras varios fallos: espere unos minutos. |
| La configuración falla con *"Failed to connect"* | Compruebe la IP o el nombre de host de administración y que Home Assistant pueda alcanzar la interfaz LAN del módem. |
| Las entidades muestran `unavailable` | Un sondeo ha fallado (reinicio del módem, conflicto de sesión, corte de red). Se recupera en el siguiente sondeo correcto; revise **Ajustes → Sistema → Registros**. |
| La integración pide volver a autenticarse | Las credenciales guardadas han sido rechazadas: introduzca la contraseña actual en el diálogo de reautenticación. |

Para un informe de error, descargue los **Diagnósticos** desde la página del dispositivo (las credenciales se redactan automáticamente) y adjúntelos a un [issue de GitHub](https://github.com/Ebenhoeh80/zte-h186/issues).

## 🗑️ Eliminación

Elimine la integración desde **Ajustes → Dispositivos y servicios → ZTE H186 DSL Modem → ⋮ → Eliminar**. Esto borra la entrada de configuración, su dispositivo y todas las entidades. Para eliminar también el código, bórrelo desde **HACS** (o elimine `custom_components/zte_h186` en una instalación manual) y reinicie Home Assistant.

---

## 🌐 Internacionalización (i18n)

La integración admite de forma nativa 4 idiomas:
- 🇬🇧 **Inglés (`en`)** – Idioma de referencia original
- 🇩🇪 **Alemán (`de`)** – Localización técnica precisa
- 🇫🇷 **Francés (`fr`)** – Traducción técnica completa
- 🇪🇸 **Español (`es`)** – Localización técnica en español

Las traducciones se aplican automáticamente a:
- Flujo de configuración y diálogos de reconfiguración
- Diálogos del flujo de opciones
- Mensajes de error y de cancelación
- Los 27 nombres y descripciones de sensores
- Atributos de diagnóstico

Para contribuir con traducciones adicionales, consulte [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🔒 Seguridad y arquitectura

- **Handshake de desafío con token**: Implementa el handshake real de 5 pasos de ZTE: decodificación hexadecimal en JavaScript de `_sessionTmpToken`, obtención del token de desafío numérico, POST con `SHA-256(password + challenge)`, conservación de la cookie de sesión `SID` y preparación de la sesión.
- **Protección de credenciales**: Las contraseñas nunca se registran en texto plano. Las descargas de diagnósticos redactan automáticamente todos los campos de credenciales.
- **Datos de ejecución**: Sigue la arquitectura moderna de Home Assistant con `entry.runtime_data = coordinator`.

---

## 🗺️ Hoja de ruta e ideas

Planificado y en estudio — **dale un 👍 a lo que te importe** y aporta tus propias ideas:

- 💡 Aviso de reparación cuando el módem no es accesible

➡️ Todas las ideas y votación: **[Discussions → Ideas](https://github.com/Ebenhoeh80/zte-h186/discussions/categories/ideas)**

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT – consulte [LICENSE](LICENSE).  
Copyright (C) 2026 Daniel Ebenhöh.

---

## ❤️ Apoya el proyecto

<div align="center">

**Desarrollo y mantengo esta integración en mi tiempo libre y asumo los costes de funcionamiento — mi tiempo, la electricidad y las herramientas de desarrollo y el equipamiento informático que utilizo — de mi propio bolsillo.**
Si te ahorra tiempo o problemas, una pequeña propina voluntaria ayuda a mantener el proyecto en marcha. Cada aportación, por pequeña que sea, se agradece enormemente. ¡Gracias! 🙏

El patrocinio es voluntario y no da derecho a soporte, funciones ni tiempos de respuesta.

</div>

[![Sponsor en GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20en%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Donar con PayPal](https://img.shields.io/badge/%E2%9D%A4%20Donar-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Invítame a un café](https://img.shields.io/badge/%E2%98%95%20Inv%C3%ADtame%20a%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)
