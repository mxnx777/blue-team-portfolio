# TryHackMe — John the Ripper: The Basics

**Fecha:** 2 de diciembre de 2026 · **Ruta:** Cyber Security 101 → John the Ripper
**Propósito:** usar John the Ripper (versión Jumbo) para crackear hashes de distintos tipos: hashes crudos, autenticación de Windows (NTLM), `/etc/shadow`, single crack mode, reglas personalizadas, archivos ZIP/RAR protegidos y claves SSH. Con lectura SOC.

> Sin flags ni contraseñas literales de la sala. Comandos y ejemplos propios o genéricos.

## 1. Diccionario de siglas

| Sigla | Nombre en inglés | Significado |
|---|---|---|
| JtR | John the Ripper | Herramienta de crackeo de hashes |
| NTLM / NThash | NT LAN Manager / NT hash | Hash de contraseñas de Windows (variante de MD4) |
| LM | LAN Manager | Hash de Windows antiguo y débil |
| SAM | Security Account Manager | Donde Windows guarda los hashes |
| NTDS.dit | NT Directory Services | Base de datos de Active Directory con los hashes del dominio |
| GECOS | General Electric Comprehensive Operating System | 5º campo de `/etc/passwd` (nombre, teléfono, etc.) |
| GPU / CPU | Graphics / Central Processing Unit | Tarjeta gráfica / procesador |
| OOM | Out Of Memory | El sistema mata un proceso por falta de RAM |
| PoC | Proof of Concept | Prueba de concepto |

## 2. Qué es John y sus modos

**John the Ripper** prueba muchísimas contraseñas candidatas, las hashea y las compara con el hash objetivo (ataque de diccionario / fuerza bruta). Usamos la versión **Jumbo**, que trae todos los formatos y las herramientas `zip2john`, `rar2john`, `ssh2john`.

Verificar que es Jumbo:
```bash
john        # la primera línea debe decir "John the Ripper 1.9.0-jumbo-1"
```

**Modos principales:**
- **Wordlist mode:** prueba palabras de una lista (`rockyou.txt`).
- **Single crack mode:** genera candidatos a partir del propio usuario (word mangling).
- **Reglas (rules):** deforma las palabras según patrones que defines.

## 3. Sintaxis básica

```bash
# Automático (John adivina el tipo — POCO CONFIABLE)
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Formato específico (lo recomendado: identificas y fuerzas)
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Ver lo ya crackeado (del potfile)
john --show hash.txt

# Listar/buscar formatos
john --list=formats | grep -iF "md5"
```

**El prefijo `raw-`:** los hashes estándar sin sal llevan prefijo `raw-` (`raw-md5`, `raw-sha1`, `raw-sha256`).

## 4. La lección más importante: identificar, no adivinar

El auto-detect de John **no es confiable**. Si le das un hash crudo, puede elegir mal (típicamente agarra `LM`) y terminar en `0g` (0 crackeados) mostrando basura.

**Cómo reconocer el tipo por el largo:**

| Caracteres hex | Tipo | `--format=` |
|---|---|---|
| 32 | MD5 (o NTLM, según contexto) | `raw-md5` / `nt` |
| 40 | SHA-1 | `raw-sha1` |
| 64 | SHA-256 | `raw-sha256` |
| 128 | SHA-512 **o** Whirlpool | `raw-sha512` / `whirlpool` |

- **Señal de que John adivinó mal:** una catarata de *"detected X, but also recognized as Y, Z..."* que termina en `0g`.
- **MD5 y NTLM miden igual (32 hex):** no se distinguen por el hash, solo por el **origen** (web → MD5; Windows/SAM → NTLM).
- **SHA-512 y Whirlpool miden igual (128 hex):** se prueba uno y si da `0g`, el otro.
- **Que John "cargue" un hash no significa que acertó el tipo.** Solo el crackeo exitoso (`1g`) lo confirma.

## 5. Hashes de autenticación de Windows (NTLM)

NTLM es el hash de Windows moderno, guardado en la **SAM** (o en **NTDS.dit** en Active Directory). Se extrae con herramientas como Mimikatz.

```bash
john --format=nt --wordlist=/usr/share/wordlists/rockyou.txt ntlm.txt
```

- Formato en John: **`nt`**.
- **No se distingue de MD5 por el largo** (32 hex); lo sabes por el contexto (viene de Windows).
- **Pass the Hash:** muchas veces ni hace falta crackearlo — el hash se usa directo para autenticarse. Robar NTLM es grave porque el hash *es* la llave.
- MITRE: volcado de SAM/NTDS = **T1003**; pass-the-hash = **T1550.002**.

## 6. Hashes de `/etc/shadow` (Linux)

`/etc/shadow` guarda los hashes de Linux (solo root lo lee). John necesita combinarlo con `/etc/passwd` usando **unshadow**:

