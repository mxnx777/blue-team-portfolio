# SOC-002 — Revisión de seguridad de una aplicación de gestión legacy

**Fecha:** 2026-12-17 (America/Santiago)
**Entorno:** sistema real en producción, con autorización escrita (sanitizado)
**Fuente:** revisión iniciada desde una tarea de soporte; evaluación autorizada
**Severidad asignada:** Crítica (contraseñas recuperables + sin cifrado en tránsito)
**Estado:** concluido; correcciones reportadas al responsable del software

> **Política de publicación.** Datos anonimizados: IPs como `192.168.x.x`, sin nombres de personas, empresas ni productos. Se publica la **metodología, el cómo y el porqué**; se omite todo lo que permita identificar el entorno o al proveedor. La divulgación al dueño del software se hizo antes por los canales internos correspondientes.

**Rol:** Blue Team / análisis defensivo. **Herramientas:** NetExec (nxc), Wireshark, CyberChef, SQL Server Management Studio, PowerShell.

---

## 1. Resumen

Evaluación de seguridad autorizada sobre una aplicación de gestión administrativa **legacy** (cliente de escritorio sobre SQL Server, con servicios web) en una red corporativa plana. Se identificó que las **contraseñas se "protegen" con una ofuscación trivial reversible** y que el servidor **las devuelve al cliente**, todo sobre **HTTP sin cifrar**. Además, las aplicaciones se conectan a la base de datos con la **cuenta de superusuario**. Los hallazgos se documentaron con evidencia reproducible, se mapearon a CWE/MITRE y se reportaron por los canales internos para que el proveedor los corrija.

---

## 2. Marco de trabajo (rules of engagement)

- Autorización escrita previa de la jefatura, con condición de resguardar la continuidad operativa.
- Pruebas solo con cuenta propia y credenciales de prueba.
- Sin modificar configuración de la aplicación ni acceder a datos de terceros.
- Límite autoimpuesto: la prueba de concepto se detiene al demostrar la debilidad; no se extrae información de otros usuarios.

---

## 3. Preparar el entorno (Kali en VMware)

**Objetivo:** poner el Kali en la misma red a auditar, sin contaminar el laboratorio.

**Conceptos:**
- Máscara `255.255.255.0` = `/24` = toda la red (se nombra terminada en `.0`, ej. `192.168.x.0/24`).
- Modos de red VMware: NAT y Host-only aíslan la VM; **Bridged (puente)** la conecta como un equipo físico más en la LAN real.

**Pasos:**
1. VM > Settings > Network Adapter > **Bridged**. Marcar "Conectado" y "Conectar al encender". Si no, la interfaz queda `NO-CARRIER` (cable virtual desenchufado).
2. `sudo ip link set eth1 up`
3. `sudo dhcpcd eth1` (en Kali actual; `dhclient` ya no viene)
4. `ip a` → la interfaz debe quedar con IP de la red objetivo y estado `UP`.
5. `ping -c2 192.168.x.3` para confirmar alcance al servidor.
6. Mantener el adaptador del laboratorio desconectado durante la auditoría; revertir al terminar.

**Diagnóstico:** si un escaneo termina en `0:00:00` sin resultados, casi siempre la interfaz no está en la red objetivo. Confirmar con `ip a`.

---

## 4. Inventario de activos por SMB

SMB responde nombre y versión de Windows sin credenciales.

```
nxc smb 192.168.x.0/24 | tee ~/equipos.txt
grep "Build 1904" ~/equipos.txt                         # equipos Windows 10
nxc smb 192.168.x.0/24 2>/dev/null | grep "SMBv1:True"  # SMBv1 activo
nxc smb 192.168.x.10                                     # un host puntual, salida limpia
```

Cada línea trae IP, nombre, build, `signing:True/False` (firma SMB) y `SMBv1:True/None`.

**Por qué importa:** no se puede defender lo que no se sabe que existe. El inventario revela SO fuera de soporte y protocolos obsoletos.

