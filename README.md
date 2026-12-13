# Laboratorio IT de una pequeña oficina · Xipiron's Games

Laboratorio práctico de **soporte informático** hecho durante el primer curso de **ASIR** (Administración de Sistemas Informáticos en Red) en la UOC.
Una empresa ficticia y tres trabajos sobre ella: diseñar su red, gestionar las cuentas de sus empleados en **Ubuntu** y **Windows 11**, y configurar la conexión entre equipos virtuales y resolver los fallos que fueron apareciendo.

## En resumen

Son las tareas del día a día de un puesto de **Soporte IT / Help Desk**, hechas en un entorno de pruebas:

- **Dar de alta, modificar y dar de baja usuarios** cuando alguien entra en la empresa, cambia de departamento, se coge una excedencia o se va.
- **Configurar la red** de los equipos y comprobar que se comunican entre sí.
- **Resolver incidencias** y documentarlas como un ticket: qué pasaba, qué comprobé, cuál era la causa y cómo lo arreglé.
- **Explicar cosas técnicas a usuarios no técnicos**, con una guía sencilla para que el portátil vaya más rápido.
- **Proponer equipos y presupuesto** para una oficina nueva.

> Todo lo hice yo en mis propias máquinas virtuales. Las tareas salen de mis prácticas de clase; la redacción, los tickets de incidencias y las notas de revisión son nuevas para este repositorio. No se incluye material del curso.

---

## El escenario

**Xipiron's Games** es un pequeño estudio de videojuegos (ficticio) que se muda a una oficina nueva:

| Zona | Equipos |
|---|---|
| Recepción | 1 sobremesa, impresora de red, router |
| RR. HH. y Administración | 2 sobremesas, 1 portátil, switch central |
| Creativos | 3 sobremesas, 1 portátil |
| Actores | 3 sobremesas, 1 portátil |
| Sonido | 2 sobremesas, 1 portátil |
| Sala de reuniones | 1 portátil |

**Total:** 11 sobremesas, 5 portátiles, 1 impresora, 1 router y 1 switch, en una única red `192.168.1.0/24`.

## Qué demuestra este laboratorio

| Competencia | Dónde verlo |
|---|---|
| Elegir equipos según necesidades y presupuesto | [01 · Diseño de la red](docs/01-network-design.md) |
| Plano de la red, plan de direcciones IP y elección del cableado | [01 · Diseño de la red](docs/01-network-design.md) |
| Altas, cambios y bajas de usuarios y grupos en Linux | [02 · Cuentas de usuario](docs/02-user-account-lifecycle.md) |
| Altas, cambios y bajas de usuarios y grupos en Windows con PowerShell | [02 · Cuentas de usuario](docs/02-user-account-lifecycle.md) |
| Políticas en el Registro de Windows (aviso al iniciar sesión, bloquear la pantalla de configuración) | [02 · Cuentas de usuario](docs/02-user-account-lifecycle.md) |
| Configurar IP fija, puerta de enlace y DNS en Ubuntu y Windows | [03 · Configuración de red](docs/03-network-configuration.md) |
| Probar la conexión y **diagnosticar un fallo de ping en un solo sentido** | [TKT-001](troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md) |
| Ver y controlar procesos en Linux y Windows (por qué va lento un equipo) | [04 · Procesos](docs/04-process-management.md) |
| Redactar instrucciones para usuarios no técnicos | [05 · Guía para el usuario](docs/05-end-user-guide-laptop-performance.md) |

## Destacado: una incidencia real, tratada como un ticket

Al probar la conexión, el `ping` del equipo Windows 1 al Windows 2 fallaba siempre (100 % de pérdida), pero en sentido contrario funcionaba.
Si la conexión funciona en un sentido, el cable, las direcciones y la red están bien, así que el problema tenía que estar en el equipo que no respondía.
En el **Firewall de Windows** del Windows 2 estaba desactivada la regla que permite responder al ping. La activé, volví a probar en los dos sentidos y lo documenté.
→ [Ticket completo](troubleshooting/TKT-001-ping-blocked-by-windows-firewall.md)

Todos los tickets: [troubleshooting/](troubleshooting/README.md)

## Entorno del laboratorio

```mermaid
flowchart LR
    subgraph HOST["PC con Windows 11 · VirtualBox"]
        NIC["Tarjeta de red física<br/>Realtek 2.5GbE"]
        U1["Ubuntu 1<br/>192.168.1.6"]
        U2["Ubuntu 2<br/>192.168.1.8"]
        W1["Windows 1<br/>192.168.1.9"]
        W2["Windows 2<br/>192.168.1.11"]
    end
    GW["Puerta de enlace 192.168.1.1"]
    DNS["DNS 8.8.8.8"]
    U1 & U2 & W1 & W2 --- NIC
    NIC --- GW --- DNS
```

| Componente | Detalle |
|---|---|
| Virtualización | Oracle VirtualBox sobre un PC con Windows 11 |
| Máquinas Linux | Ubuntu Desktop (GNOME) |
| Máquinas Windows | Windows 11 (compilación 10.0.26200) |
| Modo de red | Adaptador puente (comprobado en las capturas de Ubuntu), MAC distinta en cada máquina |
| Direcciones | IPv4 fija, máscara `/24`, puerta de enlace `192.168.1.1`, DNS `8.8.8.8` |

## Estructura del repositorio

```
small-office-it-lab/
├── README.md
├── docs/
│   ├── 01-network-design.md                    diseño de la red y presupuesto
│   ├── 02-user-account-lifecycle.md            cuentas de usuario
│   ├── 03-network-configuration.md             configuración de red
│   ├── 04-process-management.md                procesos
│   └── 05-end-user-guide-laptop-performance.md guía para el usuario
├── troubleshooting/                            tickets de incidencias
│   ├── README.md
│   ├── TKT-001-ping-blocked-by-windows-firewall.md
│   ├── TKT-002-new-localuser-parameter-errors.md
│   └── TKT-003-invalid-login-shell.md
└── assets/                                     capturas y diagramas
```

## Qué haría distinto

Revisando el laboratorio con mentalidad de soporte:

- **DHCP con reservas en vez de poner todas las IP a mano.** 18 direcciones escritas a mano son 18 ocasiones de equivocarse o de repetir una.
- **Aislar el laboratorio.** El modo puente metió las máquinas en la red real de mi casa. Una *Red interna* o una *Red NAT* de VirtualBox evitaría choques con dispositivos reales de `192.168.1.0/24`.
- **Que el plan y el laboratorio coincidan.** En el laboratorio usé `192.168.1.11` para Windows 2, una dirección que mi propio plan de IP reserva para el PC-02.
- **No escribir nunca contraseñas en la línea de comandos.** `ConvertTo-SecureString "…" -AsPlainText` deja la contraseña en el historial de PowerShell. `Read-Host -AsSecureString` lo evita.
- **Automatizar con scripts las tareas repetitivas.** Crear 15 cuentas a mano es lo que provoca errores (ver [TKT-003](troubleshooting/TKT-003-invalid-login-shell.md)).
- **Capturar el fallo, no solo el arreglo.** Del TKT-001 solo guardé capturas de las pruebas que salieron bien.

## Sobre mí

Soy Miguel Carrizo, estudiante de primero de ASIR, y busco mi primer trabajo en **Soporte IT / Help Desk**.
Más proyectos en mi [perfil de GitHub](https://github.com/miguelcarrizo) · [LinkedIn](https://www.linkedin.com/in/miguel-carrizo-it/)
