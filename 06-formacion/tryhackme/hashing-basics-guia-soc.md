# TryHackMe — Hashing Basics

**Fecha:** 1 de diciembre de 2026 · **Ruta:** Cyber Security 101 → Hashing Basics
**Propósito:** funciones hash y sus usos (almacenamiento de contraseñas e integridad), reconocimiento y crackeo de hashes, HMAC y la diferencia entre hashing, encoding y cifrado, con lectura SOC.

> Sin flags ni respuestas literales de la sala. Los ejemplos y comandos son propios o genéricos.

## 1. Diccionario de siglas

| Sigla | Nombre en inglés | Significado |
|---|---|---|
| MD5 | Message Digest 5 | Función hash de 128 bits, insegura (colisiones) |
| SHA | Secure Hash Algorithm | Familia de funciones hash (SHA-1, SHA-256, SHA-512) |
| HMAC | Keyed-Hash Message Authentication Code | Código de autenticación que mezcla un hash con una clave secreta |
| MAC | Message Authentication Code | Código que verifica autenticidad e integridad de un mensaje |
| NTLM | NT LAN Manager | Esquema de hash de contraseñas de Windows (variante de MD4) |
| LM | LAN Manager | Hash de contraseñas antiguo y débil de Windows |
| SAM | Security Accounts Manager | Donde Windows guarda los hashes de contraseñas |
| PBKDF2 | Password-Based Key Derivation Function 2 | Función lenta para derivar claves/hashes de contraseñas |
| KDF | Key Derivation Function | Función que deriva una clave a partir de una contraseña |
| GPU / CPU | Graphics / Central Processing Unit | Tarjeta gráfica / procesador central |
| OOM | Out Of Memory | Cuando el sistema mata un proceso por falta de memoria |

## 2. Qué es un hash

Una **función hash** toma datos de cualquier tamaño y devuelve una cadena de **tamaño fijo** (el *digest* o resumen). Tres propiedades:

- **De una vía (*one-way*):** no se puede revertir para obtener el dato original. No es cifrado.
- **Determinista:** la misma entrada siempre da la misma salida.
- **Efecto avalancha:** si cambia **un solo bit** de la entrada, el hash cambia por completo.

```bash
sha256sum archivo.txt      # SHA256 de un archivo
md5sum archivo.txt         # MD5 (ojo: md5sum, no "md5")
echo -n "hola" | sha256sum # hash de un texto; -n evita el salto de línea final
```

**Tamaños que hay que reconocer:**

| Algoritmo | Caracteres hex | Bits | Bytes |
|---|---|---|---|
| MD5 | 32 | 128 | 16 |
| SHA-1 | 40 | 160 | 20 |
| SHA-256 | 64 | 256 | 32 |
| SHA-512 | 128 | 512 | 64 |

Regla: cada carácter hexadecimal = 4 bits, así que **bits ÷ 4 = caracteres**. Con el número del nombre (SHA-256 → 256 bits) sacas todo.

## 3. Colisiones y efecto palomar

Una **colisión** es cuando dos entradas distintas dan el mismo hash. Son inevitables: hay **infinitas entradas** posibles pero un número **limitado** de salidas (principio del palomar: 21 palomas en 16 casillas → alguna casilla repite). Un buen hash hace que **provocar** una colisión sea prácticamente imposible.

- **MD5 y SHA-1 están rotos:** se pueden fabricar colisiones a propósito. No usar para contraseñas ni para verificar integridad.

## 4. Almacenamiento seguro de contraseñas

Un sistema de login **no necesita** recordar la contraseña, solo verificar que la sabes. Por eso guarda el **hash**, no la contraseña.

**Tres malas prácticas (con su caso real):**

| Práctica | Caso | Qué pasó |
|---|---|---|
| Texto plano | RockYou | Guardaban las contraseñas tal cual; se filtraron 14+ millones → nació `rockyou.txt` |
| Cifrado obsoleto | Adobe | Cifrado reversible viejo y "pistas" en texto plano |
| Hash inseguro | LinkedIn 2012 | SHA-1 **sin sal** |

**La sal (*salt*):** valor aleatorio, **único por usuario**, que se concatena a la contraseña antes de hashear.

