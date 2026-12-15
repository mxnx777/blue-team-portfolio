# Índice de estudio — TryHackMe · Blue Team / SOC N1

**Actualizado:** 15 de diciembre de 2026 · **Rama:** `main`

Este directorio reúne las **guías detalladas ya subidas al repositorio**. Se separan las prácticas realmente ejecutadas de los ejemplos propuestos para practicar más adelante. Cada documento incluye explicaciones, siglas, errores y preguntas para repaso.

| Orden | Guía | Lo que contiene |
|---:|---|---|
| 1 | [Active Directory: OU, delegación, GPO, Kerberos y relaciones de confianza](active-directory-ou-delegacion-gpo.md) | Tasks 1–9; diferencia entre cuentas/OU/GPO; configuración y correcciones; tickets TGT/TGS; NetNTLM; árboles, bosques y trusts; preguntas |
| 2 | [Windows CMD y PowerShell para SOC](windows-cmd-powershell-guia-practica-soc.md) | CMD, SSH, puertos, procesos, PID, filtros, pipeline, hashes, servicios, conexiones, `Invoke-Command` y ejercicios |
| 3 | [Linux Shell Scripting: script de búsqueda en logs](linux-shell-scripting-flag-hunt-laboratorio.md) | Script `flag_hunt.sh`; `for`, `grep`, `basename`; depuración de espacios, permisos; evidencia del `authentication.log`; preguntas |
| 4 | [Networking Concepts: OSI y TCP/IP](networking-concepts-osi-tcpip-guia-soc.md) | Siete capas OSI, cuatro TCP/IP, MAC/IP/puertos, SMB, DNS, SQL Server y análisis SOC |
| 5 | [Networking Concepts: IPv4, subredes y enrutamiento](networking-concepts-ipv4-subredes-enrutamiento.md) | Cuatro octetos, máscara `/24`, rangos RFC1918, NAT, router, comandos Windows/Linux, preguntas y respuestas |
| 6 | [Networking Core Protocols: DNS, WHOIS, HTTP, FTP, SMTP, POP3 e IMAP](networking-core-protocols-guia-soc.md) | Protocolos hablados a mano con `telnet`; captura DNS propia con `tshark` (beacon, CNAME, SOA); spoofing SMTP y cabeceras `Received`; errores propios; preguntas |
| 7 | [Networking Secure Protocols: TLS, HTTPS, SSH, SFTP/FTPS y VPN](networking-secure-protocols-guia-soc.md) | Certificados y CA; HTTP vs HTTPS en captura (SNI visible); descifrado TLS con key log y tramas HTTP2; SSH, SFTP/FTPS, tabla de puertos, VPN; errores del cuestionario; práctica propuesta en BLUELAB |
| 8 | [Wireshark: The Basics](wireshark-basics-guia-soc.md) | Interfaz y paneles; propiedades y hash de la captura (cadena de custodia); disección por capas; búsqueda, Export Packet Bytes / Export Objects, Expert Information; filtros y Follow Stream; patrones de ataque web observados; errores corregidos |
| 9 | [Tcpdump: The Basics](tcpdump-basics-guia-soc.md) | Opciones básicas, lectura de líneas, filtros de captura, banderas TCP (`==` vs `&`), opciones de visualización, perfil de un host desde la captura, errores propios |
| 10 | [Nmap: The Basics](nmap-basics-guia-soc.md) | Objetivos y subredes (CIDR, máscaras, bloques), segmentación, descubrimiento, tipos de escaneo, -sV/-O/-A, timing, reportes, lecturas SOC, errores propios |
| 11 | [Cryptography Basics](cryptography-basics-guia-soc.md) | Vocabulario, Kerckhoffs, César y fuerza bruta, simétrico vs asimétrico (truco de nombres), XOR y módulo, lectura SOC |
| 12 | [Public Key Cryptography Basics](public-key-cryptography-guia-soc.md) | Regla ocultar/firmar, RSA, Diffie-Hellman, claves SSH (permisos, clave cifrada, authorized_keys), firmas, certificados, GPG |
| 13 | [Hashing Basics](hashing-basics-guia-soc.md) | Funciones hash, colisiones y efecto palomar; sal y rainbow tables; reconocer hashes (`/etc/shadow`, prefijos `$6$`/`$2a$`, SAM/NTLM); crackeo con hashcat y John (GPU vs CPU, elección de herramienta); integridad y HMAC; hashing vs encoding vs cifrado; lectura SOC (T1003/T1110, Base64 en PowerShell); errores propios |
| 14 | [John the Ripper: The Basics](john-the-ripper-basics-guia-soc.md) | Modos de John (wordlist, single, reglas); identificar vs forzar formato (auto-detect no confiable); NTLM (`nt`); `/etc/shadow` con `unshadow`; single crack mode y GECOS; reglas personalizadas; ZIP/RAR/SSH con `zip2john`/`rar2john`/`ssh2john`; lectura SOC (T1003/T1110/T1550/T1552); errores propios |
| 15 | [CVE-2024-21413 (Outlook Moniker Link)](cve-2024-21413-moniker-link-guia-soc.md) | Análisis Blue Team de un CVE crítico (9.8): fuga de credenciales NTLM en Outlook; cómo funciona (`file://` + `!`, SMB, netNTLMv2); cadena de ataque; **detección** con regla YARA y SMB saliente; **remediación** (parche, firewall, control compensatorio); conexión con John |
| 16 | [Metasploit (Introduction + Exploitation)](metasploit-guia-soc.md) | Ciclo completo de una intrusión (recon → identificar → `check` → explotar → `migrate` → post-explotación); msfconsole, EternalBlue y msfvenom (payload → handler → sesión); **lectura SOC** con IoCs (puerto 4444, T1003/T1055, firma SMBv1, descarga+ejecución de `.elf`); mentalidad de resolución de problemas |
| 17 | [Metasploit: Meterpreter](metasploit-meterpreter-guia-soc.md) | Post-explotación in-memory: flavors staged vs stageless; compromiso por SMB con `psexec`; `migrate` a proceso x64, `hashdump` (SAM) y lectura de campos, `search`+`cat`; **troubleshooting real** (arquitectura x86→x64, `timed out` vs `unreachable`, "no session"=timing, IP que cambia); **lectura SOC** con EID de Sysmon y MITRE (T1021.002, T1003.001, T1055, T1070.001) |
| 18 | [Blue (EternalBlue / MS17-010)](blue-eternalblue-guia-soc.md) | Cadena de explotación en clave defensiva (recon 445/SMBv1 → EternalBlue → shell_to_meterpreter → migrate x64/SYSTEM → hashdump SAM → John NT); búsqueda recursiva (`find` vs `dir /s /b`); mapa de prompts msf/meterpreter/cmd/kali; IoCs por fase, MITRE (T1210, T1055, T1003.002, T1083, T1110.002), caza Sysmon EID 8/10 y mitigación (parche MS17-010, baja SMBv1) |
| 19 | [Web Application Basics](web-application-basics-guia-soc.md) | Fundamentos web en clave defensiva: anatomia de URL y mensajes HTTP; metodos (GET/POST/PUT/DELETE) y verb tampering; status codes como senales SOC (404 masivo = dir brute-force, 200 tras 401 = compromiso, 500 = inyeccion/DoS); headers de seguridad (CSP, HSTS, nosniff, Secure/HttpOnly) y securityheaders.io; practica de requests y Broken Access Control (OWASP #1) |
| 20 | [JavaScript Essentials](javascript-essentials-guia-soc.md) | JS en clave ofensiva/defensiva: fundamentos (variables, funciones, loops); JS interpretado = codigo fuente siempre visible; integracion internal/external y supply chain; abuso de dialogue functions (alert/prompt/confirm) como PoC de XSS; bypassing control flow (credenciales hardcodeadas en client-side = never trust the client); minify/obfuscate y deobfuscacion (DevTools, de4js, CyberChef); best practices; falsos amigos de ingles |
| 21 | [SQL Fundamentals](sql-fundamentals-guia-soc.md) | Bases de datos y SQL desde ciberseguridad: relacional vs NoSQL, tablas/filas/columnas, primary/foreign keys; DBMS y SQL; statements DDL (CREATE/ALTER/DROP/DESCRIBE); CRUD (INSERT/SELECT/UPDATE/DELETE); clauses (WHERE, ORDER BY, DISTINCT, GROUP BY, LIMIT); operators (LIKE, BETWEEN, AND/OR); functions (CONCAT, LENGTH, COUNT/SUM/MAX/MIN); lectura SOC (information_schema y SQLi, filtrar logs en SIEM) |
| 22 | [Burp Suite: The Basics](burp-suite-basics-guia-soc.md) | Framework de testing web: ediciones (Community/Pro/Enterprise) y tools (Proxy, Repeater, Intruder, Decoder, Comparer, Sequencer); el Burp Proxy (intercept/forward, HTTP history, FoxyProxy vs Burp Browser); Site map/enumeration, Scope (ruido vs senal + ROE/autorizacion); proxying HTTPS como MITM sobre TLS (CA, rogue CA = compromiso, inspeccion TLS corporativa); Example Attack: Reflected XSS bypasseando filtro client-side (tecnica, pendiente de practicar); defensas (CSP, output encoding) |

## Cómo estudiar sin limitarse a copiar

1. **Leer** la idea central y expandir todas las siglas en voz alta.
2. **Reproducir** comandos únicamente en equipos del laboratorio o con autorización.
3. **Explicar** qué salida esperamos y qué salida apareció.
4. **Separar** lo confirmado de hipótesis, pruebas pendientes y ejemplos propuestos.
5. **Responder** las preguntas sin mirar la clave, y repetir los conceptos que cuesten.

## Estado y límites

- Estas guías **no equivalen a certificaciones** ni garantizan que cada procedimiento se ejecutó en el laboratorio personal `.BLUELAB`.
- La guía de AD distingue configuraciones observadas de validaciones que quedaron pendientes.
- El laboratorio Linux se resolvió sin acceso `root` y con algunos logs inaccesibles; eso está declarado en la guía.
- La Task 4 de Networking Concepts incluye **dos respuestas confirmadas** en capturas; los ejercicios adicionales de subredes son propuestos.
- No publicar credenciales, tokens ni datos sensibles de producción.

**Objetivo del portafolio:** evidencias reproducibles, razonamiento técnico, diagnóstico, comandos explicados y documentación clara.
