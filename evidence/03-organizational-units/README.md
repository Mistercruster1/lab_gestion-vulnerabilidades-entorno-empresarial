# 03 — Estructura organizacional de Active Directory

## 1. Descripción general

Esta etapa contempla la creación y configuración de la estructura organizacional dentro de Active Directory, utilizando Unidades Organizativas (OU), grupos de seguridad y cuentas de usuario.

El objetivo es establecer una organización lógica de los objetos del dominio `empresa.test`, facilitando su administración, clasificación y asignación de permisos de acuerdo con las funciones de cada usuario dentro de la organización.

## 2. Estructura organizacional

Se definió la siguiente estructura dentro del dominio:

```text
empresa.test
│
├── Domain Controllers
│   └── DC01
│
└── Empresa
    │
    ├── Servidores
    │
    ├── Workstations
    │
    ├── Usuarios
    │   ├── j.silva
    │   ├── m.gonzalez
    │   └── p.rojas
    │
    └── Grupos
        ├── GG_IT_Admins
        ├── GG_Employees
        └── GG_Support
```

La OU predeterminada `Domain Controllers` se mantuvo para alojar el controlador de dominio DC01.

## 3. Documentación de evidencias

### 07 — Estructura de unidades organizativas

**Objetivo**

Crear una estructura lógica de unidades organizativas que permita clasificar los objetos del dominio según su función dentro de la infraestructura empresarial.

Esta organización facilita la administración de usuarios, servidores, estaciones de trabajo y grupos de seguridad.

**Procedimiento**

Se crearon las siguientes unidades organizativas mediante PowerShell:

```powershell
New-ADOrganizationalUnit -Name "Empresa" -Path "DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Servidores" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Workstations" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Usuarios" -Path "OU=Empresa,DC=empresa,DC=test"

New-ADOrganizationalUnit -Name "Grupos" -Path "OU=Empresa,DC=empresa,DC=test"
```

**Validación**

La estructura fue inspeccionada mediante la consola Active Directory Users and Computers.

Se verificó la existencia de la OU `Empresa` y de sus cuatro unidades organizativas secundarias:

- Servidores
- Workstations
- Usuarios
- Grupos

También se comprobó la permanencia de DC01 dentro de la OU predeterminada `Domain Controllers`.

**Evidencia**

`07-ou-structure.png`

---

### 08 — Creación de usuarios y grupos de seguridad

**Objetivo**

Crear cuentas de usuario y grupos de seguridad de prueba que permitan representar distintos perfiles dentro de una organización empresarial.

Los grupos de seguridad permiten agrupar usuarios según sus funciones y facilitan la posterior asignación de permisos a recursos.

**Procedimiento**

Se crearon los siguientes grupos de seguridad dentro de la OU `Grupos`:

| Grupo | Ámbito | Tipo |
|---|---|---|
| GG_IT_Admins | Global | Security |
| GG_Employees | Global | Security |
| GG_Support | Global | Security |

Posteriormente, se crearon las siguientes cuentas de usuario dentro de la OU `Usuarios`:

| Nombre completo | Nombre de usuario | Correo |
|---|---|---|
| Juan Silva | j.silva | j.silva@empresa.test |
| Maria Gonzalez | m.gonzalez | m.gonzalez@empresa.test |
| Pedro Rojas | p.rojas | p.rojas@empresa.test |

**Validación**

Se verificó la presencia de los usuarios y grupos en sus respectivas unidades organizativas mediante la consola Active Directory Users and Computers.

**Evidencia**

`08-test-users.png`

---

### 09 — Asignación de usuarios a grupos de seguridad

**Objetivo**

Establecer y verificar la pertenencia de los usuarios a sus respectivos grupos de seguridad, organizando las cuentas según sus funciones dentro de la estructura empresarial.

Esta configuración permite administrar posteriormente el acceso a recursos mediante permisos asignados a grupos, en lugar de gestionar cada usuario individualmente.

**Procedimiento**

Se establecieron las siguientes asignaciones:

| Usuario | Grupo de seguridad |
|---|---|
| j.silva | GG_IT_Admins |
| m.gonzalez | GG_Employees |
| p.rojas | GG_Support |

La pertenencia a los grupos se verificó mediante PowerShell:

```powershell
Get-ADGroupMember -Identity "GG_IT_Admins"

Get-ADGroupMember -Identity "GG_Employees"

Get-ADGroupMember -Identity "GG_Support"
```

**Validación**

Se comprobó que cada grupo contiene al usuario correspondiente, confirmando la correcta asignación de membresías dentro de Active Directory.

**Evidencia**

`09-group-membership.png`

---

## 4. Conclusión de la etapa

Se implementó una estructura organizacional dentro de Active Directory mediante la creación de unidades organizativas, grupos de seguridad y cuentas de usuario.

Los objetos fueron clasificados según su función y se establecieron membresías entre usuarios y grupos, proporcionando una estructura inicial para la administración centralizada de identidades y permisos.

Esta organización constituye la base para incorporar nuevos servidores y estaciones de trabajo al dominio, así como para aplicar posteriormente políticas de grupo y controles de acceso.

## 5. Siguiente etapa

**04 — Integración de activos empresariales**

La siguiente etapa contempla la configuración de servidores y estaciones de trabajo, la asignación de parámetros de red, la incorporación de los equipos al dominio `empresa.test` y la validación de la comunicación con el controlador de dominio DC01.