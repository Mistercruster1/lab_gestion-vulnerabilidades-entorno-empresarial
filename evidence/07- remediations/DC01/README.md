# REM-01 — APP01 Evidence

## 1. Objetivo

Esta carpeta contiene las evidencias técnicas correspondientes a la campaña REM-01 en el servidor APP01.

El objetivo es conservar los resultados de las comprobaciones iniciales, las actualizaciones aplicadas y la verificación posterior mediante Qualys VMDR.

## 2. Información del activo

| Parámetro | Valor |
|---|---|
| Hostname | APP01 |
| FQDN | APP01.empresa.test |
| IP | 192.168.100.20 |
| Sistema operativo | Windows Server 2019 Standard Evaluation |
| Compilación inicial | 17763.3650 |
| Arquitectura | 64 bits |
| Detecciones asignadas a REM-01 | 59 |

## 3. Estructura de evidencias

### 01 — Pre-Remediation Assessment

Contiene las evidencias del estado inicial del servidor:

- Información del sistema operativo.
- KB registradas mediante Get-HotFix.
- Paquetes de mantenimiento consultados mediante DISM.
- Estado de Windows Update.
- Comprobación de reinicio pendiente.
- Espacio disponible en disco.
- Servicios relacionados con Windows Update.
- Configuración consultada de políticas de Windows Update.
- Información del procesador virtual.

Archivo de comprobaciones:

`REM-01-APP01-Windows-Update-Precheck.txt`

### 02 — Update Validation

Contendrá las evidencias de la validación de actualizaciones:

- Actualizaciones ofrecidas por Windows Update.
- Identificación de KB aplicables.
- Comprobación de requisitos previos.
- Verificación de Servicing Stack Update.
- Documentación de Microsoft utilizada para justificar la selección.

### 03 — Update Implementation

Contendrá las evidencias de la instalación:

- Actualizaciones descargadas e instaladas.
- KB y paquetes aplicados.
- Reinicios realizados.
- Resultados de la instalación.
- Registro del cambio ejecutado.

### 04 — Post-Remediation Verification

Contendrá las evidencias posteriores:

- Nueva compilación de Windows.
- Actualizaciones instaladas.
- Estado de los servicios principales.
- Estado de Qualys Cloud Agent.
- Comprobaciones de funcionamiento del servidor.
- Nueva evaluación de Qualys VMDR.

### 05 — Qualys Reassessment

Contendrá los resultados de la comparación entre la evaluación inicial y la posterior:

- QID corregidos.
- QID que permanecen detectados.
- QID que requieren una corrección adicional.
- Resultados de la reducción de vulnerabilidades.

## 4. Criterios de documentación

Cada captura debe corresponder a una comprobación real realizada en APP01.

Los resultados de PowerShell deben conservarse cuando aporten información técnica relevante.

No se considerará corregido un QID únicamente por la instalación de una KB. La confirmación debe realizarse mediante una nueva evaluación de Qualys y la revisión de su lógica de detección.

## 5. Estado de la intervención

| Etapa | Estado |
|---|---|
| Evaluación previa | Completed |
| Validación de actualizaciones | In Progress |
| Instalación | Planned |
| Verificación técnica | Planned |
| Reevaluación Qualys | Planned |

## 6. Resultado esperado

Demostrar que las actualizaciones aplicadas reducen las detecciones de vulnerabilidades de APP01, conservando trazabilidad entre los QID iniciales, las KB instaladas y los resultados de la evaluación posterior.