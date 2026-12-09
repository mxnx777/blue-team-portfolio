# LAB-SOC-2026-006 — Intento de movimiento lateral por PsExec frenado por defensa en profundidad (UAC remoto + Defender) y detección SMB en Wazuh

**Fecha:** 2026-12-09 (America/Santiago)  
**Entorno:** laboratorio BLUELAB. Kali (`172.31.250.40`) → `LAB-CLIENT01` (Windows 11, `172.31.250.20`, Sysmon + agente Wazuh) → `WAZUH-SRV01` (`172.31.250.30`). `LAB-DC01` apagado; se atacan cuentas **locales** para que la telemetría quede en el endpoint.  
**Fuente de la alerta:** Sysmon y Windows Security Log de `LAB-CLIENT01` vía Wazuh; Historial de protección de Microsoft Defender.  
**Severidad asignada:** Media (intento bloqueado en dos capas, sin compromiso; el valor está en la validación de detección y en el hallazgo de defensa en profundidad).  
**Estado:** concluido (Prueba A, Defender activo). Prueba B (Defender desactivado) y verificación del canal de Defender en el SIEM quedan pendientes.

## 1. Resumen

Se simuló un movimiento lateral con **PsExec** (módulo `windows/smb/psexec` con payload Meterpreter) contra `LAB-CLIENT01`, con **Defender activo**. El intento fue frenado en **dos capas independientes**:

1. Con una cuenta **local admin creada** (`soc-victim`, RID 1002), la autenticación de red fue rechazada con `STATUS_ACCESS_DENIED`. Causa: **UAC Remote Restrictions** filtra el token de las cuentas locales no-RID500 en los logons de red; el `4624` lo confirma con `elevatedToken = No`.
2. Con el **Administrador integrado (RID 500)**, exento de ese filtrado, la autenticación pasó y el payload llegó a ejecutarse, pero **Microsoft Defender lo bloqueó** ("Amenaza bloqueada — Grave"), por lo que el servicio de PsExec no arrancó (`Service failed to start - ACCESS_DENIED`).

No se creó sesión en ningún intento. **Wazuh detectó el acceso SMB** (Sysmon EID 3 → regla `92106`, `T1021.002`, `firedtimes: 3`). Como preparación, se **tuneó Sysmon** para habilitar EID 8 (CreateRemoteThread) y EID 10 (ProcessAccess a `lsass`), que antes estaban ciegos.

**Hallazgo principal:** el ataque fue detenido por **dos controles distintos en dos fases distintas** (acceso y ejecución) — defensa en profundidad real, observada y detectada.

## 2. Alerta inicial

Ejercicio controlado ataque → detección. Punto de partida: validar qué detecta el SIEM ante un intento de movimiento lateral por PsExec, y observar el comportamiento de los controles del endpoint.

## 3. Evidencia

**Preparación — tuneo de Sysmon.** La configuración previa solo cubría `ProcessCreate` (EID 1), `NetworkConnect` (EID 3) y `ProcessTerminate` (EID 5). Se añadieron dos reglas para tapar puntos ciegos de post-explotación:

| Regla añadida | Event ID | Qué caza |
|---|---|---|
| `CreateRemoteThread` (`exclude` vacío) | 8 | Inyección de hilo (`migrate`) |
| `ProcessAccess` (`include`, `TargetImage` = `lsass.exe`) | 10 | Acceso a LSASS (credential dumping) |

> El EID 10 se filtró con `onmatch="include"` sobre `lsass.exe` para alta señal y poco ruido; el EID 8 con `exclude` vacío porque la inyección es anómala de por sí.

**Intento 1 — cuenta local creada (`soc-victim`, RID 1002):**

| Hora (aprox.) | Fuente | Evento | Dato relevante |
|---|---|---|---|
| 16:09 | Metasploit | — | `Authenticating as 'soc-victim'` → `Exploit failed [no-access]: STATUS_ACCESS_DENIED` |
| 16:09 | Security (Wazuh) | `4624` | `LogonType 3` · `NTLM` (`NtLmSsp`) · `ipAddress 172.31.250.40` · **`elevatedToken = %%1843` (No)** |

`%%1843` = token **no elevado** → confirma el filtrado de UAC remoto: la cuenta entró, pero con token de usuario estándar, sin privilegios para crear el servicio de PsExec → `ACCESS_DENIED`.

**Intento 2 — Administrador integrado (RID 500):**

| Hora (aprox.) | Fuente | Evento | Dato relevante |
|---|---|---|---|
| 16:20 | Metasploit | — | `Authenticating as 'administrador'` → `Selecting PowerShell target` → `Executing the payload...` → `Service failed to start - ACCESS_DENIED` |
| 16:20 | Defender (Historial de protección) | Amenaza bloqueada | **"Grave" × 2** — el payload se ejecutó y el AV lo neutralizó |
| 16:20–16:21 | Security (Wazuh) | `4688` | `smartscreen.exe`, `SecurityHealthHost.exe` → procesos de respuesta de Defender activándose |

El segundo `ACCESS_DENIED` es distinto del primero: aquí la autenticación **sí** pasó y el payload **sí** corrió; el servicio murió porque **Defender bloqueó el payload en ejecución**.

**Detección en Wazuh (Sysmon EID 3 → alerta correlacionada):**

