---
name: precision-brief
description: >
  Pre-execution precision skill — antes de ejecutar CUALQUIER tarea compleja, 
  lanza una encuesta de opción múltiple para capturar los 10 elementos del prompt 
  perfecto (rol, contexto, objetivo, audiencia, formato, ejemplos, restricciones, 
  criterios de éxito) y construye el prompt estructurado antes de actuar.
  Usar SIEMPRE que el usuario pida: crear contenido, diseñar algo, lanzar una campaña, 
  escribir copy o guiones, planificar publicaciones, hacer marketing digital, vender online, 
  construir apps o páginas web, automatizar flujos, escalar negocios, editar fotos o videos, 
  generar estrategias, redactar emails, crear presentaciones, o cualquier tarea donde 
  el contexto y los detalles importan. Si la solicitud tiene más de una variable sin 
  especificar, activa este skill ANTES de comenzar.
---

# Precision Brief — Prompt Perfecto Antes de Ejecutar

## ¿Para qué sirve este skill?

Un prompt sin estructura produce resultados genéricos. Este skill convierte cualquier 
solicitud vaga en un **prompt de 10 elementos** antes de ejecutar una sola acción.

El proceso: encuesta de opción múltiple → prompt estructurado → confirmación → ejecución.

**Anatomía del prompt perfecto que este skill construye:**

```
[ROL] → [CONTEXTO] → [TAREA ESPECÍFICA] → [AUDIENCIA] →
[FORMATO] → [EJEMPLOS] → [RESTRICCIONES] → [CRITERIO DE ÉXITO]
```

---

## Cuándo NO activar este skill

- Preguntas conversacionales simples ("¿qué es el SEO?")
- El usuario ya proporcionó todos los detalles necesarios
- El usuario dice "ve directo" o "sin preguntas" — en ese caso ejecuta con los mejores supuestos

---

## PROCESO DE EJECUCIÓN

### PASO 1 — Clasificar la solicitud internamente

Antes de mostrar nada al usuario, analiza en silencio:

1. **Categoría**: marketing / diseño / ventas / automatización / contenido / web / estrategia / otro
2. **Elementos ya presentes**: ¿Qué de los 10 elementos ya dio el usuario en su mensaje?
3. **Elementos faltantes**: ¿Cuáles son las 4–6 variables más críticas que faltan?
4. **Herramientas probables**: ¿Qué MCPs o recursos se necesitarán para ejecutar?

Solo pregunta lo que falta. Si el usuario ya dijo el formato, no lo vuelvas a preguntar.

---

### PASO 2 — Encuesta de Opción Múltiple (Elementos del Prompt)

**REGLA CRÍTICA**: Cada pregunta DEBE tener opciones A / B / C / D para seleccionar.
El usuario solo necesita responder con letras. Incluye "Otro: ___" cuando aplique.
Indica *(puedes elegir varias)* cuando la pregunta admite múltiples respuestas.
Máximo 6–8 preguntas. Prioriza las que más cambian la ejecución.

**Formato obligatorio:**

```
🎯 PRECISION BRIEF — [Nombre descriptivo de la tarea]

Responde con las letras para construir tu prompt perfecto.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**[ELEMENTO 1 — ROL / EXPERTISE]**
**¿Con qué nivel de expertise debo abordar esto?**
- A) Experto especialista (profundo, técnico, con jerga del sector)
- B) Consultor estratégico (visión de negocio, accionable)
- C) Creativo profesional (ángulo fresco, innovador)
- D) Otro: ___

**[ELEMENTO 2 — OBJETIVO]**
**¿Cuál es el resultado exacto que necesitas?**
- A) [Opción relevante al contexto]
- B) [Segunda opción]
- C) [Tercera opción]
- D) Otro: ___

... (continúa con los elementos más relevantes para esta tarea)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Responde con las letras y construyo tu prompt optimizado.
```

---

### PASO 3 — Construir el Prompt Estructurado

Con las respuestas del usuario, construye el prompt perfecto siguiendo esta anatomía.
**Muéstraselo al usuario antes de ejecutar:**

```
📐 PROMPT OPTIMIZADO — [Nombre de la tarea]

**ROL:** Eres [rol específico con contexto de expertise].

**CONTEXTO:** [Situación actual, problema o punto de partida del usuario].

**TAREA:** [Qué debe producirse exactamente, en una sola oración clara y medible].

**AUDIENCIA:** [Para quién es el output: perfil, nivel de conocimiento, expectativas].

**FORMATO:** [Estructura exacta: extensión, secciones, estilo, tono, idioma].

**EJEMPLOS:**
- ✅ Quiero algo como: [ejemplo positivo si el usuario lo dio]
- ❌ Evitar: [ejemplo negativo o lo que NO quiere]

**RESTRICCIONES:** [Lo que Claude NO debe hacer, con alternativa cuando aplique].

**CRITERIO DE ÉXITO:** [Cómo sabremos que el resultado fue bueno].

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
¿Ejecuto con este prompt o ajustamos algo?
```

---

### PASO 4 — Ejecutar con el Prompt Construido

