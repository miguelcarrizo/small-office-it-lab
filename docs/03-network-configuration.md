# 03 · Configuración de red y pruebas de conexión

**Objetivo:** poner dos máquinas Ubuntu y dos Windows 11 en la misma red con direcciones IP fijas y demostrar que se comunican en los dos sentidos.

← [Volver al inicio](../README.md)

---

## 1. Adaptadores de VirtualBox

Las máquinas Ubuntu usan un **adaptador puente** sobre la tarjeta de red física del PC (Realtek 2.5GbE). Así cada máquina aparece en la red como un equipo más y pueden hablar entre ellas directamente.
Como la segunda máquina es un clon, comprobé que las **direcciones MAC fueran distintas**. Dos MAC iguales en la misma red provocan cortes de conexión aleatorios.

![Adaptador puente en VirtualBox](../assets/network/virtualbox-bridged-adapter.png)

## 2. Direcciones

| Equipo | IPv4 | Máscara | Puerta de enlace | DNS |
|---|---|---|---|---|
| Ubuntu 1 | 192.168.1.6 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Ubuntu 2 | 192.168.1.8 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Windows 1 | 192.168.1.9 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |
| Windows 2 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 |

**Ubuntu:** en Configuración de GNOME → Red → Cableada → IPv4, método *Manual*. Comprobado con `ip addr` / `ip -4 addr show enp0s3` y `ip route` (ruta por defecto a través de `192.168.1.1`).

![IP fija en Ubuntu](../assets/network/ubuntu1-static-ipv4.png)

**Windows:** en las propiedades de *Protocolo de Internet versión 4 (TCP/IPv4)* del adaptador. Comprobado con `ipconfig`.

**Qué es `8.8.8.8`:** el servidor DNS público de Google. El DNS traduce nombres como `www.google.com` a direcciones IP. Sin un DNS que funcione, los equipos llegarían a las IP pero no a los nombres de las webs.

## 3. Pruebas de conexión

| Desde → Hacia | Comando | Resultado |
|---|---|---|
| Ubuntu 1 → Ubuntu 2 | `ping -c 4 192.168.1.8` | 4 de 4 recibidos, 0 % de pérdida, media de 1,74 ms |
| Ubuntu 2 → Ubuntu 1 | `ping -c 4 192.168.1.6` | 4 de 4 recibidos, 0 % de pérdida |
| Windows 1 → Windows 2 | `ping 192.168.1.11` | **Al principio, 100 % de pérdida**; después del arreglo, 4 de 4 ([TKT-001](../troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md)) |
| Windows 2 → Windows 1 | `ping 192.168.1.9` | 4 de 4 recibidos, 0 % de pérdida, menos de 1 ms |

![Ubuntu 1 a Ubuntu 2](../assets/network/ping-ubuntu1-to-ubuntu2.png)
![Windows 1 a Windows 2 después del arreglo](../assets/network/ping-win1-to-win2.png)
![Windows 2 a Windows 1](../assets/network/ping-win2-to-win1.png)

## 4. Lo mismo por comandos (como referencia)

En el laboratorio usé las ventanas de configuración. Estos son los comandos equivalentes que usaría para automatizar o documentar la misma configuración. **No** formaban parte del laboratorio original:

```bash
# Ubuntu (NetworkManager)
nmcli connection modify "Wired connection 1" ipv4.method manual \
  ipv4.addresses 192.168.1.6/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8
nmcli connection up "Wired connection 1"
```

```powershell
# Windows (como administrador)
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 192.168.1.9 -PrefixLength 24 -DefaultGateway 192.168.1.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8
```

## 5. Qué cambiaría

- **Aislar el laboratorio:** el modo puente mete el laboratorio en la red de mi casa, que también usa `192.168.1.0/24`. Una *Red interna* o una *Red NAT* de VirtualBox evitaría choques con dispositivos reales y con el DHCP del router de casa.
- **Probar por capas:** la próxima vez comprobaré en este orden la dirección del equipo (`ipconfig` / `ip addr`), la puerta de enlace, el otro equipo y un nombre (`nslookup`), y apuntaré cada resultado. Así se ve en qué paso falla, no solo *que* algo falla.
