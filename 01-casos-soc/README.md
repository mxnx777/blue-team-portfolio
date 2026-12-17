# Casos SOC

Cada caso sigue la [plantilla estándar](PLANTILLA-CASO-SOC.md). Los casos nuevos se agregan **al final** de la tabla.

| ID | Fecha | Caso | Origen | MITRE | Habilidad SOC principal |
|---|---|---|---|---|---|
| [SOC-001](SOC-001-reconocimiento-web-apache.md) | 2026-11-03 | Reconocimiento web y correlación con logs Apache | Prueba autorizada, sanitizada | T1595.003 | Análisis de logs web a escala (14.516 registros) |
| [LAB-SOC-2026-001](LAB-SOC-2026-001-fuerza-bruta-login-tryhackme.md) | 2026-11-03 | Fuerza bruta contra login | TryHackMe (simulación) | T1110.001 | Flujo N1 completo + threat intelligence |
| [LAB-SOC-2026-002](LAB-SOC-2026-002-escaneo-smb-listen-vs-filtered.md) | 2026-10-30 | Escaneo SMB: LISTEN en el endpoint, `filtered` en Nmap | Laboratorio BLUELAB | T1046 | Correlación red ↔ endpoint ↔ firewall |
| [LAB-SOC-2026-003](LAB-SOC-2026-003-fallo-kerberos-4771-brecha-visibilidad.md) | 2026-08-26 | Fallo Kerberos invisible: brecha de auditoría en el DC | Laboratorio BLUELAB | T1110.001 | Detectar y corregir brechas de visibilidad |
| [LAB-SOC-2026-004](LAB-SOC-2026-004-triage-alertas-wazuh-falsos-positivos.md) | 2026-08-27 | Triage de alertas Wazuh: falsos positivos del propio agente | Laboratorio BLUELAB | T1087 · T1070.004 | Triage y clasificación de alertas SIEM |
| [LAB-SOC-2026-005](LAB-SOC-2026-005-fuerza-bruta-smb-escalada-brecha-4732.md) | 2026-12-04 | Fuerza bruta SMB contra cuenta local, escalada a Administradores y brecha de auditoría (4732) | Laboratorio BLUELAB | T1046 · T1110.001 · T1098 | Cadena ataque→detección + detectar y corregir brecha de visibilidad |
| [LAB-SOC-2026-006](LAB-SOC-2026-006-psexec-lateral-movement-defensa-en-profundidad.md) | 2026-12-09 | Movimiento lateral por PsExec frenado por defensa en profundidad (UAC remoto + Defender) y detección SMB en Wazuh | Laboratorio BLUELAB | T1021.002 | Validación de detección + defensa en profundidad + tuneo de Sysmon (EID 8/10) |
| [LAB-SOC-2026-007](LAB-SOC-2026-007-eternalblue-ms17-010-deteccion.md) | 2026-12-10 | Explotación de EternalBlue (MS17-010) sobre SMBv1: cadena ofensiva observada y modelo de detección | TryHackMe (sala Blue) | T1210 · T1055 · T1003.002 · T1083 · T1110.002 | Cadena ofensiva→detección + mitigación de MS17-010 |
| [SOC-002](SOC-002-revision-seguridad-app-legacy.md) | 2026-12-17 | Revisión de seguridad de app de gestión legacy: contraseñas con ofuscación trivial (César +10) devueltas por HTTP, conexión como superusuario, sin cifrado | Prueba autorizada, sanitizada | T1046 · T1018 · T1040 | Criptoanálisis chosen-plaintext + análisis de tráfico (Wireshark) + inventario (nxc) + hardening SMB |

## Próximos casos (en preparación)

| Caso | Base ya hecha | Qué falta |
|---|---|---|
| Reconocimiento de AD vía LDAP con cuenta estándar | [lab 12](../02-laboratorio/12-reconocimiento-ad-ldap-cuenta-estandar.md): enumeración de usuarios, grupos y SPN con `ldapsearch` | Repetir con auditoría del DC activa y ver qué deja en Security/Wazuh (por validar) |

## Convención de IDs

- `SOC-NNN` → prácticas sobre sistemas reales con autorización (siempre sanitizadas).
- `LAB-SOC-AAAA-NNN` → laboratorio propio o plataformas de práctica.
