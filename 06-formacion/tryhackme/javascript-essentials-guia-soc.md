# TryHackMe — JavaScript Essentials

**Fecha:** 15 de diciembre de 2026 · **Ruta:** Cyber Security 101 → Web Hacking → JavaScript Essentials
**Propósito:** entender JS desde una perspectiva de ciberseguridad — cómo los atacantes abusan de funcionalidades legítimas del lenguaje — para poder **leer y analizar JS malicioso** (XSS, skimmers, phishing) y reconocer malas prácticas en una auditoría.

> Enfoque de aprendizaje y detección (Blue Team). **Sin flags ni respuestas literales de la sala** (credenciales, valores y nombres de archivo del lab se omiten a propósito). Acá va el concepto, el inglés técnico y el ángulo defensivo.

## 1. Diccionario de siglas (ES / EN)

| Sigla | Inglés | Significado |
|---|---|---|
| JS | JavaScript | Lenguaje que corre en el navegador (client-side) |
| DOM | Document Object Model | El árbol de la página que JS manipula |
| XSS | Cross-Site Scripting | Inyección de JS malicioso en una web |
| API key | — | Clave secreta para usar un servicio |
| CSP | Content-Security-Policy | Lista blanca de fuentes de scripts (anti-XSS) |

## 2. Fundamentos de JS

- **Variables** (contenedores con nombre): `var` (*function-scoped*, la vieja), `let` (*block-scoped*, mutable), `const` (*block-scoped*, no reasignable).
- **Data types:** `string`, `number`, `boolean`, `null`, `undefined`, `object` (arrays/objetos).
- **Functions:** bloque de código con nombre que recibe **argumentos** y hace una tarea.
- **Loops:** `for`, `while`, `do...while` → repiten un bloque mientras la condición sea `true`.

> Blue Team: entender funciones y loops te permite **leer JS malicioso** — un loop que exfiltra datos campo por campo, una función que intercepta el envío de un formulario (*skimmer*).

## 3. JS interpretado e integración en HTML

**JS es interpretado:** el navegador ejecuta el **código fuente directamente**, sin compilar.
→ **Consecuencia de seguridad clave:** el JS del lado cliente **siempre es visible** (`Ctrl+Shift+I` → Sources, o View Page Source). **Nunca** pongas secretos ni lógica de seguridad ahí.

**Dos formas de integrar JS:**
- **Internal:** código directo en el HTML, entre etiquetas `<script> ... </script>`.
- **External:** archivo `.js` aparte, enlazado con el atributo **`src`**: `<script src="archivo.js">`. Mejor para **reutilizar** en varias páginas.

> Blue Team: en una auditoría, **View Page Source** te dice cómo carga el JS. Si carga scripts **externos de terceros**, estás confiando en ese servidor → riesgo de **supply chain** (si lo hackean, inyectan JS en tu web sin tocarte). Así operaron **Magecart** y el ataque de **polyfill.io** (2024). El **CSP** (`script-src`) limita de dónde se puede cargar JS.

## 4. Abusing Dialogue Functions

| Función | Qué hace | Devuelve |
|---|---|---|
| `alert()` | muestra un mensaje con "OK" | nada |
| `prompt()` | pide input al usuario | el texto ingresado (o `null` si cancela) |
| `confirm()` | pregunta con OK/Cancel | `true` / `false` |

> Blue Team: estas funciones legítimas son la base del **proof-of-concept de XSS**: cuando un pentester inyecta `alert(1)` y aparece el popup, demostró que **puede ejecutar JS en tu navegador** → de ahí a robar cookies, redirigir o keyloggear hay un paso. Y un **archivo HTML adjunto** en un correo que al abrirlo corre JS (ej. un loop de alerts, o algo peor) es un **vector de phishing clásico**. Regla: ejecuta HTML/JS solo de fuentes confiables.

## 5. Bypassing Control Flow Statements — la lección central

El flujo de control (`if-else`, `switch`, loops) decide qué código corre según condiciones. El problema: **si esa lógica corre en el cliente, el usuario la controla.**

**Caso práctico (login en client-side JS):** un login que valida usuario y contraseña **en JavaScript** tiene las credenciales **escritas en el código fuente**. Con un simple **View Page Source** se leen en texto plano — sin "hackear" nada. Y aunque no se supieran, se puede **saltar el `if` completo** editando el JS en DevTools.

