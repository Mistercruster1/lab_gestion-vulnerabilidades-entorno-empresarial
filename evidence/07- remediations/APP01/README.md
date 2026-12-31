APP01 — Evidencias de gestión y remediación de vulnerabilidades
1. Objetivo
Esta carpeta reúne las evidencias de las campañas de evaluación y remediación de vulnerabilidades realizadas sobre el servidor APP01, dentro del laboratorio empresarial de gestión de vulnerabilidades.

El documento describe las intervenciones ejecutadas, el procedimiento seguido y los resultados observados en las campañas:
- REM-01: actualización de seguridad de Windows Server.
- REM-02: actualización de seguridad de VMware Tools.
- REM-03: análisis y remediación de las vulnerabilidades restantes (en preparación).
Las evidencias se organizan por campaña para conservar la trazabilidad entre la detección inicial, el análisis, la intervención técnica y la verificación posterior.
2. Información del activo
Parámetro	Valor
Hostname	APP01
FQDN	APP01.empresa.test
Dirección IP	192.168.100.20
Sistema operativo	Windows Server 2019 Standard Evaluation
Versión	10.0.17763
Arquitectura	64 bits
Dominio	empresa.test
Controlador de dominio	DC01 — 192.168.100.10
Plataforma de evaluación	Qualys VMDR / Qualys Cloud Agent
3. Organización de las evidencias
APP01/
├── README.md
├── REM01/
│   ├── 01-pre-remediation-assessment/
│   ├── 02-update-validation/
│   ├── 03-update-implementation/
│   ├── 04-post-remediation-verification/
│   └── 05-qualys-reassessment/
├── REM02/
│   ├── 01-pre-remediation-assessment/
│   ├── 02-update-validation/
│   ├── 03-update-implementation/
│   ├── 04-post-remediation-verification/
│   └── 05-qualys-reassessment/
└── REM03/
    └── (estructura por completar)
Los nombres de las subcarpetas deben mantenerse alineados con los directorios existentes en el repositorio. Cada campaña conserva sus propias capturas, transcripciones, exportaciones y documentos de análisis.
4. REM-01 — Actualizaciones de seguridad de Windows
4.1 Objetivo
Abordar detecciones de vulnerabilidades relacionadas con el nivel de actualización de Windows Server 2019 instalado en APP01, aplicando actualizaciones de seguridad y verificando posteriormente el estado del sistema.
4.2 Estado inicial
En la evaluación inicial se identificaron 59 relaciones QID–APP01 asociadas a la campaña REM-01. El sistema operativo se encontraba en:
- Sistema: Windows Server 2019 Standard Evaluation.
- Versión: 10.0.17763.
- Build inicial: 17763.3650.
- Arquitectura: 64 bits.
La selección de actualizaciones se realizó revisando el estado de Windows Update, las KB instaladas, los paquetes de mantenimiento y los requisitos previos aplicables.
4.3 Procedimiento realizado
1. Se recopiló información del sistema operativo y su compilación mediante PowerShell.
2. Se consultaron las actualizaciones instaladas con Get-HotFix.
3. Se revisaron paquetes de mantenimiento y componentes mediante DISM.
4. Se comprobó el estado de los servicios relacionados con Windows Update.
5. Se identificaron y aplicaron actualizaciones de Windows.
6. Se realizaron los reinicios requeridos durante el proceso.
7. Se verificó nuevamente la compilación, las KB instaladas y el estado operativo del servidor.
8. Se solicitó una nueva evaluación de vulnerabilidades mediante Qualys Cloud Agent.
9. Se revisaron los QID que permanecían activos después de las actualizaciones.
4.4 Resultado técnico posterior
Después de las actualizaciones, APP01 quedó documentado con:
- Build de Windows: 17763.9625.
- Actualización KB5143582 registrada entre las actualizaciones instaladas.
- Servicios principales de Windows Update comprobados.
- Conectividad con DC01 validada.
- Comprobaciones de reinicio pendiente realizadas.
La evaluación posterior de Qualys del 30-12-2026 mostró 10 QID únicos activos: 7 Confirmed y 3 Potential. La distribución fue de 4 QID de severidad 4 y 6 QID de severidad 3.

