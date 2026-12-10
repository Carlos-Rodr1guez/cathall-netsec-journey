# Lab 4: Cuestionario de repaso

**Fecha:** 26 de noviembre de 2026
**Objetivo:** comprobar que los conceptos de los labs 0 a 3 quedaron firmes antes de avanzar.

**Resultado: 18 de 20 correctas (90%).** La referencia era 16 o más (80%) para considerar la base firme.

Preguntas falladas: la **6 (NAT)** y la **10 (TTL)**. Las dos son de redes, y las redes son el cimiento de todo lo demás, así que se repasaron con otra explicación y una prueba práctica.

## Repaso 1: ¿para qué sirve NAT?

**NAT** (*Network Address Translation*, traducción de direcciones de red) funciona como un **edificio con portero**:

- Kali vive en un departamento con dirección interna (`192.168.2.128`).
- Cuando quiere salir a internet, el portero (VMware, a través de Windows) sale en su nombre con la dirección del edificio y le trae la respuesta.
- Desde la calle solo se ve el edificio: nadie puede tocarle el timbre directo a Kali.

El router de una casa hace lo mismo: el celular, la PC y el televisor salen a internet con una sola IP pública.

**Lo que confunde:** NAT no sirve para atacar ni para cifrar. Sirve para **salir** a internet sin quedar expuesto.

**Prueba práctica:**

```bash
ping -c 2 8.8.8.8    # desde Kali: funciona, sale por eth0 (NAT)
```

Metasploitable no podría hacerlo: solo tiene Host-only.

## Repaso 2: ¿qué indica `ttl=64`?

**TTL** (*Time To Live*) es un contador que lleva cada paquete: arranca en un número, cada router le resta 1 y, si llega a 0, el paquete se descarta. Evita que los paquetes perdidos circulen para siempre.

Cada sistema operativo arranca en un valor típico:

| Sistema | TTL inicial típico |
|---|---|
| Linux / macOS | 64 |
| Windows | 128 |
| Routers / equipos de red | 255 |

Si un servidor lejano responde con un TTL menor (por ejemplo 55), se redondea hacia arriba al valor típico más cercano: 64, Linux.

**Ojo:** es una **pista, no una prueba**. El TTL se puede cambiar a propósito para engañar. Un profesional lo combina con otras señales, como las versiones que muestra nmap.

**Prueba práctica:**

```bash
ping -c 2 192.168.121.1    # desde Kali hacia el Windows anfitrión
```

Si responde, muestra `ttl=128` (Windows). Si no responde, es porque el firewall de Windows bloquea el ping entrante por defecto, otra medida de seguridad.

## Preguntas de autoevaluación pendientes

1. El celular y la PC salen a internet con la misma IP pública. ¿Qué tecnología lo hace posible?
2. Un servidor responde al ping con `ttl=118`. ¿Qué sistema operativo se sospecha y por qué?
