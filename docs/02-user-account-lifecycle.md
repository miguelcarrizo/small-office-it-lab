# 02 · Altas, cambios y bajas de usuarios en Ubuntu y Windows 11

**Objetivo:** crear los usuarios y grupos de la empresa y gestionar los cambios que ocurren en cualquier oficina real: gente que entra, que cambia de departamento, que se coge una excedencia o que se va. Hecho en Ubuntu desde el terminal y en Windows 11 con PowerShell, más dos políticas aplicadas con el Registro de Windows.

← [Volver al inicio](../README.md)

> Las contraseñas se pusieron durante el laboratorio y **no** se publican aquí. Las capturas que las mostraban se han dejado fuera.

---

## Los casos resueltos

| Caso | Ubuntu | Windows 11 |
|---|---|---|
| **Altas**: crear departamentos y empleados | 5 grupos, 9 usuarios | 3 grupos, 6 usuarios |
| **Cuentas con permisos de administrador** | — | Santi y Marta añadidos a *Administradores* |
| **Cambio de departamento** | Riki: Sonido → Recepcionista | Juanca: Vigilancia → Gerencia |
| **Baja temporal**: desactivar, no borrar | Montse (año sabático): cuenta bloqueada | — |
| **Bajas**: quitar el acceso | Chema eliminado | Agus, David y Jose eliminados |
| **Limpieza** | Grupo vacío *Sonido* eliminado | Grupo vacío *Administración* eliminado |
| **Política de contraseñas** | John: mínimo 30 días y máximo 90 entre cambios, aviso 1 día antes | Las contraseñas no caducan y los usuarios no pueden cambiarlas (según el enunciado) |

---

## Parte 1 · Ubuntu

### Grupos y usuarios

```bash
sudo groupadd RRHH
sudo groupadd Creativo
sudo groupadd Actores
sudo groupadd Sonido
sudo groupadd Recepcionista

# -m crea la carpeta personal, -g pone el grupo principal y -s el intérprete de comandos
sudo useradd -m -g RRHH -s /bin/bash Anita
sudo useradd -m -g Creativo -s /bin/bash MiguelCarrizo
# … igual para el resto de usuarios

sudo passwd Anita        # contraseña puesta a mano para cada usuario

getent group RRHH Creativo Actores Sonido Recepcionista   # comprobar
getent passwd Anita Pepeluis John MiguelCarrizo Miguel Carlos Riki Chema Montse
```

![groupadd](../assets/accounts/linux-groupadd.png)
![getent con usuarios y grupos](../assets/accounts/linux-getent-users.png)

> Fíjate en la línea de John: su intérprete es `/in/bash`, que no existe. Ver [TKT-003](../troubleshooting/TKT-003-invalid-login-shell.md).

### Cambio de departamento: Riki pasa a Recepción

```bash
sudo usermod -g Recepcionista Riki   # cambia el grupo principal
groups Riki
id Riki
```

![usermod](../assets/accounts/linux-usermod-mover.png)

### Baja temporal: bloquear la cuenta de Montse sin borrarla

```bash
sudo usermod -L Montse     # bloquea la contraseña (pone "!" delante del hash)
sudo passwd -S Montse      # estado "L" = bloqueada
```

![usermod -L](../assets/accounts/linux-lock-account.png)

Al bloquear se conservan su carpeta, sus archivos y sus grupos, así que la cuenta se puede reactivar con `usermod -U` cuando vuelva.

### Baja: Chema deja la empresa y se borra el grupo que queda vacío

```bash
sudo deluser Chema
id Chema                   # "no such user" = ya no existe
sudo groupdel Sonido
getent group Sonido        # sin resultado = eliminado
```

![deluser](../assets/accounts/linux-deluser-leaver.png)
![groupdel](../assets/accounts/linux-groupdel.png)

### Caducidad de la contraseña de John

Configurada con `chage` (mínimo 30 días entre cambios, máximo 90 días, aviso 1 día antes de caducar) y comprobada con `chage -l`:

```bash
sudo chage -m 30 -M 90 -W 1 John   # comando equivalente para los valores que se ven abajo
sudo chage -l John
```

![chage](../assets/accounts/linux-chage-policy.png)

---

## Parte 2 · Windows 11 con PowerShell

### Usuarios

```powershell
New-LocalUser -Name "Santi" -Password (ConvertTo-SecureString "<redacted>" -AsPlainText -Force) -PasswordNeverExpires
Set-LocalUser -Name "Santi" -UserMayChangePassword $false
# … igual para Jose, Juanca, Agus, David y Marta

Get-LocalUser | Where-Object { $_.Name -in @("Santi","Jose","Juanca","Agus","David","Marta") } |
    Format-Table Name, Enabled, PasswordNeverExpires, UserMayChangePassword -AutoSize
```

