# TKT-001 · El ping entre dos Windows 11 solo funciona en un sentido

| Campo | Valor |
|---|---|
| Categoría | Red / Firewall del equipo |
| Prioridad | Media (bloqueaba la prueba de conexión; sin usuarios afectados en el laboratorio) |
| Estado | ✅ Resuelto |

← [Registro de incidencias](README.md)

## Resumen

El `ping` de Windows 1 a Windows 2 no obtenía respuesta (100 % de pérdida), mientras que de Windows 2 a Windows 1 funcionaba. Causa: en el Firewall de Windows Defender del Windows 2 estaba desactivada la regla que permite responder al ping.

## Entorno

- Windows 1: `192.168.1.9/24`, Windows 2: `192.168.1.11/24`, puerta de enlace `192.168.1.1`
- Las dos son máquinas virtuales Windows 11 en VirtualBox, en la misma red
- IP fija puesta a mano y comprobada con `ipconfig` en las dos

## Síntomas

- Desde Windows 1, `ping 192.168.1.11` devolvía *«Tiempo de espera agotado para esta solicitud»* en todos los paquetes: **100 % de pérdida**.
- Desde Windows 2, `ping 192.168.1.9`: 4 enviados, 4 recibidos, 0 % de pérdida.

## Diagnóstico

| # | Comprobación | Resultado | Qué descarta |
|---|---|---|---|
| 1 | `ipconfig` en los dos equipos | IP, máscara y puerta de enlace según el plan | Direcciones mal puestas o redes distintas |
| 2 | Ping en sentido **contrario** (W2 → W1) | Funciona, 0 % de pérdida | Cable, adaptador virtual, switch y rutas: el camino existe y el tráfico pasa en los dos sentidos (la respuesta del ping va de W1 a W2) |
| 3 | Solo fallan las peticiones que **llegan a Windows 2** | — | Apunta a que Windows 2 está bloqueando el ping entrante |
| 4 | Windows 2 → `wf.msc` → Reglas de entrada | *Compartir archivos e impresoras (solicitud eco: ICMPv4 de entrada)* **deshabilitada** | Causa confirmada |

La clave fue el paso 2. Si el ping funciona al revés, el problema no es «la red», sino un filtro en el equipo que no contesta.

## Causa

El Firewall de Windows Defender del Windows 2 tenía deshabilitada la regla de entrada que responde al ping (Windows 11 la trae deshabilitada), así que descartaba los pings sin avisar. Windows 1 sí respondía, así que en ese equipo la regla tenía que estar activa. Por eso solo fallaba un sentido.

## Solución

En Windows 2: *Firewall de Windows Defender con seguridad avanzada* (`wf.msc`) → Reglas de entrada → habilitar **Compartir archivos e impresoras (solicitud eco: ICMPv4 de entrada)**.

Lo mismo desde PowerShell (como referencia, no lo usé en el laboratorio):

```powershell
Get-NetFirewallRule -Name "FPS-ICMP4-ERQ-In" | Format-Table DisplayName, Profile, Enabled
Enable-NetFirewallRule -Name "FPS-ICMP4-ERQ-In"
```

## Comprobación

Ping repetido en los dos sentidos: 4 de 4 recibidos, 0 % de pérdida.

![Windows 1 a Windows 2 después del arreglo](../assets/network/ping-win1-to-win2.png)

## Prevención y notas

- **Que un ping falle no significa que el equipo esté apagado.** Muchos equipos bloquean el ping a propósito. En ese caso hay que probar un puerto que use el servicio de verdad (por ejemplo, `Test-NetConnection 192.168.1.11 -Port 445`).
- **Abrir solo lo necesario y solo donde haga falta.** Activar la regla solo para el perfil de red *Privado* y solo para la red local es más seguro que activarla para todo.
- **Pruebas:** en su momento no guardé una captura del fallo. La próxima vez, capturar primero el fallo.
