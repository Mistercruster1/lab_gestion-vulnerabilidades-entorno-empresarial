# Laboratorio: Active Directory y DNS en Windows Server

## Descripción

Implementación de un entorno de dominio Windows mediante Windows Server, utilizando Active Directory Domain Services (AD DS) y DNS. El laboratorio contempla la creación de un dominio y bosque, administración de unidades organizativas (OU), grupos de seguridad y usuarios de prueba mediante PowerShell.

## 1. Entorno de laboratorio

| Parámetro | Configuración |
|---|---|
| Plataforma de virtualización | VMware |
| Controlador de dominio | DC01 |
| Dirección IP | 192.168.100.10 |
| Dominio | empresa.test |
| NetBIOS | EMPRESA |
| Rol del servidor | Active Directory y DNS |

## 2. Objetivos

- Instalar y configurar Active Directory Domain Services.
- Promover DC01 como controlador de dominio.
- Crear el dominio y bosque `empresa.test`.
- Validar los servicios de Active Directory y DNS.
- Comprobar las zonas DNS y los registros SRV.
- Crear unidades organizativas para administrar los objetos del dominio.
- Crear grupos globales de seguridad.
- Crear usuarios de prueba y asignarlos a sus respectivos grupos.

## 3. Arquitectura

DC01 aloja los servicios de Active Directory Domain Services y DNS. Los demás equipos representados en la arquitectura corresponden a activos previstos para las siguientes etapas del laboratorio.

**Arquitectura del laboratorio**

![Arquitectura del laboratorio](../../../diagrams/arquitectura-laboratorio.png)

## 4. Validación del dominio y del bosque

Se utilizaron los siguientes comandos para consultar la configuración del dominio y del bosque:

```powershell
Get-ADDomain
Get-ADForest
```

### Resultados obtenidos

| Parámetro | Resultado |
|---|---|
| DNSRoot | empresa.test |
| NetBIOSName | EMPRESA |
| DomainMode | Windows2016Domain |
| ForestMode | Windows2016Forest |
| PDC Emulator | DC01.empresa.test |
| RID Master | DC01.empresa.test |
| Infrastructure Master | DC01.empresa.test |
| Domain Naming Master | DC01.empresa.test |
| Schema Master | DC01.empresa.test |

Los roles FSMO del dominio y del bosque se encuentran alojados en DC01.empresa.test.

## 5. Validación de servicios

Se verificó el estado de los servicios esenciales del controlador de dominio:

```powershell
Get-Service NTDS,DNS,Netlogon,KDC
```

Los cuatro servicios se encontraron en estado `Running`.

| Servicio | Función |
|---|---|
| NTDS | Servicio de Active Directory Domain Services. |
| DNS | Resolución de nombres del dominio. |
| Netlogon | Soporte para autenticación y localización de controladores de dominio. |
| KDC | Servicio de distribución de claves Kerberos. |

## 6. Configuración y validación DNS

### 6.1. Configuración del cliente DNS

Se consultó la configuración DNS de las interfaces de red:

```powershell
Get-DnsClientServerAddress
```

DC01 utiliza su propio servicio DNS mediante las direcciones de loopback IPv4 `127.0.0.1` e IPv6 `::1`.

### 6.2. Consulta de zonas DNS

```powershell
Get-DnsServerZone
```

Se identificaron las siguientes zonas integradas en Active Directory:

- `empresa.test`
- `_msdcs.empresa.test`

También se observaron las zonas inversas especiales del sistema.

### 6.3. Validación del registro SRV de LDAP

