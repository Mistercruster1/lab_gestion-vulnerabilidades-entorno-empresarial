# 04 — Integración de activos empresariales

## 1. Objetivo

Incorporar servidores y estaciones de trabajo a la infraestructura de Active Directory, centralizando su administración mediante el dominio `empresa.test`.

En esta primera actividad se preparó el servidor APP01, se configuró su conectividad de red, se incorporó al dominio y se ubicó su objeto de equipo dentro de la unidad organizativa correspondiente.

## 2. Infraestructura de referencia

| Componente | Configuración |
|---|---|
| Controlador de dominio | DC01 |
| IP de DC01 | 192.168.100.10 |
| Dominio | empresa.test |
| NetBIOS | EMPRESA |
| Servidor de aplicaciones | APP01 |
| IP de APP01 | 192.168.100.20 |
| Sistema operativo | Windows Server 2019 |
| Red VMware | VMnet8 NAT |
| Gateway | 192.168.100.2 |
| DNS | 192.168.100.10 |
| Máscara | 255.255.255.0 |

## 3. Procedimiento

### 3.1. Preparación de APP01

Se verificó la configuración inicial del servidor mediante los siguientes comandos de PowerShell:

```powershell
hostname
Get-NetIPConfiguration
Get-NetAdapter
```

Inicialmente, el servidor tenía una dirección IP asignada mediante DHCP:

- Hostname inicial: `WIN-TL1QK1HR3FL`
- Dirección IPv4: `192.168.100.132`
- Gateway: `192.168.100.2`
- DNS: `192.168.100.2`

Se verificó que el adaptador de red `Ethernet0` estuviera activo.

### 3.2. Cambio de nombre del servidor

Se estableció el nombre APP01 para identificar el servidor dentro de la infraestructura empresarial.

```powershell
Rename-Computer -NewName "APP01" -Restart
```

El comando cambió el nombre del equipo y reinició Windows Server.

### 3.3. Configuración de red estática

Se configuró una dirección IPv4 estática para APP01, utilizando la red interna del laboratorio.

```powershell
New-NetIPAddress `
-InterfaceAlias "Ethernet0" `
-IPAddress 192.168.100.20 `
-PrefixLength 24 `
-DefaultGateway 192.168.100.2
```

Posteriormente, se configuró DC01 como servidor DNS preferido:

```powershell
Set-DnsClientServerAddress `
-InterfaceAlias "Ethernet0" `
-ServerAddresses 192.168.100.10
```

Se verificó la configuración mediante:

```powershell
Get-NetIPConfiguration
```

Configuración final:

- IP: `192.168.100.20`
- Máscara: `255.255.255.0`
- Gateway: `192.168.100.2`
- DNS: `192.168.100.10`

Se utilizó DC01 como DNS para permitir la resolución de registros internos de Active Directory. Los reenviadores DNS públicos `1.1.1.1` y `8.8.8.8` permanecen configurados en el servicio DNS de DC01.

### 3.4. Validación de conectividad con DC01

Se verificó la comunicación entre APP01 y el controlador de dominio:

```powershell
ping 192.168.100.10
```

Resultado: cuatro paquetes enviados, cuatro recibidos y cero pérdida de paquetes.

### 3.5. Validación de resolución DNS

Se comprobó que APP01 pudiera resolver el dominio empresarial:

```powershell
nslookup empresa.test 192.168.100.10
```