| Campo | Valor |
|---|---|
| `rule.id` | `92106` |
| `rule.description` | "Windows System process activity over SMB port – Possible suspicious access to Windows admin shares" |
| `rule.groups` | `sysmon, sysmon_eid3_detections, windows` |
| `rule.level` | 3 |
| `rule.mitre.id` | `T1021.002` |
| `rule.firedtimes` | **3** (los 3 intentos de `exploit`) |
| EID 3 | `SourceIp 172.31.250.40` → `DestinationIp 172.31.250.20` · `DestinationPort 445` (`microsoft-ds`) |

## 4. Análisis

- **Hipótesis principal (confirmada):** intento de movimiento lateral por PsExec con entrega de payload Meterpreter.
- **Por qué falló el intento 1:** *UAC Remote Restrictions*. Toda cuenta local admin con RID ≥ 1000 recibe un token **filtrado** (usuario estándar) en un logon de red; sin privilegios administrativos efectivos, PsExec no puede escribir en `ADMIN$` ni crear el servicio → `ACCESS_DENIED`. El `elevatedToken = No` del `4624` es la prueba en el log.
- **Por qué falló el intento 2:** el **Administrador integrado (RID 500)** está exento del filtrado, así que la autenticación pasó y el payload se ejecutó — pero **Defender lo detectó y lo bloqueó** en ese instante (payload de Metasploit sin ofuscar, altamente firmado), impidiendo que el servicio arrancara.
- **Defensa en profundidad:** dos controles independientes (restricción de token + antivirus) frenaron el ataque en dos fases (acceso y ejecución). Si uno hubiera fallado, el otro contenía.

## 5. MITRE ATT&CK

Técnicas **demostradas** en la evidencia:

- **T1021.002 — Remote Services: SMB/Windows Admin Shares:** el intento de PsExec por SMB, detectado por la regla `92106`.

No demostradas (bloqueadas antes de ejecutarse, por eso fuera de evidencia):

- **T1055 — Process Injection** (`migrate`) y **T1003.001 — LSASS Memory** (`hashdump`): habrían ocurrido en la post-explotación, pero no hubo sesión. Sysmon ya quedó configurado (EID 8 y 10) para cazarlas en la Prueba B.

## 6. Detección

```text
Fuente: Sysmon + Security Log del endpoint (vía Wazuh)

Acceso SMB sospechoso (lateral movement):
  Sysmon EID 3 hacia el puerto 445 desde un host que normalmente no inicia ese tráfico
  → regla Wazuh 92106 (sysmon_eid3_detections) → T1021.002.
  Correlacionar: varias alertas seguidas (firedtimes alto) = intentos repetidos.

Uso remoto de cuenta local:
  4624 LogonType 3, NTLM (NtLmSsp), elevatedToken = No, desde IP de estación
  → cuenta local usada por red con token filtrado (posible intento frenado por UAC remoto).

PsExec (cuando logra crear el servicio):
  7045 (System) / 4697 (Security) con nombre de servicio aleatorio → alertar.

Bloqueo del endpoint (PENDIENTE de validar en el SIEM):
  Canal Microsoft-Windows-Windows Defender/Operational, EID 1116 (detección) / 1117 (acción).
  Verificar que el agente de Wazuh recolecta ese canal; si no, es un punto ciego de visibilidad.
```

Falsos positivos esperados en la regla `92106`: administración legítima por SMB (despliegues, inventario). Mitigación: línea base de qué hosts administran por 445 y en qué ventanas.

## 7. Respuesta

- **En el laboratorio:** el ataque fue contenido por los propios controles del host; no hubo compromiso ni sesión.
- **En un entorno real**, ante la alerta `92106` desde una IP de estación: aislar el origen, revisar logons `4624`/`4625` Type 3 NTLM recientes hacia el destino, buscar creación de servicios (`7045`), y confirmar que el antivirus reportó la detección al SIEM.
- **Hardening:** mantener activas las *UAC Remote Restrictions* (no establecer `LocalAccountTokenFilterPolicy = 1`). Vigilar esa clave de registro: si aparece con valor `1`, puede ser preparación de *lateral movement* con cuentas locales.

## 8. Lecciones y pendientes

- **Defensa en profundidad observada en vivo:** UAC remoto (capa de acceso) + Defender (capa de ejecución). Dos fases, dos controles, dos resultados.
- **`elevatedToken = No` (`%%1843`)** en un `4624` Type 3 delata una cuenta local con token filtrado: distingue "entró pero sin poder" de un compromiso efectivo.
- **El RID 500 está exento del filtrado** → por eso los atacantes buscan el Administrador integrado o habilitan `LocalAccountTokenFilterPolicy`.
- **Dos `ACCESS_DENIED` no son lo mismo:** uno en la autenticación/acceso (token filtrado), otro en el arranque del servicio (bloqueo del AV). Leer *en qué fase* ocurre el error dice qué control actuó.
- **Pendientes:**
  1. Verificar que Wazuh recolecta el canal `Microsoft-Windows-Windows Defender/Operational` (EID 1116/1117). Si no, agregar el `localfile` al agente — el endpoint defiende, pero el SOC debe enterarse.
  2. **Prueba B (Defender desactivado/exclusión):** repetir para obtener sesión y observar la cadena completa de post-explotación —`migrate` (EID 8) y `hashdump`/acceso a LSASS (EID 10)— ahora que Sysmon está tuneado para verla.
