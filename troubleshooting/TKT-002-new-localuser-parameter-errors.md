# TKT-002 · `New-LocalUser` da errores de parámetros

| Campo | Valor |
|---|---|
| Categoría | PowerShell / cuentas locales de Windows |
| Estado | ✅ Resuelto |

← [Registro de incidencias](README.md)

## Resumen

Crear un usuario local con «la contraseña nunca caduca» y «el usuario no puede cambiar la contraseña» en un solo comando falló tres veces con `ParameterBindingException`. Cada fallo tenía una causa distinta.

## Entorno

Windows 11, PowerShell como administrador, comandos del módulo `Microsoft.PowerShell.LocalAccounts`.

## Síntomas y diagnóstico

| Intento | Parte del comando | Error | Causa |
|---|---|---|---|
| 1 | `-PaswordNeverExpires $true` | `NamedParameterNotFound` | **Errata** en el nombre del parámetro (`Pasword`). |
| 2 | `-PasswordNeverExpires $true -UserMayNotChangePassword $true` | `PositionalParameterNotFound … argument 'True'` | `-PasswordNeverExpires` es un **interruptor**: no lleva valor, así que PowerShell interpreta `$true` como un argumento de más. |
| 3 | `-PasswordNeverExpires $true` | El mismo que en el 2 | La misma causa. |

Lo resolví desmontando el comando y volviéndolo a lanzar parámetro a parámetro hasta que dejó de fallar.

## Solución

Usar el interruptor sin valor y poner «el usuario no puede cambiar la contraseña» en un segundo paso con `Set-LocalUser`:

```powershell
New-LocalUser -Name "Santi" -Password (ConvertTo-SecureString "<redacted>" -AsPlainText -Force) -PasswordNeverExpires
Set-LocalUser -Name "Santi" -UserMayChangePassword $false
```

`New-LocalUser` también tiene su propio interruptor para esto, `-UserMayNotChangePassword`, así que las dos opciones caben en un solo comando si se escriben sin `$true`.

## Comprobación

```powershell
Get-LocalUser -Name "Santi" | Format-List Name, Enabled, PasswordNeverExpires, UserMayChangePassword
```

`UserMayChangePassword : False` en los seis usuarios.

## Notas

- **Leer el tipo de error, no solo el mensaje.** `NamedParameterNotFound` significa que el parámetro no existe (casi siempre, una errata). `PositionalParameterNotFound` significa que sobra un valor que no tiene dónde ir (a menudo, un valor puesto a un interruptor). Si hace falta dar valor a un interruptor, se escribe `-Interruptor:$true`.
- `Get-Help New-LocalUser -Parameter *` lista todos los parámetros e indica cuáles son interruptores.
- Escribir la contraseña dentro del comando la deja en el historial de PowerShell. `Read-Host -AsSecureString` lo evita.
