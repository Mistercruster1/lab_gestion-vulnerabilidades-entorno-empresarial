# 01. Diseño e implementación de la infraestructura del laboratorio

## 1. Objetivo

Diseñar e implementar una infraestructura empresarial virtualizada que permita simular un entorno corporativo compuesto por servidores y estaciones de trabajo Windows.

Esta infraestructura constituye la base para implementar servicios de directorio, resolución de nombres, administración centralizada e integración con Qualys VMDR.

## 2. Plataforma de virtualización

Para construir el entorno se utilizó VMware Workstation, permitiendo ejecutar múltiples máquinas virtuales independientes sobre un mismo equipo físico.

La infraestructura utiliza una red virtual NAT mediante el adaptador VMnet8, proporcionando conectividad entre las máquinas virtuales y acceso a redes externas a través del equipo anfitrión.

## 3. Configuración de red

Se definió una red privada para el laboratorio con el siguiente direccionamiento:

| Parámetro | Configuración |
|---|---|
| Red | 192.168.100.0/24 |
| Máscara de subred | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| Adaptador virtual | VMnet8 |
| Tipo de conexión | NAT |
| Dominio | empresa.test |
| Servidor DNS interno | 192.168.100.10 |

El direccionamiento se distribuyó entre los equipos para mantener una identificación consistente de los servidores y estaciones de trabajo.

## 4. Inventario de máquinas virtuales

La infraestructura quedó compuesta por cinco máquinas virtuales:

| Equipo | Dirección IP | Sistema operativo | Función |
|---|---|---|---|
| DC01 | 192.168.100.10 | Windows Server 2019 | Controlador de dominio y DNS |
| APP01 | 192.168.100.20 | Windows Server 2019 | Servidor de aplicaciones |
| FILE01 | 192.168.100.30 | Windows Server 2019 | Servidor de archivos |
| WS-USER01 | 192.168.100.40 | Windows 11 | Estación de trabajo |
| WS-USER02 | 192.168.100.50 | Windows 11 | Estación de trabajo |

### 4.1. DC01

DC01 cumple la función de controlador de dominio principal del entorno empresarial. En este servidor se implementaron Active Directory Domain Services y DNS.

Dirección IP: `192.168.100.10`

### 4.2. APP01

Servidor destinado a representar un equipo de infraestructura empresarial utilizado para alojar aplicaciones y servicios internos.

Dirección IP: `192.168.100.20`

### 4.3. FILE01

Servidor destinado a representar un servicio corporativo de almacenamiento y administración de archivos.

Dirección IP: `192.168.100.30`

### 4.4. WS-USER01 y WS-USER02

Estaciones de trabajo Windows 11 que representan los equipos utilizados por los usuarios de la organización.

Direcciones IP:

- WS-USER01: `192.168.100.40`
- WS-USER02: `192.168.100.50`

## 5. Arquitectura lógica

La infraestructura utiliza DC01 como punto central para los servicios de directorio y resolución DNS. Los demás equipos se integran al dominio empresarial y utilizan el servicio DNS interno para localizar los recursos del dominio.

La arquitectura permite organizar los activos según su función y realizar posteriormente actividades de inventario y evaluación de vulnerabilidades.

## 6. Validación de conectividad

La conectividad de red se comprueba mediante herramientas nativas de Windows.

Consulta de configuración IP:

```powershell
ipconfig /all
```

Comprobación de conectividad con el gateway:

```powershell
ping 192.168.100.2
```

Comprobación de conectividad con el controlador de dominio:

```powershell
ping 192.168.100.10
```

Consulta de la configuración DNS:

```powershell
Get-DnsClientServerAddress
```

Estos comandos permiten revisar la configuración de red y comprobar la conectividad entre los equipos del laboratorio.

## 7. Resultado

Se implementó una infraestructura virtualizada de cinco equipos Windows dentro de una red privada NAT.

La distribución de direcciones IP y funciones permitió establecer una arquitectura empresarial de laboratorio, utilizada posteriormente para desplegar Active Directory, DNS e integrar los equipos al dominio `empresa.test`.

Esta infraestructura sirvió como base para la implementación de Qualys VMDR y la evaluación centralizada de vulnerabilidades.