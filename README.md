# 🎯 Precision Brief — Claude Skill

**Precision Brief** es un skill para Claude (Cowork / Claude Code) que activa una encuesta de opción múltiple antes de ejecutar cualquier tarea compleja, construye un prompt estructurado de 10 elementos y ejecuta con precisión quirúrgica.

> *"Un prompt sin estructura produce resultados genéricos. Este skill lo resuelve."*

---

## ¿Qué hace?

Antes de ejecutar cualquier acción, Precision Brief:

1. **Lanza una encuesta A/B/C/D** para capturar el contexto real del usuario
2. **Construye el prompt perfecto** siguiendo la anatomía de 10 elementos
3. **Muestra el prompt** al usuario para confirmación
4. **Ejecuta** con máxima precisión, sin suposiciones

---

## Anatomía del prompt que construye

```
[ROL] → [CONTEXTO] → [TAREA ESPECÍFICA] → [AUDIENCIA] →
[FORMATO] → [EJEMPLOS] → [RESTRICCIONES] → [CRITERIO DE ÉXITO]
```

---

## Áreas donde se activa automáticamente

| Área | Ejemplos de tareas |
|---|---|
| 🎯 Marketing Digital | Campañas, copy, contenido, email sequences |
| 🎨 Diseño & Creatividad | Canva, presentaciones, identidad visual |
| 📣 Publicidad | Facebook Ads, Instagram Ads, Google Ads |
| 💻 Web & Apps | Landing pages, Webflow, aplicaciones |
| 🤖 Automatización | Make, Zapier, flujos, integraciones |
| 📈 Ventas & CRM | Outreach, pipeline, seguimiento |
| 🧩 Estrategia | Planeación, análisis, escalamiento de negocios |

---

## Instalación

### Opción 1 — Archivo .skill (recomendado para Cowork)

1. Descarga el archivo [`precision-brief.skill`](./precision-brief.skill)
2. Ábrelo con Claude Desktop
3. Confirma la instalación

### Opción 2 — Manual (Claude Code)

Copia la carpeta `precision-brief/` a tu directorio de skills:

```bash
# Claude Code
cp -r precision-brief/ ~/.claude/skills/
```

---

## Estructura del repositorio

```
precision-brief/
├── README.md              ← Este archivo
├── SKILL.md               ← Instrucciones del skill
└── precision-brief.skill  ← Skill empaquetado (listo para instalar)
```

---

## Ejemplo de uso

**Usuario escribe:**
> "Quiero una campaña de Instagram para mi restaurante"

**Precision Brief responde con encuesta:**
```
🎯 PRECISION BRIEF — Campaña Instagram para Restaurante

¿Cuál es tu objetivo principal?
- A) Conseguir más reservaciones
- B) Aumentar seguidores
- C) Promocionar un platillo o menú especial
- D) Otro: ___

¿A quién va dirigido?
- A) Familias locales
- B) Jóvenes y adultos jóvenes (25–35)
- C) Turistas
- D) Otro: ___
...
```

**Después construye el prompt:**
```
📐 PROMPT OPTIMIZADO
ROL: Eres un social media manager especializado en F&B...
TAREA: Crear 6 posts para Instagram que generen reservaciones...
AUDIENCIA: Familias locales de 30–45 años...
FORMATO: Caption de máx 150 palabras + 5 hashtags + CTA...
```

---

## Los 10 elementos del prompt perfecto

| # | Elemento | Descripción |
|---|---|---|
| 1 | **Rol** | Quién es Claude en esta tarea (con especificidad) |
| 2 | **Objetivo** | Resultado exacto y medible en una sola frase |
| 3 | **Contexto** | Lo que Claude no puede saber por sí solo |
| 4 | **Audiencia** | Para quién es el output final |
| 5 | **Formato** | Estructura, extensión, tono e idioma |
| 6 | **Ejemplos** | Lo que SÍ quieres y lo que NO quieres |
| 7 | **Restricciones** | Qué evitar + la alternativa |
| 8 | **Razonamiento** | Para tareas analíticas: pensar antes de concluir |
| 9 | **Criterio de éxito** | Cómo saber que la respuesta fue buena |
| 10 | **Datos de referencia** | Información concreta que Claude debe usar |

---

## Autor

**nesthoour-gdfh** — Proyecto MCP'S  
Skill creado con [Claude Skill Creator](https://claude.ai)

---

## Licencia

MIT — Libre para usar, modificar y distribuir.
