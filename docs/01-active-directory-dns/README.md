# Laboratorio: Active Directory y DNS en Windows Server

Proyecto práctico para implementar un dominio Windows, validar DNS y administrar OU, grupos y usuarios mediante PowerShell.

**Entorno:** VMware  
**Controlador de dominio:** DC01  
**IP:** `192.168.100.10`  
**Dominio:** `empresa.test`  
**NetBIOS:** `EMPRESA`

## 1. Objetivos

- Implementar AD DS y promover DC01 como controlador de dominio.
- Crear el dominio y bosque `empresa.test`.
- Validar servicios de AD DS y DNS.
- Comprobar zonas DNS y registros SRV.
- Crear OU, grupos globales de seguridad y usuarios de prueba.

## 2. Arquitectura

![Arquitectura del laboratorio](../../diagrams/arquitectura-laboratorio.png)

DC01 aloja AD DS y DNS. Los servidores y estaciones indicados en el diagrama son activos previstos para las siguientes etapas; todavía deben incorporarse al dominio.

## 3. Validar el dominio y el bosque

```powershell
Get-ADDomain
Get-ADForest
```

Valores observados:
- `DNSRoot`: `empresa.test`
- `NetBIOSName`: `EMPRESA`
- `DomainMode`: `Windows2016Domain`
- `ForestMode`: `Windows2016Forest`
- Roles FSMO del dominio y del bosque alojados en `DC01.empresa.test`.

## 4. Comprobar servicios

```powershell
Get-Service NTDS,DNS,Netlogon,KDC
```

Los cuatro servicios se encontraron en estado `Running`.

- `NTDS`: Active Directory Domain Services.
- `DNS`: resolución de nombres.
- `Netlogon`: soporte de autenticación y localización de DC.
- `KDC`: Kerberos Key Distribution Center.

## 5. Validación DNS

```powershell
Get-DnsClientServerAddress
Get-DnsServerZone
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
dcdiag /test:dns
```

Comprobaciones realizadas:
- DC01 consulta su DNS local mediante loopback (`127.0.0.1` y `::1`).
- Se encontraron las zonas integradas en AD `empresa.test` y `_msdcs.empresa.test`.
- El SRV LDAP resolvió a `dc01.empresa.test`, puerto `389`, dirección `192.168.100.10`.
- `dcdiag /test:dns` pasó las pruebas `Connectivity` y `DNS` de DC01 y la prueba DNS del dominio.

Estas pruebas cubren las comprobaciones realizadas en este laboratorio; no representan una auditoría exhaustiva de AD DS/DNS.

## 6. Crear la estructura de OU

Inventario inicial:

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

Inicialmente solo aparecía `Domain Controllers`.

Crear OU principal:

```powershell
New-ADOrganizationalUnit -Name "Empresa" -Path "DC=empresa,DC=test"
```

Crear OU internas:

```powershell
New-ADOrganizationalUnit -Name "Servidores" -Path "OU=Empresa,DC=empresa,DC=test"
New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Empresa,DC=empresa,DC=test"
New-ADOrganizationalUnit -Name "Usuarios" -Path "OU=Empresa,DC=empresa,DC=test"
New-ADOrganizationalUnit -Name "Grupos" -Path "OU=Empresa,DC=empresa,DC=test"
```

Verificar:

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

![Estructura de OU](../../diagrams/estructura-active-directory.png)

**Importante:** DC01 permanece en la OU especial `Domain Controllers`; no moverlo a `Empresa`.

## 7. Crear grupos globales de seguridad

```powershell
New-ADGroup -Name "GG_IT_Admins" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"
New-ADGroup -Name "GG_Employees" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"
New-ADGroup -Name "GG_Support" -GroupScope Global -GroupCategory Security -Path "OU=Grupos,OU=Empresa,DC=empresa,DC=test"
```

Verificar:

```powershell
Get-ADGroup -Filter * -SearchBase "OU=Grupos,OU=Empresa,DC=empresa,DC=test" |
Select-Object Name, GroupScope, GroupCategory
```

| Grupo | Uso |
|---|---|
| `GG_IT_Admins` | Personal de TI |
| `GG_Employees` | Usuarios generales |
| `GG_Support` | Personal de soporte |

El grupo `GG_IT_Admins` no otorga privilegios de administrador del dominio por su nombre. No se agregaron estas cuentas a `Domain Admins`.

## 8. Crear usuarios de prueba

| Nombre | Cuenta | UPN | Grupo |
|---|---|---|---|
| Juan Silva | `j.silva` | `j.silva@empresa.test` | `GG_IT_Admins` |
| Maria Gonzalez | `m.gonzalez` | `m.gonzalez@empresa.test` | `GG_Employees` |
| Pedro Rojas | `p.rojas` | `p.rojas@empresa.test` | `GG_Support` |

Solicitar contraseña segura:

```powershell
$Password = Read-Host "Ingrese una contraseña temporal" -AsSecureString
```

Crear cuentas:

