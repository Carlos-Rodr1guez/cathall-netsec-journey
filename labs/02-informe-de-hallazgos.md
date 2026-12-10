# Lab 2: Informe de hallazgos

**Fecha:** 26 de noviembre de 2026
**Objetivo:** convertir el resultado del escaneo en lo que entrega un profesional: un **informe** que le permita a otra persona decidir qué arreglar primero.

**Por qué importa la precisión:** quien lee un informe toma decisiones con él. Si se exagera un riesgo, se gasta dinero donde no hace falta; si se subestima, queda una puerta abierta.

## Método para investigar un servicio desconocido

No conocer un servicio es normal: la habilidad que importa es **saber investigarlo**.

1. **¿Qué es?** Buscar *"qué es [servicio]"* o leer su manual (`man telnet`).
2. **¿De qué año es esa versión?** Buscar *"[programa] [versión] release date"*.
3. **¿Tiene fallas conocidas?** Buscar el programa y la versión en [nvd.nist.gov](https://nvd.nist.gov) o [cve.mitre.org](https://cve.mitre.org).

## Formato de cada hallazgo

1. **Servicio:** nombre, versión, puerto, año y si tiene soporte.
2. **Riesgo:** qué puede pasar y **qué consecuencia** tendría.
3. **Solución:** acciones concretas, en orden de prioridad.

---

## Hallazgo 1: MySQL expuesto a la red

> **Servicio:** MySQL 5.0.51a (3306/tcp), de 2008 y sin soporte.
>
> **Riesgo:** la base de datos acepta conexiones desde cualquier equipo de la red. Un atacante puede intentar adivinar contraseñas o aprovechar fallas conocidas de esta versión, que ya no recibe actualizaciones de seguridad. Si lo logra, podría **leer, modificar o borrar** los datos.
>
> **Solución (en orden de prioridad):**
> 1. Que MySQL solo escuche en la propia máquina (`bind-address = 127.0.0.1`).
> 2. Firewall que bloquee el puerto 3306 desde afuera.
> 3. Actualizar a una versión con soporte.
> 4. Contraseñas fuertes y usuarios con los permisos mínimos necesarios.

**Correcciones de la primera versión:**
- *"Cualquiera puede ver lo que tiene dentro"* → no exactamente: hace falta usuario y contraseña. El riesgo real es que cualquiera puede **intentar** entrar. Es una puerta con cerradura que da a la calle.
- *"Cifrarla"* → no resuelve la exposición. El cifrado protege los datos en tránsito o guardados, pero la puerta sigue dando a la calle. Es otra capa, no la solución.

## Hallazgo 2: Telnet habilitado

> **Servicio:** Linux telnetd (23/tcp). Protocolo de 1969; implementación de principios de los 90, obsoleta.
>
> **Riesgo:** Telnet transmite todo **sin cifrar**, incluidos usuario y contraseña. Cualquier equipo en la misma red puede capturar las credenciales y usarlas para entrar al servidor. Afecta la **confidencialidad**. (Comprobado en el [Lab 3](03-wireshark-telnet-vs-ssh.md)).
>
> **Solución:**
> 1. **Reemplazar** Telnet por SSH y **apagar** Telnet.
> 2. Bloquear el puerto 23 con el firewall, también dentro de la red interna.
> 3. Contraseñas fuertes y privilegios mínimos para cada usuario.

**Correcciones de la primera versión:**
- *"Actualizar Telnet para que use SSH"* → son programas distintos: se **reemplaza** uno por otro. Es cambiar una puerta de madera por una blindada, no blindar la vieja.
- *"Cifrar el texto plano"* → sobra, porque SSH ya cifra todo.
- *"No es seguro para redes públicas"* → **la red interna tampoco es de confianza.** Muchos ataques empiezan adentro: un empleado curioso, una PC infectada, alguien en el WiFi de la oficina. Esa idea se llama **Zero Trust**.

## Hallazgo 3: vsftpd 2.3.4 con puerta trasera

> **Servicio:** vsftpd 2.3.4 (21/tcp), versión de 2011 sin soporte. **CVE-2011-2523, CVSS 9.8 (crítica).**
>
> **Riesgo:** el paquete de esta versión fue **alterado en el servidor oficial de descarga** para incluir una puerta trasera, que permite a un atacante remoto tomar control del servidor sin credenciales. Afecta los tres pilares de la tríada CIA. Además, FTP transmite credenciales sin cifrar.
>
> **Solución:**
> 1. Apagar el servicio de inmediato.
> 2. Tratar el servidor como **comprometido**: investigar, reinstalar limpio y cambiar todas las contraseñas.
> 3. Reemplazar FTP por SFTP (transferencia de archivos sobre SSH).
> 4. Verificar siempre el **hash** o la **firma digital** de lo que se instala.
> 5. Firewall: exponer solo los servicios necesarios, también en la red interna.

**Lección del caso:** es un ejemplo real de **ataque a la cadena de suministro**: en vez de atacar al servidor, se contaminó el programa que la gente iba a instalar. Verificar el hash de una descarga lo habría detectado.

---

## Conceptos que aparecieron

| Concepto | Qué es |
|---|---|
| **Superficie de ataque** | Todas las puertas por donde se podría entrar. Reducirla es la primera defensa |
| **Defensa en profundidad** | Varias capas de protección: si una falla, la siguiente frena al atacante. Reja, puerta con llave y alarma, no solo una |
| **Tríada CIA** | **C**onfidencialidad (que nadie lea lo que no debe), **I**ntegridad (que nadie altere los datos), **D**isponibilidad (que los datos estén cuando se necesitan). Todo hallazgo afecta a uno o más pilares |
| **CVE** | Identificador público de una vulnerabilidad conocida |
| **CVSS** | Puntaje de 0 a 10 que mide la gravedad. Sirve para decidir qué arreglar primero |
| **Zero Trust** | No confiar en nadie solo por estar "adentro" de la red |
| **Respuesta a incidentes** | Lo que se hace cuando un sistema ya fue comprometido: investigar, contener, limpiar, recuperar |
