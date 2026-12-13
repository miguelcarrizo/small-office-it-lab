# 04 · Procesos en Linux y Windows

**Objetivo:** saber qué se está ejecutando, qué está gastando recursos y cómo cerrar un programa sin causar problemas. Es lo primero que se mira cuando un usuario dice «el ordenador me va lento».

← [Volver al inicio](../README.md)

---

## Ubuntu

| Tarea | Comando | Qué vi |
|---|---|---|
| Ver todos los procesos | `ps aux` | Usuario, PID, %CPU, %MEM, estado y comando de cada proceso, incluidos los del sistema. |
| Ver el árbol de procesos | `pstree` | `systemd` es el proceso principal; de él cuelgan servicios como NetworkManager, cron, cups o gdm3. |
| Monitor en tiempo real | `top` | 222 tareas: 1 en ejecución, 220 en espera y **1 zombi**. `gnome-shell` era el que más consumía. |
| Procesos de un usuario | `ps -u miguel-carrizo -f` | UID, PID, PPID, hora de inicio, tiempo de CPU y comando de cada proceso de mi sesión. |
| Los que más CPU gastan | `ps -u miguel-carrizo --sort=-time -o uid,pid,ppid,time,comm \| head -n 10` | `gnome-shell` (PID 2718, PPID 2388) era el que más tiempo de CPU llevaba: 1 min 47 s. |
| Vista que se actualiza sola | `watch -n 3 'ps -u miguel-carrizo -f'` | Repite el comando cada 3 segundos. |
| Proceso en primer plano | `yes > /dev/null` y después **Ctrl+C** | El proceso ocupa el terminal hasta que Ctrl+C lo detiene (señal SIGINT). |
| Proceso en segundo plano | `sleep 5 &` | El terminal devuelve el trabajo `[1]` y su PID (5080), y se puede seguir usando. |

![ps -u](../assets/processes/ps-user-processes.png)

**Por qué importa en soporte:** `--sort=-time` junto con `head` responde en una línea a «¿qué se está comiendo la CPU?». Un proceso zombi ya ha terminado, pero el proceso que lo lanzó todavía no ha recogido su resultado. Uno solo no hace daño; si van apareciendo más, el problema está en el proceso padre.

## Windows 11

| Tarea | Cómo | Qué vi |
|---|---|---|
| Ver qué gasta más memoria | Administrador de tareas → Procesos, ordenar por *Memoria* | El primero era *Microsoft Defender Antimalware*, con 230,9 MB. Es normal: es el antivirus y no hay que cerrarlo. |
| Cerrar un programa | Seleccionar `Notepad.exe` → *Finalizar tarea* | El programa se cerró al momento y **se perdió el texto sin guardar**. |

![Finalizar tarea](../assets/processes/windows-end-task.png)

**Lección para atender a usuarios:** *Finalizar tarea* es el último recurso, no lo primero. Antes de cerrar un programa que no responde, hay que preguntar al usuario si tiene trabajo sin guardar y dar un momento al programa por si se recupera.

Comandos equivalentes (como referencia, no los usé en el laboratorio): `Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5` y `Stop-Process -Name notepad`.