```powershell
New-ADUser -Name "Juan Silva" -SamAccountName "j.silva" -UserPrincipalName "j.silva@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true

New-ADUser -Name "Maria Gonzalez" -SamAccountName "m.gonzalez" -UserPrincipalName "m.gonzalez@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true

New-ADUser -Name "Pedro Rojas" -SamAccountName "p.rojas" -UserPrincipalName "p.rojas@empresa.test" -Path "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" -AccountPassword $Password -Enabled $true -ChangePasswordAtLogon $true
```

La contraseña debe cumplir la política efectiva del dominio. Consultarla con:

```powershell
Get-ADDefaultDomainPasswordPolicy
```

### Incidencia encontrada: contraseña no válida

Durante el laboratorio, la cuenta `j.silva` quedó creada pero deshabilitada debido a que la contraseña inicial no cumplía la política. Se corrigió estableciendo una contraseña válida y habilitando la cuenta:

```powershell
$Password = Read-Host "Ingrese una nueva contraseña" -AsSecureString
Set-ADAccountPassword -Identity "j.silva" -Reset -NewPassword $Password
Enable-ADAccount -Identity "j.silva"
```

No publiques contraseñas reales ni las incluyas en el repositorio.

## 9. Asignar usuarios a grupos

```powershell
Add-ADGroupMember -Identity "GG_IT_Admins" -Members "j.silva"
Add-ADGroupMember -Identity "GG_Employees" -Members "m.gonzalez"
Add-ADGroupMember -Identity "GG_Support" -Members "p.rojas"
```

## 10. Verificar usuarios y pertenencia a grupos

```powershell
Get-ADUser -Filter * -SearchBase "OU=Usuarios,OU=Empresa,DC=empresa,DC=test" |
Select-Object Name, SamAccountName, Enabled
```

Resultado final esperado:

```text
Name           SamAccountName Enabled
----           -------------- -------
Juan Silva     j.silva        True
Maria Gonzalez m.gonzalez     True
Pedro Rojas    p.rojas         True
```

Consultar miembros:

```powershell
Get-ADGroupMember -Identity "GG_IT_Admins"
Get-ADGroupMember -Identity "GG_Employees"
Get-ADGroupMember -Identity "GG_Support"
```

Consultar grupos de una cuenta:

```powershell
Get-ADPrincipalGroupMembership -Identity "j.silva" |
Select-Object Name
```

## 11. Evidencias que debes agregar

Guarda capturas reales de tu VM en las carpetas `evidence/` de la raíz del repositorio. Los diagramas de la carpeta `diagrams/` son material ilustrativo de arquitectura, no sustituyen las capturas de ejecución:

| Archivo sugerido | Evidencia |
|---|---|
| `01-domain-info.png` | `Get-ADDomain` (en `evidence/01-active-directory/`) |
| `02-forest-info.png` | `Get-ADForest` (en `evidence/01-active-directory/`) |
| `03-services.png` | Servicios NTDS, DNS, Netlogon y KDC (en `evidence/01-active-directory/`) |
| `04-dns-zones.png` | `Get-DnsServerZone` (en `evidence/02-dns/`) |
| `05-dns-srv.png` | Consulta SRV LDAP (en `evidence/02-dns/`) |
| `06-dcdiag-dns.png` | `dcdiag /test:dns` (en `evidence/02-dns/`) |
| `07-ou-structure.png` | OU y Distinguished Names (en `evidence/03-organizational-units/`) |
| `08-security-groups.png` | Grupos creados (en `evidence/04-users-and-groups/`) |
| `09-test-users.png` | Usuarios y estado `Enabled` (en `evidence/04-users-and-groups/`) |
| `10-group-membership.png` | Miembros de cada grupo (en `evidence/04-users-and-groups/`) |

Los diagramas SVG de `assets/` son ilustraciones de arquitectura, no capturas reales de la consola. No presentes salidas simuladas como evidencia de ejecución.

## 12. Estado del proyecto

- [x] Dominio y bosque `empresa.test`.
- [x] DC01 promovido como controlador de dominio.
- [x] Servicios AD DS y DNS comprobados.
- [x] Zonas DNS, SRV LDAP y diagnóstico DNS inicial comprobados.
- [x] OU `Empresa` y OU internas creadas.
- [x] Grupos globales de seguridad creados.
- [x] Tres usuarios de prueba creados.
- [x] Usuarios asignados a sus grupos.
- [x] `j.silva` habilitado tras corregir su contraseña.

### Próxima etapa

- [ ] Preparar `APP01` y `FILE01`.
- [ ] Configurar DNS de equipos miembro hacia `192.168.100.10`.
- [ ] Unir servidores al dominio y mover sus objetos a `OU=Servidores`.
- [ ] Incorporar `WS-USER01` y `WS-USER02`.
- [ ] Instalar Qualys Cloud Agent.
- [ ] Inventariar activos, evaluar vulnerabilidades, priorizar y documentar remediaciones.

## 13. Tecnologías

Windows Server · Active Directory Domain Services · DNS · PowerShell · VMware
