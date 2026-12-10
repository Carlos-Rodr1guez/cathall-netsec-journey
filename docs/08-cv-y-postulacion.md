# 8. CV, LinkedIn y estrategia de postulación

Quinta y última parte de la **guía completa**.

**Por qué importa tanto:** un reclutador dedica pocos segundos a cada CV, y muchas empresas filtran primero con software (ATS) que busca palabras clave. Un CV que no usa las palabras de la oferta no llega a un humano, por bueno que sea el candidato.

## El CV

**Formato:** una página, PDF, diseño simple de una columna (los ATS leen mal las tablas y las columnas dobles), sin foto salvo que la oferta la pida.

**Estructura:**

1. **Encabezado:** nombre, ciudad, correo, LinkedIn y **enlace a GitHub** (este repositorio).
2. **Perfil (3 líneas):** qué se es, qué se busca y la evidencia. Ejemplo:
   > Egresado de [carrera] orientado a seguridad de redes. Laboratorio propio con Kali Linux y servidores vulnerables: reconocimiento con nmap, análisis de tráfico con Wireshark e informes de hallazgos con CVE y CVSS. Busco práctica profesional en ciberseguridad o redes.
3. **Habilidades técnicas**, con las palabras exactas de las ofertas: TCP/IP, VLAN, NAT, DHCP, DNS, VPN IPsec, FortiGate, Palo Alto, pfSense, nmap, Wireshark, Wazuh, Linux, Python.
4. **Proyectos y laboratorios:** la sección más fuerte mientras no haya experiencia laboral. Formato **verbo + herramienta + resultado**:
   - *Monté un laboratorio aislado con VMware, Kali y Metasploitable 2, con redes NAT y Host-only separadas.*
   - *Identifiqué 23 servicios expuestos con nmap y redacté un informe de hallazgos con CVE, CVSS y soluciones priorizadas.*
   - *Demostré con Wireshark la captura de credenciales en Telnet frente al cifrado de SSH.*
   - Y cada proyecto P1 a P5 a medida que se termine ([documento 7](07-proyectos-de-portafolio.md)).
5. **Certificaciones:** las obtenidas y las en curso, con fecha estimada ("CCNA, en preparación, examen previsto en junio de 2027").
6. **Formación.**
7. **Idiomas:** con nivel honesto.

**Adaptar el CV a cada oferta:** copiar las palabras clave de la oferta y comprobar que aparezcan, **solo si son verdad**. Nunca poner una herramienta que no se usó: en la entrevista técnica se nota en un minuto.

## LinkedIn

- **Titular:** no "Egresado en búsqueda de oportunidades", sino algo concreto: *Seguridad de redes | TCP/IP · Firewalls · Wireshark | Laboratorio propio documentado en GitHub*.
- **Acerca de:** el perfil del CV, un poco más largo.
- **Destacados:** enlace al repositorio y a los mejores labs.
- **Publicar** cada proyecto terminado: una publicación corta con el diagrama y lo aprendido. Hace que reclutadores y gente del rubro vean la evolución.
- **Configurar** "Open to work" con los puestos: practicante de ciberseguridad, analista SOC, NOC, soporte de redes.

## Dónde y cómo postular

| Canal | Para qué |
|---|---|
| practicas.pe, convocatoriasdetrabajo.com, bolsa de la universidad | Prácticas profesionales, privadas y del Estado |
| Bumeran, Computrabajo, Indeed, LinkedIn | Prácticas y puestos de entrada |
| Páginas de empleo de integradores, telecom y consultoras | Muchas vacantes de redes y seguridad se publican solo ahí |
| Contacto directo en LinkedIn | Mensaje breve a gente del área de seguridad o redes de empresas objetivo, pidiendo consejo, no trabajo |

**Rutina semanal:**
- 2 a 3 revisiones de portales por semana; postular el mismo día.
- Registrar cada postulación en una hoja: empresa, puesto, fecha, enlace, estado.
- Seguimiento amable a los 7 a 10 días si hubo contacto.

**Señales de alerta (no postular o desconfiar):**
- Pago simbólico o inexistente (apareció una "práctica remota" a S/ 1.00 al mes).
- Piden dinero para "capacitación" o para "reservar el puesto".
- Remoto, sin experiencia, sueldo alto y sin entrevista técnica.

## La entrevista técnica

Preguntas típicas para puestos de entrada en redes y seguridad, con dónde está la respuesta en este repositorio:

| Pregunta | Dónde se practicó |
|---|---|
| ¿Qué capas tiene el modelo OSI o TCP/IP? ¿En cuál trabaja un switch, un router, un firewall? | [Lab 3](../labs/03-wireshark-telnet-vs-ssh.md), CCNA |
| ¿Diferencia entre TCP y UDP? | CCNA |
| Calcular una subred `/26` | CCNA (subnetting) |
| ¿Qué es y para qué sirve NAT? | [Lab 4](../labs/04-cuestionario.md) |
| ¿Qué es una VLAN y por qué segmentar? | Proyecto P1 |
| ¿Qué hace un firewall con estado? ¿Qué es una zona? | Proyecto P2 |
| ¿Cómo funciona una VPN IPsec? ¿Qué revisarías si el túnel no levanta? | Proyecto P3 |
| ¿Por qué Telnet es inseguro? | [Lab 3](../labs/03-wireshark-telnet-vs-ssh.md) |
| ¿Qué es la tríada CIA? ¿Qué es un CVE y un CVSS? | [Lab 2](../labs/02-informe-de-hallazgos.md) |
| ¿Qué hace un SIEM? Cuéntame una alerta que hayas analizado | Proyecto P4 |
| Cuéntame un problema técnico que resolviste | [Lab 0](../labs/00-montaje-del-laboratorio.md): el servicio de VMware deshabilitado |

**Cómo responder:** concepto en una oración, después el ejemplo propio: *"Una VLAN separa una red física en varias lógicas. En mi proyecto P1 separé Invitados de Administración y lo comprobé con un ping que falla."* Un ejemplo propio vale más que una definición de libro.

**Si no se sabe algo:** decirlo y explicar cómo se averiguaría. Es exactamente el método del [Lab 2](../labs/02-informe-de-hallazgos.md), y en seguridad es una respuesta muy bien vista.

## Recordatorio legal (Perú)

- Las prácticas profesionales **cuentan como experiencia laboral** (Ley 31396).
- En el sector público solo se pueden hacer **dentro de los 12 meses siguientes al egreso** (DL 1401).
- Detalle completo en el [documento 3](03-como-ganar-experiencia.md).
