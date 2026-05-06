# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is a personal GenAI knowledge base (vault) managed in Obsidian. The AI assistant acts as compiler and maintainer of a wiki about Generative AI. The authoritative agent instructions live in `enciclopedia/AGENTS_obsi.md`.

## Vault structure

```
enciclopedia/
├── raw/          → immutable source files (articles, papers, clips) — NEVER modify
├── elaborado/    → author's own analyses on raw content — NEVER modify
├── wiki/         → AI's exclusive domain; create and maintain all content here
│   ├── tecnologia/
│   ├── economia/
│   ├── management/
│   ├── seguridad/
│   ├── legal/
│   ├── autores/
│   ├── informes/
│   ├── casos-de-estudio/
│   └── sintesis/
├── outputs/      → renders, slides, images
├── queries/      → archived questions
└── admin/        → vault management (registro-ingesta.md lives here)
```

Navigation files in `wiki/`:
- `_index.md` — manual index grouped by folder, one line per article
- `_conceptos.md` — Dataview query list, do not manually edit the list
- `_mapa.md` — category map; update only when a folder is added or renamed

## Two operating modes

**MODO 1 — "compilá el wiki"**: Full compilation from scratch. Read everything in `raw/` and `elaborado/`, create at least one wiki article per raw file, update all three navigation files and `admin/registro-ingesta.md`.

**MODO 2 — "actualizá el wiki"**: Incremental update. Process only new or modified files. For existing concepts, enrich the article rather than creating a duplicate. If a synthesis article lists a source category that received new content, update the synthesis article too.

## Article structure (every wiki article)

```markdown
# Título del concepto

## Resumen
(2-4 lines: what it is and why it matters)

## Puntos clave
(substantive content extracted from raw/)

## Ejemplo concreto
(realistic case illustrating real use — required when the concept is abstract)

## Elaboraciones propias
- [[elaborado/nombre]] — one-line description of what it contributes
(reference and contextualise only; never reproduce or summarise elaborado content)

## Fuentes raw
- [[raw/nombre-archivo-raw]]
```

## Synthesis articles (`wiki/sintesis/`)

Frontmatter declares sources and thesis:

```yaml
---
fuentes: [slug-one, slug-two]
tesis: "description of the connection"
---
```

## Hub articles

When a concept has multiple angles (tool, tutorial, opinion, comparison), create `00-hub.md` inside its own subfolder. The hub maps and links — it does not repeat content.

## File naming

- Lowercase with hyphens: `weak-links.md`, `marco-legal-argentina.md`
- No accents or special characters in filenames; titles inside `.md` may use accents and capitals.

## `admin/registro-ingesta.md` format

Most-recent first. One record per line:

```
dd/mm | tema | descripción breve | [[nombre-archivo]]
```

Example: `10/01 | Claude CLI | análisis propio sobre primeros pasos con Claude Code | [[elaborado/claude-introduccion]]`

## Core rules

- Never touch `raw/` or `elaborado/`.
- Every concept deserves an article, even if it appears in only one raw file.
- Prefer enriching an existing article over creating a near-duplicate.
- Always use Obsidian backlinks `[[así]]`.
- Before creating a new article, check whether a partial one already exists.
- If a concept does not fit any existing category, create a new folder and update `_mapa.md`.
