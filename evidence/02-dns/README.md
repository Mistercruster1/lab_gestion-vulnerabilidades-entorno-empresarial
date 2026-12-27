# 02 — Configuración y validación de DNS

## 1. Descripción general

Esta etapa contempla la configuración y validación del servicio DNS (Domain Name System) integrado con Active Directory Domain Services (AD DS).

El objetivo es garantizar la resolución de nombres dentro del dominio `empresa.test`, permitiendo que los equipos identifiquen los servicios del controlador de dominio y puedan localizar los recursos necesarios para la autenticación y comunicación de Active Directory.

Adicionalmente, se configuraron reenviadores DNS externos para permitir la resolución de nombres de dominios públicos y facilitar la conectividad con servicios externos.

## 2. Infraestructura

| Componente | Configuración |
|---|---|
| Servidor DNS | DC01 |
| Dirección IP de DC01 | 192.168.100.10 |
| Dominio | empresa.test |
| DNS local | 127.0.0.1 |
| Gateway NAT | 192.168.100.2 |
| Red virtual | VMware VMnet8 |
| Reenviador DNS primario | 1.1.1.1 |
| Reenviador DNS secundario | 8.8.8.8 |

## 3. Documentación de evidencias

### 04 — Zonas DNS

**Objetivo**

Verificar la creación y configuración de las zonas DNS necesarias para el funcionamiento de Active Directory, permitiendo la resolución de nombres del dominio y la localización de los servicios asociados al bosque.

**Procedimiento**

Se consultaron las zonas DNS configuradas en DC01 mediante PowerShell:

```powershell
Get-DnsServerZone
```

**Validación**

Se confirmó la existencia de las siguientes zonas principales:

- `empresa.test`: zona principal correspondiente al dominio.
- `_msdcs.empresa.test`: zona utilizada para localizar controladores de dominio y servicios específicos del bosque.

Ambas zonas se encuentran configuradas como zonas principales integradas con Active Directory.

**Evidencia**

`04-dns-zones.png`

---

### 05 — Registros DNS SRV

**Objetivo**

Comprobar que los registros de localización de servicios (SRV) necesarios para Active Directory se encuentren registrados correctamente y permitan identificar los servicios disponibles en el dominio.

Estos registros permiten que los equipos localicen servicios como LDAP y Kerberos sin necesidad de conocer manualmente la dirección del servidor.

**Procedimiento**

Se realizó una consulta DNS para identificar el registro SRV correspondiente al servicio LDAP de los controladores de dominio:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 127.0.0.1
```

**Validación**

La consulta devolvió correctamente la información del controlador de dominio:

| Parámetro | Resultado |
|---|---|
| Servidor | dc01.empresa.test |
| Dirección IP | 192.168.100.10 |
| Servicio | LDAP |
| Puerto | 389 |
| Prioridad | 0 |
| Peso | 100 |

Esto confirmó que los registros SRV necesarios para localizar el servicio LDAP estaban disponibles en el DNS interno.

**Evidencia**

`05-dns-srv.png`

---

### 06 — Diagnóstico y validación DNS

**Objetivo**

Validar el funcionamiento general del servicio DNS asociado a Active Directory, comprobando la resolución interna del dominio, los reenviadores externos, las delegaciones, las actualizaciones dinámicas y el registro de los recursos necesarios para localizar los servicios del controlador de dominio.

**Procedimiento**

Se ejecutó el diagnóstico DNS mediante la herramienta `dcdiag` de Windows Server:

```powershell
dcdiag /test:dns /v
```

Durante la configuración también se identificó un problema de resolución DNS externa desde DC01.

Para solucionarlo, se revisó la configuración de red virtual de VMware y se reinició el servicio VMware NAT. Posteriormente, se configuraron los siguientes reenviadores DNS en DC01:

- `1.1.1.1`
- `8.8.8.8`

Se mantuvo `192.168.100.2` como gateway NAT de la máquina virtual y `127.0.0.1` como DNS local del controlador de dominio.

**Validación**

Se realizaron consultas para comprobar tanto la resolución externa como la resolución interna del dominio.

Resolución de un dominio público:

```powershell
Resolve-DnsName google.com -Server 127.0.0.1
```

Resolución del registro SRV de Active Directory:

```powershell
nslookup -type=SRV _ldap._tcp.dc._msdcs.empresa.test 127.0.0.1
```

Finalmente, el diagnóstico `dcdiag /test:dns /v` confirmó que DC01 superó las pruebas de autenticación, configuración básica, reenviadores, delegaciones, actualizaciones dinámicas y registro de recursos DNS.

El dominio `empresa.test` obtuvo el resultado `PASS` en todas las pruebas DNS evaluadas.

**Evidencia**

`06-dcdiag-dns.png`

---

## 4. Conclusión de la etapa

Se configuró y validó correctamente el servicio DNS integrado con Active Directory.

Las pruebas realizadas confirmaron que DC01 puede resolver los nombres correspondientes al dominio interno `empresa.test`, localizar los servicios de Active Directory mediante registros SRV y resolver nombres de dominios públicos a través de los reenviadores DNS configurados.

También se verificó el funcionamiento de las delegaciones, las actualizaciones dinámicas y el registro de los recursos DNS necesarios para el controlador de dominio.

Esta configuración proporciona la base para que los futuros servidores y estaciones de trabajo puedan localizar los servicios del dominio y acceder a recursos externos.

## 5. Siguiente etapa

**03 — Estructura organizacional de Active Directory**

La siguiente etapa contempla la creación y organización de unidades organizativas (OU), grupos de seguridad y usuarios de prueba, estableciendo una estructura lógica para la administración de identidades y permisos dentro del dominio.