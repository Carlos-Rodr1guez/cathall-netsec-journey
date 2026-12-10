# 1. Ofertas remotas de seguridad de redes

> Investigado el 10 de diciembre de 2026. Cada oferta se abrió y se revisó una por una; las cerradas o con enlace roto se descartaron.

## Hallazgo principal: casi ninguna oferta junta las tres cosas

Prácticamente no hay ofertas que sean al mismo tiempo **junior + 100% remotas + abiertas a Perú**. Hay dos razones:

1. **Seguridad de redes implica tocar el firewall de una empresa.** Un error puede dejar sin internet a toda la organización, así que las empresas casi nunca le dan ese acceso en remoto a alguien que recién empieza.
2. **"Remoto LATAM" no significa "cualquier país de LATAM".** Muchas ofertas exigen residir en un país concreto (Colombia, México, Brasil) por temas de contrato, impuestos y permiso de trabajo, además de compartir zona horaria.

**Conclusión:** el trabajo remoto llega *después* de 1 o 2 años de experiencia. Se entra por un puesto junior (presencial, híbrido o de SOC) y desde ahí se salta al remoto.

## Ofertas vigentes analizadas

| # | Puesto / Empresa | Modalidad y país | Nivel | Requisitos técnicos |
|---|---|---|---|---|
| **A** | [Ingeniero de Infraestructura y Seguridad, Zemsania](https://freehire.me/jobs/ingeniero-de-infraestructura-y-seguridad-remoto-zemsania-4kcq77io) | **100% remoto** con visitas puntuales; exige residir en **Colombia** (Bogotá) | 2 a 4 años | TCP/IP, routing, switching, VLAN, NAT, DNS, DHCP, VPN site-to-site, firewalls de nueva generación (Fortinet, Palo Alto, Cisco, Check Point), seguridad perimetral, segmentación, control de acceso, lectura de diagramas, documentación técnica. Título en Sistemas, Telecomunicaciones o Electrónica |
| **B** | [Ingeniero(a) Residente de Ciberseguridad CyberSOC, Joltech Perú](https://freehire.me/jobs/ingeniero-a-residente-de-ciberseguridad-cybersoc-joltech-peru-en6tpsta) | Lima, cliente del sector minero ("residente" suele ser presencial). Publicada el 2 dic 2026 | **Junior** | Administración de firewalls Palo Alto y Fortinet, seguridad perimetral, TCP/IP, VPN, análisis de logs, alertas de SIEM, gestión de cambios, tickets y SLA, coordinación con SOC y soporte del fabricante. Bachiller en Sistemas, Informática o Telecomunicaciones |
| **C** | [Senior Network Security Engineer (Check Point), NTT Data](https://freehire.me/jobs/senior-network-security-engineer-check-point-remote-ntt-data-europe-latam-lcyrthch) | Remoto desde Mexicali, México | Senior, más de 6 años | Firewalls, VPN, IDS/IPS, SIEM, análisis de logs, protección de endpoints, pentesting, gestión de vulnerabilidades, ISO 27001, NIST, DevSecOps. CISSP, CEH o CISM deseables |
| **D** | Senior Security Engineer, Internet Scanning & Detection, SecurityScorecard ([listado](https://www.infosecjobboard.com/remote-cybersecurity-jobs-in-latin-america)) | Remoto Canadá/LATAM. USD 70,000 a 86,000 al año | Senior, en inglés | Escaneo de internet y detección |
| **E** | Information Security Analyst Junior, Capgemini ([listado](https://www.remoterocketship.com/country/latin-america/jobs/junior-security-analyst/)) | Remoto Brasil/México | Junior | Analista de seguridad: la puerta de entrada estilo SOC |

## Ofertas descartadas

| Oferta | Motivo |
|---|---|
| Launchpad Technologies, Network Engineer LATAM | Ya no está publicada |
| Atmosera, Information Security Analyst LATAM | Enlace roto (404) |
| Jobgether, Security Analyst LATAM/NAMER | Enlace roto (404) |
| Werben HR, Sr Security Engineer LATAM | Tiene 6 meses y es de seguridad de aplicaciones, no de redes |
| Indra, Ingeniero de Redes y Seguridad (Palo Alto) | Presencial en Madrid |

## Decisión

- **Meta: oferta A (Zemsania).** Es exactamente el perfil buscado: seguridad de redes, 100% remoto y alcanzable en 1 o 2 años. Lo que pide (firewalls de nueva generación más fundamentos de redes) se repite en casi todo el mercado: prepararse para esta oferta prepara para el 80% de las demás.
- **Primer escalón: oferta B (Joltech).** Es junior, está en Perú y pide los mismos firewalls (Palo Alto y Fortinet).
- **Referencia de techo: oferta C (NTT Data).** Muestra adónde lleva el camino con más de 6 años: SIEM, IDS/IPS, marcos ISO 27001 y NIST, y certificaciones como CISSP.

## Lo que se repite en todas las ofertas

Estos son los requisitos que aparecen una y otra vez, y por lo tanto los que más conviene dominar:

- **Fundamentos de redes:** TCP/IP, routing, switching, VLAN, NAT, DNS, DHCP.
- **VPN:** site-to-site e IPsec/SSL.
- **Firewalls de nueva generación:** Fortinet y Palo Alto sobre todo; Check Point y Cisco como complemento.
- **Monitoreo:** lectura de logs y alertas de SIEM.
- **Habilidades de trabajo:** documentación técnica, diagramas de red, tickets y SLA, gestión de cambios.
- **Inglés:** obligatorio en las ofertas internacionales mejor pagadas (nivel B2 a C1).