**Nota metodológica:** la salida de `nxc` con varios hilos puede desalinear visualmente la IP de la izquierda con el detalle de la derecha. Para datos fiables, escanear el host puntual o filtrar con `grep`, no leer por alineación.

---

## 5. Señales de MITM en el mapa de red

- `signing:False` → firma SMB desactivada → habilita **NTLM relay**.
- `SMBv1:True` → protocolo obsoleto (familia EternalBlue).
- Línea base ARP del gateway: `arp -a 192.168.x.1`. Si esa MAC aparece en otra IP, posible **ARP spoofing**. Suplantar el gateway permite espiar todo el tráfico hacia internet; suplantar un servidor, el tráfico hacia él.

---

## 6. ¿El tráfico viaja cifrado? (Wireshark, paso a paso)

**Concepto clave:** en una red con **switch**, cada equipo solo recibe SU propio tráfico (el switch no reparte todo a todos). Por eso, desde una tercera máquina no verías el login de otro sin hacer ARP spoofing (ponerte al medio), que **no se hace en producción** porque corta la conexión de la víctima. La prueba limpia es capturar TU PROPIO login, en el equipo donde corre la app.

**Instalación:**
1. Descargar Wireshark del sitio oficial (`wireshark.org` > Download > Windows x64 Installer).
2. En el instalador, aceptar **Npcap** (el driver que permite capturar). Sin eso, Wireshark no "oye" la red.

**Captura:**
3. Abrir Wireshark como administrador. En la pantalla inicial aparece la lista de interfaces; cada una con un mini-gráfico. Elegir la **Ethernet** activa (la que muestra movimiento y tiene la IP de la LAN), no la VPN ni la de loopback.
4. (Opcional, para capturar limpio) poner un **filtro de captura** en el recuadro verde: `host 192.168.x.3`. Así solo graba tráfico del servidor.
5. Empezar la captura (aleta azul) y **hacer login en la aplicación** con la cuenta propia.
6. Detener la captura (cuadrado rojo).

**Análisis:**
7. Aplicar un **filtro de visualización** (barra superior; si queda en rojo, la sintaxis está mal): `ip.addr == 192.168.x.3`. Nota: la IP sola no es filtro válido; hay que usar `ip.addr ==`.
8. Mirar la columna **Protocol**:
   - `HTTP` → el servicio va **sin cifrar** (en TLS/HTTPS verías `TLS`, no el contenido).
   - `TDS` → protocolo de SQL Server.
   - `TCP` "pelado" → mirar los paquetes de mayor `Length` (los que llevan datos).
9. Filtrar los envíos: `http.request.method == "POST" && ip.addr == 192.168.x.3`. Revisar la cabecera **SOAPAction** de cada POST para distinguir la operación. Ojo: puede haber una llamada que **cierra** sesión (solo manda identificador) y otra que la **inicia** (la que trae/valida credenciales). La de cierre no tiene la clave; buscar la de inicio.
10. Para ver la conversación completa de un paquete: clic derecho > **Follow > HTTP Stream**. Ahí se lee el XML (SOAP) de ida y vuelta.
11. Buscar el campo de contraseña directamente en toda la captura: filtro `frame contains "Clave"` (probar también `"Pass"`, `"password"`; las mayúsculas importan).

**Hallazgo:** el servicio responde por **HTTP (puerto 80)**. En el cuerpo SOAP de la respuesta del servidor se leen, en claro, datos personales del usuario y el campo de contraseña (ofuscada, ver sección 7). Es decir, el servidor **devuelve la contraseña al cliente**, algo que un sistema bien diseñado nunca hace.

> **Al documentar con capturas: tapar con recuadro negro los datos personales y el valor de la contraseña.** La evidencia es que el campo viaja legible, no cuál es su valor.

---

## 7. Criptoanálisis del "cifrado" de contraseñas (chosen-plaintext)

**Método:** elegir contraseñas conocidas, ver cómo quedan, deducir la transformación (*chosen-plaintext analysis*).

