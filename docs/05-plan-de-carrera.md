# 5. Línea de carrera y plan mes a mes

Segunda parte de la **guía completa**.

## La línea de carrera completa

| Etapa | Cuándo | Puesto | Qué se gana |
|---|---|---|---|
| **0. Formación + primer ingreso** | Meses 0 a 12 | Práctica profesional en ciberseguridad o redes; plan B: soporte N1/N2 o NOC | Experiencia formal, que cuenta legalmente (Ley 31396) |
| **1. Junior** | Año 1 a 2 | Puesto tipo **oferta B**: administración de firewalls, CyberSOC, NOC/SOC N1-N2 | Manos en Palo Alto/Fortinet reales, tickets, cambios, incidentes |
| **2. Ingeniero de seguridad de redes** | Año 2 a 4 | Puesto tipo **oferta A**, ya en **remoto** | Autonomía, diseño de segmentación y VPN, trabajo para clientes de otros países |
| **3. Seguridad en la nube** | Año 4 en adelante | Cloud Network Security Engineer | Lo mismo, en AWS/Azure: ver el [documento 2](02-camino-a-seguridad-en-la-nube.md) |
| **Techo de referencia** | Año 6+ | Senior tipo **oferta C** (NTT Data) | SIEM, IDS/IPS, marcos ISO 27001 y NIST, certificaciones avanzadas |

## Supuestos del plan

- Se empieza en **diciembre de 2026**, recién egresado.
- **10 a 15 horas semanales** de estudio, compatibles con una práctica o un trabajo.
- Presupuesto ajustado: **una sola certificación paga en el primer año**.
- Las fechas de examen son reales y verificadas (ver [temario y recursos](06-temario-y-recursos.md)).

## Cambio respecto de la ruta original

La ruta acordada en noviembre era *Fortinet FCF → Security+ → CCNA*. Al verificar para esta guía aparecieron dos cosas:

1. **Fortinet dejó de emitir la FCF el 15 de julio de 2026.** El programa pasó a 8 niveles (NSE 1 a NSE 8). El equivalente de entrada ahora es **NSE 1**.
2. **Las ofertas meta piden sobre todo redes y firewalls**, no seguridad general.

Por eso la recomendación pasa a ser **NSE 1 → CCNA → NSE 4 (FortiGate)**, con **Security+ como opcional** para quien apunte a SOC:

| Opción | Ventaja | Desventaja |
|---|---|---|
| **CCNA primero (recomendada)** | Cubre la mayoría de requisitos de las ofertas A y B; USD 300 | Más técnica y larga de estudiar |
| Security+ primero | Es el filtro de RR. HH. más común en puestos de seguridad general | Cuesta más (alrededor de USD 439, precio no confirmado por CompTIA) y cubre poco de routing, switching y VLAN |

## Fase 0: arranque inmediato (diciembre de 2026, 2 semanas)

**Por qué primero:** el plazo para prácticas profesionales corre desde el egreso. Postular no puede esperar a "estar listo".

- [ ] CV de una página y perfil de LinkedIn ([documento 8](08-cv-y-postulacion.md)).
- [ ] Este repositorio público o enlazado en el CV como portafolio.
- [ ] Primera tanda de postulaciones a prácticas profesionales.
- [ ] Rutina fija: revisar portales **2 a 3 veces por semana**.
- [ ] Inscribirse al curso gratuito de **NSE 1** de Fortinet.
- [ ] Terminar el [Lab 5](../labs/05-reconocimiento-web-y-logs.md) (está a medio camino).

## Fase 1: fundamentos de red, CCNA (enero a mayo de 2027)

**Por qué:** es el hueco más grande y la base de todo lo demás. Sin routing, VLAN y NAT, un firewall es una caja negra.

