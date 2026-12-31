# REM-01 — Windows Security Updates

## 1. Objetivo

Identificar, validar e implementar actualizaciones de seguridad de Windows en los equipos del entorno empresarial virtualizado.

Se busca corregir vulnerabilidades relacionadas con el sistema operativo mediante actualizaciones oficiales, reduciendo las detecciones identificadas durante la evaluación inicial de Qualys VMDR.

## 2. Justificación

Durante la evaluación inicial se identificaron vulnerabilidades relacionadas con actualizaciones de seguridad de Windows.

Estos hallazgos pueden compartir una misma actualización acumulativa o estar asociados a diferentes versiones y compilaciones del sistema operativo.

Por este motivo, se decidió agruparlos en una campaña específica para evitar instalaciones redundantes y facilitar una planificación centralizada.

La campaña priorizará la identificación de actualizaciones que permitan corregir múltiples QID mediante una misma intervención.

## 3. Alcance

| Activo | Sistema operativo | Dirección IP |
|---|---|---|
| DC01 | Windows Server 2019 | 192.168.100.10 |
| APP01 | Windows Server 2019 | 192.168.100.20 |
| FILE01 | Windows Server 2019 | 192.168.100.30 |
| WS-USER01 | Windows 11 | 192.168.100.40 |
| WS-USER02 | Windows 11 | 192.168.100.50 |

La inclusión de cada activo en una actualización específica dependerá de su edición, compilación, arquitectura y aplicabilidad del parche.

## 4. Metodología de trabajo

### 4.1 Identificación de vulnerabilidades

- Revisar los QID relacionados con actualizaciones de seguridad de Windows.
- Identificar los activos afectados.
- Registrar la severidad y el tipo de detección.
- Revisar las recomendaciones de remediación proporcionadas por Qualys.

### 4.2 Validación de actualizaciones

- Identificar las KB recomendadas.
- Comprobar la versión y compilación del sistema operativo.
- Revisar si las actualizaciones ya están instaladas.
- Identificar actualizaciones acumulativas y posibles sustituciones.
- Consultar la documentación oficial de Microsoft.
- Determinar qué actualización corresponde a cada activo.

### 4.3 Preparación

- Crear snapshots o respaldos cuando corresponda.
- Comprobar el estado de los servicios.
- Identificar dependencias y requisitos previos.
- Planificar las ventanas de mantenimiento.
- Definir los mecanismos de recuperación.

### 4.4 Implementación

La implementación comenzará utilizando APP01 como equipo piloto.

Una vez validado el procedimiento, se extenderá a los demás activos de acuerdo con su sistema operativo y función.

DC01 tendrá una validación adicional debido a su función como controlador de dominio y servidor DNS.

### 4.5 Verificación posterior

- Comprobar que las actualizaciones se instalaron correctamente.
- Revisar las compilaciones y versiones de los componentes.
- Verificar el funcionamiento de los servicios.
- Permitir que Qualys Cloud Agent actualice la información del activo.
- Ejecutar una nueva evaluación de vulnerabilidades.
- Comparar los resultados con la línea base inicial.

## 5. Criterios de aceptación

Una corrección se considerará aplicada cuando la actualización correspondiente haya sido instalada y exista evidencia técnica de ello.

Un QID se considerará verificado cuando una evaluación posterior de Qualys confirme que la detección ya no está presente, considerando los filtros y el alcance de la evaluación.

Los hallazgos que permanezcan deberán analizarse y documentarse individualmente.

## 6. Precauciones

No se instalarán actualizaciones basándose únicamente en el título de un QID.

Antes de implementar cualquier KB se deberá comprobar:

- Edición y compilación de Windows.
- Arquitectura del sistema.
- Aplicabilidad de la actualización.
- Actualizaciones acumulativas y supersedencia.
- Requisitos previos.
- Compatibilidad con los servicios.
- Necesidad de reinicio.

## 7. Seguimiento

| Actividad | Estado inicial |
|---|---|
| Identificación de QID | Planned |
| Validación de actualizaciones | Planned |
| Agrupación de KB | Planned |
| Preparación de activos | Planned |
| Implementación piloto | Planned |
| Implementación en los demás activos | Planned |
| Verificación mediante Qualys | Planned |

## 8. Evidencias

Las evidencias de esta campaña se almacenarán en:

`evidence/07-vulnerability-remediation/REM-01-windows-security-updates/`

Se conservarán registros del estado previo, validación de las actualizaciones, instalación y evaluación posterior.

## 9. Resultado esperado

Reducir las detecciones relacionadas con actualizaciones de seguridad de Windows, manteniendo la estabilidad de los activos y demostrando mediante Qualys VMDR qué vulnerabilidades fueron efectivamente corregidas.