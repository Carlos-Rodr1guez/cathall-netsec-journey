# Lab 5: Reconocimiento web y rastro en los logs

**Fecha de inicio:** 28 de noviembre de 2026
**Estado:** ⏳ en curso (falta ejecutar los pasos y entregar el hallazgo)

**Objetivo:** mirar el servicio web (puerto 80) desde los dos lados: primero como atacante que junta información, después como defensor que busca en los registros del servidor el rastro que quedó.

**Por qué la web:** es la superficie más atacada del mundo, porque casi todo lo que se usa a diario es una aplicación web. Y un buen profesional entiende las dos miradas.

## Parte A: el lado del atacante

### Paso 1: mirar como un usuario normal

Abrir `http://192.168.121.128` en el navegador de Kali y revisar el código fuente con **Ctrl + U**.

*Por qué:* el primer paso de cualquier reconocimiento web es mirar lo que está a la vista. A veces quedan comentarios, rutas internas o pistas en el HTML.

### Paso 2: pedir las cabeceras al servidor

```bash
curl -I http://192.168.121.128
```

*Por qué:* el servidor responde con una **cabecera** (datos técnicos) y un **cuerpo** (la página). `-I` pide solo la cabecera, donde los servidores suelen revelar de más.

| Línea | Qué significa |
|---|---|
| `HTTP/1.1 200 OK` | Código de estado: 200 = bien, 404 = no existe, 403 = prohibido, 500 = error del servidor |
| `Server:` | Qué servidor web es y en qué versión |
| `X-Powered-By:` | Qué lenguaje hay detrás y su versión |

### Paso 3: buscar `robots.txt`

```bash
curl http://192.168.121.128/robots.txt
```

*Por qué:* `robots.txt` les pide a los buscadores que no indexen ciertas carpetas. Al decir "no mires acá", le muestra el camino a cualquiera. Si devuelve 404, eso también es información.

## Parte B: el lado del defensor

### Paso 4: entrar al servidor por SSH

```bash
ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.121.128
```

*Por qué por SSH:* la consola de Metasploitable usa teclado en inglés; desde Kali se escribe con el teclado propio y se puede copiar y pegar.

### Paso 5: leer el registro del servidor web

```bash
sudo tail -n 20 /var/log/apache2/access.log
```

- `/var/log/` guarda los registros de todo lo que pasa en Linux.
- `access.log` es el diario del servidor web: **cada visita queda anotada**.
- Requiere `sudo` porque, si cualquiera pudiera leer o **borrar** los logs, un atacante borraría su rastro.

Cada línea muestra: la **IP** del visitante, la **fecha y hora**, **qué pidió** (`GET /`, `GET /robots.txt`), el **código de respuesta** y el **User-Agent** (con qué programa se visitó: se nota la diferencia entre Firefox y `curl`).

## Entregable pendiente

1. **Hallazgo:** divulgación de versiones en las cabeceras HTTP.
   - **Riesgo:** ¿qué gana un atacante sabiendo esas versiones?
   - **Solución:** investigar las opciones `ServerTokens` y `ServerSignature` de Apache, y `expose_php` de PHP.
2. **Pregunta de defensor:** mirando el `access.log`, ¿qué detalle haría sospechar que la visita no fue de un usuario normal sino de alguien haciendo reconocimiento?

## Próximos pasos

Las aplicaciones web vulnerables de Metasploitable (DVWA, Mutillidae) son laboratorios completos con niveles de dificultad. Se trabajarán más adelante con una guía estructurada (TryHackMe, PortSwigger Web Security Academy).
