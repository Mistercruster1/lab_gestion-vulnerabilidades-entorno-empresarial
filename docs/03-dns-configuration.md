# 03. Configuración y validación del servicio DNS

## 1. Objetivo

Configurar y validar el servicio DNS asociado al dominio `empresa.test`, permitiendo la resolución de nombres de los equipos y la localización de los servicios de Active Directory.

El servicio DNS se implementó en DC01, que cumple simultáneamente las funciones de controlador de dominio y servidor DNS.

## 2. Configuración del servidor DNS

| Parámetro | Valor |
|---|---|
| Servidor DNS | DC01 |
| Dirección IP | 192.168.100.10 |
| Dominio | empresa.test |
| Tipo de zona | Integrada con Active Directory |
| Sistema operativo | Windows Server 2019 |

Los equipos miembros del dominio utilizan la dirección IP de DC01 como servidor DNS preferido.

## 3. Zonas DNS

Se configuró el servicio DNS para el dominio empresarial `empresa.test`.

La zona principal se encuentra integrada con Active Directory, permitiendo que sus registros se almacenen y repliquen mediante los mecanismos del directorio.

También se utiliza la información DNS asociada a Active Directory para localizar servicios como LDAP y los controladores de dominio.

## 4. Validación de la configuración DNS

Se utilizaron los siguientes comandos para comprobar el funcionamiento del servicio.

### 4.1. Consultar los servidores DNS configurados

```powershell
Get-DnsClientServerAddress
```

Este comando permite consultar los servidores DNS configurados en las interfaces de red del equipo.

### 4.2. Consultar las zonas DNS

```powershell
Get-DnsServerZone
```

Permite visualizar las zonas configuradas en el servidor DNS.

### 4.3. Consultar registros SRV de Active Directory

Se utilizó la siguiente consulta para comprobar la localización del servicio LDAP del dominio:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
```

La consulta permitió obtener el registro SRV asociado al servicio LDAP y comprobar que apuntaba al controlador de dominio:

`dc01.empresa.test`

Esta comprobación es importante porque los clientes utilizan los registros SRV para localizar los servicios de Active Directory.

### 4.4. Diagnóstico DNS del controlador de dominio

Se ejecutó:

```powershell
dcdiag /test:dns
```

Esta herramienta permite evaluar diferentes aspectos de la configuración DNS del controlador de dominio.

Durante las pruebas, DC01 superó las verificaciones de conectividad y las pruebas principales de DNS. Sin embargo, el diagnóstico también informó advertencias relacionadas con la configuración de forwarders y root hints:

- Los forwarders configurados no eran válidos.
- Se informó que los root hints y forwarders no estaban configurados correctamente o no respondían.
- Se registraron fallos en determinadas consultas PTR hacia servidores DNS externos.

Estos mensajes se deben distinguir de las comprobaciones satisfactorias de conectividad y resolución de los servicios internos del dominio.

## 5. Configuración DNS en los equipos miembros

Los equipos del laboratorio utilizan DC01 como servidor DNS preferido:

| Equipo | Servidor DNS |
|---|---|
| DC01 | 192.168.100.10 |
| APP01 | 192.168.100.10 |
| FILE01 | 192.168.100.10 |
| WS-USER01 | 192.168.100.10 |
| WS-USER02 | 192.168.100.10 |

Esta configuración permite que los equipos resuelvan los nombres internos y localicen los servicios del dominio `empresa.test`.

## 6. Importancia de DNS para Active Directory

DNS es un componente fundamental para el funcionamiento de Active Directory.

Los clientes utilizan registros DNS, especialmente registros SRV, para encontrar controladores de dominio y servicios como LDAP.

Una configuración DNS incorrecta puede impedir que los equipos localicen el controlador de dominio, autentiquen usuarios o completen correctamente su integración al dominio.

Por este motivo, se verificó la resolución de los registros SRV y la conectividad con DC01 antes de continuar con la integración de los equipos.

## 7. Resultado

Se configuró y validó el servicio DNS en DC01 para el dominio `empresa.test`.

Las consultas permitieron comprobar la disponibilidad de los registros asociados a Active Directory y la localización del controlador de dominio mediante el registro SRV de LDAP.

El diagnóstico también identificó observaciones en la configuración de resolución DNS externa, que se diferenciaron de la funcionalidad DNS interna requerida por el laboratorio.