Se ejecutó una consulta para comprobar la localización del servicio LDAP mediante DNS:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
```

Resultado obtenido:

| Parámetro | Resultado |
|---|---|
| Priority | 0 |
| Weight | 100 |
| Port | 389 |
| Hostname | dc01.empresa.test |
| IP | 192.168.100.10 |

La consulta permitió localizar el servicio LDAP asociado al controlador de dominio.

### 6.4. Diagnóstico DNS

```powershell
dcdiag /test:dns
```

Las pruebas `Connectivity` y `DNS` de DC01 fueron aprobadas. También se aprobó la prueba DNS del dominio `empresa.test`.

Estas verificaciones corresponden a las pruebas realizadas durante el laboratorio y no constituyen una auditoría exhaustiva de Active Directory o DNS.

## 7. Creación de unidades organizativas (OU)

### 7.1. Inventario inicial

Se consultaron las unidades organizativas existentes:

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

Inicialmente se identificó la OU predeterminada `Domain Controllers`.

### 7.2. Creación de la OU principal

```powershell
New-ADOrganizationalUnit -Name "Empresa" -Path "DC=empresa,DC=test"
```

### 7.3. Creación de las OU internas

```powershell
New-ADOrganizationalUnit -Name "Servidores" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Usuarios" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Grupos" -Path "OU=Empresa,DC=empresa,DC=test"
```

### 7.4. Verificación de la estructura

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

**Estructura organizativa implementada**

![Estructura de Active Directory](../../../diagrams/estructura-active-directory.png)

La estructura resultante contempla la OU `Domain Controllers`, que contiene el controlador DC01, y la OU principal `Empresa`, que contiene las unidades organizativas destinadas a servidores, estaciones de trabajo, usuarios y grupos.

DC01 permanece dentro de la OU predeterminada `Domain Controllers`.

## 8. Creación de grupos globales de seguridad

Se crearon tres grupos globales de seguridad dentro de `OU=Grupos`:

```powershell
New-ADGroup -Name "GG_IT_Admins" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"

New-ADGroup -Name "GG_Employees" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"

New-ADGroup -Name "GG_Support" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"
```

### Verificación

```powershell
Get-ADGroup -Filter * -SearchBase "OU=Grupos,OU=Empresa,DC=empresa,DC=test" |
Select-Object Name, GroupScope, GroupCategory
```

### Grupos implementados

| Grupo | Finalidad |
|---|---|
| GG_IT_Admins | Clasificación de usuarios del área de TI. |
| GG_Employees | Clasificación de usuarios generales. |
| GG_Support | Clasificación de usuarios del área de soporte. |

Los grupos creados corresponden a grupos globales de seguridad. Su creación no implica la asignación automática de privilegios administrativos sobre el dominio.

## 9. Creación de usuarios de prueba

Se crearon tres cuentas de usuario dentro de `OU=Usuarios`.

### Usuarios implementados

| Nombre | SamAccountName | UPN | Grupo asignado |
|---|---|---|---|
| Juan Silva | j.silva | j.silva@empresa.test | GG_IT_Admins |
| Maria Gonzalez | m.gonzalez | m.gonzalez@empresa.test | GG_Employees |
| Pedro Rojas | p.rojas | p.rojas@empresa.test | GG_Support |

### Solicitud de contraseña

```powershell
$Password = Read-Host "Ingrese una contraseña temporal" -AsSecureString
```

### Creación de cuentas

```powershell
New-ADUser -Name "Juan Silva" -SamAccountName "j.silva" -UserPrincipalName "j.silva@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true

New-ADUser -Name "Maria Gonzalez" -SamAccountName "m.gonzalez" -UserPrincipalName "m.gonzalez@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true

New-ADUser -Name "Pedro Rojas" -SamAccountName "p.rojas" -UserPrincipalName "p.rojas@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
```

La política de contraseñas del dominio se consultó mediante:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

### Incidencia: contraseña no válida

Durante la creación de las cuentas, la contraseña inicial de `j.silva` no cumplió la política de contraseñas del dominio. La cuenta quedó creada, pero deshabilitada.

La incidencia se resolvió estableciendo una nueva contraseña válida y habilitando la cuenta:

```powershell
$Password = Read-Host "Ingrese una nueva contraseña" -AsSecureString

Set-ADAccountPassword -Identity "j.silva" -Reset -NewPassword $Password

