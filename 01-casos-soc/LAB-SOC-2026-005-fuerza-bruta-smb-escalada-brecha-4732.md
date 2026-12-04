# LAB-SOC-2026-005 — Fuerza bruta SMB contra cuenta local, escalada a Administradores y brecha de auditoría (4732)

**Fecha:** 2026-12-04 (America/Santiago)  
**Entorno:** laboratorio BLUELAB. Kali (`172.31.250.40`) → `LAB-CLIENT01` (Windows 11, `172.31.250.20`, Sysmon + agente Wazuh) → `WAZUH-SRV01` (`172.31.250.30`). `LAB-DC01` apagado; se ataca una cuenta **local** para que la telemetría quede en el endpoint.  
**Fuente de la alerta:** Windows Security Log de `LAB-CLIENT01` vía Wazuh.  
**Severidad asignada:** Alta (compromiso efectivo de la cuenta + brecha de visibilidad en la escalada).  
**Estado:** concluido, brecha corregida y verificada.

## 1. Resumen

Se ejecutó una cadena de ataque realista contra una cuenta local (`soc-victim`): reconocimiento de puertos, fuerza bruta por SMB hasta obtener acceso, y escalada agregando la cuenta al grupo **Administradores**. La fuerza bruta quedó **completamente registrada** (7 × `4625` + el `4624` del compromiso). La escalada, en cambio, **no generó ninguna alerta**: el host no auditaba los cambios de grupos de seguridad. Se identificó la causa con `auditpol`, se corrigió y, al repetir, apareció el evento **4732**.

**Hallazgo principal:** una técnica de consolidación de acceso muy usada (agregarse a Administradores) habría pasado **invisible** para el SIEM.

## 2. Alerta inicial

No hubo alerta externa: es un ejercicio controlado de ataque → detección. El punto de partida fue verificar qué deja cada fase en el SIEM y dónde hay puntos ciegos.

## 3. Evidencia

**Reconocimiento (Kali):**

```bash
nmap -Pn -p 135,139,445,3389 -sV 172.31.250.20
```

| Puerto | Estado | Lectura |
|---|---|---|
| 445/tcp | `open` (microsoft-ds) | SMB expuesto → superficie de ataque |
| 135, 3389/tcp | `filtered` | firewall descartando las sondas |

Banner del host: `signing:True` (SMB signing activo, mitiga relay) · `SMBv1:None` (SMBv1 deshabilitado).

**Fuerza bruta por SMB (T1110):** diccionario corto contra `soc-victim` con `--local-auth`. La herramienta del atacante (`netexec`) reportó *timeouts* en los intentos fallidos, pero **el SIEM registró todos**:

| Hora | Evento | Cantidad | Campos clave |
|---|---|---|---|
| 12:03:58 | `4624` ANONYMOUS LOGON | 1 | Enumeración por sesión nula (lectura del banner) desde `.40` |
| 12:04:27–31 | `4625` | 7 | `LogonType 3` · `NTLM` · `subStatus 0xC000006A` (contraseña incorrecta) · `ipAddress 172.31.250.40` |
| 12:04:33 | `4624` | 1 | `soc-victim` · `NTLM V2` · desde `.40` · **compromiso** |

- **`0xC000006A`** = usuario válido, contraseña incorrecta → el atacante conoce una cuenta existente.
- **7 fallos en ~4 segundos** = firma temporal de automatización.
- **`elevatedToken` = No elevado** en el `4624`: el acceso es de usuario estándar, no administrador.

**Escalada por manipulación de cuenta (T1098):** se agrega `soc-victim` al grupo local Administradores.

> Primera búsqueda de `4732` en Wazuh → **No Results**, pese a que `net localgroup Administradores` confirma que la cuenta **sí** quedó en el grupo. Ausencia de evidencia, no evidencia de ausencia.

**Diagnóstico de la causa:**

```cmd
auditpol /get /subcategory:{0CCE9237-69AE-11D9-BED3-505054503030}
```

Resultado: **"Sin auditoría"** en *Administración de grupos de seguridad* → Windows no generaba el `4732`.

**Corrección y verificación:**

```cmd
auditpol /set /subcategory:{0CCE9237-69AE-11D9-BED3-505054503030} /success:enable
net localgroup Administradores soc-victim /delete
net localgroup Administradores soc-victim /add
```

Repetida la prueba → **Event ID 4732** en `LAB-CLIENT01`:

| Campo | Valor | Interpretación |
|---|---|---|
| `targetUserName` / `targetSid` | `Administradores` / `S-1-5-32-544` | Grupo Administradores integrado (SID bien conocido, universal) |
| `memberSid` | `S-1-5-21-…-1002` | Cuenta local agregada (RID ≥ 1000 = creada a mano) |
| `subjectUserName` | `adm-mxnx` | Quién ejecutó el cambio |

## 4. Análisis

- **Hipótesis principal (confirmada):** la fuerza bruta tuvo éxito y el atacante consolidó acceso agregándose a Administradores.
- **Por qué no había `4732`:** la subcategoría *Security Group Management* estaba sin auditar, no porque el cambio no ocurriera.
- **Regla operativa:** cuando falta la evidencia esperada, primero se valida que la fuente esté configurada para producirla.
- **Sobre la herramienta vs el log:** `netexec` mostró *timeouts* en los intentos fallidos, pero el endpoint los registró igual. Se confía en la telemetría del objetivo, no en la consola del atacante.

## 5. MITRE ATT&CK

Técnicas **demostradas** en la evidencia:

- **T1046 — Network Service Discovery:** `nmap` contra el objetivo.
- **T1110.001 — Password Guessing:** fuerza bruta por SMB (`4625` + `4624`).
- **T1098 — Account Manipulation:** alta en el grupo Administradores (`4732`).

No demostradas (escenario relacionado, fuera de alcance): escalada de privilegios por explotación (requiere foothold interactivo); ejecución remota post-compromiso (bloqueada por falta de privilegios de la cuenta).

## 6. Detección

```text
Fuente: Security Log del endpoint (vía Wazuh)

Fuerza bruta local (SMB):
  SI una misma IP acumula ≥ 10 eventos 4625 (LogonType 3) contra una cuenta en 10 min
  ENTONCES posible fuerza bruta → revisar 4624 posterior desde esa IP (señal de éxito).

Escalada por manipulación de cuenta:
  Event ID 4732/4733 sobre el grupo S-1-5-32-544 (Administradores)
  → alerta siempre: todo cambio en Administradores locales se revisa.
```

Falsos positivos esperados en `4732`: altas legítimas por parte de TI. Mitigación: correlacionar con cuenta que ejecuta (`subjectUserName`) y ventana de cambio autorizada.

## 7. Respuesta

- **En el laboratorio:** se corrigió la causa raíz (auditoría de grupos de seguridad activada).
- **En un entorno real**, ante este patrón: aislar el host, deshabilitar/forzar cambio de contraseña de la cuenta comprometida, revisar membresías de grupos privilegiados, y buscar actividad posterior desde la IP de origen (`172.31.250.40` en el lab).

## 8. Lecciones

- La visibilidad se valida **antes** de necesitarla: provocar el evento y comprobar que llega al SIEM.
- `S-1-5-32-544` es el SID universal del grupo Administradores: reconocerlo acelera el triage.
- La corrección con `auditpol` es local y un dominio gobernado por GPO puede revertirla; el arreglo **permanente** va por GPO (*Advanced Audit Policy → Account Management → Audit Security Group Management → Success*).
- `subStatus 0xC000006A` distingue "cuenta válida, clave mala" de "cuenta inexistente" (`0xC0000064`): dato clave para medir la gravedad.
