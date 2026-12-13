# Troubleshooting log

Issues I hit while building the lab, written up the way I'd document a ticket at a service desk.

← [Back to README](../README.md)

| ID | Title | Area | Status |
|---|---|---|---|
| [TKT-001](TKT-001-ping-blocked-by-windows-firewall.md) | One-way ping failure between two Windows 11 hosts | Network / Firewall | ✅ Resolved |
| [TKT-002](TKT-002-new-localuser-parameter-errors.md) | `New-LocalUser` fails with parameter binding errors | PowerShell | ✅ Resolved |
| [TKT-003](TKT-003-invalid-login-shell.md) | User created with an invalid login shell | Linux accounts | 🟡 Found in review, fix documented |

## Format used

Every ticket follows the same structure:

1. **Summary**: one line a colleague can scan.
2. **Environment**: where it happened.
3. **Symptoms**: what was observed, with the exact error text.
4. **Diagnosis**: what I checked, in order, and what each check ruled out.
5. **Root cause**
6. **Resolution**
7. **Verification**: how I proved the fix worked.
8. **Prevention / notes**
