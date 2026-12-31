# Gestión de vulnerabilidades en un entorno empresarial

## Descripción del proyecto

Este proyecto consiste en la implementación de un laboratorio empresarial virtualizado para practicar procesos de gestión de vulnerabilidades (*Vulnerability Management*), evaluación de riesgos, priorización, remediación y validación de seguridad.

El laboratorio representa una infraestructura empresarial de cinco máquinas virtuales y utiliza Windows Server, Active Directory, DNS, VMware y Qualys VMDR para desarrollar un flujo de trabajo de gestión de vulnerabilidades.

## Objetivos

- Implementar una infraestructura empresarial virtualizada.
- Configurar Active Directory y DNS.
- Administrar usuarios, grupos y equipos mediante Active Directory.
- Integrar servidores y estaciones de trabajo al dominio.
- Implementar Qualys Cloud Agent en los activos.
- Realizar inventario y evaluación de vulnerabilidades.
- Analizar y priorizar hallazgos según su criticidad y riesgo.
- Aplicar medidas de remediación controladas.
- Ejecutar nuevas evaluaciones para validar los resultados.
- Documentar evidencias y mantener trazabilidad de cada campaña.

## Arquitectura del laboratorio

| Equipo | Función | Dirección IP | Estado |
|---|---|---:|---|
| DC01 | Windows Server, Active Directory y DNS | 192.168.100.10 | Configurado |
| APP01 | Servidor de aplicaciones | 192.168.100.20 | Configurado; campañas REM-01 y REM-02 ejecutadas |
| FILE01 | Servidor de archivos | 192.168.100.30 | Implementación / evaluación pendiente |
| WS-USER01 | Estación de trabajo | 192.168.100.40 | Implementación / evaluación pendiente |
| WS-USER02 | Estación de trabajo | 192.168.100.50 | Implementación / evaluación pendiente |

**Dominio:** `empresa.test`  
**Controlador de dominio:** `DC01`  
**Dirección IP de DC01:** `192.168.100.10`  
**Virtualización:** VMware Workstation  
**Red del laboratorio:** `192.168.100.0/24`

## Tecnologías y herramientas

- Windows Server 2019
- Windows 11
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell
- VMware Workstation y VMware Tools
- Qualys VMDR
- Qualys Cloud Agent

## Desarrollo del proyecto

### Etapa 1. Infraestructura y Active Directory

- [x] Preparación inicial de DC01.
- [x] Instalación y configuración de Active Directory.
- [x] Creación del dominio `empresa.test`.
- [x] Configuración del servicio DNS.
- [x] Validación de registros DNS y registros SRV.
- [x] Creación de unidades organizativas (OU).
- [x] Creación de grupos de seguridad.
- [x] Creación de usuarios de prueba.
- [x] Validación de servicios y diagnóstico DNS.

Documentación: `docs/01-active-directory-dns/README.md`

### Etapa 2. Integración de equipos al dominio

- [ ] Preparación y validación de todos los servidores y estaciones de trabajo.
- [ ] Configuración DNS en equipos miembros.
- [ ] Unión de los equipos restantes al dominio.
- [ ] Organización de equipos en sus respectivas OU.
- [ ] Validación de autenticación y conectividad.

Documentación: `docs/02-integracion-equipos-dominio/README.md`

### Etapa 3. Implementación de Qualys VMDR

- [x] Implementación de Qualys Cloud Agent en APP01.
- [x] Registro de APP01 en Qualys.
- [x] Habilitación y comprobación del módulo VM en APP01.
- [ ] Completar la incorporación y validación de los demás activos.
- [x] Obtener exportaciones de vulnerabilidades para el análisis inicial.

Documentación: `docs/03-qualys-vmdr/README.md`

### Etapa 4. Evaluación y análisis de vulnerabilidades

- [x] Evaluación inicial de vulnerabilidades.
- [x] Identificación y clasificación de QID.
- [x] Análisis de severidad y estado Confirmed/Potential.
- [x] Priorización de hallazgos para APP01.
- [x] Preparación de campañas de remediación.

Documentación: `docs/04-evaluacion-vulnerabilidades/README.md`

### Etapa 5. Remediación y validación

#### REM-01 — Actualizaciones de seguridad de Windows en APP01

- [x] Evaluación previa del sistema operativo y actualizaciones.
- [x] Validación de actualizaciones aplicables.
- [x] Instalación de actualizaciones de Windows.
- [x] Verificación técnica posterior.
- [x] Reevaluación posterior en Qualys.
- [x] Análisis de detecciones que permanecen activas.

