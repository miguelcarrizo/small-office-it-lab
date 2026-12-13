# Registro de incidencias

Problemas que me encontré montando el laboratorio, documentados como se haría con un ticket en un servicio de soporte.

← [Volver al inicio](../README.md)

| ID | Título | Área | Estado |
|---|---|---|---|
| [TKT-001](TKT-001-ping-blocked-by-windows-firewall.md) | El ping entre dos Windows 11 solo funciona en un sentido | Red / Firewall | ✅ Resuelto |
| [TKT-002](TKT-002-new-localuser-parameter-errors.md) | `New-LocalUser` da errores de parámetros | PowerShell | ✅ Resuelto |
| [TKT-003](TKT-003-invalid-login-shell.md) | Usuario creado con un intérprete de comandos que no existe | Cuentas en Linux | 🟡 Detectado al revisar, arreglo documentado |

## Formato de cada ticket

Todos siguen la misma estructura:

1. **Resumen:** una línea que un compañero pueda leer de un vistazo.
2. **Entorno:** dónde pasó.
3. **Síntomas:** qué se veía, con el texto exacto del error.
4. **Diagnóstico:** qué comprobé, en qué orden, y qué descartaba cada comprobación.
5. **Causa**
6. **Solución**
7. **Comprobación:** cómo demostré que el arreglo funcionaba.
8. **Prevención y notas**
