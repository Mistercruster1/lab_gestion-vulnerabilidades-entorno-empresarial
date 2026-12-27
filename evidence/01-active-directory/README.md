# 01 — Implementación de Active Directory

## 1. Descripción general

Esta etapa contempla la implementación y configuración inicial de Active Directory Domain Services (AD DS) utilizando Windows Server 2019.

El objetivo es establecer una infraestructura centralizada de administración de identidades y directorios, mediante la creación de un dominio y un bosque de Active Directory que permitan gestionar la autenticación y administración de los recursos de la organización.

## 2. Infraestructura

| Componente | Configuración |
|---|---|
| Controlador de dominio | DC01 |
| Sistema operativo | Windows Server 2019 Standard Evaluation |
| Nombre del dominio | empresa.test |
| Nombre NetBIOS | EMPRESA |
| Dirección IP de DC01 | 192.168.100.10 |
| Red virtual | VMware VMnet8 |
| Subred | 192.168.100.0/24 |

## 3. Documentación de evidencias

### 01 — Información del dominio

**Objetivo**

Verificar la creación y configuración del dominio de Active Directory, identificando su nombre DNS, nombre NetBIOS, nivel funcional y roles operativos del controlador de dominio.

**Procedimiento**

Se consultó la configuración del dominio mediante el módulo de PowerShell de Active Directory:

```powershell
Get-ADDomain
```

**Validación**

El resultado confirmó la existencia del dominio `empresa.test`, con `EMPRESA` como nombre NetBIOS.

Se identificó el nivel funcional del dominio como `Windows2016Domain` y se confirmó que DC01 mantiene los siguientes roles:

- PDC Emulator
- RID Master
- Infrastructure Master

**Evidencia**

`01-domain-info.png`

---

### 02 — Información del bosque

**Objetivo**

Verificar la creación y configuración del bosque de Active Directory, identificando su dominio raíz, nivel funcional, catálogo global y roles operativos del bosque.

**Procedimiento**

Se consultó la configuración del bosque mediante PowerShell:

```powershell
Get-ADForest
```

**Validación**

El resultado confirmó que `empresa.test` corresponde al dominio raíz del bosque y que DC01 está registrado como servidor de catálogo global.

Se identificó el nivel funcional del bosque como `Windows2016Forest`.

También se confirmó que DC01 mantiene los siguientes roles:

- Schema Master
- Domain Naming Master

**Evidencia**

`02-forest-info.png`

---

### 03 — Servicios de Active Directory

**Objetivo**

Verificar que los servicios esenciales de Windows Server necesarios para el funcionamiento de Active Directory, la autenticación del dominio y la administración del directorio se encuentren operativos.

**Procedimiento**

Se consultó el estado de los principales servicios mediante PowerShell:

```powershell
Get-Service NTDS, DNS, Netlogon, KDC
```

**Validación**

Se verificó que los siguientes servicios se encontraban en ejecución:

| Servicio | Descripción |
|---|---|
| NTDS | Servicios de dominio de Active Directory |
| DNS | Sistema de nombres de dominio |
| Netlogon | Servicios de autenticación del dominio y canal seguro |
| KDC | Centro de distribución de claves Kerberos |

Los resultados confirmaron que los servicios esenciales del controlador de dominio estaban operativos.

**Evidencia**

`03-services.png`

---

## 4. Conclusión de la etapa

Se implementaron correctamente los Servicios de dominio de Active Directory en Windows Server 2019.

Se creó el dominio `empresa.test` y su correspondiente bosque, configurando DC01 como controlador de dominio y servidor de catálogo global.

Asimismo, se verificó que los principales servicios de Active Directory se encontraban en ejecución, estableciendo la base para la autenticación centralizada y la administración de los recursos de la infraestructura empresarial.

## 5. Siguiente etapa

**02 — Configuración y validación de DNS**

La siguiente etapa contempla la configuración de zonas DNS, registros de localización de servicios de Active Directory (SRV), reenviadores DNS externos y validación del funcionamiento mediante herramientas de diagnóstico de Windows Server.