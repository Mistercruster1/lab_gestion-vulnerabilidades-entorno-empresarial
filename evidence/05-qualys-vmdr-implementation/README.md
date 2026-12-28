# 05. Implementación de Qualys Cloud Agent

## 1. Objetivo

Implementar Qualys Cloud Agent en los activos que componen el entorno empresarial de laboratorio, permitiendo su comunicación con la plataforma centralizada Qualys Cloud Platform.

El objetivo de esta etapa es incorporar los servidores y estaciones de trabajo al inventario de activos de Qualys, habilitando la recopilación de información para la posterior gestión y evaluación de vulnerabilidades mediante Vulnerability Management, Detection and Response (VMDR).

## 2. Infraestructura considerada

La implementación se realizó sobre los cinco equipos previamente incorporados al dominio `empresa.test`.

| Equipo | Dirección IP | Sistema operativo | Función |
|---|---|---|---|
| DC01 | 192.168.100.10 | Windows Server 2019 | Controlador de dominio y DNS |
| APP01 | 192.168.100.20 | Windows Server 2019 | Servidor de aplicaciones |
| FILE01 | 192.168.100.30 | Windows Server 2019 | Servidor de archivos |
| WS-USER01 | 192.168.100.40 | Windows 11 | Estación de trabajo |
| WS-USER02 | 192.168.100.50 | Windows 11 | Estación de trabajo |

Todos los equipos se encuentran conectados a la red virtual VMnet8 de VMware Workstation y pertenecen al dominio `empresa.test`.

## 3. Preparación de la instalación

### 3.1. Descarga del instalador

Se utilizó el instalador oficial de Qualys Cloud Agent para Windows de 64 bits:

`QualysCloudAgent_WINDOWS_x64_7.0.0.69.exe`

El archivo fue descargado desde la plataforma Qualys y transferido a los equipos correspondientes.

### 3.2. Verificación de conectividad

Antes de realizar la instalación se verificaron las condiciones básicas de conectividad de los equipos, incluyendo:

- Conectividad de red.
- Resolución DNS.
- Acceso HTTPS hacia la plataforma Qualys.
- Configuración de fecha, hora y zona horaria.

En APP01 se corrigió la zona horaria, configurándola para Santiago de Chile mediante PowerShell:

```powershell
Set-TimeZone -Id "Pacific SA Standard Time"
```

### 3.3. Parámetros de instalación

Para registrar los agentes se utilizaron los siguientes parámetros proporcionados por la plataforma Qualys:

| Parámetro | Descripción |
|---|---|
| CustomerId | Identificador del cliente o tenant de Qualys |
| ActivationId | Identificador de la clave de activación |
| WebServiceUri | Endpoint de comunicación de Qualys |

Endpoint utilizado:

`https://qagpublic.qg2.apps.qualys.eu/CloudAgent/`

Los identificadores de cliente y activación se obtuvieron desde la configuración de activación de agentes de Qualys.

**Nota de seguridad:** los identificadores de activación no se incluyen en este documento, capturas ni repositorio público.

## 4. Procedimiento de instalación

La instalación se realizó individualmente en cada uno de los cinco equipos Windows.

### 4.1. Ejecución del instalador

Se abrió PowerShell con privilegios de administrador y se accedió al directorio donde se encontraba el instalador:

```powershell
cd "C:\Users\Administrator\Desktop"
```

Posteriormente se ejecutó el instalador mediante el operador `&` de PowerShell, entregando los parámetros de configuración como argumentos independientes:

```powershell
& ".\QualysCloudAgent_WINDOWS_x64_7.0.0.69.exe" `
"CustomerId={CUSTOMER_ID}" `
"ActivationId={ACTIVATION_ID}" `
"WebServiceUri=https://qagpublic.qg2.apps.qualys.eu/CloudAgent/"
```

Los valores `{CUSTOMER_ID}` y `{ACTIVATION_ID}` representan los identificadores reales proporcionados por Qualys, que se utilizaron localmente durante la instalación.

Se empleó esta sintaxis para evitar problemas de interpretación de los argumentos por parte de PowerShell.

### 4.2. Resultado de la instalación

Al ejecutar correctamente el instalador, se obtuvo el siguiente mensaje:

```text
Successfully installed Qualys Windows Cloud Agent.
```

Este mensaje confirmó que el proceso de instalación había finalizado correctamente.

### 4.3. Verificación del servicio

Después de la instalación se comprobó que el servicio de Qualys Cloud Agent estuviera instalado y en ejecución.

Se utilizó el siguiente comando en PowerShell:

```powershell
Get-Service QualysAgent
```

También se utilizó una consulta para identificar los servicios relacionados con Qualys:

```powershell
Get-Service | Where-Object {
    $_.DisplayName -match "Qualys|Cloud Agent" -or
    $_.Name -match "Qualys|Cloud"
} | Format-Table Name, DisplayName, Status, StartType -AutoSize
```

El resultado esperado fue:

```text
Name        DisplayName         Status  StartType
----        -----------         ------  ---------
QualysAgent Qualys Cloud Agent  Running Automatic
```

Esta comprobación permite verificar que el servicio se encuentra iniciado y configurado para ejecutarse automáticamente durante el inicio de Windows.

## 5. Incorporación y validación en Qualys Cloud Platform

Una vez instalados los agentes, se verificó su comunicación y registro en la plataforma centralizada.

Desde la consola de Qualys se accedió a:

**Global AssetView (GAV) → Inventory → Assets**

En el inventario se identificaron los cinco equipos mediante sus nombres de host y direcciones IP.

La plataforma permitió comprobar los siguientes atributos:

- Nombre del activo.
- Dirección IP.
- Sistema operativo.
- Fabricante del hardware virtual.
- Fuente de identificación del activo.
- Última actividad registrada.
- Módulos habilitados.
- Etiquetas asociadas.

### 5.1. Resultado del inventario

La consola presentó un total de cinco activos:

| Activo | IP | Identificación en Qualys |
|---|---|---|
| DC01.empresa.test | 192.168.100.10 | Registrado |
| APP01.empresa.test | 192.168.100.20 | Registrado |
| FILE01.empresa.test | 192.168.100.30 | Registrado |
| WS-USER01.empresa.test | 192.168.100.40 | Registrado |
| WS-USER02.empresa.test | 192.168.100.50 | Registrado |

En la vista del inventario se observó que los cinco activos presentaban los módulos:

- **GAV:** Global AssetView.
- **VM:** Vulnerability Management.

La fuente de identificación de los activos correspondía a Cloud Agent.

## 6. Validación de resultados

La implementación se considera completada tras verificar:

1. Instalación del agente en los cinco equipos.
2. Existencia del servicio `QualysAgent`.
3. Estado de ejecución del servicio.
4. Incorporación de los equipos al inventario centralizado.
5. Identificación de los activos mediante sus nombres y direcciones IP.
6. Disponibilidad de los módulos VM y GAV en el inventario.

Como resultado, se consiguió incorporar los cinco activos del entorno empresarial a Qualys Cloud Platform.

## 7. Evidencias

Las capturas de pantalla de esta etapa se almacenan en el directorio actual.

| Archivo | Descripción |
|---|---|
| `01-qualys-cloud-platform.png` | Acceso a la plataforma Qualys Cloud Platform. |
| `02-app01-agent-installation.png` | Ejecución del instalador y confirmación de instalación en APP01. |
| `03-app01-agent-service.png` | Verificación del servicio QualysAgent en ejecución. |
| `04-qualys-central-inventory.png` | Inventario centralizado con los cinco activos registrados. |
| `05-qualys-agent-modules.png` | Visualización de los módulos VM y GAV asociados a los activos. |

## 8. Conclusión

Se completó la implementación de Qualys Cloud Agent en los cinco equipos que conforman el entorno empresarial de laboratorio.

Los activos quedaron incorporados al inventario centralizado de Qualys Cloud Platform, permitiendo disponer de una primera visión de la infraestructura desde una herramienta de gestión de activos y vulnerabilidades.

Esta etapa establece la base para continuar con la clasificación de activos, revisión de inventario, evaluación de vulnerabilidades, análisis de CVE y CVSS, priorización de riesgos y posterior remediación.

**Estado de la etapa:** Implementación de agentes completada. Evaluación y remediación de vulnerabilidades pendientes.