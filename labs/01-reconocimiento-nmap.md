# Lab 1: Reconocimiento con ping y nmap

**Fecha:** 26 de noviembre de 2026
**Objetivo:** armar el "mapa" de la máquina objetivo: si está viva, qué sistema usa y qué servicios expone.

**Por qué empezar por acá:** en un pentest profesional esta etapa se llama **reconocimiento** y ocupa la mayor parte del tiempo. Un buen mapa decide todo lo que viene después.

## Comandos

```bash
ping -c 4 192.168.121.128
nmap -sV 192.168.121.128
```

- `-c 4`: en Linux, `ping` no se detiene solo; así envía 4 paquetes y frena.
- `-sV`: además de ver qué puertos están abiertos, nmap pregunta **qué programa y qué versión** atiende en cada uno. La versión es clave: con ella se buscan fallas conocidas.

## Qué dice el ping

| Dato | Significado |
|---|---|
| `0% packet loss` | Los 4 paquetes volvieron: hay conexión |
| `ttl=64` | Pista del sistema operativo: Linux suele empezar en 64, Windows en 128 y los equipos de red en 255 |
| `time=0.3 ms` | Latencia mínima, porque las dos máquinas están dentro del mismo equipo |

**TTL (*Time To Live*)** es un contador que lleva cada paquete: cada router le resta 1 y, si llega a 0, el paquete se descarta. Existe para que los paquetes perdidos no circulen para siempre. Es una **pista, no una prueba**: se puede modificar a propósito.

## Otros datos de red que aparecieron

- **`/24`**: los tres primeros números de la IP identifican la red ("el barrio") y el último identifica el equipo ("la casa").
- **Dirección MAC `00:0c:29:...`**: los tres primeros pares identifican al fabricante de la placa. Ese prefijo es de **VMware**: quien lo ve en una red sabe que es una máquina virtual.

## Cómo leer el resultado de nmap

| Columna | Significado |
|---|---|
| **PORT** | Número de "puerta" y protocolo (`tcp`) |
| **STATE** | `open`: hay un programa escuchando |
| **SERVICE** | Tipo de servicio (web, base de datos, etc.) |
| **VERSION** | Programa y versión exactos. **La columna más valiosa** |

nmap revisó los 1000 puertos más comunes: **23 estaban abiertos**. Un servidor bien configurado suele exponer 2 o 3.

## Servicios encontrados, por tipo

| Grupo | Puertos | Comentario |
|---|---|---|
| Acceso remoto | 21, 22, 23, 512-514, 2121, 5900 | Demasiadas formas de entrar a la misma máquina |
| Web | 80, 8180 | Dos servidores web (Apache y Tomcat) |
| Bases de datos | 3306, 5432 | MySQL y PostgreSQL abiertas a la red |
| Compartir archivos | 139, 445, 2049 | Samba (estilo Windows) y NFS |
| Otros | 25, 53, 111, 1099, 1524, 6000, 6667, 8009 | Correo, DNS, chat IRC y más |

## Señales de alarma que vería un profesional

1. **Versiones muy antiguas** (2007-2008): cada programa viejo arrastra años de fallas publicadas.
2. **Protocolos sin cifrado:** Telnet, FTP y los servicios `r` envían usuarios y contraseñas en texto plano.
3. **Servicios que no deberían estar expuestos:** las bases de datos casi nunca deben aceptar conexiones desde la red.
4. **Puerto 1524:** nmap lo identifica como una consola de administrador abierta. Es el peor caso posible, puesto a propósito.

## Cómo lo corregiría un administrador

- **Apagar** todo servicio que no se use.
- **Actualizar** lo que sí se use.
- **Reemplazar** Telnet, FTP y los servicios `r` por SSH y SFTP.
- **Firewall:** que las bases de datos solo acepten conexiones desde la propia máquina.

**Concepto clave:** todo esto se resume en reducir la **superficie de ataque**: cuantas menos puertas haya, menos lugares por donde entrar.
