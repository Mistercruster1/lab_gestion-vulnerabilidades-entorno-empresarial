# Gestión de vulnerabilidades en un entorno empresarial

## Descripción del proyecto

Este proyecto consiste en la implementación de un laboratorio empresarial virtualizado para practicar procesos de gestión de vulnerabilidades (*Vulnerability Management*), evaluación de riesgos, priorización, remediación y validación de seguridad.

El laboratorio está diseñado con cinco máquinas virtuales que representan una infraestructura empresarial. Se utilizarán tecnologías de Windows Server, Active Directory, DNS y Qualys VMDR para desarrollar un flujo de trabajo de gestión de vulnerabilidades.

## Objetivos

- Implementar una infraestructura empresarial virtualizada.
- Configurar Active Directory y DNS.
- Administrar usuarios, grupos y equipos mediante Active Directory.
- Integrar servidores y estaciones de trabajo al dominio.
- Implementar Qualys Cloud Agent en los activos.
- Realizar inventario y evaluación de vulnerabilidades.
- Analizar y priorizar hallazgos según su criticidad y riesgo.
- Aplicar medidas de remediación.
- Ejecutar nuevas evaluaciones para validar los resultados.

## Arquitectura del laboratorio

| Equipo | Función | Estado |
|---|---|---|
| DC01 | Windows Server, Active Directory y DNS | Configurado |
| APP01 | Servidor de aplicaciones | Pendiente |
| FILE01 | Servidor de archivos | Pendiente |
| WS-USER01 | Estación de trabajo | Pendiente |
| WS-USER02 | Estación de trabajo | Pendiente |

**Dominio:** `empresa.test`  
**Controlador de dominio:** `DC01`  
**Dirección IP de DC01:** `192.168.100.10`  
**Virtualización:** VMware

## Tecnologías y herramientas

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell
- VMware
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

Documentación: [Active Directory y DNS](docs/01-active-directory-dns/README.md)

### Etapa 2. Integración de equipos al dominio

- [ ] Preparación de servidores y estaciones de trabajo.
- [ ] Configuración DNS en equipos miembros.
- [ ] Unión de equipos al dominio.
- [ ] Organización de equipos en sus respectivas OU.
- [ ] Validación de autenticación y conectividad.

Documentación: [Integración de equipos](docs/02-integracion-equipos-dominio/README.md)

### Etapa 3. Implementación de Qualys VMDR

- [ ] Preparación de la plataforma.
- [ ] Instalación de Qualys Cloud Agent.
- [ ] Registro e identificación de activos.
- [ ] Verificación de comunicación con la plataforma.

Documentación: [Implementación de Qualys VMDR](docs/03-qualys-vmdr/README.md)

### Etapa 4. Evaluación y análisis de vulnerabilidades

- [ ] Ejecución de evaluaciones.
- [ ] Identificación de vulnerabilidades.
- [ ] Análisis de severidad y riesgo.
- [ ] Priorización de hallazgos.

Documentación: [Evaluación de vulnerabilidades](docs/04-evaluacion-vulnerabilidades/README.md)

### Etapa 5. Remediación y validación

- [ ] Selección de vulnerabilidades para remediar.
- [ ] Aplicación de medidas correctivas.
- [ ] Nueva evaluación de los activos.
- [ ] Comparación de resultados antes y después.
- [ ] Documentación de los resultados.

Documentación: [Remediación y validación](docs/05-remediacion-y-validacion/README.md)

## Evidencias

El directorio `evidence/` contiene capturas de pantalla y resultados de las pruebas realizadas durante las distintas etapas del laboratorio.

## Alcance

Este es un laboratorio educativo desarrollado en un entorno virtual controlado. Su finalidad es practicar la administración de infraestructura Windows, la gestión de vulnerabilidades y la validación de medidas de seguridad.

El proyecto se irá actualizando a medida que se implementen y documenten las distintas etapas.