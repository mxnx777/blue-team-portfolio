# TryHackMe — Web Application Basics

**Fecha:** 12 de diciembre de 2026 · **Ruta:** Cyber Security 101 → Web Hacking → Web Application Basics
**Propósito:** entender cómo funciona una aplicación web por dentro —URL, mensajes HTTP, métodos, códigos de respuesta y headers— leído en clave defensiva: qué de cada parte se ataca, qué deja en los logs y cómo se mitiga. Es la base para analizar logs web y cazar ataques en un SOC.

> Enfoque de aprendizaje y detección (Blue Team). **Sin flags ni respuestas literales de la sala.** Acá va el concepto, el inglés técnico y el ángulo defensivo.

## 1. Diccionario de siglas (ES / EN)

| Sigla | Inglés | Significado |
|---|---|---|
| URL | Uniform Resource Locator | Dirección web de un recurso |
| HTTP / HTTPS | HyperText Transfer Protocol (Secure) | Protocolo web (seguro = cifrado) |
| WAF | Web Application Firewall | Filtro que bloquea requests maliciosas |
| CSP | Content-Security-Policy | Lista blanca de fuentes permitidas (anti-XSS) |
| HSTS | Strict-Transport-Security | Fuerza el uso de HTTPS |
| XSS | Cross-Site Scripting | Inyección de scripts en una web |
| SQLi | SQL Injection | Inyección de comandos SQL |
| MIME | Multipurpose Internet Mail Extensions | Tipo/formato de un archivo |

## 2. Anatomía de una web app

- **Front End** (lo que ve el usuario): **HTML** (estructura), **CSS** (estilo), **JavaScript** (lógica en el navegador).
- **Back End** (el motor, no se ve): **Web Server** (aloja y entrega el contenido → *de aquí salen los access logs*), **Database** (guarda datos), **WAF** (filtra ataques), infraestructura (redes, almacenamiento).
- **Tool del cliente:** el **Web Browser** (navegador).

> Blue Team: el **web server** es tu fuente principal de logs; el **WAF** es prevención **y** fuente de detección (sus logs muestran los ataques que frenó: SQLi, XSS, path traversal).

## 3. Anatomía de una URL

```
https://user:pass@sitio.cl:443/ruta/pagina?busqueda=valor#seccion
└scheme┘└──user──┘└─host──┘└port┘└───path───┘└───query───┘└fragment┘
```

| Parte | Qué es | Lectura Blue Team |
|---|---|---|
| **Scheme** | protocolo (`http`/`https`) | HTTPS cifra → en captura no ves el contenido sin descifrar TLS |
| **User** | credenciales en la URL (raro/inseguro) | credenciales en claro = riesgo |
| **Host/Domain** | qué sitio | **typosquatting** (`g00gle.com`) = phishing |
| **Port** | 80 HTTP / 443 HTTPS | puerto raro = servicio inusual |
| **Path** | qué recurso (`/admin`) | `/admin`, `/.env` = objetivos sensibles |
| **Query String** | datos tras `?` (`?id=1`) | **donde viven SQLi / XSS / path traversal** |
| **Fragment** | sección tras `#` | modificable por el usuario → validar |

> Regla: **toda parte que el usuario puede modificar (query, fragment, path) es un punto de ataque.**

## 4. Mensajes HTTP

Es una conversación: el cliente **pide** (request) y el servidor **responde** (response). Ambos usan 4 partes:

1. **Start Line** — request: método + path + versión (`GET /login HTTP/1.1`); response: versión + status code (`HTTP/1.1 200 OK`).
2. **Headers** — pares **clave-valor** (`Content-Type: text/html`): la clave dice *qué* es el dato, el valor es el dato.
3. **Empty Line** — divisor entre headers y body.
4. **Body** — el contenido (formulario enviado, o la página devuelta).

> Blue Team clave: en un `GET` el dato va en la **URL** (sale en el access log); en un `POST` va en el **body** (el access log normal **no lo registra**) → para cazar ataques en logins/formularios necesitas el **WAF** o inspección de la petición.

## 5. HTTP Request: métodos

| Método | Qué hace | Riesgo / nota de seguridad |
|---|---|---|
| **GET** | lee/obtiene datos (van en la URL) | no poner tokens/passwords en la URL (quedan en claro) |
| **POST** | envía datos (crea/actualiza, van en el body) | validar input → SQLi/XSS |
| **PUT** | crea o reemplaza un recurso | exigir autorización antes de aceptar |
| **DELETE** | elimina un recurso | solo usuarios autorizados |
| **PATCH** | actualiza parte de un recurso | validar datos |
| **HEAD** | como GET pero solo headers | — |
| **OPTIONS** | lista qué métodos permite el server | deshabilitar si no se usa (ayuda al recon) |
| **TRACE** | muestra métodos, para debug | deshabilitar por seguridad |
| **CONNECT** | crea túnel seguro (HTTPS) | — |

> Blue Team: en los logs el método es lo primero que miras. `PUT`/`DELETE` donde no deberían = intento de subir webshell o borrar/defacear. Ráfaga de `OPTIONS` = recon. Abusar de métodos mal configurados = **HTTP verb tampering**.

**Request Line:** `METHOD /path HTTP/version`. **Versión más usada: HTTP/1.1** (trajo *persistent connections* y *chunked transfer encoding*).

## 6. HTTP Request: headers y body

**Headers comunes:** `Host` (qué sitio del servidor — *virtual hosting*), `User-Agent` (qué navegador), `Referer` (de dónde viene), `Cookie` (datos guardados), `Content-Type` (formato del dato).

**Formatos del body:**

