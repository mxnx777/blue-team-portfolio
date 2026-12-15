# TryHackMe — Burp Suite: The Basics

**Fecha:** 15 de diciembre de 2026 · **Ruta:** Cyber Security 101 → Web Hacking → Burp Suite: The Basics
**Propósito:** entender Burp Suite —el framework estándar de testing de aplicaciones web— y su núcleo, el **Burp Proxy**, desde una perspectiva de ciberseguridad: cómo intercepta/modifica tráfico HTTP(S), qué rastro deja y cómo se usa tanto para atacar como para defender/testear lo propio.

> Enfoque de aprendizaje y detección (Blue Team). **Sin flags ni respuestas literales de la sala.** Acá van los conceptos, el inglés técnico y el ángulo defensivo.

## 1. Diccionario de siglas (ES / EN)

| Sigla | Inglés | Significado |
|---|---|---|
| XSS | Cross-Site Scripting | Inyección de JS malicioso en una web |
| PoC | Proof of Concept | Prueba de que algo es explotable |
| CA | Certificate Authority | Autoridad certificadora (firma certificados TLS) |
| TLS | Transport Layer Security | Cifrado de HTTPS |
| MITM | Man-in-the-Middle | Atacante/herramienta en el medio del tráfico |
| ROE | Rules of Engagement | Reglas/alcance autorizado de un pentest |

## 2. Qué es Burp Suite y sus ediciones

Framework en Java para **web app penetration testing**. Captura y permite manipular **todo el tráfico HTTP/HTTPS** entre el navegador y el servidor. Testea web, **mobile** y **APIs**.

| Edición | Qué es |
|---|---|
| **Community** (gratis) | manual, con límites (fuzzer *rate-limited*). La de este room. |
| **Professional** (pago) | scanner automático, fuzzer sin límite, Collaborator, guardar proyectos |
| **Enterprise** (pago) | vive en un servidor, **escaneo continuo** (como Nessus, pero para web) |

## 3. Features de Burp Community

| Tool | Para qué |
|---|---|
| **Proxy** | interceptar y modificar requests/responses (el corazón) |
| **Repeater** | capturar, modificar y **reenviar** la misma request (prueba y error de payloads, ej. SQLi) |
| **Intruder** | **spraying** de requests → brute-force / fuzzing |
| **Decoder** | codificar/decodificar datos |
| **Comparer** | comparar dos datos (palabra o byte) |
| **Sequencer** | medir la aleatoriedad de tokens (ej. cookies de sesión) |

Extensible con el **Extender** + **BApp Store** (Java/Python/Ruby), ej. **Logger++**.

## 4. El Burp Proxy (el núcleo)

Se mete **entre el navegador y el servidor** e **intercepta** el tráfico HTTP. Puntos clave:
- **Intercept on/off:** con el intercept **on**, cada request queda **retenido** (el navegador se cuelga) hasta que lo **Forward** (reenvías), **Drop** (botas) o editas. Con **off**, el tráfico pasa pero Burp **igual lo loguea** (passive crawl → HTTP history).
- **HTTP history / WebSockets history:** registro de todo lo que pasó por el proxy, para análisis retrospectivo.
- **Match and Replace:** reglas (regex) para modificar requests/responses al vuelo (ej. cambiar el User-Agent o cookies).

**Dos formas de enrutar el navegador hacia Burp:**
- **FoxyProxy** (extensión de Firefox): perfil que apunta a `127.0.0.1:8080`; se prende/apaga con un clic.
- **Burp Browser** (botón "Open browser"): Chromium propio de Burp, **ya pre-configurado** por el proxy (sin FoxyProxy). En la AttackBox corre como root → puede necesitar desactivar el sandbox (ver §7).

**Flujo de trabajo útil para interceptar un formulario:** llena el form con el **intercept apagado**, préndelo **justo antes** de enviar, y así atrapas **solo** el POST del envío (no las cargas de página).

## 5. Site Map, Issue Definitions y Scope

- **Site map** (Target tab): árbol de todas las páginas visitadas con el proxy activo → **enumeration**. Se llena navegando el sitio.
- **Issue definitions:** catálogo de vulnerabilidades web con descripciones/referencias (útil para **reportes**).
- **Scope:** define qué se proxea/loguea. `Target` → clic derecho en el objetivo → **Add To Scope**. Luego en `Proxy settings` → marca **"And URL Is in target scope"** para que el proxy **ignore** lo fuera de scope.

> **Dos lecciones Blue Team del scope:**
> 1. **Reducir ruido = enfocar la señal** (igual que filtrar en un SIEM). Ej: `firefox-portal-detection.com` es ruido de fondo del propio navegador → se excluye.
> 2. **El scope es el límite de autorización (ROE).** Testear fuera de scope = atacar lo no autorizado = problema legal. El scope es la autorización hecha configuración.

## 6. Enumeration — cazar el endpoint raro

Navegando el sitio, el Site map arma el árbol. Entre rutas con patrón predecible, **el endpoint que no encaja** (un nombre random, una ruta fuera de patrón) es el sospechoso → se visita y se revisa su **Response**.
> Blue Team: es la versión **pasiva** del *directory brute-forcing* (los 404 masivos). **Lo que no enlazas igual se descubre** → todo endpoint expuesto es superficie de ataque. Misma skill que spotear la entrada rara en un log.

## 7. Proxying HTTPS (interceptar TLS)

Para leer HTTPS, Burp lo **descifra** poniéndose en el medio con **su propia CA** (PortSwigger CA). El navegador no confía en ese cert → error. Solución: instalar la **PortSwigger CA** como autoridad de confianza (`http://burp/cert` → `cacert.der` → importar en Firefox). (La AttackBox ya viene configurada.)