La compilación de APP01 documentada después de las actualizaciones fue `17763.9625`. La evaluación posterior del 30-12-2026 mostró 10 QID únicos activos (7 Confirmed y 3 Potential). La comparación con las 59 relaciones QID–APP01 del inventario inicial requiere conciliación individual de QID, filtros y alcance; no se interpreta automáticamente como 49 vulnerabilidades corregidas.

Evidencias: `evidence/07-vulnerability-remediation/REM01/`

#### REM-02 — Actualización de seguridad de VMware Tools en APP01

- [x] Identificación de cuatro QID asociados a VMware Tools.
- [x] Evaluación previa de la versión instalada y servicios.
- [x] Actualización de VMware Tools de `12.5.3.24819442` a `12.5.6.25941300`.
- [x] Verificación local de `vmtoolsd.exe` versión `12.5.6.52812`.
- [x] Comprobación de servicios principales y conectividad con DC01.
- [x] Exportación y análisis de un reporte posterior de Qualys.
- [ ] Confirmar que el reporte posterior corresponde exclusivamente a APP01 y que el análisis se completó con el mismo alcance.

Los cuatro QID inicialmente asociados a VMware Tools —389819, 386741, 389766 y 385437— no aparecen en el reporte posterior recibido del 31-12-2026. El CSV recibido lista seis detecciones restantes. La ausencia en ese reporte es un resultado favorable, pero el cierre formal de REM-02 queda sujeto a confirmar el alcance del reporte y la reevaluación del activo.

Evidencias: `evidence/07-vulnerability-remediation/REM02/`

#### REM-03 — Análisis y remediación de vulnerabilidades restantes

Estado: **En preparación / evaluación inicial pendiente**.

El reporte posterior recibido lista los siguientes QID candidatos para análisis:

| QID | Hallazgo | Severidad |
|---|---|---:|
| 378332 | Microsoft WinVerifyTrust Signature Validation | 4 |
| 91462 | Spectre/Meltdown Registry Configuration | 4 |
| 105228 | Built-in Guest Account Not Renamed | 3 |
| 90043 | SMB Signing Disabled | 3 |
| 378985 | Sweet32 TLS | 3 |
| 90044 | Allowed Null Session | 3 |

Estos QID deben validarse contra el activo y el alcance del reporte antes de iniciar cambios. La remediación se realizará individualmente, recopilando evidencia previa, evaluando impacto, aplicando el cambio aprobado y verificando el resultado mediante Qualys.

Evidencias previstas: `evidence/07-vulnerability-remediation/REM03/`

Documentación general: `docs/05-remediacion-y-validacion/README.md`

## Estado general del proyecto

| Área | Estado |
|---|---|
| Infraestructura base y DC01 | Configurado |
| Integración de todos los equipos al dominio | En progreso |
| Qualys Cloud Agent en APP01 | Implementado |
| Evaluación inicial de APP01 | Realizada |
| REM-01 — Windows Security Updates | Ejecutada; resultados documentados |
| REM-02 — VMware Tools | Actualización y verificación local realizadas; cierre Qualys por confirmar |
| REM-03 — Vulnerabilidades restantes | En preparación |

## Evidencias

El directorio `evidence/` conserva capturas, exportaciones de Qualys, transcripciones de PowerShell y otros resultados técnicos de las pruebas realizadas.

Las campañas de remediación se organizan bajo `evidence/07-vulnerability-remediation/`, separando las evidencias de REM-01, REM-02 y REM-03. Dentro de cada campaña se documenta el activo intervenido y las etapas de evaluación previa, validación, implementación, verificación posterior y reevaluación cuando corresponda.

## Criterios de validación

- No declarar una vulnerabilidad corregida únicamente por instalar una actualización o cambiar una configuración.
- Confirmar los resultados mediante evidencia técnica y reevaluación de Qualys.
- Comparar reportes con el mismo activo, filtros y alcance.
- Mantener separados los resultados Confirmed y Potential.
- Documentar cualquier limitación de los datos o diferencias entre exportaciones.
- Realizar cambios de manera controlada y conservar evidencia antes/después.

## Alcance

Este es un laboratorio educativo desarrollado en un entorno virtual controlado. Su finalidad es practicar la administración de infraestructura Windows, la gestión de vulnerabilidades, el análisis de riesgos y la validación de medidas de seguridad.

El proyecto se actualizará a medida que se incorporen activos y se completen nuevas campañas de remediación.
