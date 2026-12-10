# 7. Proyectos de portafolio

Cuarta parte de la **guía completa**.

**Por qué proyectos y no solo cursos:** un certificado dice "estudié esto". Un proyecto documentado dice "**sé hacerlo**, y así lo hice". Cada proyecto de esta lista responde a un requisito concreto de las ofertas A y B ([documento 4](04-resumen-de-requisitos.md)), así que en una entrevista se puede contestar con un ejemplo real.

## Resumen

| # | Proyecto | Requisito que cubre | Herramientas | Fase |
|---|---|---|---|---|
| **P1** | Red empresarial segmentada | Routing, switching, VLAN, DHCP, DNS, NAT, ACL | Packet Tracer | 1 |
| **P2** | Firewall perimetral con zonas | Seguridad perimetral, control de acceso, NGFW | pfSense/OPNsense + FortiGate-VM | 2 |
| **P3** | VPN site-to-site | VPN IPsec | Dos firewalls virtuales | 2 |
| **P4** | SOC casero | Logs, alertas de SIEM, diagnóstico de incidentes | Wazuh + Suricata | 3 |
| **P5** | Endurecimiento con antes y después | Hardening, gestión de vulnerabilidades | Metasploitable 2 + nmap | 3 |
| **P6** | Automatización (opcional) | Scripting, operación | Python | 3 |

## Estructura de cada proyecto en el repositorio

Cada uno va en `proyectos/P#-nombre/README.md`, con estas secciones:

1. **Objetivo:** qué problema resuelve, en una oración.
2. **Diagrama de red:** dibujo con zonas, IP y equipos.
3. **Decisiones y su porqué:** como en los labs.
4. **Configuración:** los pasos clave (sin contraseñas reales).
5. **Pruebas:** cómo se comprobó que funciona; lo que debe pasar y lo que debe bloquearse.
6. **Problemas y solución:** cada error encontrado y cómo se resolvió. **Esta sección es la que más valoran los entrevistadores.**
7. **Qué aprendí** y **resumen en inglés** (3 a 5 líneas).

---

## P1: Red empresarial segmentada

**Escenario:** una pequeña empresa con tres áreas (Administración, Ventas, Invitados) y un servidor.

**A construir:**
- Una VLAN por área y routing entre VLAN.
- DHCP para cada VLAN y un servidor DNS.
- NAT para la salida a internet.
- **ACL:** Invitados solo sale a internet; no puede llegar a Administración ni al servidor.
- Acceso de administración a los equipos solo por SSH (Telnet deshabilitado: lección del [Lab 3](../labs/03-wireshark-telnet-vs-ssh.md)).

**Prueba de éxito:** desde Invitados, el ping a Administración **falla** y la navegación **funciona**.

## P2: Firewall perimetral con zonas

**Escenario:** el mismo de P1, ahora protegido por un firewall con tres zonas: **WAN**, **LAN** y **DMZ** (donde va un servidor web).

**A construir:**
- Primero en **pfSense u OPNsense**, sin límites, para dominar los conceptos.
- Después replicado en **FortiGate-VM** con licencia de prueba permanente. Encaja justo en sus límites: **3 interfaces** (WAN, LAN, DMZ) y **3 políticas**:
  1. LAN → WAN: permitido (navegación).
  2. WAN → DMZ: solo HTTP/HTTPS al servidor web.
  3. LAN → DMZ: solo administración por SSH.
- Todo lo demás, bloqueado por defecto: **mínimo privilegio**.

**Prueba de éxito:** escanear con nmap desde la WAN y que solo aparezcan los puertos web. Comparar con el escaneo de Metasploitable del [Lab 1](../labs/01-reconocimiento-nmap.md): de 23 puertos abiertos a 2.

## P3: VPN site-to-site

**Escenario:** la empresa abre una sucursal y las dos oficinas tienen que comunicarse de forma cifrada por internet.

**A construir:**
- Dos firewalls virtuales (dos pfSense, o pfSense y FortiGate) con un túnel **IPsec** entre ellos.
- Políticas que permitan solo el tráfico necesario entre sedes.

**Prueba de éxito:**
- Ping de una sede a la otra por el túnel.
- Captura con **Wireshark** en el tramo "internet": solo se ve tráfico ESP cifrado, sin contenido legible. Es el mismo experimento que Telnet vs SSH, a escala de red.
- **Romper el túnel a propósito** (claves distintas en cada extremo) y documentar cómo se diagnosticó.

## P4: SOC casero

**Escenario:** detectar y analizar actividad sospechosa en el laboratorio.

**A construir:**
- **Wazuh** recibiendo logs de los equipos del lab y del firewall.
- **Suricata** como IDS observando el tráfico.
- Generar actividad desde Kali **dentro del laboratorio aislado** (por ejemplo, el escaneo con nmap) y ver qué alertas aparecen.

**Entregable clave:** un **informe de incidente** de una página: qué alerta saltó, qué se investigó, qué se concluyó y qué se recomienda. Es exactamente la tarea de la oferta B: "análisis de alertas del SIEM y diagnóstico de incidentes".

**Aviso de recursos:** Wazuh es la máquina más pesada del laboratorio. No encender todas las VM a la vez: solo las de cada prueba.

## P5: Endurecimiento con antes y después

**Escenario:** Metasploitable 2 es un servidor mal configurado. Se aplican las soluciones del [Lab 2](../labs/02-informe-de-hallazgos.md).

**A construir:**
- Antes de tocar nada: **snapshot** y escaneo con nmap como línea base.
- Aplicar las correcciones del informe: apagar Telnet, FTP y los servicios `r`; MySQL solo en `127.0.0.1`; firewall local que deje solo lo necesario.
- Escaneo final con nmap.

**Entregable clave:** tabla **antes / después** de puertos abiertos, con el porqué de cada cambio. Muestra el ciclo completo de un profesional: encontrar, informar y corregir.

## P6: Automatización (opcional)

Un script en Python que haga **una** de estas tareas:
- Leer el `access.log` del [Lab 5](../labs/05-reconocimiento-web-y-logs.md) y listar las IP con más pedidos y los User-Agent sospechosos.
- Comparar dos escaneos de nmap y avisar qué puertos nuevos aparecieron.

**Por qué:** la oferta C y el camino a la nube piden automatización. Empezar con algo pequeño y útil vale más que un tutorial largo.

---

## Reglas para todos los proyectos

- **Solo en el laboratorio propio y aislado.** Nunca contra redes o equipos ajenos.
- **Nada de contraseñas reales ni datos personales** en el repositorio.
- **Primero el porqué, después los pasos**, igual que en los labs.
- **Un proyecto terminado y bien documentado vale más que tres a medias.**
