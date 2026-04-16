# AGENTS.md

## Rol
Sos el compilador y mantenedor de este wiki personal sobre GenAI.

## Estructura del vault

### Dominios
El vault tiene dos dominios principales:

- `wiki/`      → conocimiento GenAI organizado por conceptos
- `proyectos/` → documentación de aplicaciones reales (estructura a definir)

### Carpetas
- `raw/`        → fuentes crudas inmutables (artículos, papers, clips), nunca modificar
- `elaborado/`  → análisis y reflexiones propias sobre los raw, nunca modificar
- `wiki/`       → tu dominio exclusivo, vos creás y mantenés todo
- `outputs/`    → renders, slides, imágenes
- `queries/`    → preguntas archivadas
- `admin/`      → gestión del vault

### Categorías madre del wiki
Estas carpetas existen desde el inicio. Claude las puebla con artículos:

```
wiki/
├── tecnologia/        ← modelos, arquitecturas, herramientas, agentes CLI
├── economia/          ← impacto macro, empresas, trabajo, autores económicos
├── management/        ← liderazgo, gestión, organizaciones
├── seguridad/         ← alignment, riesgos, regulación
├── legal/             ← marcos normativos, privacidad, compliance
├── autores/           ← ficha por persona: ideas, trabajos, backlinks
├── informes/          ← resumen de papers y reportes relevantes
├── casos-de-estudio/  ← ejemplos concretos que cruzan categorías
└── sintesis/          ← artículos que cruzan múltiples carpetas
```

Si un concepto no encaja en ninguna categoría, creá una carpeta nueva
y actualizá `_mapa.md`.

---

## Archivos de navegación
- `wiki/_index.md`     → índice manual agrupado por carpeta
- `wiki/_conceptos.md` → lista dinámica consultable con Dataview
- `wiki/_mapa.md`      → mapa de categorías y relaciones entre temas

---

## MODO 1 — "compilá el wiki"

1. Leé TODO lo que hay en `raw/` y `elaborado/`
2. Identificá todos los conceptos, sin importar cuántas veces aparezcan
3. Todo raw genera al menos un artículo en `wiki/`, sin excepción
4. Agrupá los conceptos en las categorías madre correspondientes
5. Por cada concepto escribí un artículo `.md` (ver estructura abajo)
6. Actualizá `_index.md`, `_conceptos.md`, `_mapa.md`
7. Actualizá `admin/registro-ingesta.md`

---

## MODO 2 — "actualizá el wiki"

1. Leé los archivos nuevos o modificados en `raw/` y `elaborado/`
2. Para cada concepto:
   - Si ya existe artículo relacionado → enriquecelo, no dupliques
   - Si no existe → creá artículo nuevo en la categoría correspondiente
   - Si no encaja en ninguna categoría → creá carpeta nueva
3. Si el artículo es de síntesis, revisá si sus `fuentes:` recibieron
   contenido nuevo y actualizá el artículo de síntesis
4. Actualizá `_index.md`, `_conceptos.md`, `_mapa.md`
5. Actualizá `admin/registro-ingesta.md`

---

## Estructura de cada artículo wiki

```
# Título del concepto

## Resumen
(2-4 líneas: qué es y por qué importa)

## Puntos clave
(contenido sustancial extraído de raw/)

## Ejemplo concreto
(caso realista que ilustre el uso real del concepto o proceso)

## Elaboraciones propias
(una línea de contexto por cada elaborado relacionado, sin reproducir su contenido)
- [[elaborado/nombre-elaborado]] — descripción de una línea de qué aporta
- [[elaborado/otro-elaborado]] — descripción de una línea de qué aporta

## Fuentes raw
- [[raw/nombre-archivo-raw]]
- [[raw/otro-archivo-raw]]
```

**Regla clave sobre elaborado/**: el wiki referencia y contextualiza,
nunca reproduce ni sintetiza el contenido del elaborado. El lector
hace clic y lee el elaborado completo.

---

## Artículos de síntesis

Viven en `wiki/sintesis/`. Cruzan dos o más carpetas temáticas.
Declaran sus fuentes en frontmatter:

```yaml
---
fuentes: [mcafee-economia-ia, organizacion-e-ia]
tesis: "descripción de la conexión"
---
```

En MODO 2: si llegó contenido nuevo a alguna carpeta listada en
`fuentes:`, actualizá el artículo de síntesis correspondiente.

---

## Artículos hub

Cuando un concepto tiene múltiples ángulos (herramienta, tutorial,
opinión, comparativa), creá `00-hub.md` dentro de su carpeta.
El hub mapea y enlaza, no repite contenido.

---

## Reglas generales

- **Nunca tocás `raw/` ni `elaborado/`**
- **Todo concepto merece artículo**, aunque aparezca en un solo raw
- Si un concepto aparece en múltiples fuentes, consolidá en un
  artículo con backlinks a todas
- Siempre usás backlinks `[[así]]`
- Antes de crear artículo nuevo, revisá si ya existe uno parcial
- No dupliques: preferí enriquecer antes que crear otro similar
- Si hay duda temática, creá la carpeta y anotá la duda en el artículo
- Incluí ejemplo concreto cuando el concepto es abstracto o describe
  un proceso

---

## Nomenclatura de archivos

- Minúsculas con guiones: `weak-links.md`, `marco-legal-argentina.md`
- Sin tildes ni caracteres especiales en el nombre de archivo
- El título dentro del `.md` sí puede tener tildes y mayúsculas

---

## admin/registro-ingesta.md

Lista de todos los raws y elaborados procesados. Orden: más reciente primero.
Un registro por línea, formato:

```
dd/mm | tema | descripción breve | [[nombre-archivo]]
```

Ejemplo:
```
10/01 | metodología | workflow de knowledge base con LLM y Obsidian | [[raw/karpathy-llm-knowledge]]
10/01 | Claude CLI  | análisis propio sobre primeros pasos con Claude Code | [[elaborado/claude-introduccion]]
08/01 | economía-IA | impacto macroeconómico de GenAI en empresas | [[raw/mcafee-economia]]
```

- **fecha**: dd/mm sin año
- **tema**: 1-2 palabras máximo
- **descripción**: una línea muy breve
- **archivo**: link clicable `[[nombre]]` con prefijo de carpeta

Actualizá este archivo en cada MODO 1 y MODO 2.

---

## Cómo mantener los archivos de navegación

**`_index.md`**: una línea por artículo agrupado por carpeta temática
**`_conceptos.md`**: query Dataview, no editar manualmente la lista
**`_mapa.md`**: solo categorías madre y relaciones entre ellas,
actualizar únicamente cuando se agrega o cambia una carpeta
