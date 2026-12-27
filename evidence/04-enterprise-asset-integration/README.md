# 04 - Integración de activos empresariales

## 1. Objetivo

Incorporar servidores y estaciones de trabajo a un entorno empresarial basado en Windows Server y Active Directory Domain Services (AD DS).

En esta etapa se preparan los servidores APP01 y FILE01, se configura su conectividad de red, se establece el DNS interno del dominio `empresa.test` y se realiza su incorporación al dominio.

Finalmente, los objetos de equipo se organizan dentro de la unidad organizativa `Empresa → Servidores`.

## 2. Infraestructura del laboratorio

El entorno utiliza VMware Workstation con una red virtual NAT (VMnet8).

| Equipo | Función | Dirección IP |
|---|---|---|
| DC01 | Controlador de dominio y DNS | 192.168.100.10 |
| APP01 | Servidor de aplicaciones | 192.168.100.20 |
| FILE01 | Servidor de archivos | 192.168.100.30 |
| WS-USER01 | Estación de trabajo | Pendiente |
| WS-USER02 | Estación de trabajo | Pendiente |

**Parámetros de red:**

| Parámetro | Configuración |
|---|---|
| Red virtual | VMnet8 - NAT |
| Subred | 192.168.100.0/24 |
| Máscara | 255.255.255.0 |
| Gateway | 192.168.100.2 |
| DNS interno | 192.168.100.10 |
| Dominio | empresa.test |
| NetBIOS | EMPRESA |

Los equipos miembros utilizan DC01 como servidor DNS para resolver los registros internos de Active Directory. Los reenviadores DNS externos se encuentran configurados en el servicio DNS de DC01.

## 3. Procedimiento

### 3.1. Preparación de APP01

Se instaló Windows Server 2019 y se configuró el nombre del equipo como `APP01`.

Comando utilizado para cambiar el hostname:

```powershell
Rename-Computer -NewName "APP01" -Restart
```

### 3.2. Configuración de red de APP01

Se asignó una dirección IP estática para mantener una dirección estable dentro de la infraestructura.

```powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet0" `
-IPAddress 192.168.100.20 `
-PrefixLength 24 `
-DefaultGateway 192.168.100.2
```

Se configuró DC01 como servidor DNS:

```powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet0" `
-ServerAddresses 192.168.100.10
```

### 3.3. Preparación de FILE01

Se instaló Windows Server y se configuró el hostname como `FILE01`.

Se comprobó el nombre del equipo mediante:

```powershell
hostname
```

El resultado confirmó que el hostname era `FILE01`, por lo que no fue necesario realizar un cambio adicional.

### 3.4. Configuración de red de FILE01

Se asignó una dirección IP estática para mantener una dirección estable dentro de la infraestructura.

```powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet0" `
-IPAddress 192.168.100.30 `
-PrefixLength 24 `
-DefaultGateway 192.168.100.2
```

Se configuró DC01 como servidor DNS:

```powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet0" `
-ServerAddresses 192.168.100.10
```

### 3.5. Validación de conectividad y DNS

Antes de incorporar los servidores al dominio, se verificó la comunicación con DC01 y la resolución DNS.

Las comprobaciones se realizaron desde APP01 y FILE01.

**Conectividad con el controlador de dominio:**

```powershell
ping 192.168.100.10
```

**Resolución del dominio:**

```powershell
nslookup empresa.test 192.168.100.10
```

**Consulta del registro SRV de LDAP:**

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
```

Esta consulta permite comprobar que los equipos pueden localizar el servicio LDAP anunciado por el controlador de dominio.

**Descubrimiento del controlador de dominio:**

```powershell
nltest /dsgetdc:empresa.test
```

Se utilizó este comando para comprobar que los servidores podían localizar DC01 dentro del dominio.

### 3.6. Incorporación de APP01 al dominio

Una vez comprobada la conectividad y la resolución DNS, se ejecutó desde APP01:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se utilizaron credenciales de una cuenta autorizada del dominio:

```text
EMPRESA\Administrator
```

Después del reinicio, APP01 quedó incorporado al dominio `empresa.test`.

### 3.7. Incorporación de FILE01 al dominio

Se realizó el mismo procedimiento desde FILE01:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se utilizaron las credenciales de la cuenta de administración del dominio.