También se verificó el registro SRV de LDAP utilizado por Active Directory para localizar sus servicios:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 192.168.100.10
```

Resultado obtenido:

- Controlador de dominio: `dc01.empresa.test`
- Dirección IP: `192.168.100.10`
- Servicio LDAP: puerto `389`

### 3.6. Descubrimiento del controlador de dominio

Se ejecutó el siguiente comando:

```powershell
nltest /dsgetdc:empresa.test
```

El resultado identificó correctamente a DC01:

```text
DC: \\DC01.empresa.test
Address: \\192.168.100.10
Dom Name: empresa.test
Forest Name: empresa.test
The command completed successfully
```

Esto confirmó que APP01 podía localizar los servicios del dominio mediante Active Directory y DNS.

### 3.7. Unión de APP01 al dominio

Se ejecutó PowerShell como administrador y se utilizó el siguiente comando:

```powershell
Add-Computer -DomainName "empresa.test" -Credential (Get-Credential) -Restart
```

Se proporcionaron las credenciales de una cuenta autorizada del dominio:

```text
EMPRESA\Administrator
```

Después de validar las credenciales, Windows incorporó APP01 al dominio y reinició el servidor.

### 3.8. Validación de la unión al dominio

Después del reinicio, se ejecutó:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Resultado obtenido:

```text
Name   Domain       PartOfDomain
----   ------       ------------
APP01  empresa.test True
```

También se verificó el canal seguro entre APP01 y el dominio:

```powershell
nltest /sc_verify:empresa.test
```

Resultado obtenido:

```text
Trusted DC Name \\DC01.empresa.test
Trusted DC Connection Status Status = 0 0x0 NERR_Success
Trust Verification Status = 0 0x0 NERR_Success
The command completed successfully
```

La validación confirmó que el canal seguro con el controlador de dominio estaba funcionando correctamente.

### 3.9. Organización del objeto de equipo en Active Directory

Una vez incorporado al dominio, el objeto de equipo APP01 se trasladó desde el contenedor predeterminado `Computers` hacia la unidad organizativa destinada a los servidores empresariales.

OU de destino:

```text
empresa.test
└── Empresa
    └── Servidores
        └── APP01
```

Se utilizó el siguiente comando desde DC01:

```powershell
Move-ADObject `
-Identity "CN=APP01,CN=Computers,DC=empresa,DC=test" `
-TargetPath "OU=Servidores,OU=Empresa,DC=empresa,DC=test"
```

Finalmente, se comprobó su ubicación:

```powershell
Get-ADComputer APP01 |
Select-Object Name, DistinguishedName
```

Resultado obtenido:

```text
Name   DistinguishedName
----   -----------------
APP01  CN=APP01,OU=Servidores,OU=Empresa,DC=empresa,DC=test
```

## 4. Validación final

| Validación | Resultado |
|---|---|
| Adaptador de red activo | Correcto |
| Configuración IPv4 estática | Correcto |
| Conectividad con DC01 | PASS |
| Resolución DNS del dominio | PASS |
| Localización del controlador de dominio | PASS |
| Unión al dominio empresa.test | PASS |
| Canal seguro con DC01 | PASS |
| Ubicación en OU Servidores | PASS |

APP01 quedó integrado correctamente en la infraestructura de Active Directory y organizado dentro de la unidad organizativa `Empresa → Servidores`.

## 5. Evidencia

### Evidencia 10 — Integración de APP01

**Archivo:** `10-app01-domain-integration.png`

**Ubicación:**

```text
evidence/04-enterprise-asset-integration/10-app01-domain-integration.png
```

La captura muestra la consola Active Directory Users and Computers con APP01 dentro de la OU `Servidores`, junto con su DistinguishedName obtenido mediante PowerShell.

Esta evidencia permite comprobar la incorporación del servidor al dominio y su correcta ubicación en la estructura organizativa.

## 6. Estado del proyecto

| Activo | Dirección IP | Estado |
|---|---|---|
| DC01 | 192.168.100.10 | Integrado y operativo |
| APP01 | 192.168.100.20 | Integrado y validado |
| FILE01 | 192.168.100.30 | Pendiente |
| WS-USER01 | 192.168.100.40 | Pendiente |
| WS-USER02 | Por definir | Pendiente |

**Próxima actividad:** preparar e integrar FILE01 al dominio `empresa.test` y ubicarlo en la OU `Empresa → Servidores`.