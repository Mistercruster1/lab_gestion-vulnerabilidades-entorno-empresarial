# 05. Implementación de Qualys VMDR y Cloud Agent

## 1. Objetivo

Implementar Qualys Cloud Agent en los servidores y estaciones de trabajo del laboratorio para incorporar los equipos a Qualys Cloud Platform y habilitar la gestión centralizada de activos y vulnerabilidades mediante Qualys VMDR.

## 2. Alcance

La implementación se realizó sobre los cinco equipos Windows del dominio `empresa.test`.

| Equipo | Dirección IP | Sistema operativo | Función |
|---|---|---|---|
| DC01 | 192.168.100.10 | Windows Server 2019 | Controlador de dominio y DNS |
| APP01 | 192.168.100.20 | Windows Server 2019 | Servidor de aplicaciones |
| FILE01 | 192.168.100.30 | Windows Server 2019 | Servidor de archivos |
| WS-USER01 | 192.168.100.40 | Windows 11 | Estación de trabajo |
| WS-USER02 | 192.168.100.50 | Windows 11 | Estación de trabajo |

## 3. Instalador y endpoint

Se utilizó el instalador de Qualys Cloud Agent para Windows x64:

`QualysCloudAgent_WINDOWS_x64_7.0.0.69.exe`

El endpoint de comunicación utilizado fue:

`https://qagpublic.qg2.apps.qualys.eu/CloudAgent/`

## 4. Instalación y activación

La instalación se ejecutó mediante PowerShell con privilegios administrativos.

El comando utilizado fue:

```powershell
& ".\QualysCloudAgent_WINDOWS_x64_7.0.0.69.exe" `
"CustomerId={CUSTOMER_ID}" `
"ActivationId={ACTIVATION_ID}" `
"WebServiceUri=https://qagpublic.qg2.apps.qualys.eu/CloudAgent/"
```

Los parámetros utilizados fueron:

| Parámetro | Función |
|---|---|
| CustomerId | Identifica la cuenta de cliente de Qualys. |
| ActivationId | Permite activar el agente asociado a la cuenta. |
| WebServiceUri | Define el endpoint de comunicación con Qualys Cloud Platform. |

Los identificadores reales se excluyen de la documentación para proteger la cuenta y el entorno.

El instalador devolvió el siguiente mensaje:

```text
Successfully installed Qualys Windows Cloud Agent.
```

El procedimiento se realizó en DC01, APP01, FILE01, WS-USER01 y WS-USER02.

## 5. Verificación del servicio

Después de la instalación se utilizó PowerShell para consultar el servicio del agente:

```powershell
Get-Service QualysAgent
```

La comprobación mostró el siguiente resultado:

```text
Status   Name         DisplayName
------   ----         -----------
Running  QualysAgent  Qualys Cloud Agent
```

El estado `Running` confirma que el servicio se encontraba en ejecución.

Para consultar el tipo de inicio del servicio también se utilizó:

```powershell
Get-CimInstance Win32_Service -Filter "Name='QualysAgent'" |
Select-Object Name, State, StartMode
```

## 6. Verificación en Qualys Cloud Platform

Una vez instalados los agentes, se revisó su registro desde la consola de Qualys.

### 6.1. Inventario centralizado

Desde Global AssetView, en `Inventory → Assets`, se verificó la aparición de los cinco activos.

| Activo | Dirección IP | Fuente |
|---|---|---|
| DC01.empresa.test | 192.168.100.10 | Cloud Agent |
| APP01.empresa.test | 192.168.100.20 | Cloud Agent |
| FILE01.empresa.test | 192.168.100.30 | Cloud Agent |
| WS-USER01.empresa.test | 192.168.100.40 | Cloud Agent |
| WS-USER02.empresa.test | 192.168.100.50 | Cloud Agent |

En el inventario se identificaron los sistemas operativos correspondientes y los módulos VM y GAV habilitados en los activos.

### 6.2. Administración de agentes

Desde la vista de administración de Cloud Agent se verificó el registro y la comunicación de los cinco agentes con la plataforma.

Esta vista permite revisar información como la versión del agente y la última comunicación registrada.

## 7. Clasificación de activos mediante Tags

Se crearon cuatro etiquetas para clasificar los equipos del laboratorio:

| Tag | Descripción |
|---|---|
| LAB | Identifica los activos pertenecientes al laboratorio. |
| Windows_Servers | Identifica los servidores Windows. |
| Windows_Workstations | Identifica las estaciones de trabajo Windows. |
| Domain_Controllers | Identifica los controladores de dominio. |

La asignación se realizó manualmente:

| Activo | Tags |
|---|---|
| DC01 | LAB, Windows_Servers, Domain_Controllers |
| APP01 | LAB, Windows_Servers |
| FILE01 | LAB, Windows_Servers |
| WS-USER01 | LAB, Windows_Workstations |
| WS-USER02 | LAB, Windows_Workstations |

Esta clasificación permite segmentar los activos y facilitar la revisión de resultados de seguridad según la función de cada equipo.

## 8. Resultado

La implementación permitió incorporar cinco equipos Windows a Qualys Cloud Platform mediante Cloud Agent.

Se completaron las siguientes actividades:

- Instalación y activación de los agentes.
- Verificación del servicio `QualysAgent`.
- Registro de los cinco activos en el inventario.
- Verificación de la comunicación de los agentes desde la consola.
- Comprobación de la disponibilidad de los módulos VM y GAV.
- Creación y asignación de Tags para clasificar los activos.

La infraestructura quedó preparada para realizar evaluaciones de vulnerabilidades mediante Qualys VMDR.

## 9. Evidencias

Las evidencias de esta etapa se encuentran en:

`evidence/05-qualys-vmdr-implementation/`

Incluyen capturas de administración de agentes, inventario centralizado, clasificación mediante Tags y resultados de la implementación.

## 10. Consideraciones de seguridad

Los identificadores de cliente y activación utilizados durante la instalación no se incluyen en el repositorio.

Tampoco se deben publicar credenciales administrativas, datos de acceso ni identificadores internos sensibles de la cuenta de Qualys.

Las capturas destinadas a GitHub deben proteger la información identificativa de la cuenta y los identificadores internos que no sean necesarios para demostrar la actividad.