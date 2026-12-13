# TKT-003 · Usuario creado con un intérprete de comandos que no existe

| Campo | Valor |
|---|---|
| Categoría | Linux / cuentas de usuario |
| Estado | 🟡 Detectado al revisar el laboratorio para este repositorio; arreglo documentado, aún sin aplicar en la máquina virtual |

← [Registro de incidencias](README.md)

## Resumen

El usuario `John` se creó con el intérprete de comandos `/in/bash` en vez de `/bin/bash`, por una errata. `useradd` solo mostró un aviso y creó la cuenta igualmente, así que el problema pasó desapercibido durante el laboratorio.

## Síntomas

Al crear el usuario:

```
$ sudo useradd -m -g Creativo -s /in/bash John
useradd: Warning: missing or non-executable shell '/in/bash'
```

Después repetí el comando con la ruta correcta, pero la cuenta ya existía:

```
$ sudo useradd -m -g Creativo -s /bin/bash John
useradd: el usuario «John» ya existe
```

`getent passwd` confirma que sigue puesto el intérprete equivocado:

```
John:x:1003:1002::/home/John:/in/bash
```

![Salida de getent](../assets/accounts/linux-getent-users.png)

## Impacto

Con un intérprete que no existe, John no puede abrir una sesión (ni en la consola ni por SSH): el inicio de sesión falla porque no hay nada que arrancar. Es el típico ticket de *«la contraseña está bien, pero no me deja entrar»*.

## Causa

Una errata en el parámetro `-s`. `useradd` trata un intérprete inexistente como un aviso, no como un error, y el segundo intento falló porque la cuenta ya existía, así que se quedó la primera versión, la incorrecta.

## Solución

```bash
sudo usermod -s /bin/bash John
getent passwd John        # debe terminar en /bin/bash
```

## Prevención y notas

- **Leer los avisos, no solo los errores.** El comando «funcionó», pero no hizo lo que se quería.
- **Si al repetir sale «ya existe», corregir con `usermod`**: el primer intento ya había creado la cuenta.
- **Comprobar después de cada cambio masivo.** La salida de `getent passwd` que capturé ya mostraba el problema; simplemente no la leí línea a línea.
- **Usar un script.** Crear los usuarios desde una lista con un script evita este tipo de erratas.
