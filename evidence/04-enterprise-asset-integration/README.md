# 04 - Integración de activos empresariales

## 1. Objetivo

Incorporar servidores y estaciones de trabajo al dominio de Active Directory previamente configurado, con el propósito de construir un entorno empresarial centralizado que permita administrar e identificar los activos de la infraestructura.

Esta etapa contempla la integración de:

- APP01: servidor de aplicaciones.
- FILE01: servidor de archivos.
- WS-USER01: estación de trabajo.
- WS-USER02: estación de trabajo.

La infraestructura servirá como entorno de pruebas para implementar posteriormente Qualys VMDR, realizar inventario de activos, identificar vulnerabilidades y evaluar los riesgos de seguridad.

## 2. Infraestructura

### 2.1. Configuración de red

La infraestructura utiliza una red virtual NAT de VMware Workstation mediante el adaptador VMnet8.

| Parámetro | Configuración |
|---|---|
| Red virtual | VMnet8 (NAT) |
| Subred | 192.168.100.0/24 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| Dominio | empresa.test |
| Controlador de dominio | DC01 |
| Dirección IP de DC01 | 192.168.100.10 |
| Servidor DNS para los equipos miembros | 192.168.100.10 |

### 2.2. Inventario de activos

| Equipo | Dirección IPv4 | Función |
|---|---|---|
| DC01 | 192.168.100.10 | Controlador de dominio y servidor DNS |
| APP01 | 192.168.100.20 | Servidor de aplicaciones |
| FILE01 | 192.168.100.30 | Servidor de archivos |
| WS-USER01 | 192.168.100.40 | Estación de trabajo |
| WS-USER02 | 192.168.100.50 | Estación de trabajo |

Los equipos miembros utilizan DC01 como servidor DNS para resolver los registros del dominio y localizar los servicios de Active Directory.

### 2.3. Estructura organizativa

Los activos se organizan en las siguientes unidades organizativas:

```text
empresa.test
│
├── Domain Controllers
│   └── DC01
│
└── Empresa
    │
    ├── Servidores
    │   ├── APP01
    │   └── FILE01
    │
    └── Workstations
        ├── WS-USER01
        └── WS-USER02
```

## 3. Procedimiento

### 3.1. Preparación de APP01

Se instaló Windows Server 2019 y se configuró el nombre del equipo como `APP01`.

Se estableció una configuración de red estática:

| Parámetro | Valor |
|---|---|
| Nombre | APP01 |
| IPv4 | 192.168.100.20 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| DNS | 192.168.100.10 |

### 3.2. Validación de conectividad y DNS en APP01

Se comprobó la conectividad con el controlador de dominio:

```powershell
ping 192.168.100.10
```

Se verificó la resolución del dominio:

```powershell
nslookup empresa.test 192.168.100.10
```

