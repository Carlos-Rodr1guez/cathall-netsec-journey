# 2. Del mundo de redes a la seguridad en la nube

**Pregunta:** si en el futuro quiero crecer hacia seguridad en la nube, ¿es algo muy diferente a esta ruta?

**Respuesta corta: no.** Es el mismo camino con un piso más arriba.

## Por qué no es otra carrera

Una analogía de construcción: en seguridad de redes se aprende a poner **puertas, paredes y guardias** en un edificio propio (firewall, VPN, segmentación). En la nube el edificio es alquilado (AWS, Azure, Google Cloud), pero **sigue necesitando puertas, paredes y guardias**. La diferencia es que se configuran con software, no con un equipo en un rack.

| En redes | Su equivalente en la nube |
|---|---|
| VLAN y segmentación | VPC / VNet y subredes |
| Reglas de firewall, NAT | Security Groups, NACL, NAT Gateway |
| FortiGate o Palo Alto físico | Los **mismos fabricantes** en versión virtual (FortiGate-VM, Palo Alto VM-Series, Prisma Access) |
| VPN site-to-site | La VPN que une la oficina con la nube (nube híbrida) |
| Logs y SIEM | Los mismos conceptos con logs de la nube (CloudTrail, Microsoft Sentinel) |

Existe un puesto que demuestra esta continuidad: el **Cloud Network Security Engineer**. Las empresas que migran a la nube necesitan a alguien que entienda firewalls y VPN, y ese perfil viene de redes, no de programación.

## Lo que sí cambia

1. **La identidad es el nuevo perímetro.** En la nube casi nunca se entra por un puerto abierto, sino por una cuenta con demasiados permisos o una clave filtrada. Hay que aprender IAM: roles, mínimo privilegio y MFA. Es el cambio de mentalidad más importante.
2. **La infraestructura se escribe como código.** El firewall ya no se configura a mano: se define en un archivo con Terraform. Hace falta Python básico y Terraform.
3. **La responsabilidad es compartida.** El proveedor cuida el hardware y el cliente cuida su configuración. La mayoría de los incidentes en la nube son **configuraciones mal hechas**, no ataques sofisticados.

## Cómo encaja en la ruta

1. **Base de redes y firewalls:** Fortinet NSE 1 → CCNA → Fortinet NSE 4, con Security+ como opcional. Es la puerta de entrada (ofertas B y A). Detalle y motivo del orden en el [documento 5](05-plan-de-carrera.md).
2. **Nube básica:** AZ-900 y SC-900, o AWS Cloud Practitioner.
3. **Seguridad en la nube:** **SC-500** de Microsoft. Verificado: el AZ-500 se retiró el 31 de agosto de 2026 y el SC-500 (*Cloud and AI Security Engineer Associate*) es su reemplazo, ahora con temas de seguridad de IA. Del lado de AWS hay una certificación de seguridad especializada cuya versión vigente queda por confirmar.

> Saltarse la etapa de redes para ir directo a la nube es un error: sin entender qué es una subred o un NAT, en la nube solo se copian configuraciones sin saber qué protegen. La base de redes **no se tira**: es el cimiento del piso de arriba.