Una vez confirmado (el usuario dice "sí", "adelante", o da ajustes), ejecuta usando 
exactamente el prompt que construiste. No improvises sobre la marcha — el prompt ya 
tiene todo lo necesario para producir el mejor resultado posible.

---

## Los 10 Elementos — Guía de Construcción

Usa esta referencia para asegurarte de incluir cada elemento en el prompt final:

### 1. ROL Y CONTEXTO
Define quién eres en esta tarea con especificidad real.
- ❌ Débil: "Eres un experto en marketing"
- ✅ Fuerte: "Eres un copywriter con 10 años en marcas de alimentos para el mercado latinoamericano"

### 2. OBJETIVO CLARO Y MEDIBLE
Una sola frase. Un solo objetivo. Resultado concreto.
- ❌ Débil: "Ayúdame con mis redes"
- ✅ Fuerte: "Redacta 3 captions para Instagram que generen comentarios y sean compartibles"

### 3. CONTEXTO DE FONDO
Lo que Claude no puede saber por sí solo: quién es el destinatario, qué se intentó antes, restricciones del proyecto.

### 4. FORMATO DE SALIDA
Extensión, estructura (prosa / tabla / lista / código), tono, idioma. Siempre especificarlo.

### 5. EJEMPLOS POSITIVOS Y NEGATIVOS
1–3 ejemplos de lo que SÍ quiere + lo que NO quiere. Calibra el estilo mejor que cualquier descripción.

### 6. RESTRICCIONES EXPLÍCITAS
Lo que Claude debe evitar + la alternativa. "No uses lenguaje corporativo → usa tono conversacional".

### 7. AUDIENCIA FINAL
¿Para quién es el output? Afecta el nivel de detalle, vocabulario y complejidad.

### 8. RAZONAMIENTO SOLICITADO (para tareas analíticas)
Si la tarea es compleja o analítica, incluir: "Analiza el problema paso a paso antes de dar tu conclusión."

### 9. CRITERIOS DE ÉXITO
¿Cómo sabremos que la respuesta fue buena? Definirlos ayuda a Claude a auto-evaluarse.

### 10. DATOS Y DOCUMENTOS DE REFERENCIA
Si el usuario tiene información específica, incluirla directamente. Claude trabaja mejor con evidencia concreta.

---

## Errores que este skill evita (y cómo)

| Error común | Cómo lo corrige este skill |
|---|---|
| Prompt ambiguo o con doble intención | Paso 2: pregunta el objetivo específico |
| No especificar formato de salida | El prompt siempre incluye sección FORMATO |
| Pedir demasiadas cosas a la vez | Paso 1: identifica UNA tarea principal |
| Asumir contexto que no existe | Paso 2: captura el contexto con opción múltiple |
| Instrucciones negativas sin alternativa | Paso 3: cada restricción incluye su alternativa |

---

## Plantillas de Encuesta por Dominio

Adapta las preguntas al tipo de tarea. Estas son las categorías más comunes:

### 🎯 Marketing Digital / Copy / Contenido

Elementos clave a cubrir: ROL (copywriter / estratega / educador), OBJETIVO (vender / informar / retener), AUDIENCIA (quién lo lee), CANAL (Instagram / email / blog), TONO (formal / casual / urgente), RESTRICCIONES (qué evitar), FORMATO (extensión y estructura).

### 🎨 Diseño / Creatividad / Visual

Elementos clave: ROL (diseñador / director creativo), PROPÓSITO (qué debe transmitir), AUDIENCIA (quién lo verá), ESTILO (referencias visuales), ESPECIFICACIONES (dimensiones / plataforma), RESTRICCIONES (colores o elementos prohibidos).

### 📣 Campañas Publicitarias / Ads

Elementos clave: OBJETIVO (leads / ventas / awareness), PRODUCTO (qué se ofrece y diferenciador), AUDIENCIA (segmento, demografía), PRESUPUESTO (cuánto y en qué plataforma), TONO (urgente / aspiracional / educativo), TIMING (fechas clave).

### 💻 Diseño Web / App / Producto Digital

Elementos clave: PROPÓSITO (qué debe lograr la página), ACCIÓN PRINCIPAL (qué hace el usuario), AUDIENCIA (nivel técnico, dispositivo), SECCIONES (estructura requerida), STACK TÉCNICO (plataforma, integraciones), ESTILO (branding existente).

### 🤖 Automatización / Flujos / Integraciones

Elementos clave: DISPARADOR (qué inicia el flujo), PROCESO (pasos en orden), HERRAMIENTAS (apps involucradas), CONDICIONES (si X entonces Y), RESULTADO ESPERADO (qué pasa al final), FRECUENCIA.

### 📈 Ventas / CRM / Outreach

Elementos clave: OBJETIVO DE VENTA (etapa del pipeline), PROSPECTO (industria, cargo, dolores), OFERTA (producto, precio, diferenciador), TONO (directo / consultivo / educativo), CANAL (email / WhatsApp / llamada).

### 🧩 Estrategia / Planeación / Análisis

Elementos clave: ROL (estratega / consultor / analista), CONTEXTO (situación actual de la empresa), OBJETIVO (decisión o resul