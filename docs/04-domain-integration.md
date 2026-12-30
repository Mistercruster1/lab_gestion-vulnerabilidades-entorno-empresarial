# 04. Estructura organizacional e integración de equipos al dominio

## 1. Objetivo

Organizar los objetos de Active Directory mediante unidades organizativas, usuarios y grupos de seguridad, e integrar los servidores y estaciones de trabajo al dominio empresarial `empresa.test`.

Esta etapa permite establecer una estructura administrativa para los activos del laboratorio y centralizar su administración mediante el controlador de dominio DC01.

## 2. Dominio empresarial

La infraestructura utiliza el siguiente dominio:

| Parámetro | Valor |
|---|---|
| Dominio DNS | empresa.test |
| Nombre NetBIOS | EMPRESA |
| Controlador de dominio | DC01 |
| Dirección IP de DC01 | 192.168.100.10 |

## 3. Creación de unidades organizativas

Se definió una estructura de unidades organizativas para separar los objetos de acuerdo con su función dentro de la organización.

La estructura creada fue:

```text
empresa.test
│
├── Domain Controllers
│
└── Empresa
    ├── Servidores
    ├── Workstations
    ├── Usuarios
    └── Grupos
```

Las unidades organizativas creadas bajo `Empresa` fueron:

| Unidad organizativa | Propósito |
|---|---|
| Servidores | Agrupar los servidores del laboratorio. |
| Workstations | Agrupar las estaciones de trabajo. |
| Usuarios | Organizar las cuentas de usuario. |
| Grupos | Organizar los grupos de seguridad. |

La unidad `Domain Controllers` corresponde al contenedor organizativo utilizado por Active Directory para los controladores de dominio.

## 4. Creación de usuarios

Se crearon cuentas de usuario para representar a los integrantes de la organización.

| Nombre | Nombre de inicio de sesión |
|---|---|
| Juan Silva | j.silva |
| María González | m.gonzalez |
| Pedro Rojas | p.rojas |

Las cuentas se organizaron dentro de la unidad organizativa `Usuarios`.

Para la administración de cuentas se utilizó el módulo de Active Directory de PowerShell.

### 4.1. Comandos de administración y consulta

Consultar los usuarios del dominio:

```powershell
Get-ADUser -Filter * -SearchBase "OU=Usuarios,OU=Empresa,DC=empresa,DC=test"
```

Consultar información de una cuenta:

```powershell
Get-ADUser -Identity "j.silva" -Properties Enabled
```

Consultar las unidades organizativas:

```powershell
Get-ADOrganizationalUnit -Filter *
```

## 5. Creación de grupos de seguridad

Se crearon los siguientes grupos para organizar las cuentas según su función:

| Grupo | Propósito |
|---|---|
| GG_IT_Admins | Agrupar cuentas asociadas a administración de TI. |
| GG_Employees | Agrupar usuarios de la organización. |
| GG_Support | Agrupar cuentas asociadas a soporte. |

Los grupos se organizaron dentro de la unidad `Grupos`.

La utilización de grupos permite administrar permisos y asignaciones de acceso de forma centralizada, evitando depender exclusivamente de configuraciones individuales por usuario.

## 6. Integración de equipos al dominio

Se incorporaron los servidores y estaciones de trabajo al dominio `empresa.test`.

| Equipo | Dirección IP | Sistema operativo | Unidad organizativa |
|---|---|---|---|
| APP01 | 192.168.100.20 | Windows Server 2019 | Servidores |
| FILE01 | 192.168.100.30 | Windows Server 2019 | Servidores |
| WS-USER01 | 192.168.100.40 | Windows 11 | Workstations |
| WS-USER02 | 192.168.100.50 | Windows 11 | Workstations |

DC01 permaneció como controlador de dominio dentro de la unidad `Domain Controllers`.

Antes de integrar los equipos se utilizó la configuración DNS interna del laboratorio, apuntando a DC01 mediante la dirección `192.168.100.10`.

### 6.1. Validación de pertenencia al dominio

En los equipos Windows se puede consultar la pertenencia al dominio mediante:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

El resultado esperado para los equipos miembros es:

- `Domain`: empresa.test
- `PartOfDomain`: True

### 6.2. Validación desde Active Directory

Desde DC01 se puede consultar la existencia de los equipos mediante:

```powershell
Get-ADComputer -Filter * -Properties IPv4Address |
Select-Object Name, IPv4Address
```

También se puede consultar un equipo específico:

```powershell
Get-ADComputer -Identity "APP01" -Properties *
```

## 7. Resultado

Se implementó una estructura organizacional en Active Directory con unidades organizativas destinadas a separar servidores, estaciones de trabajo, usuarios y grupos.

Se crearon las cuentas `j.silva`, `m.gonzalez` y `p.rojas`, junto con los grupos `GG_IT_Admins`, `GG_Employees` y `GG_Support`.

Además, los cuatro equipos miembros APP01, FILE01, WS-USER01 y WS-USER02 quedaron integrados al dominio `empresa.test` y organizados en las unidades correspondientes.

Esta estructura permitió disponer de un entorno empresarial centralizado y preparado para la incorporación de Qualys Cloud Agent.