Mis primeros intentos de hacerlo todo en un solo comando `New-LocalUser` dieron error. Los errores y cómo los resolví están en [TKT-002](../troubleshooting/TKT-002-new-localuser-parameter-errors.md).

### Grupos y miembros

```powershell
New-LocalGroup -Name "Gerencia"
New-LocalGroup -Name "Administración"
New-LocalGroup -Name "Vigilancia"

Add-LocalGroupMember -Group "Gerencia"       -Member "Santi","Marta"
Add-LocalGroupMember -Group "Vigilancia"     -Member "Jose","Juanca"
Add-LocalGroupMember -Group "Administración" -Member "Agus","David"

# Santi y Marta son administradores
Add-LocalGroupMember -Group "Administradores" -Member "Santi","Marta"
```

![Miembros de los grupos](../assets/accounts/windows-add-groupmember.png)
![Administradores](../assets/accounts/windows-administrators.png)

> En un Windows en español el grupo se llama *Administradores*; en inglés, *Administrators*. Para que un script funcione en cualquier idioma es mejor usar su identificador fijo, `S-1-5-32-544`: `Add-LocalGroupMember -SID "S-1-5-32-544" -Member "Santi"`.

### Bajas y limpieza

Agus y David hicieron un mal uso de la tarjeta de empresa y se fueron. Se eliminaron sus cuentas y, con ellas, el grupo *Administración*, que quedó vacío:

```powershell
Remove-LocalUser -Name "Agus"
Remove-LocalUser -Name "David"
Remove-LocalGroup -Name "Administración"
```

![Bajas](../assets/accounts/windows-remove-leavers.png)

### Cambio de departamento: Juanca asciende de Vigilancia a Gerencia

```powershell
Remove-LocalGroupMember -Group "Vigilancia" -Member "Juanca"
Add-LocalGroupMember    -Group "Gerencia"   -Member "Juanca"
```

![Cambio de departamento](../assets/accounts/windows-mover-juanca.png)

Por último se fue Jose (`Remove-LocalUser -Name "Jose"`). Estado final: *Gerencia* = Juanca, Marta y Santi; *Vigilancia* vacío; *Administración* eliminado.

---

## Parte 3 · Políticas con el Registro de Windows

### Aviso legal antes de iniciar sesión (para todo el equipo)

Clave: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`

| Valor | Tipo | Dato |
|---|---|---|
| `legalnoticecaption` | REG_SZ | `Xipiron'sGame \| Miguel Carrizo` |
| `legalnoticetext` | REG_SZ | `Xipiron'sGame \| Miguel Carrizo` |

![Aviso legal en el Registro](../assets/accounts/registry-legalnotice.png)
![Resultado al iniciar sesión](../assets/accounts/registry-legalnotice-result.png)

### Bloquear la configuración de pantalla (solo para el usuario actual)

Clave: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System` → `NoDispCPL` = `1` (REG_DWORD).
La clave `System` no existía dentro de `Policies` para este usuario, así que la creé primero.

![NoDispCPL](../assets/accounts/registry-nodispcpl.png)

Resultado: Configuración avisa de que la organización administra algunas opciones, y la resolución y la orientación aparecen en gris, sin poder cambiarse.

![Configuración de pantalla bloqueada](../assets/accounts/registry-nodispcpl-result.png)

Los mismos cambios se pueden hacer desde la línea de comandos, que es más fácil de repetir y de documentar (en el laboratorio los hice con el Editor del Registro):

```bat
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v legalnoticecaption /t REG_SZ /d "Xipiron'sGame | Miguel Carrizo" /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v NoDispCPL /t REG_DWORD /d 1 /f
```

`reg add` también crea las claves que falten por el camino, así que la clave `System` que faltaba no habría sido un problema.

---

## Conclusiones

- **Desactivar antes de borrar.** Bloquear una cuenta conserva los datos y el historial y se puede deshacer; borrarla, no.
- **Limpiar después de cada baja.** Los grupos vacíos y las cuentas olvidadas hacen que los permisos se descontrolen con el tiempo.
- **Comprobar cada cambio** (`getent`, `id`, `Get-LocalGroupMember`) en vez de dar por hecho que el comando funcionó. Esa costumbre es la que destapó el [TKT-003](../troubleshooting/TKT-003-invalid-login-shell.md).
- **En una empresa real** esto se haría con Active Directory y directivas de grupo, no con cuentas locales y cambios en el Registro. Es el siguiente laboratorio que tengo previsto.