1. Fijar una clave de prueba conocida que cumpla la política (8+ caracteres y un número). Ej. `AAAAAAAA1?`.
2. Capturar el valor devuelto. Ej. `KKKKKKKK;I`.
3. Comparar en ASCII:
   - `A`(65)→`K`(75) = +10
   - `1`(49)→`;`(59) = +10
   - `?`(63)→`I`(73) = +10
4. Es un corrimiento **+10 por byte** (César). Se revierte restando 10.
5. Verificar en CyberChef: operación **SUB**, Key `0a` (hex). Entrada = valor cifrado → salida = la contraseña original.

**Trampa que vale documentar:** probar primero `XOR 0x0A` coincide en `A` y `1`, pero falla en `?` (da `C`). Eso demuestra que la operación real era SUMA, no XOR. **Lección:** validar la hipótesis con un carácter que distinga ambas operaciones.

**Conclusión:** no es cifrado, es ofuscación trivial reversible en segundos con una herramienta pública. Y el solo hecho de que el servidor devuelva la contraseña (aunque ofuscada) indica almacenamiento en formato recuperable, no un hash de un solo sentido.

---

## 8. Verificaciones en SQL Server (solo lectura)

```sql
-- ¿con qué usuario se conectan las apps?
SELECT login_name, host_name, program_name
FROM sys.dm_exec_sessions WHERE is_user_process = 1;

-- política de la cuenta de superusuario
SELECT name, is_policy_checked, is_expiration_checked
FROM sys.sql_logins WHERE name = 'sa';

-- ¿conexiones cifradas?
SELECT encrypt_option, COUNT(*) FROM sys.dm_exec_connections GROUP BY encrypt_option;

-- escalada por TRUSTWORTHY
SELECT name, is_trustworthy_on FROM sys.databases WHERE database_id > 4;
```

Resultado observado: la mayoría de las conexiones usaban la cuenta de superusuario (`sa`), esta sin política de contraseña, y la mayoría de las conexiones sin cifrar (`encrypt_option = FALSE`).

---

## 9. Respaldo seguro antes de pruebas (SQL, COPY_ONLY)

Respaldo que no altera la cadena ni pisa los backups programados, con verificación:

```sql
SET NOCOUNT ON;
DECLARE @name sysname, @file nvarchar(4000);
DECLARE @path nvarchar(400) = N'C:\Backups\MANUAL_' + FORMAT(GETDATE(),'yyyyMMdd_HHmm') + N'\';
EXEC master.sys.xp_create_subdir @path;
DECLARE c CURSOR LOCAL FAST_FORWARD FOR
  SELECT name FROM sys.databases
  WHERE database_id <> 2 AND state_desc='ONLINE' AND source_database_id IS NULL;
OPEN c; FETCH NEXT FROM c INTO @name;
WHILE @@FETCH_STATUS=0 BEGIN
  SET @file=@path+REPLACE(@name,N' ',N'_')+N'.bak';
  BACKUP DATABASE @name TO DISK=@file WITH COPY_ONLY, INIT, COMPRESSION, CHECKSUM, STATS=25;
  RESTORE VERIFYONLY FROM DISK=@file WITH CHECKSUM;
  FETCH NEXT FROM c INTO @name;
END
CLOSE c; DEALLOCATE c;
```
Luego copiar la carpeta a OTRO equipo. Buena práctica antes de que un tercero intervenga datos en producción.

---

## 10. Firma SMB: de `signing:False` a `signing:True` (hardening propio)

### Qué es y por qué importa

Cuando dos equipos Windows comparten carpetas hablan por **SMB** (Server Message Block). Cada mensaje puede ir **firmado** o no:
- **Firmado** = lleva un sello criptográfico; si alguien lo altera en el camino, el receptor lo rechaza.
- **Sin firmar** = nadie verifica integridad ni origen.