> 🔴 **Regla de oro (grabada): *never trust the client*.** La autenticación y la validación van **SIEMPRE en el servidor**, nunca solo en JS. Un login hecho en client-side es una vulnerabilidad **crítica**. Hermano del **Broken Access Control** (OWASP #1) visto en Web Application Basics. El patrón: *confiar en el cliente para seguridad = desastre.* No importa cuán "compleja" sea una contraseña si está hardcodeada en el cliente — su complejidad es irrelevante cuando está expuesta.

## 6. Minified & Obfuscated files + deobfuscación

- **Minify:** comprimir el JS (quitar espacios, saltos, comentarios; acortar nombres). Objetivo: velocidad. Efecto lateral: menos legible.
- **Obfuscate:** **esconder la intención a propósito** — renombrar a gibberish, código basura (*dummy code*), aritmética hex para disfrazar valores.

Un bloque enorme de "gibberish" puede hacer algo tan simple como un `alert()`. La ofuscación **no previene** el análisis, solo lo encarece: el atacante (o el defensor) **eventually** (*tarde o temprano, con el tiempo*) lo revierte.

**Cómo deobfuscar:**
- **DevTools → botón `{ }` "Pretty print"** → formatea en un clic. Primera parada.
- **de4js** (`lelinhtinh.github.io/de4js`) → deobfuscador/unpacker.
- **CyberChef** (`gchq.github.io/CyberChef`) → la "navaja suiza" del cyber (Base64, hex, XOR, etc.).
- **Truco:** para resolver aritmética hex ofuscada (`age = 0x1*0x247e+...`), pega **solo la operación** en la Console → te da el valor. Evalúas la aritmética, **no** ejecutas el script.

> ⚠️ Regla de análisis: deobfuscas y **lees** en una herramienta aislada / sandbox. **Nunca ejecutes** JS sospechoso en tu equipo real.

## 7. Best Practices (el resumen del room)

1. **No confiar solo en validación client-side** → repetir siempre en el servidor.
2. **No incluir librerías no confiables** → riesgo de supply chain; verificar la fuente (hay librerías maliciosas con nombres parecidos a las legítimas — *typosquatting* de paquetes).
3. **No hardcodear secretos** (API keys, tokens, credenciales) en el JS → el usuario los lee en el source.
4. **Minificar y ofuscar tu código** en producción → no es seguridad real, pero sube el costo al atacante (defensa en profundidad).

## 8. Lectura SOC — qué me llevo

El hilo de toda la sala: **funciones legítimas de JS usadas con fines maliciosos**, y el principio **"never trust the client"**. Como analista esto me sirve para:
- **Leer y deobfuscar** JS sospechoso de páginas de phishing, skimmers y droppers.
- Reconocer en una auditoría: credenciales hardcodeadas, validación solo client-side, scripts de terceros no confiables.
- Entender por qué el **CSP** y las cookies `HttpOnly`/`Secure` (de Web Application Basics) son las defensas contra el JS malicioso.

## 9. Herramientas (toolkit de análisis JS)

| Herramienta | Para qué | Dónde |
|---|---|---|
| DevTools "Pretty print" `{ }` | formatear JS minificado | ya en Chrome |
| de4js | deobfuscar/unpack | `lelinhtinh.github.io/de4js` |
| CyberChef | decodificar (Base64, hex, XOR…) | `gchq.github.io/CyberChef` |
| Console del navegador | evaluar expresiones (ej. hex) | DevTools → Console |

## 10. Preguntas de repaso (sin respuestas literales)

1. ¿Por qué el código JS del lado cliente nunca puede guardar un secreto?
2. ¿Qué devuelve `prompt()` y qué `confirm()`?
3. ¿Por qué un login validado solo en JavaScript está roto por diseño?
4. ¿Qué diferencia hay entre *minify* y *obfuscate*?
5. ¿Cómo resolverías rápido un valor escondido en aritmética hex, sin ejecutar el script?
6. Nombra dos de las cuatro "best practices" de JS y por qué importan.

## 11. Errores propios y lecciones

- **Falsos amigos de inglés que me costaron:**
  - `blindly` = **ciegamente / a ciegas** (NO "blindar"). "Include JS blindly" = incluirlo sin verificar → mala práctica.
  - `eventually` = **finalmente / tarde o temprano** (NO "eventualmente/quizás"). Cambia el sentido: la ofuscación **sí** se revierte, solo es cuestión de tiempo.
- **Lección de precisión:** un carácter o una palabra mal leída cambia todo (como `user` vs `users` en la sala anterior). El detalle es el trabajo; es músculo entrenable.
- **Método que funciona:** leer el texto en inglés yo primero, y usar la Console/herramientas en vez de calcular a mano.

## 12. Glosario de inglés técnico

| Inglés | Pronunciación aprox. | Traducción |
|---|---|---|
| client-side / server-side | cláiant sáid / sérver sáid | lado cliente / lado servidor |
| to render | rénder | dibujar/mostrar en pantalla |
| built-in function | bílt-in | función incorporada |
| to embed | imbéd | incrustar/empotrar |
| hardcoded | járdcoded | fijo/escrito en el código |
| to bypass | báipas | saltarse/eludir |
| minified / obfuscated | mínifaid / óbfasqueited | minificado / ofuscado |
| gibberish | shíberish | galimatías/ilegible |
| attack surface | — | superficie de ataque |
| to rely on | rilái on | depender de |

**Falsos amigos (ojo):** `blindly` ≠ blindar (= ciegamente) · `eventually` ≠ eventualmente (= finalmente) · `actually` ≠ actualmente (= en realidad) · `to realize` ≠ realizar (= darse cuenta) · `library` ≠ librería/tienda (= biblioteca).
