# TKT-002 · `New-LocalUser` fails with parameter binding errors

| Field | Value |
|---|---|
| Category | PowerShell / Windows local accounts |
| Status | ✅ Resolved |

← [Troubleshooting log](README.md)

## Summary

Creating a local user with "password never expires" and "user can't change password" in a single command failed three times with `ParameterBindingException`. Each failure had a different cause.

## Environment

Windows 11, PowerShell running as administrator, `Microsoft.PowerShell.LocalAccounts` cmdlets.

## Symptoms and diagnosis

| Attempt | Fragment of the command | Error | Cause |
|---|---|---|---|
| 1 | `-PaswordNeverExpires $true` | `NamedParameterNotFound` | **Typo** in the parameter name (`Pasword`). |
| 2 | `-PasswordNeverExpires $true -UserMayNotChangePassword $true` | `PositionalParameterNotFound … argument 'True'` | `-PasswordNeverExpires` is a **switch**: it takes no value, so `$true` is read as an extra positional argument. |
| 3 | `-PasswordNeverExpires $true` | Same as #2 | Same cause. |

I worked through it by taking the command apart and re-running it one parameter at a time until it stopped failing.

## Resolution

Use the switch on its own, and set "user may not change password" in a second step with `Set-LocalUser`:

```powershell
New-LocalUser -Name "Santi" -Password (ConvertTo-SecureString "<redacted>" -AsPlainText -Force) -PasswordNeverExpires
Set-LocalUser -Name "Santi" -UserMayChangePassword $false
```

`New-LocalUser` also has its own switch for this, `-UserMayNotChangePassword`, so both settings fit in one command when it is written without `$true`.

## Verification

```powershell
Get-LocalUser -Name "Santi" | Format-List Name, Enabled, PasswordNeverExpires, UserMayChangePassword
```

`UserMayChangePassword : False` for all six users.

## Notes

- **Read the error category, not just the message.** `NamedParameterNotFound` means the parameter doesn't exist (usually a typo). `PositionalParameterNotFound` means an extra value with nowhere to go (often a value passed to a switch). The syntax for passing a value to a switch is `-Switch:$true`.
- `Get-Help New-LocalUser -Parameter *` lists every parameter and shows which ones are switches.
- Typing the password inside the command leaves it in the PowerShell history. `Read-Host -AsSecureString` avoids that.