Después del reinicio, FILE01 quedó incorporado al dominio `empresa.test`.

### 3.8. Validación de pertenencia al dominio

En ambos servidores se utilizó el siguiente comando para verificar su pertenencia al dominio:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

El resultado esperado para cada servidor es:

| Name | Domain | PartOfDomain |
|---|---|---|
| APP01 | empresa.test | True |
| FILE01 | empresa.test | True |

También se verificó el canal seguro con el dominio:

```powershell
nltest /sc_verify:empresa.test
```

La validación satisfactoria devuelve `NERR_Success`.

### 3.9. Organización de los equipos en Active Directory

Después de incorporar los servidores al dominio, sus objetos de equipo se organizaron dentro de la OU `Servidores`.

La estructura de Active Directory queda organizada de la siguiente manera:

```text
empresa.test
│
├── Domain Controllers
│   └── DC01
│
└── Empresa
    ├── Servidores
    │   ├── APP01
    │   └── FILE01
    │
    ├── Workstations
    ├── Usuarios
    └── Grupos
```

**Consulta del objeto APP01:**

```powershell
Get-ADComputer APP01 |
Select-Object Name, DistinguishedName
```

**Consulta del objeto FILE01:**

```powershell
Get-ADComputer FILE01 |
Select-Object Name, DistinguishedName
```

Si el objeto se encuentra inicialmente en el contenedor `Computers`, se mueve a la OU correspondiente.

**Mover APP01:**

```powershell
Move-ADObject `
-Identity "CN=APP01,CN=Computers,DC=empresa,DC=test" `
-TargetPath "OU=Servidores,OU=Empresa,DC=empresa,DC=test"
```

**Mover FILE01:**

```powershell
Move-ADObject `
-Identity "CN=FILE01,CN=Computers,DC=empresa,DC=test" `
-TargetPath "OU=Servidores,OU=Empresa,DC=empresa,DC=test"
```

Los comandos de movimiento presuponen que los objetos se encuentran en el contenedor predeterminado `Computers`. Se debe comprobar previamente el `DistinguishedName` para utilizar la ubicación real del objeto.

## 4. Validación

Se completó la incorporación de los dos servidores a Active Directory.

| Comprobación | APP01 | FILE01 |
|---|---|---|
| Windows Server instalado | Completado | Completado |
| Hostname configurado | Completado | Completado |
| IP estática configurada | Completado | Completado |
| DNS interno configurado | Completado | Completado |
| Incorporación al dominio | Completado | Completado |
| Organización en OU Servidores | Completado | Completado |

La estructura de Active Directory permite mantener separados los servidores y las futuras estaciones de trabajo, facilitando su administración y la aplicación de políticas de grupo.

## 5. Evidencias

Las capturas de pantalla se almacenan dentro de esta misma carpeta:

`evidence/04-enterprise-asset-integration/`

| Archivo | Evidencia |
|---|---|
| `10-app01-domain-integration.png` | Incorporación de APP01 al dominio y ubicación en la OU Servidores. |
| `11-file01-domain-integration.png` | Incorporación de FILE01 al dominio y ubicación en la OU Servidores. |

Las capturas corresponden a evidencias obtenidas durante la configuración del laboratorio.

## 6. Estado de la etapa

- [x] Instalación y preparación de APP01.
- [x] Configuración de red y DNS de APP01.
- [x] Incorporación de APP01 al dominio.
- [x] Organización de APP01 en la OU Servidores.
- [x] Instalación y preparación de FILE01.
- [x] Configuración de red y DNS de FILE01.
- [x] Incorporación de FILE01 al dominio.
- [x] Organización de FILE01 en la OU Servidores.
- [ ] Incorporación de WS-USER01.
- [ ] Incorporación de WS-USER02.

## 7. Próxima etapa

La siguiente actividad consiste en incorporar las estaciones de trabajo WS-USER01 y WS-USER02 al dominio `empresa.test`, siguiendo el mismo procedimiento de configuración de red, DNS, validación de conectividad e integración con Active Directory.

Una vez completada la infraestructura, se avanzará hacia la instalación de Qualys Cloud Agent para comenzar el inventario de activos y la evaluación de vulnerabilidades mediante Qualys VMDR.