- **Sin sal:** dos usuarios con la misma contraseña tienen el mismo hash → crackear uno sirve para ambos, y las *rainbow tables* funcionan.
- **Con sal:** cada hash queda distinto aunque la contraseña sea igual → hay que crackear cuenta por cuenta y las rainbow tables dejan de servir.
- **No es secreta.** Se guarda junto al hash. Su trabajo no es esconderse, es desordenar: aunque el atacante la vea, igual debe crackear cada hash por separado.

**Receta correcta:** algoritmo lento hecho para contraseñas (**Argon2, scrypt, bcrypt o PBKDF2**) + sal única + concatenar + hashear + guardar hash y sal.

**¿Por qué no cifrar las contraseñas?** El cifrado es reversible y necesita una **clave**; quien roba la clave descifra todas de una vez. El hash no tiene clave y no se revierte.

## 5. Reconocer un hash

Las herramientas automáticas (hashID) fallan seguido; **el contexto manda**. Un hash de 32 hex puede ser MD5 o NTLM: si viene de una base de datos web, probablemente MD5; si viene de Windows, NTLM.

**Linux — `/etc/shadow`** (solo root lo lee; antes era `/etc/passwd`, legible por todos). Formato del campo de contraseña: **`$prefijo$opciones$sal$hash`**.

| Prefijo | Algoritmo |
|---|---|
| `$y$` | yescrypt (actual y recomendado) |
| `$6$` | sha512crypt (Linux más antiguo) |
| `$2a$`, `$2b$`, `$2y$` | bcrypt (basado en Blowfish) |
| `$1$` | md5crypt (débil) |

**Windows — SAM:** hashes NTLM; se extraen con herramientas como mimikatz. Leer `/etc/shadow` o volcar la SAM es **T1003 – OS Credential Dumping** en MITRE ATT&CK.

Referencia de modos: **Hashcat Example Hashes** (hashcat.net/wiki/doku.php?id=example_hashes), con Ctrl+F.

## 6. Crackeo de contraseñas

No se "descifra" un hash: se **prueban** millones de candidatos (p. ej. `rockyou.txt`), se hashea cada uno con su sal y se compara con el objetivo. Herramientas: **hashcat** y **John the Ripper**.

**Sintaxis hashcat:**
```bash
hashcat -m <tipo> -a 0 hash.txt /usr/share/wordlists/rockyou.txt
# -m: tipo de hash (0 = MD5, 1400 = SHA256, 3200 = bcrypt, 1800 = sha512crypt)
# -a 0: ataque directo (prueba la lista palabra por palabra)
hashcat -m 1400 hash.txt --show   # muestra lo ya crackeado (del potfile)
```

**Sintaxis John the Ripper:**
```bash
john --format=<formato> --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
john --show hash.txt
# formatos: bcrypt, crypt (genérico del sistema, lee los $6$), raw-md5, raw-sha256 (solo en la versión "jumbo")
```

**GPU vs CPU:** las GPU tienen miles de núcleos y crackean mucho más rápido. **bcrypt, scrypt y yescrypt** están diseñados para ser lentos y para que la GPU no dé ventaja: por eso resisten el crackeo.

**Elección de herramienta (lección práctica):** en una VM con poca RAM y sin GPU, hashcat puede quedarse sin memoria (el sistema lo mata: *Killed*). **John usa CPU y transmite la lista de a poco**, consumiendo mucha menos memoria, así que es la opción correcta en máquinas con pocos recursos. La herramienta se elige según el hardware disponible.

## 7. Integridad y HMAC

**Verificar que un archivo no cambió:** mismo contenido → mismo hash; un bit distinto → hash distinto. Se publica el hash oficial (p. ej. de un ISO) y se compara con `sha256sum` de la copia descargada. También sirve para detectar **duplicados** (mismo hash = mismo archivo).

**HMAC** = hash + **clave secreta**. Un hash pelado prueba solo **integridad**; el HMAC prueba además **autenticidad** (quien lo creó tiene la clave). Sin la clave, nadie puede falsificar un HMAC válido.

- Los dos "pad" (`ipad` = `0x36`, `opad` = `0x5C`) son constantes **públicas y fijas**, no secretas: sirven para mezclar la clave dos veces, en dos rondas.
- Fórmula: `HMAC(K,M) = H((K⊕opad) || H((K⊕ipad) || M))`.

## 8. Hashing vs encoding vs cifrado

| | ¿Se revierte? | ¿Necesita clave? | Para qué |
|---|---|---|---|
| **Hashing** | No (una vía) | No | Integridad y contraseñas |
| **Encoding** | Sí, cualquiera | No | Cambiar de formato (no protege nada) |
| **Cifrado** | Sí, con la clave | Sí | Confidencialidad |

