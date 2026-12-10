# 3. Cómo ganar experiencia siendo egresado

**Pregunta:** soy egresado reciente, mis conocimientos son básicos y necesito experiencia. ¿Cómo llego a un puesto así si todavía no tengo el nivel?

**Idea clave:** nadie espera que un egresado ya sepa hacer el trabajo de un ingeniero de seguridad de redes. Las ofertas que piden 2 a 6 años son la **meta**, no la puerta de entrada. Lo que hace falta es el **primer escalón**: un lugar donde te paguen por aprender.

## 1. Prácticas profesionales: la puerta legal para egresados

En Perú existe una figura pensada para esta situación. La empresa no exige experiencia porque el convenio es formativo, y lo que se haga ahí **cuenta como experiencia laboral**.

Marco legal verificado:

| Norma | Qué establece |
|---|---|
| **Ley 31396** (vigente desde el 19 de enero de 2022) | Reconoce como **experiencia laboral** las prácticas preprofesionales y profesionales, en instituciones públicas y privadas |
| **DL 1401** (sector público) | Las prácticas profesionales solo pueden hacerse **dentro de los 12 meses siguientes al egreso**. Vencido ese plazo, el convenio caduca |
| **Ley 28518** (sector privado) | Convenio de hasta 12 meses; subvención mínima de una remuneración mínima vital (proporcional si la jornada es menor); máximo 8 horas diarias y 48 semanales para egresados |

> ⚠️ **El reloj corre desde el egreso.** Es el recurso más valioso del momento y no se recupera: es la prioridad número uno.

### Dónde buscar

- **Empresa privada:** consultoras (PwC publicó una [práctica de ciberseguridad](https://www.bumeran.com.pe/empleos/practicante-de-ciberseguridad-pwc-1118425256.html) que pedía OSI/TCP-IP, VLAN, firewalls, VPN y SIEM), energía y logística ([Red de Energía del Perú](https://conecto.utec.edu.pe/trabajar-en-red-de-energia-del-peru/trabajos/joven-profesional-de-ciberseguridad/891280) ofreció S/ 1,700 en modalidad híbrida) y telecomunicaciones (Movistar publicó prácticas de proyectos de red).
- **Estado:** oficinas de informática de ministerios y entidades como SUNARP (por ejemplo, el [Ministerio de Cultura](https://www.practicas.pe/oferta-convocatoria-001-practicante-oficina-informatica-telecomunicaciones-ministerio-cultura-lima-60941.html)). Salen seguido y hay menos competencia.
- **Portales:**
  - [practicas.pe](https://www.practicas.pe/profesionales.php)
  - [convocatoriasdetrabajo.com](https://www.convocatoriasdetrabajo.com/convocatorias-practicas-profesionales-preprofesionales-vigentes.php)
  - [Indeed, últimos 3 días](https://pe.indeed.com/ciberseguridad-practicas-jobs?fromage=3)
  - [Bumeran, seguridad informática](https://www.bumeran.com.pe/empleos-area-tecnologia-sistemas-y-telecomunicaciones-subarea-seguridad-informatica.html)
  - [LinkedIn, ciberseguridad en Perú](https://pe.linkedin.com/jobs/ciberseguridad-empleos)
  - La bolsa de trabajo de la universidad

**Estrategia:** casi todas las ofertas puntuales revisadas ya estaban vencidas. Duran pocos días. No hay que esperar "la oferta perfecta": hay que **revisar dos o tres veces por semana y postular rápido**.

## 2. Puestos de entrada que no dicen "seguridad"

Casi todos los ingenieros de seguridad de redes empezaron cuidando redes, no defendiéndolas. En estos puestos se tocan equipos reales, se aprende cómo falla una red y se ven alertas de verdad.

| Puesto | Qué se hace | Por qué sirve |
|---|---|---|
| **Soporte técnico N1/N2** | Resolver problemas de usuarios y de red | El más fácil de conseguir. Hubo uno de soporte N2 en ciberseguridad e infraestructura que pagaba S/ 2,000 a 4,000 |
| **Operador NOC** | Monitorear que la red funcione | Es el pariente directo de la seguridad de redes |
| **Analista SOC N1** | Revisar alertas de seguridad y escalar | La entrada clásica a ciberseguridad |

El orden es: **Soporte o NOC → SOC o seguridad de redes → remoto.** Por ejemplo, Entel pedía 2 a 4 años de experiencia en SOC, NOC o monitoreo: ese es el segundo escalón, no el primero.

## 3. ¿Remoto desde el primer día?

Es lo más difícil de conseguir al principio, por las razones del [documento 1](01-ofertas-remotas.md).

**Cuidado con las trampas:** apareció una "práctica remota de ciberseguridad, sin experiencia" que pagaba **S/ 1.00 al mes**. Si una oferta remota para junior parece demasiado fácil, hay que desconfiar.

Lo remoto realista al comienzo es **estudiar y construir portafolio desde casa**.

## 4. La experiencia que uno mismo construye

Un reclutador ve cien CV de egresados que dicen "conocimientos en redes". Quien muestra **evidencia** deja de ser uno más.

- **Laboratorio propio documentado:** escaneos con nmap a máquinas vulnerables de práctica, informes de servicios inseguros (Telnet, FTP, bases de datos expuestas) y capturas de Wireshark comparando protocolos inseguros con seguros. Pulido y publicado en GitHub o LinkedIn, explicando qué se encontró y cómo se defendería. Los primeros ya están en la carpeta [labs](../labs/README.md).
- **Laboratorio de firewall:** un firewall gratuito como pfSense u OPNsense, con segmentación, VPN y reglas, todo documentado. Es exactamente lo que pide la oferta meta.
- **Formación gratuita:** cursos de Fortinet NSE 1 (reemplazo de la FCF desde julio de 2026) y Cisco Networking Academy (en Perú hay un curso de *Fundamentos de Redes y Ciberseguridad* con Pronabec).
- **Voluntariado:** ayudar a una ONG o a un negocio pequeño a ordenar su red y su WiFi, **siempre con autorización por escrito**. Cuenta como experiencia en el CV.

## Plan recomendado para los próximos 12 meses

Trabajar dos frentes a la vez:

1. **Postular sin parar** a prácticas profesionales de ciberseguridad o redes, con soporte y NOC como plan B.
2. **Estudiar nivel CCNA y armar el laboratorio de firewall**, documentándolo todo.

Con 12 a 18 meses de práctica más un portafolio, el siguiente paso son puestos como la **oferta B**; con eso encima, la **oferta A (remoto)**. Es un camino, no un salto.
