# 02 · User account lifecycle on Ubuntu and Windows 11

**Goal:** create the company's users and groups, then handle the changes that happen in any real office: people who join, change team, go on leave or leave the company. Done on Ubuntu from the terminal and on Windows 11 with PowerShell, plus two policies applied through the Windows Registry.

← [Back to README](../README.md)

> Passwords were set during the lab and are **not** published here. Screenshots that showed them have been left out.

---

## The events handled

| Event | Ubuntu | Windows 11 |
|---|---|---|
| **Joiners**: create departments and staff | 5 groups, 9 users | 3 groups, 6 users |
| **Privileged accounts** | — | Santi and Marta added to *Administradores* |
| **Mover**: changes department | Riki: Sonido → Recepcionista | Juanca: Vigilancia → Gerencia |
| **Temporary leave**: disable, don't delete | Montse (sabbatical): account locked | — |
| **Leavers**: remove access | Chema deleted | Agus, David and Jose deleted |
| **Clean-up** | Empty group *Sonido* deleted | Empty group *Administración* deleted |
| **Password policy** | John: min 30 / max 90 days, warning 1 day before | Passwords never expire, users can't change them (as specified) |

---

## Part 1 · Ubuntu

### Groups and users

```bash
sudo groupadd RRHH
sudo groupadd Creativo
sudo groupadd Actores
sudo groupadd Sonido
sudo groupadd Recepcionista

# -m creates the home directory, -g sets the primary group, -s the login shell
sudo useradd -m -g RRHH -s /bin/bash Anita
sudo useradd -m -g Creativo -s /bin/bash MiguelCarrizo
# … same pattern for the other users

sudo passwd Anita        # password set interactively for each user

getent group RRHH Creativo Actores Sonido Recepcionista   # verify
getent passwd Anita Pepeluis John MiguelCarrizo Miguel Carlos Riki Chema Montse
```

![groupadd](../assets/accounts/linux-groupadd.png)
![getent users and groups](../assets/accounts/linux-getent-users.png)

> Look closely at John's line: his shell is `/in/bash`. See [TKT-003](../troubleshooting/TKT-003-invalid-login-shell.md).

### Mover: Riki joins Reception

```bash
sudo usermod -g Recepcionista Riki   # change primary group
groups Riki
id Riki
```

![usermod](../assets/accounts/linux-usermod-mover.png)

### Temporary leave: lock Montse's account without deleting it

```bash
sudo usermod -L Montse     # lock the password (prefixes the hash with "!")
sudo passwd -S Montse      # status "L" = locked
```

![usermod -L](../assets/accounts/linux-lock-account.png)

Locking keeps the user's home directory, files and group memberships, so the account can be reactivated with `usermod -U` when she comes back.

### Leaver: Chema leaves the company, and the empty group is removed

```bash
sudo deluser Chema
id Chema                   # "no such user"
sudo groupdel Sonido
getent group Sonido        # no output = gone
```

![deluser](../assets/accounts/linux-deluser-leaver.png)
![groupdel](../assets/accounts/linux-groupdel.png)

### Password ageing policy for John

Configured with `chage` (minimum 30 days between changes, maximum 90 days, warning 1 day before expiry) and verified with `chage -l`:

```bash
sudo chage -m 30 -M 90 -W 1 John   # equivalent command for the values shown below
sudo chage -l John
```

![chage](../assets/accounts/linux-chage-policy.png)

---

## Part 2 · Windows 11 with PowerShell

### Users

```powershell
New-LocalUser -Name "Santi" -Password (ConvertTo-SecureString "<redacted>" -AsPlainText -Force) -PasswordNeverExpires
Set-LocalUser -Name "Santi" -UserMayChangePassword $false
# … same for Jose, Juanca, Agus, David and Marta

Get-LocalUser | Where-Object { $_.Name -in @("Santi","Jose","Juanca","Agus","David","Marta") } |
    Format-Table Name, Enabled, PasswordNeverExpires, UserMayChangePassword -AutoSize
```