Criterio de interpretación: las 59 relaciones iniciales y los 10 QID únicos posteriores no se consideran por sí solos una comparación directa de vulnerabilidades corregidas. Para atribuir una remediación a REM-01 es necesario comparar cada QID con el mismo activo, alcance y filtros de Qualys.
5. REM-02 — Actualización de seguridad de VMware Tools
5.1 Objetivo
Actualizar VMware Tools en APP01 para abordar cuatro detecciones identificadas por Qualys asociadas a una versión anterior del componente.
5.2 Estado inicial
Durante la evaluación previa se identificó:
Parámetro	Valor inicial
VMware Tools	12.5.3.24819442
FileVersion de vmtoolsd.exe	12.5.3.52671
ProductVersion	12.5.3 build-24819442
Directorio	C:\Program Files\VMware\VMware Tools\
Los servicios observados antes de la actualización incluían:
- VGAuthService — VMware Alias Manager and Ticket Service.
- VM3DService — VMware SVGA Helper Service.
- VMTools — VMware Tools.
- vmvss — VMware Snapshot Provider.
5.3 QID identificados inicialmente
QID	Vulnerabilidad	Severidad	Estado inicial
389819	VMware Tools Denial-of-Service Vulnerability	3	Confirmed
386741	VMware Tools Local Privilege Escalation	4	Potential
389766	VMware Tools SAML Token Signature Bypass	3	Potential
385437	VMware Tools Improper Authorization	4	Confirmed
5.4 Procedimiento realizado
1. Se recopiló la versión inicial de VMware Tools desde el registro de Windows.
2. Se verificó la versión del ejecutable vmtoolsd.exe.
3. Se identificaron los servicios asociados a VMware Tools y sus estados.
4. Se preparó la intervención de actualización sobre la instalación existente, sin desinstalar manualmente la versión anterior.
5. Se ejecutó el instalador de VMware Tools 12.5.6 para Windows x64.
6. Después de la instalación se verificó la versión registrada en Windows y la versión del ejecutable principal.
7. Se comprobó el estado de los servicios de VMware.
8. Se consultaron indicadores de reinicio pendiente en el registro.
9. Se validó la conectividad entre APP01 y DC01.
10. Se generó una nueva evaluación de vulnerabilidades y se revisó el reporte posterior de Qualys.
5.5 Resultado técnico posterior
La verificación local confirmó:
Parámetro	Resultado posterior
VMware Tools	12.5.6.25941300
FileVersion de vmtoolsd.exe	12.5.6.52812
ProductVersion	12.5.6 build-25941300
VMTools	Running
VGAuthService	Running
VM3DService	Running
vmvss	Stopped — Manual
El sistema operativo continuó en Windows Server 2019 Standard Evaluation, build 17763, arquitectura de 64 bits.

Las dos comprobaciones de reinicio pendiente consultadas devolvieron False:
- ComponentBasedServicingRebootPending
- WindowsUpdateRebootRequired
La prueba de conectividad con DC01 (192.168.100.10) obtuvo cuatro respuestas de cuatro solicitudes.
5.6 Resultado de Qualys posterior
El reporte recibido el 31-12-2026 no incluyó los cuatro QID de VMware Tools identificados inicialmente:
- 389819
- 386741
- 389766
- 385437
El mismo reporte listó seis detecciones restantes:
QID	Hallazgo	Severidad
378332	Microsoft WinVerifyTrust Signature Validation	4
91462	Spectre/Meltdown Registry Configuration	4
105228	Built-in Guest Account Not Renamed	3
90043	SMB Signing Disabled	3
378985	Sweet32 TLS	3
90044	Allowed Null Session	3
Limitación de alcance: el CSV posterior recibido no muestra una columna visible con hostname, dirección IP o identificador de activo que permita confirmar por sí solo que el reporte corresponde exclusivamente a APP01. Por ello, la ausencia de los cuatro QID es un resultado favorable y consistente con la actualización, pero el cierre formal de REM-02 requiere confirmar el activo y el alcance de la reevaluación en Qualys.
6. REM-03 — Vulnerabilidades restantes
Las seis detecciones del reporte posterior se han considerado candidatas para una nueva campaña de análisis y remediación. Antes de modificar configuraciones, cada QID debe validarse en el activo y analizarse individualmente.

QID candidatos:
- 378332 — Microsoft WinVerifyTrust Signature Validation.
- 91462 — Spectre/Meltdown Registry Configuration.
- 105228 — Built-in Guest Account Not Renamed.
- 90043 — SMB Signing Disabled.
- 378985 — Sweet32 TLS.
- 90044 — Allowed Null Session.
El procedimiento previsto para cada hallazgo es:
1. Confirmar el alcance y la detección en Qualys.
2. Recopilar evidencia técnica previa en APP01.
3. Investigar la causa y el criterio de detección del QID.
4. Evaluar impacto, dependencias y posibles efectos operacionales.
5. Definir y aplicar una medida correctiva controlada.
6. Verificar localmente el cambio.
7. Ejecutar una nueva evaluación de Qualys.
8. Comparar el resultado antes/después y documentar el estado final.
No se aplicarán cambios en bloque ni se declarará corregido un QID sin evidencia técnica y reevaluación.
7. Criterios generales de documentación y cierre
- Cada evidencia debe corresponder a una comprobación real realizada en APP01.
- Conservar transcripciones de PowerShell, exportaciones de Qualys y capturas relevantes.
- Registrar versiones, KB, fechas y estados tal como aparecen en las herramientas.
- Separar detecciones Confirmed y Potential.
- Comparar reportes con el mismo activo, filtros y alcance.
- No atribuir una reducción de detecciones a una campaña sin conciliación de QID.
- Mantener separadas la verificación local de una actualización y la confirmación de remediación en Qualys.
8. Resumen del estado de APP01
Campaña	Intervención	Estado documentado
REM-01	Actualizaciones de seguridad de Windows	Actualizaciones y verificación técnica realizadas; QID residuales analizados
REM-02	Actualización de VMware Tools 12.5.3 a 12.5.6	Actualización y verificación local realizadas; confirmación del alcance de Qualys pendiente
REM-03	Análisis y remediación de detecciones restantes	En preparación; evaluación individual de QID pendiente
9. Evidencias principales
REM-01
- Evaluación previa de Windows Update.
- Validación de actualizaciones y KB.
- Evidencias de implementación.
- Validación posterior del sistema.
- Exportaciones y análisis de Qualys.
REM-02
- REM-02-APP01-PreUpdate-Validation.txt
- REM-02-APP01-PostUpdate-Validation.txt
- REM-02-APP01-Qualys-PostUpdate-Summary.txt
- Exportación AV_asset_vulnerabilities_umayr5np_20261231.csv
REM-03
- Se incorporarán evidencias de evaluación previa, análisis, implementación, verificación y reevaluación para cada QID intervenido.