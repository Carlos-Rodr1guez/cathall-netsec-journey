# Lab 0: Montaje del laboratorio

**Fecha:** 23 al 26 de noviembre de 2026
**Objetivo:** tener un entorno seguro donde practicar ataques y defensas sin riesgo para la computadora principal ni para nadie más.

## Decisiones y su porqué

| Decisión | Por qué |
|---|---|
| **No reemplazar Windows por Linux** | Lo que hace falta es *saber usar* Linux, no *vivir* en Linux. Además, la mayoría de las empresas usan Windows y Active Directory, así que también hay que conocerlo. Kali está pensado para pentesting, no como sistema de uso diario |
| **Máquinas virtuales (VM)** | Una VM es una computadora "falsa" dentro de la real. Si se rompe, el sistema principal ni se entera. Es practicar demoliciones en una maqueta y no en la casa |
| **VMware Workstation y no VirtualBox** | El equipo tiene Hyper-V activo (lo usa WSL2), y VMware convive mejor con él |
| **Descargar solo de la página oficial** | Un hipervisor se instala con el máximo nivel de permisos. Un instalador alterado tendría control total del equipo: eso es un **ataque a la cadena de suministro** |
| **Imagen prearmada de Kali, no el ISO** | Instalar Kali desde cero no enseña nada de ciberseguridad; la imagen ya viene lista |
| **Kali con 4 GB de RAM y 2 núcleos** | Suficiente para Kali sin quitarle recursos al sistema principal |
| **Kali en red NAT** | NAT es como un edificio con portero: Kali sale a internet para actualizarse, pero desde afuera nadie la ve directamente |
| **Cambiar la contraseña por defecto y actualizar** | `kali/kali` la conoce todo el mundo, y actualizar trae parches de seguridad |
| **Snapshots** | Una "foto" del estado de la VM. Si algo se rompe, se vuelve a ese punto en segundos |
| **Metasploitable 2 antes que la 3** | Es más simple y liviana (512 MB). Se aprende de menor a mayor |
| **Metasploitable solo en Host-only** | **La decisión más importante.** Es una máquina llena de agujeros a propósito. Host-only es una red privada entre el equipo y sus VMs, sin internet: un cuarto cerrado para practicar |
| **Una sola placa de red en Metasploitable** | Con dos placas tendría dos IP y sería fácil confundirse |
| **Segunda placa Host-only en Kali** | Kali y Metasploitable estaban en redes distintas y no se veían. Una puerta hacia la calle (NAT) y otra hacia el patio (Host-only) |
| **Responder "I copied it" al importar** | VMware genera una identidad de red nueva y se evitan choques entre VMs |

## Problema encontrado: no encendía ninguna VM

**Síntoma:** VMware mostraba un error al encender cualquier máquina virtual.

**Causa:** el servicio de Windows *VMware Authorization Service* (`VMAuthdService`) estaba **deshabilitado**.

- *Detenido* = no está corriendo ahora.
- *Deshabilitado* = Windows no permite arrancarlo.

**Solución** (en PowerShell como administrador):

```powershell
Set-Service VMAuthdService -StartupType Automatic; Start-Service VMAuthdService
Get-Service VMAuthdService   # Status debe decir Running
```

**Lección:** cambiar servicios del sistema requiere permisos de administrador, y es correcto que sea así: si cualquier programa pudiera hacerlo sin preguntar, eso sería en sí mismo un problema de seguridad.

## Otros aprendizajes del montaje

- **El sistema dice "contraseña incorrecta" aunque el usuario no exista.** Es a propósito: si dijera "ese usuario no existe", un atacante podría probar nombres hasta descubrir los reales (**enumeración de usuarios**).
- **Quien tiene acceso físico a una máquina, la controla.** Desde el gestor de arranque (GRUB) se puede iniciar Linux directamente con una terminal de administrador y cambiar cualquier contraseña. Por eso los servidores están en salas con llave y los discos se cifran.
- **El portapapeles compartido es un canal** entre la VM y el equipo real. Para analizar malware se desactiva (*Guest Isolation*), para que nada salte de la VM al sistema principal.
- **En la terminal de Linux, Ctrl + C cancela el comando**; para copiar y pegar se usa **Ctrl + Shift + C / V**.

## Atajos de VMware

| Atajo | Qué hace |
|---|---|
| **Ctrl + Alt** | Suelta mouse y teclado y devuelve el control a Windows. **El más importante** |
| **Ctrl + G** | Le da el control a la VM |
| **Ctrl + Alt + Enter** | Entra o sale de pantalla completa |
| **Ctrl + Alt + Insert** | Envía Ctrl+Alt+Supr **a la VM** |
| **Ctrl + Alt + Supr** | Siempre va al Windows real: salida de emergencia garantizada |
| **Ctrl + Tab** | Cambia entre pestañas de VMs |

**Escalera de emergencia** (subir un escalón solo si el anterior no funcionó):

1. Ctrl + Alt para recuperar el mouse.
2. Ctrl + Alt + Enter si estaba en pantalla completa.
3. VM colgada: menú **VM → Power → Power Off**.
4. VMware colgado: Administrador de tareas → terminar `vmware-vmx.exe`.
5. VM dañada: restaurar el snapshot.

## Verificación final

```bash
ip a                          # en Kali: eth0 192.168.2.128 (NAT), eth1 192.168.121.129 (Host-only)
ifconfig                      # en Metasploitable: eth0 192.168.121.128
ping -c 4 192.168.121.128     # desde Kali: 0% packet loss
```

Kali y Metasploitable comparten los tres primeros números de la IP (`192.168.121`) con máscara `/24`: están en la misma red y se pueden comunicar.
