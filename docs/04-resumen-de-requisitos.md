# 4. Resumen de requisitos y brechas

Primera parte de la **guía completa**. Antes de planificar hay que saber dos cosas: **qué pide exactamente** el puesto meta y **qué tan lejos** se está hoy.

## Las dos ofertas de referencia

| | Primer escalón: **oferta B** | Meta: **oferta A** |
|---|---|---|
| Puesto | Ingeniero(a) Residente de Ciberseguridad, CyberSOC | Ingeniero de Infraestructura y Seguridad |
| Empresa | Joltech Perú (cliente minero) | Zemsania |
| Modalidad | Lima, probablemente presencial | 100% remoto, con residencia en Colombia |
| Experiencia | Junior, "experiencia demostrable" | 2 a 4 años |
| Formación | Bachiller en Sistemas, Informática o Telecomunicaciones | Título en Sistemas, Telecomunicaciones o Electrónica |

Detalle completo en el [documento 1](01-ofertas-remotas.md).

## Todo lo que piden, agrupado

| Área | Requisito | B | A | Nivel actual | Cómo se cubre |
|---|---|:-:|:-:|---|---|
| **Fundamentos de red** | TCP/IP | ✅ | ✅ | 🟡 Básico (visto en el [Lab 3](../labs/03-wireshark-telnet-vs-ssh.md)) | CCNA |
| | Routing y switching | | ✅ | 🔴 Sin práctica | CCNA + Packet Tracer |
| | VLAN y segmentación | | ✅ | 🔴 Sin práctica | CCNA + proyecto P1 |
| | NAT, DNS, DHCP | | ✅ | 🟡 NAT entendido (Lab 4); DNS y DHCP solo teoría | CCNA + proyecto P1 |
| | Lectura de diagramas de red | | ✅ | 🟡 Topología del lab propio | Diagramar cada proyecto |
| **VPN** | IPsec site-to-site, acceso remoto | ✅ | ✅ | 🔴 Sin práctica | Proyecto P3 |
| **Firewalls** | Palo Alto | ✅ | ✅ | 🔴 | Formación gratuita del fabricante |
| | Fortinet (FortiGate) | ✅ | ✅ | 🔴 | NSE 4 + FortiGate-VM de prueba (proyecto P2) |
| | Cisco / Check Point | | ✅ | 🔴 | Conceptos de CCNA; Check Point como complemento |
| | Seguridad perimetral y control de acceso | ✅ | ✅ | 🟡 Concepto de superficie de ataque (Lab 1) | Proyectos P2 y P5 |
| **Monitoreo** | Análisis de logs | ✅ | | 🟡 Lab 5 en curso | Terminar el Lab 5 + proyecto P4 |
| | Alertas de SIEM | ✅ | | 🔴 | Proyecto P4 (Wazuh) + TryHackMe SOC Level 1 |
| | Diagnóstico de incidentes | ✅ | | 🟡 Respuesta a incidentes vista en el Lab 2 | Proyecto P4 |
| **Operación** | Troubleshooting | ✅ | ✅ | 🟡 Arreglo del servicio de VMware, IP del lab | Documentar cada problema de los proyectos |
| | Gestión de cambios, tickets y SLA | ✅ | | 🔴 | Práctica profesional o soporte N1 |
| | Documentación técnica | | ✅ | 🟢 Este repositorio | Seguir documentando |
| | Coordinación con SOC y fabricantes | ✅ | | 🔴 | Experiencia laboral |
| **Transversal** | Inglés técnico | | ✅* | ❓ Sin evaluar | Estudio semanal constante |

\* Las ofertas remotas internacionales mejor pagadas piden inglés B2 a C1 aunque la oferta A no lo mencione.

**Leyenda:** 🟢 cubierto · 🟡 base inicial · 🔴 por aprender · ❓ sin evaluar

## Lectura honesta de la brecha

- **Lo que ya se tiene:** laboratorio propio funcionando, nociones reales de capas de red, puertos, cifrado y logs, y la costumbre de **documentar**. Eso último es raro en un egresado y es exactamente lo que pide la oferta A.
- **El hueco principal son los fundamentos de red prácticos:** routing, switching, VLAN, DHCP y DNS configurados con las propias manos. Es la base de todo lo demás, por eso la guía empieza por ahí.
- **El segundo hueco son los firewalls de marca y la VPN:** se cubren con la formación gratuita de los fabricantes y con laboratorios.
- **Lo que solo da la experiencia:** tickets, SLA, gestión de cambios y coordinación con equipos. No se aprende en casa: por eso la práctica profesional es prioridad desde el primer día.

## Lo que se repite en casi todo el mercado

Si se ordena por frecuencia lo que piden estas ofertas y las demás revisadas, el orden de estudio sale solo:

1. **Fundamentos de red** (aparecen en todas).
2. **Firewalls de nueva generación**, con Fortinet y Palo Alto a la cabeza.
3. **VPN.**
4. **Logs y SIEM.**
5. **Documentación y troubleshooting.**

La [línea de carrera y el plan mes a mes](05-plan-de-carrera.md) siguen exactamente ese orden.