My first attempts to do all of this in a single `New-LocalUser` command failed. The errors and how I fixed them are in [TKT-002](../troubleshooting/TKT-002-new-localuser-parameter-errors.md).

### Groups and membership

```powershell
New-LocalGroup -Name "Gerencia"
New-LocalGroup -Name "Administración"
New-LocalGroup -Name "Vigilancia"

Add-LocalGroupMember -Group "Gerencia"       -Member "Santi","Marta"
Add-LocalGroupMember -Group "Vigilancia"     -Member "Jose","Juanca"
Add-LocalGroupMember -Group "Administración" -Member "Agus","David"

# Santi and Marta are administrators
Add-LocalGroupMember -Group "Administradores" -Member "Santi","Marta"
```

![Group membership](../assets/accounts/windows-add-groupmember.png)
![Administrators](../assets/accounts/windows-administrators.png)

> On a Spanish Windows the built-in group is called *Administradores*. In a script meant for any language, the well-known SID `S-1-5-32-544` is safer: `Add-LocalGroupMember -SID "S-1-5-32-544" -Member "Santi"`.

### Leavers and clean-up

Agus and David misused the company card and left. Their accounts were removed, and with them the now-empty *Administración* group:

```powershell
Remove-LocalUser -Name "Agus"
Remove-LocalUser -Name "David"
Remove-LocalGroup -Name "Administración"
```

![Leavers](../assets/accounts/windows-remove-leavers.png)

### Mover: Juanca is promoted from Vigilancia to Gerencia

```powershell
Remove-LocalGroupMember -Group "Vigilancia" -Member "Juanca"
Add-LocalGroupMember    -Group "Gerencia"   -Member "Juanca"
```

![Mover](../assets/accounts/windows-mover-juanca.png)

Finally Jose left (`Remove-LocalUser -Name "Jose"`). End state: *Gerencia* = Juanca, Marta, Santi; *Vigilancia* empty; *Administración* removed.

---

## Part 3 · Policies through the Windows Registry

### Legal notice shown before logon (machine-wide)

Key: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System`

| Value | Type | Data |
|---|---|---|
| `legalnoticecaption` | REG_SZ | `Xipiron'sGame \| Miguel Carrizo` |
| `legalnoticetext` | REG_SZ | `Xipiron'sGame \| Miguel Carrizo` |

![Registry legal notice](../assets/accounts/registry-legalnotice.png)
![Logon notice result](../assets/accounts/registry-legalnotice-result.png)

### Block the Display settings (current user)

Key: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System` → `NoDispCPL` = `1` (REG_DWORD).
The `System` key did not exist under `Policies` for this user, so I created it first.

![NoDispCPL](../assets/accounts/registry-nodispcpl.png)

Result: Settings shows *"Some settings are managed by your organization"*, and resolution and orientation are greyed out.

![Display settings locked](../assets/accounts/registry-nodispcpl-result.png)

The same changes can be made from the command line, which is easier to repeat and to document (I made them with Registry Editor in the lab):

```bat
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v legalnoticecaption /t REG_SZ /d "Xipiron'sGame | Miguel Carrizo" /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v NoDispCPL /t REG_DWORD /d 1 /f
```

`reg add` also creates any missing keys along the path, so the missing `System` key would not have been a problem.

---

## Takeaways

- **Disable before you delete.** Locking keeps data and access history and can be undone; deleting cannot.
- **Clean up after leavers.** Empty groups and orphaned accounts are how permissions drift over time.
- **Verify every change** (`getent`, `id`, `Get-LocalGroupMember`) instead of assuming the command worked. That habit is what caught [TKT-003](../troubleshooting/TKT-003-invalid-login-shell.md).
- **In a real company** this would live in Active Directory with group policies rather than local accounts and Registry edits. That is my next lab.
