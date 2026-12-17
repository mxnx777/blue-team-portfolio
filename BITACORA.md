# Bitácora de avance

Registro cronológico **append-only**: las entradas nuevas se agregan al final y no se editan las anteriores. Sirve para mostrar constancia y trazabilidad.

## Cómo crece este portafolio

| Cuando hago… | Va a… | Formato |
|---|---|---|
| Un room de TryHackMe / BTLO | `06-formacion/tryhackme/` (o `btlo/`) + fila en su índice | Guía: conceptos, comandos, errores y preguntas de repaso. **Sin flags ni respuestas literales** |
| Un room de investigación (logs, SIEM, phishing, alertas) | Además, a `01-casos-soc/` | [Plantilla de caso SOC](01-casos-soc/PLANTILLA-CASO-SOC.md) |
| Un ejercicio en BLUELAB | `02-laboratorio/` con el siguiente número | Guía del lab |
| Un ejercicio en BLUELAB con ataque + detección | Además, a `01-casos-soc/` y al catálogo de `03-detecciones/` | Caso + fila de detección con su estado real |
| Cualquiera de los anteriores | Una línea al final de esta bitácora | `AAAA-MM-DD — qué se hizo → dónde quedó` |

---

## Registro

- 2026-07-29 — Inicio del laboratorio BLUELAB: DC Windows Server 2022, cliente Windows 11, red aislada → [lab 01](02-laboratorio/01-bluelab-active-directory.md)
- 2026-08-26 — Auditoría Kerberos en el DC corregida por GPO; aparece el 4771 → [LAB-SOC-2026-003](01-casos-soc/LAB-SOC-2026-003-fallo-kerberos-4771-brecha-visibilidad.md)
- 2026-08-27 — Wazuh manager desplegado, agente Windows + Sysmon, primeros triages → [LAB-SOC-2026-004](01-casos-soc/LAB-SOC-2026-004-triage-alertas-wazuh-falsos-positivos.md)
- 2026-10-30 — Kali vs. endpoint: puerto → PID → servicio → firewall; DROP confirmado → [LAB-SOC-2026-002](01-casos-soc/LAB-SOC-2026-002-escaneo-smb-listen-vs-filtered.md)
- 2026-11-03 — Caso de reconocimiento web con logs Apache → [SOC-001](01-casos-soc/SOC-001-reconocimiento-web-apache.md)
- 2026-11-03 — TryHackMe Defensive Security Intro: informe SOC simulado → [LAB-SOC-2026-001](01-casos-soc/LAB-SOC-2026-001-fuerza-bruta-login-tryhackme.md)
- 2026-11-04 — Autoevaluación de Linux → [06-formacion/linux-autoevaluacion](06-formacion/linux-autoevaluacion/)
- 2026-11-16 — Índice de guías TryHackMe → [06-formacion/tryhackme](06-formacion/tryhackme/)
- 2026-11-18 — Creación del portafolio público: material migrado y ordenado, experiencia laboral anonimizada, 3 casos SOC nuevos a partir del laboratorio, catálogo de detecciones
- 2026-11-19 — Repaso práctico de ICMP, TTL y ARP con tcpdump: el firewall de Windows bloquea el ping pero ARP delata al host; ARP repetido revela agente Wazuh sin manager → [fundamentos/redes](06-formacion/fundamentos/redes-icmp-ttl-arp-lab.md)
- 2026-11-19 — TryHackMe Networking Core Protocols: DNS, WHOIS, HTTP, FTP, SMTP, POP3 e IMAP hablados a mano; captura DNS propia en la AttackBox → [guía](06-formacion/tryhackme/networking-core-protocols-guia-soc.md)
- 2026-11-20 — TryHackMe Networking Secure Protocols (cierre de la serie de redes, 4/4): descifrado TLS con key log en Wireshark → [guía](06-formacion/tryhackme/networking-secure-protocols-guia-soc.md)
- 2026-11-23 — TryHackMe Wireshark: The Basics: disección por capas, extracción de archivos, Expert Information y filtros → [guía](06-formacion/tryhackme/wireshark-basics-guia-soc.md)
- 2026-11-24 — TryHackMe Tcpdump: The Basics y Nmap: The Basics; repaso de subredes CIDR y segmentación → [tcpdump](06-formacion/tryhackme/tcpdump-basics-guia-soc.md) · [nmap](06-formacion/tryhackme/nmap-basics-guia-soc.md)
- 2026-11-25 — TryHackMe Cryptography Basics y Public Key Cryptography Basics → [cripto](06-formacion/tryhackme/cryptography-basics-guia-soc.md) · [clave pública](06-formacion/tryhackme/public-key-cryptography-guia-soc.md)
- 2026-12-01 — TryHackMe Hashing Basics: funciones hash, colisiones y sal, rainbow tables, reconocimiento de hashes y crackeo con hashcat/John (bcrypt y sha512crypt en una VM sin GPU → John con `--format=crypt`), HMAC e integridad, y diferencia entre hashing, encoding y cifrado → [guía](06-formacion/tryhackme/hashing-basics-guia-soc.md)
- 2026-12-02 — TryHackMe John the Ripper: The Basics: crackeo de hashes crudos (identificar vs forzar formato), NTLM, `/etc/shadow` con `unshadow`, single crack mode, reglas personalizadas, y ZIP/RAR/SSH con las herramientas `X2john` → [guía](06-formacion/tryhackme/john-the-ripper-basics-guia-soc.md)
- 2026-12-02 — TryHackMe CVE-2024-21413 (Outlook Moniker Link): análisis Blue Team de la fuga de credenciales NTLM vía `file://` + `!`; detección con YARA y monitoreo de SMB saliente, y remediación → [guía](06-formacion/tryhackme/cve-2024-21413-moniker-link-guia-soc.md)
- 2026-12-03 — TryHackMe Metasploit (Introduction + Exploitation): ciclo completo de intrusión con msfconsole (recon, `check`, EternalBlue, `migrate`, post-explotación) y msfvenom (payload → handler → sesión); enfoque en los IoCs que deja cada paso (puerto 4444, T1003/T1055, firma SMBv1) y en la mentalidad de resolución de problemas → [guía](06-formacion/tryhackme/metasploit-guia-soc.md)
- 2026-12-04 — BLUELAB: fuerza bruta SMB contra cuenta local (7×4625 + 4624 del compromiso), escalada agregando la cuenta a Administradores; el 4732 no se registraba (auditoría de grupos apagada) → diagnóstico con `auditpol`, corrección y verificación → [LAB-SOC-2026-005](01-casos-soc/LAB-SOC-2026-005-fuerza-bruta-smb-escalada-brecha-4732.md)
- 2026-12-09 — TryHackMe Metasploit: Meterpreter: post-explotación in-memory (migrate, hashdump/SAM, search+cat) sobre compromiso por SMB con psexec; troubleshooting real (arquitectura x86→x64, timed out vs unreachable, "no session"=timing, IP que cambia) y detección Sysmon/Wazuh + MITRE (T1021.002, T1003.001, T1055, T1070.001) → [guía](06-formacion/tryhackme/metasploit-meterpreter-guia-soc.md)
- 2026-12-09 — BLUELAB: intento de movimiento lateral por PsExec con Defender activo, frenado en dos capas (UAC remoto filtra el token de la cuenta local → ACCESS_DENIED; el RID 500 entra pero Defender bloquea el payload); Wazuh detecta el acceso SMB (regla 92106, T1021.002, firedtimes 3). Tuneo previo de Sysmon (EID 8 y 10) → [LAB-SOC-2026-006](01-casos-soc/LAB-SOC-2026-006-psexec-lateral-movement-defensa-en-profundidad.md)
- 2026-12-10 — TryHackMe Blue (EternalBlue / MS17-010): sala resuelta y documentada en dos frentes — guía de la cadena completa en clave defensiva + caso SOC con IoCs reales del ataque y modelo de detección (T1210, T1055, T1003.002, T1083, T1110.002) → [guía](06-formacion/tryhackme/blue-eternalblue-guia-soc.md) · [LAB-SOC-2026-007](01-casos-soc/LAB-SOC-2026-007-eternalblue-ms17-010-deteccion.md)
- 2026-12-12 — TryHackMe Web Application Basics: fundamentos web en clave defensiva — anatomia de URL y HTTP, metodos y verb tampering, status codes como senales de ataque en logs (404 masivo, 200 tras 401, 500), headers de seguridad (CSP/HSTS/nosniff/Secure/HttpOnly) y Broken Access Control (OWASP #1) → [guia](06-formacion/tryhackme/web-application-basics-guia-soc.md)
- 2026-12-15 — TryHackMe JavaScript Essentials: JS desde ciberseguridad — fundamentos; JS interpretado (codigo fuente siempre visible); internal/external y supply chain; abuso de alert/prompt/confirm como PoC de XSS; bypassing control flow (credenciales hardcodeadas en client-side, 'never trust the client'); minify/obfuscate y deobfuscacion (DevTools Pretty print, de4js, CyberChef) → [guia](06-formacion/tryhackme/javascript-essentials-guia-soc.md)
- 2026-12-15 — TryHackMe SQL Fundamentals: bases de datos y SQL desde ciberseguridad — relacional vs NoSQL, tablas/keys, DBMS; DDL, CRUD, clauses (WHERE/ORDER BY/DISTINCT/GROUP BY), operators (LIKE/BETWEEN) y functions (COUNT/SUM/MAX/MIN); lectura SOC (information_schema y SQLi, filtrar logs en un SIEM) → [guia](06-formacion/tryhackme/sql-fundamentals-guia-soc.md)
- 2026-12-15 — TryHackMe Burp Suite: The Basics: framework de testing web en clave defensiva — Proxy (intercept/forward, FoxyProxy vs Burp Browser), Site map/enumeration, Scope (ruido vs senal + autorizacion/ROE), proxying HTTPS como MITM sobre TLS (rogue CA = compromiso, inspeccion TLS corporativa) y Example Attack de Reflected XSS bypasseando filtro client-side (tecnica entendida, ejecucion pendiente); defensas CSP/output encoding → [guia](06-formacion/tryhackme/burp-suite-basics-guia-soc.md)
- 2026-12-17 — Revisión de seguridad autorizada (sanitizada) sobre una app de gestión legacy en producción: inventario de red con nxc, confirmación de tráfico sin cifrar con Wireshark y criptoanálisis chosen-plaintext de la ofuscación de contraseñas (César +10, reversible con CyberChef SUB 0x0A); el servidor devuelve la clave ofuscada por HTTP y las apps se conectan como superusuario. Hallazgos mapeados a CWE/MITRE y reportados por canales internos → [SOC-002](01-casos-soc/SOC-002-revision-seguridad-app-legacy.md)