| Mes | Contenido | Práctica |
|---|---|---|
| **Enero** | Modelo OSI y TCP/IP, cableado, Ethernet, direccionamiento IPv4 y **subnetting** | Packet Tracer: primera red con 2 switches y 1 router |
| **Febrero** | Switching, **VLAN**, trunks, STP, EtherChannel | Packet Tracer: red con 3 VLAN |
| **Marzo** | Routing estático, **OSPF**, routing entre VLAN, IPv6 básico | Proyecto **P1** (red empresarial) |
| **Abril** | **DHCP, DNS, NAT**, NTP, SSH, **ACL**, seguridad de capa 2 | P1 completo: con ACL y NAT |
| **Mayo** | Wireless, automatización básica, IA en operaciones de red (tema nuevo de la v2.0); repaso y exámenes de práctica | **Examen CCNA v2.0** a fines de mayo o en junio |

**Nota:** la CCNA v1.1 solo se puede rendir hasta el **2 de febrero de 2027**; no da el tiempo. Se estudia directamente para la **v2.0**, que se rinde desde el **3 de febrero de 2027**. Los fundamentos son los mismos; antes de rendir hay que revisar el temario oficial de la v2.0.

## Fase 2: firewalls y VPN (junio a agosto de 2027)

**Por qué:** es el corazón de las ofertas A y B: Palo Alto y Fortinet con nombre propio.

| Mes | Contenido | Práctica |
|---|---|---|
| **Junio** | Firewalls con estado, zonas, políticas, NAT en el firewall | Proyecto **P2** con pfSense u OPNsense |
| **Julio** | Curso gratuito de **NSE 4 FortiOS Administrator**; FortiGate-VM con licencia de prueba permanente | P2 replicado en FortiGate |
| **Agosto** | **VPN IPsec** site-to-site y de acceso remoto; Palo Alto (formación del fabricante, Cybersecurity Apprentice como opcional) | Proyecto **P3** (VPN entre dos sitios) |

## Fase 3: monitoreo y defensa (septiembre a noviembre de 2027)

**Por qué:** la oferta B pide logs, SIEM e incidentes, y es lo que convierte a un administrador en alguien de **seguridad**.

| Mes | Contenido | Práctica |
|---|---|---|
| **Septiembre** | Linux para administradores (OverTheWire Bandit), logs del sistema | Proyecto **P5** (endurecer Metasploitable, antes y después) |
| **Octubre** | SIEM e IDS: Wazuh y Suricata; ruta SOC Level 1 de TryHackMe | Proyecto **P4** (SOC casero) |
| **Noviembre** | Python básico para automatizar; repaso general | Proyecto **P6** (opcional) |

**Si en este punto se apunta a SOC:** sumar **Security+ V8 (SY0-801)** entre septiembre y diciembre.

## Fase 4: cierre del primer año (diciembre de 2027)

- [ ] Portafolio con los proyectos P1 a P5 documentados en este repositorio.
- [ ] CV actualizado con CCNA, práctica profesional y proyectos.
- [ ] **Examen NSE 4** si el presupuesto lo permite.
- [ ] Postular a puestos junior como la **oferta B**.

## Hábitos de todo el año

| Hábito | Frecuencia | Por qué |
|---|---|---|
| Revisar portales y postular | 2 a 3 veces por semana | Las ofertas duran pocos días |
| Inglés técnico | 3 horas por semana | Es la llave del trabajo remoto internacional |
| Documentar en el repositorio | Cada proyecto y cada problema resuelto | Es la evidencia que diferencia el CV |
| TryHackMe o un reto práctico | 1 por semana | Mantiene la práctica viva entre proyectos |

## Indicadores para saber si se va bien

| Al mes | Debería haber |
|---|---|
| 1 | CV listo, 10 o más postulaciones, NSE 1 en curso |
| 3 | Subnetting resuelto sin calculadora; P1 empezado |
| 6 | CCNA aprobada o con fecha; práctica o primer trabajo conseguido |
| 9 | P2 y P3 documentados; FortiGate configurado con las propias manos |
| 12 | Cinco proyectos en el portafolio y postulaciones a puestos junior |

Si a los 6 meses no hay práctica ni trabajo, no se cambia de plan: se revisa el CV, se amplía la búsqueda a soporte y NOC, y se pide opinión del CV a alguien del rubro.