| Formato | Uso | Riesgo que miras |
|---|---|---|
| `x-www-form-urlencoded` | formularios simples (`key=value&...`) | SQLi, XSS |
| `multipart/form-data` | **subir archivos/binarios** | **subida de webshell** |
| `application/json` | APIs modernas | inyección en API |
| `application/xml` | APIs/legacy | **XXE** (XML External Entity) |

> Blue Team de oro: un **`User-Agent`** tipo `sqlmap`, `Nikto` o `curl` en los logs = herramienta de ataque, no un usuario real. Detección N1 fácil y efectiva.

## 7. HTTP Response: status codes

La **Status Line** = versión + código + *reason phrase* (`HTTP/1.1 404 Not Found`).

| Categoría | Significado | Lectura SOC |
|---|---|---|
| **1xx** Informational | "sigue" | raro |
| **2xx** Success (200 OK) | funcionó | `200` en `/admin` o tras muchos fallos = acceso exitoso |
| **3xx** Redirect (301/302) | se movió | cadenas raras = redirect abuse |
| **4xx** Client Error | error del cliente | ver abajo |
| **5xx** Server Error (500) | se rompió el server | pico de `500` = inyección rompiendo la app o DoS |

**Los 4xx clave:** `401` falta auth · `403` sin permiso · `404` no existe (**muchos 404 seguidos = directory brute-forcing** con gobuster/dirb) · `429` rate limit (fuerza bruta frenada).

> La regla: **no es el código suelto, es el volumen + la secuencia.** 300 `404` juntos = scan. 50 `401` seguidos de un `200` = compromiso.

## 8. HTTP Response: headers y seguridad

- **Server** → delata software/versión (`nginx`) → el atacante busca exploits para esa versión (*banner grabbing*). **Quitarlo/ocultarlo.**
- **Set-Cookie** → debe traer **`Secure`** (solo HTTPS) + **`HttpOnly`** (JavaScript no la lee → protege la sesión aun con XSS) + ideal `SameSite`.
- **Location** → usado en redirects; si no se valida → **open redirect** (phishing).
- **Cache-Control: no-cache** → evita cachear info sensible.

**Security Headers (los de una auditoría):**

| Header | Qué hace |
|---|---|
| **Content-Security-Policy (CSP)** | lista blanca de fuentes → mitiga XSS (`script-src` define de dónde cargan scripts) |
| **Strict-Transport-Security (HSTS)** | fuerza HTTPS (`includeSubDomains` lo extiende a subdominios) |
| **X-Content-Type-Options: nosniff** | el navegador no adivina el MIME type (evita MIME sniffing) |
| **X-Frame-Options** | contra **clickjacking** (enmarcar tu sitio) |
| **Referrer-Policy** | controla cuánta info de origen se filtra al salir |

> Herramienta: **securityheaders.io** escanea cualquier sitio público y reporta qué headers faltan → mini-assessment listo (escaneo pasivo, no invasivo). Un sitio con nota **F** = todos los headers faltando = hallazgos de hardening directos.

## 9. Práctica: hacer requests a mano

Con `curl` o un cliente HTTP se arman requests manualmente eligiendo método, URL y body:
- `GET /api/users` → lee la lista.
- `POST /api/user/2` con body `country=US` → actualiza (el dato va en el body).
- `DELETE /api/user/1` → elimina.

> **Hallazgo Blue Team principal:** si una API deja **actualizar y borrar sin autenticación ni permisos**, eso es **Broken Access Control** — el **#1 del OWASP Top 10**. Los "reminders" de cada método (PUT/DELETE: *only authorised users*) son exactamente esta mitigación.

## 10. Preguntas de repaso (sin respuestas literales)

1. ¿En qué parte de la URL se esconden normalmente SQLi y XSS, y por qué?
2. ¿Dónde viaja la contraseña en un `POST /login`: URL o body? ¿Qué implica eso para el log que debes mirar?
3. Ves 300 `404` desde una IP en segundos. ¿Qué ataque es?
4. Ves un `200` tras 50 `401`. ¿Qué pasó?
5. Nombra las dos flags que debe tener una cookie segura y qué protege cada una.
6. ¿Qué hace el header `Server` que lo convierte en un riesgo, y cuál es la mitigación?
7. ¿Qué es Broken Access Control y por qué el ejercicio de la API lo demuestra?

## 11. Errores propios (para no repetirlos)

- Confundí el endpoint: usé `/api/users/2` (plural) cuando era `/api/user/2` (singular) → me salió un **`404` "Cannot find page"**. Lección: **leer el status code y que él me guíe**, en vez de volver a probar a ciegas. El 404 ya decía "ruta mala".
- Mandé el update con método `GET` cuando debía ser `POST`.
- (De la sesión de puertos) confundí DNS con el `55` cuando es el **`53`**.
- **Patrón a trabajar:** la precisión al detalle (un carácter, un dígito cambian todo). En ciberseguridad el detalle es el trabajo; es músculo entrenable, no defecto.

## 12. Glosario de inglés técnico

| Inglés | Pronunciación aprox. | Traducción |
|---|---|---|
| request / response | rikuést / rispóns | petición / respuesta |
| header / body | jéder / bódi | cabecera / cuerpo |
| key-value pair | kí-váliu per | par clave-valor |
| endpoint | éndpoint | recurso de la API |
| status code / reason phrase | stéitus coud / ríson fréis | código de estado / frase explicativa |
| to retrieve / to fulfil | ritríiv / fulfíl | obtener / cumplir |
| flag (de cookie) | flag | bandera/opción |
| to sanitise / to mitigate | sánitais / mítigueit | limpiar / mitigar |
| banner grabbing | — | sacar la versión de un servicio |
| broken access control | — | control de acceso roto |