```bash
unshadow [passwd] [shadow] > unshadowed.txt
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

- **Los hashes de shadow llevan prefijo**, así que el auto-detect SÍ es confiable aquí: `$6$` = sha512crypt, `$2a$` = bcrypt, `$y$` = yescrypt, `$1$` = md5crypt.
- Si un archivo ya trae la línea de passwd + la de shadow juntas, no necesitas `unshadow`: John lo crackea directo.
- **sha512crypt ≠ raw-sha512.** El primero (`$6$`) lleva sal + miles de iteraciones; el segundo es SHA512 puro. Si fuerzas `raw-sha512` sobre un `$6$`, falla.

## 7. Single Crack Mode (word mangling)

Genera candidatos deformando el **nombre de usuario** (no usa diccionario). Explota contraseñas basadas en el propio nombre.

```bash
john --single --format=raw-md5 archivo.txt
```

- **Requisito clave:** el archivo debe tener el usuario pegado adelante del hash → `usuario:HASH`. Si no, John no sabe qué deformar.
  ```bash
  echo "joker:$(cat ARCHIVO)" > joker.txt
  ```
- Ejemplo de mangling: `joker` → `Joker1`, `J0ker`, `joker!`, `Jok3r`...
- **GECOS:** John también deforma el 5º campo de `/etc/passwd` (nombre completo, etc.) cuando crackea shadow en single mode.

## 8. Reglas personalizadas (Custom Rules)

Se definen en `john.conf`. Explotan la **predictibilidad de la complejidad**: la gente pone mayúscula al inicio y número+símbolo al final (`Polopassword1!`).

- `[List.Rules:Nombre]` → nombra la regla.
- `Az` → agrega al final; `A0` → agrega al inicio; `c` → capitaliza.
- Conjuntos: `[0-9]` números, `[A-Z]` mayúsculas, `[a-z]` minúsculas, `[!£$%@]` símbolos.
- Ejemplo: `cAz"[0-9] [!£$%@]"` → `Polopassword1!`.
- Llamarla: `john --wordlist=... --rule=Nombre archivo.txt`.

**Lectura SOC:** una política de "1 mayúscula + 1 número + 1 símbolo" es débil (todos hacen `Nombre1!`). Protege más la **longitud** (frases largas) que la complejidad obligada.

## 9. Archivos protegidos y claves SSH (patrón `X2john`)

Mismo patrón para los tres: una herramienta **extrae** el hash del archivo, y John lo crackea.

```bash
# ZIP
zip2john secure.zip > zip_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
unzip secure.zip        # con la clave, para leer el contenido

# RAR
rar2john secure.rar > rar_hash.txt        # o /opt/john/rar2john si no está en PATH
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
unrar x secure.rar

# SSH (clave privada id_rsa con passphrase)
ssh2john id_rsa > id_rsa_hash.txt          # o: python3 /opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```

- Estos hashes llevan prefijo (`$zip2$`, `$pkzip$`, `$rar5$`, `$sshng$`), así que no necesitas `--format`.
- Una clave SSH cifrada se reconoce por `Proc-Type: 4,ENCRYPTED` + `DEK-Info: AES-...` en el archivo.

## 10. Lectura SOC

- **Crackeo offline vs ataque online.** Robar hashes (SAM, shadow, id_rsa) y crackearlos pasa en la máquina del atacante → no se ve en tiempo real. Lo que se detecta es el **robo** (T1003, T1552.004 para claves privadas). El ataque **online** (probar claves contra SSH/RDP/web) sí deja *failed logins* en los logs → **T1110**.
- **Password auditing (defensivo):** correr John contra los propios hashes (con permiso) para detectar claves débiles antes que un atacante.
- **Hallazgos:** `id_rsa` fuera de `~/.ssh` con permisos abiertos; contraseñas que caen con rockyou; una clave privada que aparece en un volcado o log (nunca debería viajar).
- **Movimiento lateral:** un `id_rsa` robado con passphrase débil permite saltar a otras máquinas haciéndose pasar por el dueño.

## 11. Errores propios

| Error | Corrección |
|---|---|
| Confiar en el auto-detect con hashes crudos (`0g` + basura) | Identificar por largo y forzar `--format` |
| Confundir NTLM con MD5 (ambos 32 hex) | Distinguir por el **origen**, no por el hash |
| Forzar `raw-sha512` sobre un `$6$` | Es sha512crypt (lleva sal); usar `crypt`/sha512crypt |
| Typos en nombres de comando (`jhon`, `bycrypt`, `ssh2jhn`) y de archivo (`hashes07`) | **Usar Tab** para autocompletar; copiar/pegar comandos largos |
| Editar la línea `password = input(...)` pensando que ahí va la clave | `input()` pide la clave al ejecutar, no se escribe en el archivo |
| Leer el valor crackeado del rango de candidatos en pantalla | Usar `john --show` para verlo confiable |

## 12. Preguntas de repaso

1. ¿Cómo verificas que tienes la versión Jumbo de John?
2. ¿Por qué no hay que confiar en el auto-detect con hashes crudos?
3. Un hash de 32 hex: ¿cómo decides si es MD5 o NTLM?
4. ¿Qué formato de John se usa para NTLM?
5. ¿Para qué sirve `unshadow`?
6. ¿Qué diferencia hay entre `raw-sha512` y sha512crypt (`$6$`)?
7. En single crack mode, ¿qué hay que hacer con el archivo antes de crackear?
8. ¿Qué explotan las reglas personalizadas?
9. ¿Qué patrón siguen `zip2john`, `rar2john` y `ssh2john`?
10. ¿Cómo distingues una clave SSH cifrada mirando el archivo?

<details>
<summary><strong>Respuestas (abrir después de intentarlo)</strong></summary>

1. Corriendo `john`: la primera línea debe decir `1.9.0-jumbo-1`.
2. Porque elige mal (típico: LM) y termina en `0g` con basura; el hash crudo no tiene prefijo que lo identifique.
3. Por el origen: web/base de datos → MD5; Windows/SAM → NTLM. Por el hash solo, no se puede.
4. `nt`.
5. Combinar `/etc/passwd` y `/etc/shadow` en un archivo que John entiende.
6. `raw-sha512` es SHA512 puro; sha512crypt (`$6$`) lleva sal + miles de iteraciones y es lento a propósito.
7. Pegarle el usuario adelante del hash: `usuario:HASH`.
8. La predictibilidad de la complejidad de las contraseñas (mayúscula al inicio, número+símbolo al final).
9. La herramienta extrae el hash del archivo y John lo crackea.
10. Lleva las líneas `Proc-Type: 4,ENCRYPTED` y `DEK-Info: AES-...`.

</details>
