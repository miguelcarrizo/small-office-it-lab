# 01 · Diseño de la red y propuesta de equipos

**Objetivo:** equipar la nueva oficina de 6 salas de Xipiron's Games con ordenadores, una impresora y una red con cable y wifi, sin pasarse del presupuesto fijado para cada equipo.

← [Volver al inicio](../README.md)

---

## 1. Necesidades

| Elemento | Requisito |
|---|---|
| Sobremesas (×11) | Trabajo de oficina (navegador, ofimática, correo). Presupuesto **≤ 550 €** cada uno. |
| Portátiles (×5) | Multimedia y edición ligera, con **cable de red y wifi**. Presupuesto **≤ 450 €** cada uno. |
| Impresora | Compartida por toda la oficina. |
| Red | Router para salir a Internet, switch para los sobremesas con cable y wifi para los portátiles. |
| Condición del local | Oficina en un polígono industrial: **muchas interferencias electromagnéticas**. |

## 2. Equipos elegidos y por qué

### Sobremesa (537,50 €, 12,50 € por debajo del presupuesto)

| Componente | Elección | Motivo |
|---|---|---|
| Procesador | AMD Ryzen 5 3400G (4 núcleos / 8 hilos, gráfica Radeon Vega 11) | Suficiente para ofimática; la gráfica integrada ahorra comprar una tarjeta gráfica. |
| Placa base | ASUS PRIME A520M-K | Compatible con el procesador; 2 ranuras DDR4 para doble canal; ranura M.2; HDMI y red. |
| RAM | 16 GB (2 × 8 GB) Silicon Power DDR4 | Dos módulos para doble canal; trabajar con varios programas abiertos sin problema. |
| Disco | SSD M.2 Kingston NV3 de 1 TB | Mucho más rápido que un disco duro tradicional; con 1 TB el espacio no será un límite. |
| Monitor | Alurin 23,8" IPS, 1920×1080, 120 Hz | Tamaño y resolución adecuados para documentos y hojas de cálculo; buena visión desde los lados. |
| Teclado y ratón | Modelos básicos | El dinero va a las piezas que afectan al rendimiento; se pueden cambiar más adelante. |

### Portátil (399,99 €, 50,01 € por debajo del presupuesto)

AMDEVPRO 16: Intel Core i5-8300H (4 núcleos / 8 hilos, 45 W), 16 GB de RAM en 2 ranuras (ampliable), SSD M.2 de 512 GB, gráfica Intel UHD 630, pantalla de 16" a 1920×1080, **red Gigabit por cable y wifi 5**, USB-C, HDMI 2.0 y Windows 11 Pro.
La gráfica integrada basta para el uso previsto (multimedia y edición ligera, no juegos ni edición profesional).

### Red e impresión

| Equipo | Elección | Motivo |
|---|---|---|
| Impresora | Brother HL-L2445DW (láser en blanco y negro) | Conexión por cable al switch, impresión a doble cara automática, 32 páginas por minuto, bandeja de 250 hojas. |
| Router | TP-Link Archer AX23 | Wifi 6 (AX1800) para los portátiles, 1 puerto WAN + 4 LAN Gigabit, seguridad WPA3. |
| Switch | TP-Link TL-SG1024 | 24 puertos Gigabit para 11 sobremesas + impresora + router, con margen para crecer; no necesita configuración. |

## 3. Presupuesto

| Equipo | Unidades | Precio unitario | Total |
|---|---:|---:|---:|
| Sobremesa | 11 | 537,50 € | 5.912,50 € |
| Portátil | 5 | 399,99 € | 1.999,95 € |
| Impresora láser | 1 | 139,00 € | 139,00 € |
| Router | 1 | 61,98 € | 61,98 € |
| Switch | 1 | 90,99 € | 90,99 € |
| **Total** | | | **8.204,42 €** |

Ahorro frente al presupuesto por equipo: 137,50 € en los sobremesas y 250,05 € en los portátiles. Con eso se cubrió la impresora, que no tenía partida propia.
El cableado no está incluido.

## 4. Plano físico de la red

Topología en estrella: cada sobremesa va cableado por las paredes hasta un **switch de 24 puertos en la sala de RR. HH.**, la más céntrica. El router y la impresora están en Recepción, en el centro de la planta. Los portátiles se conectan por wifi.

![Topología física](../assets/design/physical-topology.png)

## 5. Esquema lógico y plan de direcciones IP

Una sola red, `192.168.1.0/24`, con direcciones fijas agrupadas por tipo de equipo:

| Rango | Equipos |
|---|---|
| `192.168.1.1` | Router / puerta de enlace |
| `192.168.1.10` – `.20` | PC-01 … PC-11 (sobremesas) |
| `192.168.1.21` – `.25` | PORT-01 … PORT-05 (portátiles) |
| `192.168.1.26` | Impresora de red |

![Topología lógica](../assets/design/logical-topology.png)

## 6. Cableado con interferencias

La oficina está en un polígono con maquinaria e instalaciones eléctricas cerca, así que elegí **cable de par trenzado apantallado (STP) de categoría 6**. El apantallado reduce el ruido que se mete en los cables y mantiene estable la conexión donde un cable sin apantallar (UTP) recogería interferencias.

## 7. Notas de revisión (añadidas para este repositorio)

Releyendo mi propuesta original encontré estos fallos:

- **Precio que no cuadra.** La impresora aparece a 141,99 € en el texto y a 139,00 € en la tabla del presupuesto. Con 141,99 € el total sería 8.207,41 €.
- **Tipo de RAM por confirmar.** La ficha del portátil dice «16 GB DDR3», pero el i5-8300H admite DDR4 (y LPDDR3). Habría que confirmarlo con el fabricante antes de comprar.
- **Todas las direcciones fijas** funciona, pero DHCP con reservas sería más fácil de mantener, y tendría más sentido dejar los portátiles en DHCP.
- **Una sola red para todo.** Separar una wifi de invitados de la red de la oficina sería el siguiente paso lógico.

## Herramientas usadas

Dia (diagramas de red), Canva (fichas de los equipos para el cliente) y Microsoft Word. Como indiqué en la entrega original, usé ChatGPT para dar formato a la tabla del presupuesto a partir de mis propias cifras.