> 🔴 **Lo más importante del room para un defensor:**
> - Esto **es un MITM sobre TLS**. Funciona **solo porque tú confías manualmente** en la CA de Burp.
> - **Rogue CA = compromiso grave:** si un atacante instala SU CA en un equipo (malware, admin malicioso), **descifra todo el HTTPS invisiblemente**. Auditar las root CAs instaladas es tarea de SOC.
> - Uso legítimo: los proxies de inspección TLS corporativos (Zscaler, Palo Alto) usan **el mismo mecanismo** (CA corporativa en los equipos).
> - Conecta con Networking Secure Protocols (descifrado TLS con key log): otro método, mismo objetivo.
>
> Nota de seguridad del Burp Browser: correr sin **sandbox** y como **root** = si el navegador se compromete, el atacante llega a toda la máquina. Principio: **least privilege** y aislamiento.

## 8. Example Attack — Reflected XSS bypasseando filtro client-side (técnica; pendiente de practicar)

Formulario de soporte en `/ticket/`. El campo email tiene un **filtro del lado cliente** que bloquea caracteres especiales (`<`, `>`, `"`). Cómo saltarlo con Burp:

1. Con **intercept off**, llenar el form con datos **legítimos** (ej. email `pentester@example.thm`, query `Test Attack`).
2. Prender **intercept on** y **Submit** → el request queda atrapado.
3. En el request, reemplazar el valor del campo email por el payload:
   `<script>alert("Succ3ssful XSS")</script>`
4. **Seleccionar el payload** y **URL-encode con `Ctrl + U`** (los `<` `>` `"` → `%3C` `%3E` `%22`, para que viaje bien).
5. **Forward** → salta un alert = **XSS reflejado exitoso.**

> 🔴 **Por qué esto cierra todo el estudio:** el filtro estaba **solo en el cliente** → se saltó pasando por Burp, **sin pasar por el navegador**. Es *never trust the client* **explotado** en vivo.
> **Defensa (Blue Team):** sanitización **en el servidor** + **output encoding** + un **CSP** (`script-src`) que habría **bloqueado** el script. La validación client-side es UX, no seguridad.
>
> *Estado:* técnica entendida; ejecución práctica **pendiente** (en la sesión se trabajó sobre el form equivocado `/contact/` por error; el ataque va en `/ticket/`).

## 9. Lectura SOC — qué me llevo

- **"Never trust the client"** es el hilo de todo el módulo web (JS, SQL, Burp): toda validación/seguridad real va en el **servidor**.
- **Intruder** (brute-force/fuzzing) deja ráfagas de requests con muchos `401`/`404` → firma detectable en logs.
- **Rogue CA** en el trust store = indicio de MITM/compromiso → auditar.
- **Scope = autorización.** Un pentest fuera de scope es ilegal; técnicamente se enforce con el scope de Burp.
- **CSP + output encoding** = las defensas contra el XSS que Burp demuestra.

## 10. Preguntas de repaso (sin respuestas literales)

1. ¿Qué hace el Burp Proxy y por qué el navegador "se cuelga" con el intercept on?
2. ¿Diferencia entre Repeater e Intruder?
3. ¿Por qué Burp necesita instalar su CA para interceptar HTTPS, y qué implica eso de seguridad?
4. ¿Qué es el scope y por qué es además un límite legal/ético?
5. ¿Por qué un filtro client-side no es seguridad, y cómo se bypassea con Burp?
6. ¿Qué defensas del servidor detienen el XSS reflejado del Example Attack?

## 11. Errores propios y lecciones

- **Trabajé sobre `/contact/` cuando el ataque iba en `/ticket/`** → por eso el POST salía vacío (`Content-Length: 0`). Lección: **leer bien la URL/instrucción de la task** antes de ejecutar (precisión, el patrón de siempre: `user` vs `users`, `:` de más, etc.).
- **Workflow del intercept:** llenar el form con intercept **off**, prenderlo justo **antes** de enviar → atrapas solo el request que importa, sin el ruido de las cargas de página.
- **Herramienta nueva = curva de aprendizaje normal.** "Es cosa de acostumbrarse" — con 2-3 sesiones se le agarra la mano; lo abrumador al principio no es falta de capacidad.

## 12. Glosario de inglés técnico (incluye los "cuáticos")

| Inglés | Pronunciación aprox. | Traducción |
|---|---|---|
| to intercept | intersépt | interceptar |
| to forward / to drop | fórwuard / drop | reenviar / descartar (botar) |
| to tamper | támper | manipular / alterar |
| payload | péiloud | carga (maliciosa) |
| to bypass | báipas | saltarse / eludir |
| scope | scoup | alcance / ámbito |
| sandbox | sándbox | entorno aislado / caja de arena |
| Certificate Authority (CA) | — | autoridad certificadora |
| although | oldóu | aunque |
| renowned | rináund | célebre / muy reconocido |
| to leverage | léverich | aprovechar / sacar partido |
| to spray (spraying) | spréi | rociar / esparcir |
| comparison | compárison | comparación (verbo: *to compare* = comparar) |
| through / though / thought | zrú / dóu / zót | a través de / aunque / pensamiento |

**Falsos amigos (ojo):** `eventually` ≠ eventualmente (= finalmente) · `actually` ≠ actualmente (= en realidad) · `library` ≠ librería (= biblioteca) · `blindly` ≠ blindar (= a ciegas).
