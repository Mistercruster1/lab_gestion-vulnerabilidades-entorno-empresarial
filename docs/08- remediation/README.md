# Remediation Documentation

## 1. Objetivo

Esta sección documenta las campañas de remediación ejecutadas en el entorno empresarial del laboratorio de gestión de vulnerabilidades con Qualys VMDR.

El objetivo es reducir las vulnerabilidades detectadas, aplicar correcciones de forma controlada y comprobar mediante nuevas evaluaciones que los hallazgos han sido efectivamente corregidos.

Cada campaña dispone de:
- Un documento de planificación y metodología.
- Un procedimiento técnico por activo cuando corresponda.
- Un libro de trabajo para el seguimiento.
- Evidencias previas, durante la intervención y posteriores.

## 2. Campañas de remediación

| Campaña | Descripción | Estado |
|---|---|---|
| REM-01 | Actualizaciones de seguridad de Windows | En ejecución |
| REM-02 | Actualizaciones y correcciones de aplicaciones | Pendiente de planificación |
| REM-03 | Configuraciones de seguridad y hardening | Pendiente de planificación |
| REM-04 | Revisión prioritaria de vulnerabilidades críticas | Pendiente de planificación |

Las campañas se organizan por tipo de intervención para evitar mezclar actualizaciones, cambios de configuración y correcciones específicas.

Los hallazgos críticos con indicadores de explotación activa deben evaluarse y escalarse inmediatamente, aunque estén asignados a otra campaña.

## 3. REM-01 — Windows Security Updates

### Objetivo

Corregir vulnerabilidades de Windows mediante actualizaciones de seguridad y acumulativas oficiales, priorizando aquellas que permitan corregir múltiples detecciones de forma controlada.

### Alcance inicial

El libro de trabajo REM-01 contiene 184 relaciones QID–activo y 66 QID únicos distribuidos entre cuatro activos:

- APP01
- DC01
- FILE01
- WS-USER02

La cantidad de relaciones por activo no debe confundirse con la cantidad de KB necesarias.

### Metodología

La campaña seguirá este procedimiento:

1. Revisar los QID asociados a cada activo.
2. Identificar el sistema operativo, edición, compilación y arquitectura.
3. Extraer las KB mencionadas por Qualys.
4. Contrastar las KB con la documentación oficial de Microsoft.
5. Identificar actualizaciones acumulativas y requisitos previos.
6. Comprobar las actualizaciones ofrecidas por Windows Update.
7. Realizar un piloto en APP01.
8. Extender el procedimiento a los demás activos.
9. Ejecutar una nueva evaluación de Qualys.
10. Registrar los resultados y las evidencias.

### Justificación técnica

No se instalarán todas las KB históricas identificadas por Qualys de manera individual.

Las actualizaciones acumulativas pueden incorporar correcciones anteriores, lo que permite reducir la cantidad de instalaciones necesarias. Sin embargo, cada QID debe verificarse según su lógica de detección, el sistema operativo afectado y la documentación del fabricante.

Los hallazgos de configuración o aquellos que requieren una corrección específica se mantendrán separados de la actualización acumulativa.

### Secuencia de estados

`Planned → Validated → In Progress → Remediated → Verified`

- Planned: intervención planificada.
- Validated: aplicabilidad y requisitos confirmados.
- In Progress: intervención iniciada.
- Remediated: corrección aplicada.
- Verified: Qualys confirma que el QID ya no se detecta.
- Exception: existe una excepción documentada y justificada.

## 4. Documentación de REM-01

La campaña se desarrolla en:

`08-remediation/REM-01-windows-security-updates/`

Documentos principales:

- `REM-01-windows-security-updates.md`: metodología, alcance y justificación de la campaña.
- `APP01-remediation-procedure.md`: procedimiento técnico del servidor piloto.
- `REM-01_Windows_Security_Updates_Workbook.xlsx`: seguimiento de QID, KB, activos y cambios.

## 5. Evidencias

Las evidencias se almacenan en la carpeta correspondiente a cada campaña y activo.

Cada equipo dispone de un README propio para describir sus capturas, registros y resultados.

Se conservarán tres etapas:

- Evaluación previa a la remediación.
- Ejecución de las actualizaciones y cambios.
- Verificación posterior y reevaluación Qualys.

## 6. Criterio de cierre

Una campaña no se considera finalizada solamente porque se hayan instalado las actualizaciones.

El cierre requiere comprobar los cambios realizados, conservar evidencias, ejecutar una nueva evaluación y documentar las vulnerabilidades corregidas y las que continúan presentes.