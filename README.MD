# Centro de Control Remoto IIoT para Estación de Pintado (PLC + Modbus TCP/IP + MQTT/TLS)

![Estado](https://img.shields.io/badge/Estado-Entregado%20en%20Campo-0D9488?style=flat-square)
![Entrega](https://img.shields.io/badge/Recepci%C3%B3n%20Definitiva-Mar%202024-1E3A5F?style=flat-square)
![Protocolos](https://img.shields.io/badge/OT%2FIT-Modbus%20TCP%2FIP%20%7C%20MQTT%20%7C%20TLS%2FSSL-334155?style=flat-square)
![Hardware](https://img.shields.io/badge/Edge-PLC%20%7C%20Raspberry%20Pi%204%20(8GB)%20%7C%20EZVIZ%20IP-0284C7?style=flat-square)

> **Nota sobre evidencia y código fuente:** Este repositorio documenta la arquitectura y los entregables verificados de un proyecto industrial ejecutado y puesto en marcha en campo (Ambato, Ecuador). El código fuente original del proyecto no se conserva en este repositorio; el respaldo de ejecución y aceptación sin fallas corresponde al **Acta de Recepción Definitiva** firmada el 18 de marzo de 2024 (extracto censurado al pie).

---

## 1. Resumen Ejecutivo

Diseño, integración y puesta en marcha de un **centro de control y monitoreo remoto** que interconecta una estación industrial de pintado ubicada en una planta operativa con un puesto de supervisión en la planta matriz de la empresa cliente (sector carrocero / fibra de vidrio).

* **Fecha de recepción definitiva:** 18 de marzo de 2024.
* **Problema resuelto:** Permitir la supervisión operativa, el control remoto y la verificación visual en tiempo real de una estación de pintado situada en una planta remota sin requerir presencia física continua junto al tablero de control.
* **Resultado verificado en acta:** Sistema entregado en operación conforme a las especificaciones acordadas y funcionando sin fallas al momento de la recepción definitiva.

---

## 2. Arquitectura IT/OT Reconstruida (a partir de entregables del acta)

```mermaid
flowchart LR
    subgraph P2["Planta de Producción — Estación de Pintado"]
        PLC["PLC Industrial<br/>(Controlador Lógico Programable)"]
        RPI["Raspberry Pi 4 (8 GB)<br/>Gateway Edge + Broker MQTT"]
        CAM["Cámaras IP EZVIZ<br/>(Alta Resolución)"]
        PLC <-->|"Modbus TCP/IP<br/>(Red Local OT)"| RPI
    end

    subgraph SEC["Enlace Remoto Seguro (Fuera de LAN)"]
        TLS["MQTT sobre TLS/SSL<br/>Certificados de Autenticación<br/>y Autorización"]
    end

    subgraph PM["Planta Matriz — Centro de Control Remoto"]
        PC["Ordenador de Control<br/>(Cliente MQTT Remoto)"]
        GUI["Interfaz Gráfica de Usuario (GUI)<br/>Control, Monitoreo y<br/>Paneles de Cámaras"]
        PC <--> GUI
    end

    RPI <-->|"Internet / WAN"| TLS
    TLS <--> PC
    CAM -.->|"Integración visual<br/>a la interfaz"| GUI
```

---

## 3. Componentes y Tecnologías Integradas

| Capa | Elemento | Función en el sistema |
| :--- | :--- | :--- |
| **Control OT (Campo)** | **PLC** (Controlador Lógico Programable) | Control industrial de la estación de pintado e intercambio de registros con la capa Edge. |
| **Gateway Edge** | **Raspberry Pi 4 (8 GB)** | Nodo de integración local y alojamiento del bróker de mensajería para enlace remoto. |
| **Comunicación OT** | **Modbus TCP/IP** | Enlace de datos bidireccional entre el PLC y la Raspberry Pi 4 dentro de la planta operativa. |
| **Mensajería IIoT** | **Broker MQTT** | Transporte desacoplado de telemetría y comandos entre la planta operativa y la estación de control remoto. |
| **Seguridad de Red** | **TLS/SSL + Certificados** | Cifrado en tránsito, autenticación y autorización para comunicaciones seguras fuera de la red local. |
| **Supervisión y Video** | **Cámaras IP EZVIZ (alta resolución)** | Vigilancia visual de la estación integrada directamente en paneles dentro de la aplicación de control. |
| **HMI Remoto** | **Interfaz Gráfica de Usuario (GUI)** | Aplicación instalada en el ordenador del centro de control para monitoreo, operación y visualización de cámaras. |

---

## 4. Entregables Verificados en Acta de Recepción Definitiva

Durante la recepción definitiva se validó el cumplimiento de los siguientes alcances técnicos:

1. Instalación y colocación de **Raspberry Pi 4 (8 GB)**.
2. Instalación, colocación y configuración de **cámaras IP EZVIZ** de alta resolución.
3. Integración del protocolo de comunicación **Modbus TCP/IP** entre el PLC y la Raspberry Pi 4.
4. Montaje de **bróker MQTT** en la Raspberry Pi 4 para conexión con el centro de control remoto.
5. Integración de **cifrado TLS/SSL y certificados de autenticación y autorización** para comunicaciones seguras fuera de la red local.
6. Integración remota al **bróker MQTT** en el ordenador del centro de control.
7. Programación de la **interfaz gráfica de usuario (GUI)** para el control y monitoreo de la estación de pintado.
8. Integración de **paneles de visualización de cámaras (EZVIZ)** dentro de la interfaz gráfica de usuario.

---

## 5. Respaldo Documental

* [📄 Ver extracto del Acta de Recepción Definitiva — 18 de marzo de 2024 (datos personales y financieros censurados)](./docs/acta-recepcion-censurada.jpg)