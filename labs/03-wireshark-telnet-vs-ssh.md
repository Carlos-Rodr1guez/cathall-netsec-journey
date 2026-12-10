# Lab 3: Wireshark, Telnet vs SSH

**Fecha:** 26 de noviembre de 2026
**Objetivo:** **ver** con los propios ojos la diferencia entre un protocolo sin cifrar y uno cifrado, capturando el tráfico de un inicio de sesión.

**Por qué este ejercicio:** "texto plano" es una frase hasta que uno ve su propia contraseña viajando por la red. Además, Wireshark es una de las herramientas más usadas en ciberseguridad, tanto para atacar como para defender.

Todo se hizo dentro del laboratorio aislado y con tráfico propio.

## Procedimiento

1. Abrir Wireshark en Kali y capturar en **`eth1`**, la placa conectada al laboratorio:
   ```bash
   sudo wireshark &
   ```
   - `sudo`: escuchar una placa de red requiere permisos de administrador; si cualquier programa pudiera hacerlo, cualquiera podría espiar.
   - `&`: abre Wireshark en segundo plano y deja la terminal libre.
2. En otra terminal, iniciar sesión por Telnet y salir con `exit`:
   ```bash
   telnet 192.168.121.128
   ```
3. Detener la captura, filtrar por `telnet` y usar **Analyze → Follow → TCP Stream** para ver la conversación completa.
4. Repetir con SSH:
   ```bash
   ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa msfadmin@192.168.121.128
   ```
   Metasploitable 2 usa métodos de cifrado de 2008 que Kali hoy rechaza por inseguros; esas opciones los aceptan solo para esta conexión. **Tener cifrado no alcanza: tiene que ser cifrado moderno.**

## Problemas en el camino (y qué enseñaron)

- **Primer intento sin contraseña visible:** el servidor cerró la conexión porque no se escribió el usuario a tiempo. Es una medida de seguridad: un login abierto para siempre sería una puerta entornada.
- **Doble clic en un paquete en vez de Follow TCP Stream:** muestra un solo paquete, no la conversación. Igual sirvió para ver las capas de red (ver abajo).
- **El atajo de Follow TCP Stream (Ctrl+Alt+Shift+T) no funciona dentro de la VM:** VMware captura Ctrl+Alt. Se usa el menú.

## Resultado con Telnet

En el *TCP Stream*:

- El **usuario aparece duplicado** (`mmssffaaddmmiinn`): cada letra viaja al servidor (rojo) y el servidor la devuelve para mostrarla en pantalla (azul). Es el **eco**.
- La **contraseña aparece una sola vez, completa y legible**, en rojo. El servidor no la devuelve para que no se vea en pantalla, pero viajó igual sin protección.
- **Cada tecla viaja en su propio paquete** (`1 byte data`). Los paquetes que van en un solo sentido, sin eco, delatan dónde está la contraseña: un analista la ubica solo por el patrón.
- **Los intentos fallidos también se ven.** Esto es grave: quien se equivoca suele escribir otra contraseña suya (la del correo, la del banco), y el que escucha se la lleva también.
- El mensaje de bienvenida del servidor (*"Last login..."*) viaja legible.

## Resultado con SSH

- Al principio, **una sola línea legible**: `SSH-2.0-OpenSSH_4.7p1 Debian...`. Antes de cifrar, las dos máquinas se dicen qué versión usan. **De ahí obtuvo nmap la versión** en el [Lab 1](01-reconocimiento-nmap.md).
- **Todo lo demás es ilegible.** Buscar la contraseña con *Find* no da resultados.
- En la terminal, el servidor muestra *"Last login ... from 192.168.121.129"*: **registró desde qué IP se entró**. Esos registros (logs) son la principal herramienta del defensor.

## Comparación

| | Telnet | SSH |
|---|---|---|
| ¿Se ve la contraseña? | Sí, legible | No |
| ¿Se ve lo que se escribe? | Sí, letra por letra | No |
| Paquetes | 56 del cliente + 41 del servidor | 10 del cliente + 12 del servidor |
| Bytes | 1.544 | 2.056 |

- **SSH envía muchos menos paquetes:** la contraseña se escribe localmente y viaja junta en un solo mensaje cifrado.
- **Pero usa más bytes:** al inicio las máquinas intercambian claves para acordar cómo cifrar (*key exchange*), y el cifrado agrega un pequeño "envoltorio". La seguridad tiene un costo mínimo en tamaño.

## Las capas de red vistas en un paquete

| Capa | Qué indica | En la captura |
|---|---|---|
| **Frame** | El paquete completo | 99 bytes |
| **Ethernet II** | Direcciones **MAC** (de qué placa a qué placa) | Prefijo de VMware |
| **IP** | Direcciones **IP** (de qué máquina a qué máquina) | De `.129` (Kali) a `.128` (Metasploitable) |
| **TCP** | **Puertos** (de qué programa a qué programa) | Origen `48992` (elegido al azar por Kali), destino `23` (Telnet) |
| **Telnet** | El contenido | Negociación de opciones antes de la sesión |

Es el **modelo de capas TCP/IP** funcionando: un sobre dentro de otro sobre. Los primeros paquetes de Telnet (`Do Terminal Type`, `Will`, `Won't`) son las máquinas poniéndose de acuerdo antes de hablar: en hexadecimal, `ff` = "viene una instrucción", `fd` = "hacé esto", `fb` = "yo voy a hacer esto".

## Conclusión

Con Telnet, cualquiera conectado a la misma red obtiene las credenciales **sin hackear nada, solo escuchando**. Por eso Telnet debe reemplazarse por SSH, y por eso la red interna tampoco se considera de confianza.