**Encoding** (Base64, Base32, ASCII, UTF-8) solo cambia la forma de los datos; **no es seguridad**.

```bash
echo "TryHackMe" | base64        # codificar
echo "VHJ5SGFja01lCg==" | base64 -d   # decodificar (-d = decode)
```

## 9. Lectura SOC

- **Crackeo offline vs ataque online.** El crackeo de hashes robados ocurre en la máquina del atacante: **no se ve en tiempo real**. Lo que se detecta es el **robo de los hashes** (T1003, lectura de `/etc/shadow` o volcado de SAM). El ataque **online** (probar contraseñas contra un login SSH/RDP/web) sí deja rastro: muchos *failed login* seguidos → **T1110 – Brute Force**.
- **Base64 ≠ cifrado.** Los atacantes lo usan para disfrazar payloads y pasar filtros simples. `powershell -enc <Base64>` es una bandera roja: hay que **decodificar** para ver el comando real.
- **Password auditing (defensivo).** Un equipo Blue Team corre hashcat/John contra los **propios** hashes (con autorización) para detectar contraseñas débiles antes que un atacante.
- **Cadena de custodia.** Hashear la evidencia (una captura, un volcado de memoria) con SHA256: si el hash cambia después, la evidencia fue alterada.
- **Hallazgos de configuración.** MD5/SHA-1 sin sal para contraseñas, o Cisco "type 7" (ofuscación reversible, no hash) en una config, son hallazgos.

## 10. Errores propios

| Error | Corrección |
|---|---|
| Insistir con hashcat en una VM que se quedaba sin RAM (*Killed*) | Cambiar a John the Ripper, más liviano en CPU/memoria |
| `--format=raw-sha256` en un John sin la versión "jumbo" (*Unknown ciphertext format*) | Reconocer que faltaba el formato; usar `--format=crypt`/`bcrypt`, que sí estaban |
| `sha512crypt` no reconocido por nombre | Usar el formato genérico `crypt`, que delega en el `crypt(3)` del sistema y lee los `$6$` |
| Confundir el tamaño del hash con el tamaño del archivo | El tamaño de salida es fijo por algoritmo, no depende del archivo |
| Escribir la respuesta sin leer la palabra clave de la pregunta | Escribir primero "Clave:" y luego la respuesta |

## 11. Preguntas de repaso

1. ¿Por qué un hash no es lo mismo que un cifrado?
2. ¿Cuántos bits de salida tiene MD5? ¿Y SHA-256?
3. ¿Qué es una colisión y por qué es inevitable?
4. ¿Para qué sirve la sal y por qué no necesita ser secreta?
5. ¿Qué algoritmo indica el prefijo `$6$` en `/etc/shadow`? ¿Y `$2a$`?
6. Un atacante crackea en su PC unos hashes que robó. ¿Qué detecta el SOC?
7. ¿Qué le agrega un HMAC a un hash normal y gracias a qué?
8. Verdadero o falso: si un dato viene en Base64, está cifrado.
9. ¿Por qué bcrypt resiste mejor el crackeo por GPU?
10. En una VM con poca RAM y sin GPU, ¿hashcat o John? ¿Por qué?

<details>
<summary><strong>Respuestas (abrir después de intentarlo)</strong></summary>

1. El hash es de una vía y no tiene clave; no se puede revertir. El cifrado es reversible con la clave.
2. MD5 = 128 bits; SHA-256 = 256 bits.
3. Dos entradas distintas con el mismo hash. Inevitable porque hay más entradas posibles que salidas (principio del palomar).
4. Hace que contraseñas iguales den hashes distintos e inutiliza las rainbow tables. No es secreta porque su función es desordenar, no esconderse: aunque se conozca, hay que crackear cada hash por separado.
5. `$6$` = sha512crypt; `$2a$` = bcrypt.
6. El robo de los hashes (T1003, lectura de `/etc/shadow` o volcado de SAM); el crackeo en sí ocurre offline y no se ve.
7. Autenticidad, además de la integridad, gracias a la clave secreta.
8. Falso. Base64 es encoding: reversible sin clave, no protege nada.
9. Está diseñado para ser lento y para que la GPU no dé ventaja sobre la CPU.
10. John: usa CPU y consume mucha menos memoria; hashcat puede quedarse sin RAM y ser matado por el sistema.

</details>