También se comprobó la existencia del registro SRV LDAP:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
```

Finalmente, se verificó la localización del controlador de dominio:

```powershell
nltest /dsgetdc:empresa.test
```

Los resultados permitieron identificar a DC01 mediante su nombre y dirección IP.

### 3.3. Incorporación de APP01 al dominio

Se ejecutó el siguiente comando desde PowerShell:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se proporcionaron las credenciales de una cuenta autorizada del dominio y se reinició el servidor.

### 3.4. Validación de integración de APP01

Después del reinicio, se verificó la pertenencia al dominio:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Resultado esperado:

| Name | Domain | PartOfDomain |
|---|---|---|
| APP01 | empresa.test | True |

Se verificó también la relación de confianza con el dominio:

```powershell
nltest /sc_verify:empresa.test
```

La validación devolvió `NERR_Success`.

### 3.5. Organización de APP01 en Active Directory

Desde DC01 se trasladó el objeto de equipo APP01 a la OU `Servidores`:

```powershell
Move-ADObject `
-Identity "CN=APP01,CN=Computers,DC=empresa,DC=test" `
-TargetPath "OU=Servidores,OU=Empresa,DC=empresa,DC=test"
```

Se comprobó su ubicación mediante:

```powershell
Get-ADComputer APP01 |
Select-Object Name, DistinguishedName
```

La ruta esperada es:

```text
CN=APP01,OU=Servidores,OU=Empresa,DC=empresa,DC=test
```

### 3.6. Preparación e incorporación de FILE01

Se instaló Windows Server y se configuró el nombre del equipo como `FILE01`.

Se estableció la siguiente configuración de red:

| Parámetro | Valor |
|---|---|
| Nombre | FILE01 |
| IPv4 | 192.168.100.30 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| DNS | 192.168.100.10 |

Se verificó la conectividad con DC01, la resolución DNS del dominio y la localización del controlador de dominio.

Posteriormente, se incorporó FILE01 al dominio `empresa.test` mediante PowerShell:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se proporcionaron credenciales autorizadas del dominio y se reinició el servidor.

### 3.7. Organización de FILE01 en Active Directory

Desde DC01 se verificó el objeto de equipo:

```powershell
Get-ADComputer FILE01 |
Select-Object Name, DistinguishedName
```

Si el objeto se encontraba en el contenedor predeterminado `Computers`, se trasladó a la OU `Servidores`:

```powershell
Move-ADObject `
-Identity "CN=FILE01,CN=Computers,DC=empresa,DC=test" `
-TargetPath "OU=Servidores,OU=Empresa,DC=empresa,DC=test"
```

La ubicación esperada es:

```text
CN=FILE01,OU=Servidores,OU=Empresa,DC=empresa,DC=test
```

### 3.8. Preparación de WS-USER01

Se configuró la estación de trabajo con el nombre `WS-USER01` y una dirección IPv4 estática.

| Parámetro | Valor |
|---|---|
| Nombre | WS-USER01 |
| IPv4 | 192.168.100.40 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| DNS | 192.168.100.10 |

Se realizaron las siguientes comprobaciones desde PowerShell:

**Conectividad con DC01:**

```powershell
ping 192.168.100.10
```

**Resolución DNS del dominio:**

```powershell
nslookup empresa.test 192.168.100.10
```

**Localización del controlador de dominio:**

```powershell
nltest /dsgetdc:empresa.test /force
```

Una vez comprobada la conectividad y resolución DNS, se incorporó la estación al dominio:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se proporcionaron credenciales autorizadas del dominio y se reinició el equipo.

### 3.9. Preparación de WS-USER02

Se configuró la segunda estación de trabajo con el nombre `WS-USER02` y una dirección IPv4 estática.

| Parámetro | Valor |
|---|---|
| Nombre | WS-USER02 |
| IPv4 | 192.168.100.50 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| DNS | 192.168.100.10 |

Se realizaron las comprobaciones de conectividad y resolución DNS con DC01.

Posteriormente, se incorporó al dominio mediante PowerShell:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se utilizaron credenciales autorizadas del dominio y se reinició el equipo.

### 3.10. Validación de las estaciones de trabajo

Después de incorporar ambas estaciones al dominio, se verificó su pertenencia mediante:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

El resultado esperado para cada equipo es:

| Equipo | Dominio | PartOfDomain |
|---|---|---|
| WS-USER01 | empresa.test | True |
| WS-USER02 | empresa.test | True |

Se verificó la configuración de red:

```powershell
Get-NetIPConfiguration
```

También se comprobó la relación de confianza con el dominio:

```powershell
nltest /sc_verify:empresa.test
```

La validación debe devolver `NERR_Success`.

### 3.11. Organización de las estaciones en Active Directory

Desde el controlador de dominio DC01, se verificó que los objetos de equipo estuvieran ubicados en la OU `Workstations`.

Para consultar los equipos:

```powershell
Get-ADComputer -SearchBase "OU=Workstations,OU=Empresa,DC=empresa,DC=test" -Filter * |
Select-Object Name, Enabled, DistinguishedName |
Format-Table -AutoSize
```

Los equipos esperados son:

- WS-USER01
- WS-USER02

La ubicación correspondiente es:

```text
OU=Workstations,OU=Empresa,DC=empresa,DC=test
```

## 4. Validación general de la infraestructura

La integración de los activos permite disponer de una infraestructura centralizada bajo el dominio `empresa.test`.

Las siguientes comprobaciones permiten revisar la organización de los equipos desde DC01:

**Servidores:**

```powershell
Get-ADComputer -SearchBase "OU=Servidores,OU=Empresa,DC=empresa,DC=test" -Filter * |
Select-Object Name, Enabled, DistinguishedName |
Format-Table -AutoSize
```

**Estaciones de trabajo:**

```powershell
Get-ADComputer -SearchBase "OU=Workstations,OU=Empresa,DC=empresa,DC=test" -Filter * |
Select-Object Name, Enabled, DistinguishedName |
Format-Table -AutoSize
```

**Todos los activos dentro de la OU Empresa:**

```powershell
Get-ADComputer -Filter * -SearchBase "OU=Empresa,DC=empresa,DC=test" |
Select-Object Name, Enabled, DistinguishedName |
Format-Table -AutoSize
```

## 5. Evidencias

Las capturas de pantalla de esta etapa se almacenan en la carpeta:

`evidence/04-enterprise-asset-integration/`

| Archivo | Descripción |
|---|---|
| `10-app01-domain-integration.png` | Integración de APP01 al dominio y organización en la OU Servidores. |
| `11-file01-domain-integration.png` | Integración de FILE01 al dominio y organización en la OU Servidores. |
| `12-workstations-domain-integration.png` | Visualización conjunta de WS-USER01 y WS-USER02 dentro de la OU Workstations en Active Directory Users and Computers. |

## 6. Resultado de la etapa

Se ha construido una infraestructura empresarial compuesta por un controlador de dominio, dos servidores y dos estaciones de trabajo.

Los activos se encuentran organizados mediante unidades organizativas en Active Directory, permitiendo una administración centralizada y una estructura que facilita la identificación de los equipos.

Esta infraestructura constituye la base para continuar con la implementación de la gestión de vulnerabilidades mediante Qualys VMDR.

## 7. Próxima etapa

**Etapa 05 - Implementación de Qualys VMDR**

Las siguientes actividades contemplan:

1. Preparación de los equipos para la comunicación con la plataforma Qualys.
2. Instalación de Qualys Cloud Agent en los activos seleccionados.
3. Verificación del registro de los activos en la plataforma.
4. Recopilación de información del inventario.
5. Identificación y análisis de vulnerabilidades.
6. Evaluación de vulnerabilidades mediante CVE y CVSS.
7. Planificación de actividades de remediación y posterior re-test.