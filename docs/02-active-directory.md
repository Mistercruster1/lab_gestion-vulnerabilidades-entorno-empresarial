# 02. Implementación de Active Directory

## 1. Objetivo

Implementar Active Directory Domain Services (AD DS) para establecer un servicio centralizado de administración de identidades, autenticación y recursos dentro del entorno empresarial virtualizado.

La implementación se realizó en DC01, utilizando Windows Server 2019 como sistema operativo del controlador de dominio.

## 2. Configuración del controlador de dominio

| Parámetro | Valor |
|---|---|
| Nombre del servidor | DC01 |
| Sistema operativo | Windows Server 2019 |
| Dirección IP | 192.168.100.10 |
| Dominio DNS | empresa.test |
| Nombre NetBIOS | EMPRESA |
| Rol | Controlador de dominio |
| Servicio complementario | DNS |

El dominio `empresa.test` se configuró como dominio principal del entorno de laboratorio.

## 3. Implementación de Active Directory Domain Services

Se instaló el rol Active Directory Domain Services en DC01 y se realizó la promoción del servidor a controlador de dominio, creando un nuevo bosque para el entorno empresarial.

La configuración del dominio quedó establecida con los siguientes niveles funcionales:

| Parámetro | Valor |
|---|---|
| Domain Mode | Windows2016Domain |
| Forest Mode | Windows2016Forest |
| DNS Root | empresa.test |
| NetBIOS | EMPRESA |

## 4. Verificación de Active Directory

Una vez implementado el dominio, se utilizaron comandos de PowerShell para comprobar la configuración.

### 4.1. Consultar información del dominio

```powershell
Get-ADDomain
```

Este comando permite consultar información general del dominio, incluyendo su nombre DNS, nombre NetBIOS y contenedores de Active Directory.

### 4.2. Consultar información del bosque

```powershell
Get-ADForest
```

Permite verificar el nombre del bosque, los dominios asociados y el nivel funcional configurado.

### 4.3. Consultar los controladores de dominio

```powershell
Get-ADDomainController -Filter *
```

Permite identificar los controladores de dominio registrados en el entorno.

## 5. Estructura del dominio

El dominio implementado es:

`empresa.test`

La estructura de Active Directory se utilizó para centralizar la administración de los equipos, usuarios y grupos de seguridad.

La organización de los objetos se desarrolló mediante unidades organizativas, documentadas en la etapa de integración al dominio.

## 6. Validación del servicio

Se verificó que DC01 estuviera funcionando como controlador de dominio y que la información del dominio pudiera consultarse mediante las herramientas administrativas de Active Directory.

La validación se complementó con las pruebas de DNS y localización de servicios del dominio descritas en el documento de configuración DNS.

## 7. Resultado

Se implementó Active Directory Domain Services en DC01 y se creó el dominio empresarial `empresa.test`.

El servidor quedó configurado como controlador de dominio principal, estableciendo la base para administrar usuarios, grupos y equipos de forma centralizada.

La implementación permitió integrar posteriormente los servidores APP01 y FILE01, junto con las estaciones de trabajo WS-USER01 y WS-USER02.