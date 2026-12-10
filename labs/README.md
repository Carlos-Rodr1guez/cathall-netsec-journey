# Laboratorios prácticos

Prácticas hechas en un laboratorio propio y aislado, siguiendo el enfoque de **práctica primero y teoría en el camino**: cada ejercicio parte de algo concreto y de ahí salen los conceptos.

> **Regla de oro:** todo se practica **solo** en máquinas propias o en plataformas hechas para eso. Escanear o atacar sistemas ajenos sin permiso es delito, aunque sea "para aprender". Las máquinas vulnerables de este laboratorio viven en una red aislada, sin acceso a internet.

## Índice

| # | Laboratorio | Qué se practica | Estado |
|---|---|---|---|
| 0 | [Montaje del laboratorio](00-montaje-del-laboratorio.md) | Máquinas virtuales, redes NAT y Host-only, snapshots, diagnóstico de servicios de Windows | ✅ Completo |
| 1 | [Reconocimiento con ping y nmap](01-reconocimiento-nmap.md) | IP, máscara, MAC, TTL, puertos, servicios y versiones, superficie de ataque | ✅ Completo |
| 2 | [Informe de hallazgos](02-informe-de-hallazgos.md) | Redactar hallazgos profesionales: MySQL, Telnet, vsftpd 2.3.4. CVE, CVSS, tríada CIA | ✅ Completo |
| 3 | [Wireshark: Telnet vs SSH](03-wireshark-telnet-vs-ssh.md) | Captura de tráfico, modelo de capas, texto plano vs cifrado, logs | ✅ Completo |
| 4 | [Cuestionario de repaso](04-cuestionario.md) | 20 preguntas sobre lo anterior: 18/20 (90%) | ✅ Completo |
| 5 | [Reconocimiento web y rastro en los logs](05-reconocimiento-web-y-logs.md) | Cabeceras HTTP, `robots.txt`, `access.log` de Apache: la mirada del atacante y la del defensor | ⏳ En curso |

## Topología del laboratorio

```
                     Internet
                        │
                ┌───────┴───────┐
                │  VMnet8 (NAT) │  192.168.2.0/24
                └───────┬───────┘
                        │ eth0  192.168.2.128
                ┌───────┴────────┐
                │      Kali      │  máquina atacante / puesto de mando
                └───────┬────────┘
                        │ eth1  192.168.121.129
             ┌──────────┴───────────┐
             │ VMnet1 (Host-only)   │  192.168.121.0/24, SIN internet
             └──────────┬───────────┘
                        │ eth0  192.168.121.128
             ┌──────────┴───────────┐
             │   Metasploitable 2   │  máquina vulnerable a propósito
             └──────────────────────┘
```

- **Kali** tiene dos placas de red: una hacia internet (NAT) para actualizarse y otra hacia el laboratorio (Host-only).
- **Metasploitable 2** solo tiene la placa Host-only: no puede salir a internet ni nadie de afuera puede llegar a ella.

## Herramientas

VMware Workstation · Kali Linux 2025.2 · Metasploitable 2 · nmap · Wireshark · telnet · ssh · curl

## Recursos para seguir practicando

| Plataforma | Para qué |
|---|---|
| OverTheWire: Bandit | Terminal Linux y SSH, nivel a nivel |
| TryHackMe (*Pre Security*, *Cyber Security 101*, *SOC Level 1*) | Laboratorios guiados en el navegador |
| picoCTF | CTF para principiantes |
| PortSwigger Web Security Academy | Vulnerabilidades web con laboratorios |
| CyberDefenders / Blue Team Labs Online | Lado defensivo: logs, tráfico, análisis |

**Método de estudio:** intentar 30 a 60 minutos antes de mirar una pista; anotar cada cosa que no se entiende (esa lista es el temario de teoría); escribir un informe propio de cada reto, y leer soluciones ajenas solo después de resolverlo.
