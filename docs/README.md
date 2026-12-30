# Documentación técnica del laboratorio

Esta carpeta contiene la documentación técnica del proyecto de implementación de un entorno empresarial virtualizado y gestión de vulnerabilidades mediante Qualys VMDR.

Los documentos describen la arquitectura del laboratorio, la configuración de los servicios de infraestructura, la integración de los equipos al dominio y la implementación de la plataforma de gestión de vulnerabilidades.

## Índice de documentación

| Documento | Descripción |
|---|---|
| [01 - Infraestructura del laboratorio](01-lab-infrastructure.md) | Arquitectura, virtualización, direccionamiento IP y distribución de máquinas virtuales. |
| [02 - Active Directory](02-active-directory.md) | Configuración del controlador de dominio y creación del dominio empresarial. |
| [03 - Configuración DNS](03-dns-configuration.md) | Configuración del servicio DNS y validación de resolución de nombres. |
| [04 - Integración al dominio](04-domain-integration.md) | Estructura organizacional, usuarios, grupos e integración de servidores y estaciones de trabajo. |
| [05 - Implementación de Qualys](05-qualys-implementation.md) | Instalación, activación y verificación de Qualys Cloud Agent. |
| [06 - Evaluación de vulnerabilidades](06-vulnerability-assessment.md) | Proceso de evaluación y revisión de detecciones mediante Qualys VMDR. |
| [07 - Línea base de vulnerabilidades](07-vulnerability-baseline.md) | Análisis de resultados iniciales y estado de seguridad previo a la remediación. |

## Objetivo del proyecto

Construir un entorno empresarial virtualizado compuesto por servidores Windows y estaciones de trabajo integrados en un dominio de Active Directory, e implementar Qualys VMDR para centralizar el inventario de activos, evaluar vulnerabilidades y establecer una línea base de seguridad.

## Organización de las evidencias

Las capturas de pantalla, resultados de configuración y archivos generados durante las actividades se encuentran organizados en la carpeta `evidence/` del repositorio.

Cada etapa dispone de su propio README para describir las evidencias correspondientes.

## Alcance

El laboratorio comprende las siguientes actividades:

1. Diseño y configuración de la infraestructura virtual.
2. Implementación de Active Directory.
3. Configuración y validación del servicio DNS.
4. Creación de la estructura organizacional e integración de equipos al dominio.
5. Implementación de Qualys Cloud Agent.
6. Evaluación de vulnerabilidades mediante Qualys VMDR.
7. Análisis de resultados y establecimiento de la línea base para la remediación.

La documentación refleja las actividades realizadas en el entorno de laboratorio y sus resultados observados.