Enable-ADAccount -Identity "j.silva"
```

## 10. Asignación de usuarios a grupos

Se asignó cada usuario al grupo correspondiente:

```powershell
Add-ADGroupMember -Identity "GG_IT_Admins" -Members "j.silva"

Add-ADGroupMember -Identity "GG_Employees" -Members "m.gonzalez"

Add-ADGroupMember -Identity "GG_Support" -Members "p.rojas"
```

## 11. Verificación de usuarios y grupos

### 11.1. Estado de las cuentas

```powershell
Get-ADUser -Filter * -SearchBase "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -Properties Enabled |
Select-Object Name, SamAccountName, Enabled
```

Resultado final esperado y declarado para las cuentas creadas:

| Nombre | Cuenta | Enabled |
|---|---|---|
| Juan Silva | j.silva | True |
| Maria Gonzalez | m.gonzalez | True |
| Pedro Rojas | p.rojas | True |

### 11.2. Verificación de membresía

```powershell
Get-ADGroupMember -Identity "GG_IT_Admins"

Get-ADGroupMember -Identity "GG_Employees"

Get-ADGroupMember -Identity "GG_Support"
```

### 11.3. Consulta de grupos de una cuenta

```powershell
Get-ADPrincipalGroupMembership -Identity "j.silva" |
Select-Object Name
```

## 12. Registro de evidencias

Las capturas de pantalla y los resultados obtenidos durante la implementación se organizan en el directorio `evidence/` del repositorio.

| Archivo | Contenido | Ubicación |
|---|---|---|
| 01-domain-info.png | Información del dominio mediante Get-ADDomain. | evidence/01-active-directory/ |
| 02-forest-info.png | Información del bosque mediante Get-ADForest. | evidence/01-active-directory/ |
| 03-services.png | Estado de servicios AD DS, DNS, Netlogon y KDC. | evidence/01-active-directory/ |
| 04-dns-zones.png | Zonas DNS configuradas. | evidence/02-dns/ |
| 05-dns-srv.png | Resolución del registro SRV LDAP. | evidence/02-dns/ |
| 06-dcdiag-dns.png | Resultado del diagnóstico DNS. | evidence/02-dns/ |
| 07-ou-structure.png | Estructura de OU y Distinguished Names. | evidence/03-organizational-units/ |
| 08-security-groups.png | Grupos globales de seguridad. | evidence/04-users-and-groups/ |
| 09-test-users.png | Usuarios de prueba y estado de las cuentas. | evidence/04-users-and-groups/ |
| 10-group-membership.png | Membresía de los grupos de seguridad. | evidence/04-users-and-groups/ |

Los diagramas de arquitectura y estructura organizativa son representaciones visuales de la infraestructura y no sustituyen las evidencias de ejecución.

## 13. Estado de implementación

| Actividad | Estado |
|---|---|
| Creación del dominio y bosque empresa.test | Completado |
| Promoción de DC01 como controlador de dominio | Completado |
| Validación de servicios AD DS y DNS | Completado |
| Validación inicial de zonas y registros SRV | Completado |
| Diagnóstico DNS mediante DCDIAG | Completado |
| Creación de OU | Completado |
| Creación de grupos de seguridad | Completado |
| Creación de usuarios de prueba | Completado |
| Asignación de usuarios a grupos | Completado |
| Habilitación de j.silva tras corregir contraseña | Completado |

## 14. Próximas etapas

- Preparación de APP01 y FILE01.
- Configuración de DNS de los equipos miembros hacia `192.168.100.10`.
- Incorporación de los servidores al dominio.
- Organización de los servidores dentro de `OU=Servidores`.
- Incorporación de WS-USER01 y WS-USER02 al dominio.
- Instalación y configuración de Qualys Cloud Agent.
- Inventario y evaluación de vulnerabilidades.
- Análisis y priorización de hallazgos.
- Remediación y validación mediante nuevas evaluaciones.

## 15. Tecnologías utilizadas

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- PowerShell
- VMware