Con la firma desactivada se habilita el **NTLM relay**: el atacante se pone al medio (típicamente con ARP spoofing), captura una autenticación legítima y la **reenvía** a otro equipo para entrar sin saber la contraseña. La firma SMB invalida ese ataque, porque el relay no puede firmar en nombre de la víctima.

### Qué validar en el servidor

```powershell
Get-SmbServerConfiguration | Select EnableSecuritySignature, RequireSecuritySignature
```
- `EnableSecuritySignature` → el servidor **ofrece** firmar.
- `RequireSecuritySignature` → el servidor **exige** firmar (rechaza a quien no firme). **Este es el que de verdad protege.**

### Cómo se llega a `signing:True`, por pasos y por qué en ese orden

**Paso 1 — Permitir (inofensivo, se puede en el día):**
```powershell
Set-SmbServerConfiguration -EnableSecuritySignature $true -Force
```
Al solo *ofrecer*, los clientes modernos empiezan a firmar solos; uno antiguo que no sepa, simplemente no firma y **sigue conectando**. No corta a nadie.

**Paso 2 — Exigir (en ventana de mantención):**
```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
```
Al *exigir*, un equipo que no pueda firmar queda fuera. Por eso se hace fuera de horario crítico y se verifica de inmediato que sigan funcionando los servicios que usan carpetas compartidas (por ejemplo, los respaldos). Reversible:
```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $false -Force
```

### Verificación (medir-cambiar-medir)

Volver a escanear desde Kali y comprobar que el servidor figura con `signing:True`:
```
nxc smb 192.168.x.3
```

### Relacionado: SMBv1 y RDP

```powershell
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol | Select State
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol   # pide reinicio; confirmar que nada viejo dependa de SMBv1
Test-NetConnection 192.168.x.3 -Port 3389                          # ¿RDP expuesto? False = cerrado (correcto)
```

---

## 11. Hallazgos y CWE

| # | Hallazgo | CWE | Responsable |
|---|----------|-----|-------------|
| 1 | Contraseñas con ofuscación trivial (+10) y devueltas al cliente | CWE-257 / CWE-327 | Software |
| 2 | Apps conectadas a la BD como superusuario | CWE-250 | Software |
| 3 | Comunicación sin cifrar (HTTP / SQL sin TLS) | CWE-319 | Software |
| 4 | Ejecutables sin firma de código reconocida | — | Software |
| 5 | SMBv1 en una estación + firma SMB desactivada | — | Hardening propio |

---

## 12. MITRE ATT&CK

**Técnicas demostradas en la evidencia:**
- **T1046 — Network Service Discovery:** enumeración de servicios SMB en la red con `nxc`.
- **T1018 — Remote System Discovery:** inventario de equipos y versiones de SO.
- **T1040 — Network Sniffing:** captura del propio login, que expuso credenciales y datos en claro.

**Técnicas posibles (NO ejecutadas; habilitadas por los hallazgos):**
- **T1557 — Adversary-in-the-Middle / NTLM relay:** habilitado por `signing:False`. No realizado.
- **T1210 — Exploitation of Remote Services:** superficie por SMBv1. No explotado.

---

## 13. Ángulo defensivo (Blue Team): detección

- **NSM (Zeek/Suricata):** alertar credenciales o PII sobre HTTP interno; detectar SMBv1; detectar MAC del gateway duplicada (ARP spoofing).
- **SQL Server:** auditar inicios de sesión del superusuario desde estaciones.
- **Línea base:** inventario periódico de SO y servicios para detectar equipos fuera de soporte.

---

## 14. Lecciones aprendidas

- La autorización escrita y el alcance acotado son parte del trabajo, no un trámite.
- Un hallazgo de una sola corrida, o leído por alineación visual, no es evidencia: confirmar con prueba dirigida y reproducible.
- Calibrar la severidad al dato real: no es lo mismo "texto plano" que "cifrado reversible". Afirmar de más resta credibilidad.
- Divulgación responsable: reportar primero al dueño del software por los canales correctos; publicar el caso de forma anonimizada.
