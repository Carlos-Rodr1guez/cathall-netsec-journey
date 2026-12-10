# 6. Temario y recursos

Tercera parte de la **guía completa**: qué estudiar en cada área y con qué, priorizando recursos gratuitos.

> Datos verificados el 10 de diciembre de 2026 en las páginas oficiales de cada fabricante, salvo donde se indica.

## Certificaciones: estado actual

| Certificación | Estado verificado | Precio | Papel en la ruta |
|---|---|---|---|
| **Fortinet NSE 1** | Desde el 15 de julio de 2026 Fortinet usa 8 niveles (NSE 1 a NSE 8). La FCF y las demás (FCA, FCP, FCSS, FCX) **ya no se emiten**; las existentes valen hasta su vencimiento | Cursos a ritmo propio gratuitos; costo del examen no publicado | Primer paso (curso gratuito) |
| **Cisco CCNA** | La v1.1 se rinde hasta el **2 de febrero de 2027**; la **v2.0** se rinde desde el **3 de febrero de 2027**. Mismo código: 200-301 | **USD 300** (oficial) | La certificación central del primer año |
| **Fortinet NSE 4** (*FortiOS Administrator*) | Valida configurar, operar y administrar equipos FortiGate. Examen supervisado | No publicado; Fortinet ajustó tarifas de exámenes avanzados desde septiembre de 2026 | Firewall de marca que piden las ofertas A y B |
| **CompTIA Security+** | La **V8 (SY0-801)** salió el **17 de noviembre de 2026**. La V7 (SY0-701) se retira el 11 de junio de 2027 en inglés y el 13 de agosto de 2027 en español | Alrededor de **USD 439** (dato de terceros, no confirmado por CompTIA) | Opcional, para puestos SOC |
| **Palo Alto Cybersecurity Apprentice / Practitioner** | Certificaciones de nivel fundamental de Palo Alto Networks | No publicado en su web | Opcional, para sumar la otra marca que piden las ofertas |
| **AZ-900, SC-900 → SC-500** | La AZ-500 se retiró el 31 de agosto de 2026; la reemplaza la SC-500 | Variable | Etapa de nube, después del primer empleo |

**Regla:** antes de pagar cualquier examen, confirmar precio y versión en la página oficial del día. Este campo cambia seguido: en 2026 cambiaron Fortinet, Microsoft y CompTIA.

## Área 1: fundamentos de red (prioridad máxima)

**Temas:** modelo OSI y TCP/IP · Ethernet y cableado · direccionamiento IPv4 e IPv6 · **subnetting** · switching y **VLAN** · STP · routing estático y **OSPF** · **DHCP, DNS, NAT** · **ACL** · SSH · seguridad de capa 2 · wireless · automatización básica.

| Recurso | Tipo | Costo |
|---|---|---|
| **Jeremy's IT Lab**: curso CCNA completo en YouTube, día por día, con labs de Packet Tracer y flashcards | Video | Gratis |
| **Cisco Packet Tracer**: simulador de redes de Cisco; se obtiene inscribiéndose al curso gratuito *Introduction to Packet Tracer* en Networking Academy | Simulador | Gratis |
| **Cisco Networking Academy**: cursos introductorios de redes y ciberseguridad | Curso | Gratis |
| Practical Networking: subnetting | Artículos y ejercicios | Gratis |
| Exámenes de práctica (por ejemplo Boson ExSim) | Simulacro | Pago, solo al final |

**Ojo:** gran parte del material gratuito está hecho para la v1.1. Sirve para los fundamentos; para los temas nuevos de la v2.0 (incluido un dominio sobre IA y operaciones de red), usar el temario oficial de Cisco.

## Área 2: firewalls y VPN

**Temas:** firewall con estado vs sin estado · zonas y políticas · NAT en el firewall · inspección de aplicaciones (NGFW) · IPS · **VPN IPsec** (fases, propuestas, túneles site-to-site) · VPN de acceso remoto · alta disponibilidad (concepto) · registros del firewall.

| Recurso | Tipo | Costo |
|---|---|---|
| **Fortinet Training Institute**: cursos a ritmo propio de NSE 1 y NSE 4 | Curso oficial | Gratis (los laboratorios guiados son pagos) |
| **FortiGate-VM con licencia de prueba permanente** | Laboratorio | Gratis. No vence, pero está limitada a 1 CPU, 2 GB de RAM, cifrado bajo y **un máximo de 3 interfaces, 3 políticas y 3 rutas**; una sola copia por cuenta de FortiCare |
| **pfSense u OPNsense** | Firewall de código abierto | Gratis, sin esos límites: ideal para practicar conceptos |
| **Palo Alto Networks**: formación digital en learn.paloaltonetworks.com | Curso oficial | Revisar: la web ofrece una prueba gratuita de suscripción |

## Área 3: monitoreo, SIEM y defensa

**Temas:** logs de sistema y de red · formato y análisis de logs · SIEM: qué hace y cómo alerta · IDS/IPS · triage de alertas · respuesta a incidentes · MITRE ATT&CK (concepto).

| Recurso | Tipo | Costo |
|---|---|---|
| **Wazuh** | SIEM de código abierto, fácil de instalar en un laboratorio | Gratis |
| **Suricata** | IDS de código abierto | Gratis |
| **TryHackMe, ruta SOC Level 1** | Laboratorios guiados | Parte gratis |
| CyberDefenders / Blue Team Labs Online | Retos defensivos | Parte gratis |

## Área 4: seguridad general (si se apunta a SOC)

**Temas:** tríada CIA · amenazas y vulnerabilidades · criptografía básica · identidad y acceso · gestión de riesgos · marcos y cumplimiento (ISO 27001, NIST).

| Recurso | Tipo | Costo |
|---|---|---|
| **Professor Messer**: curso completo de Security+ en video. Verificado para la SY0-701; no se encontró aún uno para la SY0-801 | Video | Gratis |
| Objetivos oficiales del examen (CompTIA) | Temario | Gratis |

## Área 5: Linux y scripting

| Recurso | Para qué | Costo |
|---|---|---|
| **OverTheWire: Bandit** | Terminal Linux, permisos, SSH | Gratis |
| WSL2 con Ubuntu (ya instalado) | Práctica diaria de terminal | Gratis |
| Python básico (cualquier curso introductorio) | Automatizar tareas y analizar logs | Gratis |

## Área 6: inglés técnico

**Por qué no es opcional:** la documentación de los fabricantes, los exámenes y las ofertas remotas internacionales están en inglés. Las ofertas mejor pagadas piden B2 a C1.

- Estudiar la CCNA y los cursos de Fortinet **directamente en inglés**: es práctica de lectura técnica gratis.
- Escribir en inglés el resumen de cada proyecto del portafolio.
- Practicar entrevistas técnicas en voz alta, en inglés.
