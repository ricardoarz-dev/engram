# Plan: Bóveda Documental Organizada + Memoria del Agente

> **Proyecto "Bibliotecario"** — sistema paralelo e independiente de Engram.
> Primero el orden (la bóveda), después la memoria (Engram).
> Engram nunca se modifica: la integración ocurre exclusivamente a través del agente.

---

## 0. Principios de diseño (no negociables)

1. **Aislamiento total de Engram.** El Bibliotecario es un *sidecar*: vive en su propio
   directorio (`/srv/bibliotecario/`), con su propio estado, sus propios scripts y su propio
   ciclo de vida. **Nunca** toca el código de Engram, **nunca** escribe en
   `~/.engram/engram.db`, **nunca** depende de internals (esquema SQL, paquetes Go, rutas
   privadas).
2. **El único puente es el agente.** Toda interacción con Engram pasa por las herramientas
   MCP públicas (`mem_save`, `mem_search`, `mem_get_observation`, ...) o el CLI público
   (`engram ...`), invocadas por el agente. Si Engram se actualiza, el contrato que nos
   importa es su interfaz pública — la misma que usa cualquier otro agente del mundo.
3. **Drive es la fuente de verdad de los documentos.** El VPS solo mantiene un espejo de
   lectura. Toda reorganización (mover, renombrar) se hace contra la API de Drive, nunca
   sobre el espejo.
4. **No destructivo por defecto.** En una bóveda compartida por muchos usuarios, el agente
   propone → un humano aprueba → el agente ejecuta. Todo movimiento queda logueado con
   file IDs (los enlaces compartidos de Drive sobreviven a moves/renames porque el ID no
   cambia).
5. **80/20 antes que RAG.** Búsqueda léxica sobre derivados de texto + memoria curada en
   Engram. Solo se escala a embeddings si la práctica demuestra que no alcanza.

---

## 1. Arquitectura general

```
┌─────────────────────────────── VPS ────────────────────────────────┐
│                                                                    │
│  /srv/bibliotecario/          ← sistema independiente (este plan)  │
│  ├── reglas/                    plantillas y prompts del agente    │
│  ├── state/                     catálogo, logs de movimientos      │
│  └── bin/                       scripts (sync, derivados, reporte) │
│                                                                    │
│  /srv/vault/                  ← espejo rclone de Drive (solo-lectura)│
│  /srv/vault-derivados/        ← .txt/.csv extraídos (grepeables)   │
│                                                                    │
│  Agente (Claude Code / Agent SDK, headless)                        │
│   ├─ MCP → Google Drive (service account, unidad compartida)       │
│   └─ MCP → Engram local (stdio)                                    │
│                                                                    │
│  Engram (binario intacto)     ← se actualiza por su cuenta         │
│  ~/.engram/engram.db          ← solo Engram lo toca                │
│   └── engram sync --cloud → Engram Cloud (dashboard, replicación)  │
└────────────────────────────────────────────────────────────────────┘
                 ▲
                 │ rclone sync (cron) + API Drive (reorganización)
                 ▼
        Google Drive — Bóveda compartida (muchos usuarios)
```

Tres planos, acoplados solo por interfaces públicas:

| Plano | Dueño | Quién lo modifica |
|---|---|---|
| Bóveda (Drive) | Los usuarios + el Bibliotecario | API de Drive vía agente |
| Bibliotecario (`/srv/bibliotecario/`) | Este plan | Tú |
| Memoria (Engram + Cloud) | Engram | Solo Engram; el agente le habla por MCP |

---

## 2. Fase 1 — Orden en la bóveda (Drive)

### 2.1 Estructura objetivo

```
BovedaCompartida/
├── _REGLAS.md           ← taxonomía + nomenclatura (apéndice A)
├── _inbox/              ← los humanos sueltan TODO aquí, sin pensar
├── _revision/           ← lo que el agente no clasificó con confianza
├── 01-administracion/
│   ├── contratos/
│   ├── facturas/
│   └── legal/
├── 02-proyectos/
│   └── {nombre-proyecto}/
├── 03-referencia/       ← manuales, specs, documentación externa
└── 04-media/
    ├── imagenes/
    └── videos/
```

Reglas estructurales:

- **Máximo 3 niveles de profundidad.** Más profundo y nadie (humano o agente) archiva bien.
- **`_inbox/` cambia el contrato social:** no se le pide a muchos usuarios aprender una
  taxonomía; se les pide una sola cosa — "suéltalo en `_inbox/`". La taxonomía la cumple
  una sola entidad: el agente.
- **Nomenclatura:** `YYYY-MM-DD_tipo_descripcion-corta.ext`
  (ej. `2026-05-12_factura_proveedor-acme.pdf`). Fecha al frente = orden alfabético es
  orden cronológico gratis.
- La taxonomía concreta (qué carpetas de nivel 1 y 2 existen) se ajusta al contenido real
  durante el triage; la de arriba es el punto de partida.

### 2.2 Campaña de triage (una vez, por lotes)

El desorden existente se ataca como campaña, no como big bang:

1. **Inventario:** el agente recorre la bóveda vía MCP de Drive y produce
   `state/inventario.csv` (ruta, file ID, tipo, tamaño, dueño, fecha).
2. **Plan de movimientos:** por lotes de ~100-200 archivos, el agente genera
   `state/plan-lote-N.csv` con columnas:
   `origen, destino_propuesto, nombre_nuevo, confianza (alta/media/baja), razon`.
   **No mueve nada.**
3. **Revisión humana:** filtrar el CSV por confianza media/baja toma minutos. Se aprueba
   el lote (ajustando lo que haga falta).
4. **Ejecución:** el agente aplica el lote vía API de Drive y escribe
   `state/log-movimientos.csv` (con file IDs → todo es reversible).
5. **Retroalimentación:** las dudas recurrentes del lote se convierten en reglas nuevas en
   `_REGLAS.md`. Cada lote clasifica mejor que el anterior.

### 2.3 Mantenimiento continuo (el cron bibliotecario)

Corrida programada (diaria o cada pocas horas) en el VPS:

- Clasifica lo nuevo en `_inbox/`: confianza alta → archiva directo; dudoso →
  `_revision/` con nota de por qué.
- Detecta deriva: archivos creados fuera del inbox en lugar incorrecto, nombres fuera de
  norma → reporta (y corrige, cuando el sistema ya tenga historial de aciertos).
- Actualiza `state/catalogo.csv`: ruta, file ID, tipo, fecha, dueño, resumen de una línea.
- Reporte semanal: qué archivó, qué quedó en `_revision/`, qué reglas generaron dudas
  (señal de que `_REGLAS.md` necesita ajuste).

Para clasificar usa: nombre + metadata + lectura superficial del contenido (primera página
del PDF, pestañas del Excel); las imágenes puede verlas; para videos basta nombre/contexto
en esta etapa.

---

## 3. Fase 2 — Espejo procesable en el VPS

Objetivo: que TODO el contenido sea alcanzable por búsqueda léxica, sin RAG.

### 3.1 Espejo de solo-lectura

```bash
# Service account de Google agregada como lector a la unidad compartida
# (evita OAuth interactivo en un VPS headless)
rclone sync gdrive:BovedaCompartida /srv/vault \
  --drive-export-formats md,csv     # Google Docs → md, Sheets → csv
# cron cada 15 min
```

El espejo **nunca** se edita a mano: es un derivado de Drive.

### 3.2 Derivados de texto (post-sync, solo archivos nuevos/modificados)

| Formato | Herramienta | Salida en /srv/vault-derivados/ |
|---|---|---|
| PDF con texto | `pdftotext` | `.txt` espejo de la ruta |
| PDF escaneado / imágenes con texto | `tesseract` (OCR) | `.txt` |
| Excel | `xlsx2csv` | `.csv` |
| Video / audio | `whisper` (local, corre de noche) | `.txt` transcripción |
| Imágenes (contenido visual) | el agente las ve bajo demanda | — |

Esto es la "data pipeline" del nivel 7 del RAG agéntico, pero desembocando en grep/lectura
directa en vez de base vectorial. Si algún día se necesita RAG de verdad, estos derivados
son exactamente el insumo de ingesta — nada se tira.

---

## 4. Fase 3 — Integración con Engram (cuando la bóveda ya esté ordenada)

> **Recordatorio del principio 1:** esta fase NO añade código a Engram ni lee/escribe su
> base de datos. Todo lo que sigue son llamadas del agente a herramientas MCP públicas.

### 4.1 Patrón: Engram como índice curado de la bóveda

Cuando el agente procese o consulte un documento, guarda una memoria-índice:

```
mem_save:
  type: discovery
  scope: project
  topic_key: doc/administracion/contratos/acme-2026
  title: "Contrato ACME 2026: resumen y cláusulas clave"
  content: |
    What:  …resumen destilado…
    Where: /srv/vault/01-administracion/contratos/2026-01-15_contrato_acme.pdf
           (Drive ID: 1AbC…)
    Learned: …
  capture_prompt: false        # guardado automatizado, sin contexto de prompt
```

Por qué este patrón sobrevive a cualquier update de Engram:

- **`topic_key` derivado de la ruta** → estable porque la Fase 1 estabilizó las rutas.
  Si el documento cambia y el agente lo reprocesa, el upsert por `topic_key` actualiza la
  memoria existente (`revision_count++`) en vez de duplicar — ideal para una bóveda que
  muchos usuarios modifican.
- **El catálogo (`state/catalogo.csv`) es la semilla:** un recorrido del catálogo genera
  las `mem_save` iniciales. Si Engram se reinstalara desde cero, se regeneran desde el
  catálogo. La fuente de verdad del índice vive en el Bibliotecario, no en Engram.
- **`_REGLAS.md` se guarda como memoria tipo `decision`** al conectar, para que el agente
  la tenga presente entre sesiones.

### 4.2 Flujo de consulta (progressive disclosure de punta a punta)

```
1. mem_search "contrato acme penalizaciones"   → memoria-índice (~100 tokens)
2. Memoria contiene resumen + ruta + Drive ID
3. ¿Falta detalle? → leer /srv/vault-derivados/...txt (grep barato)
4. ¿Falta el original? → /srv/vault/... o el enlace de Drive
```

La ventana de contexto solo carga lo necesario en cada paso.

### 4.3 Replicación

`engram sync --cloud --project boveda` replica la capa de memoria al Engram Cloud del VPS
(dashboard para humanos). Configuración estándar de Engram, sin nada especial del
Bibliotecario.

---

## 5. Contrato de independencia (qué pasa cuando Engram se actualiza)

| Cambio en Engram | Impacto en el Bibliotecario |
|---|---|
| Actualización de versión del binario | Ninguno. No compartimos código ni esquema. |
| Cambio de esquema interno de `engram.db` | Ninguno. Jamás leemos/escribimos la DB. |
| Cambio de nombre/firma de una tool MCP | Se ajusta el **prompt** del agente (texto), no código. |
| Engram desaparece del VPS | Fases 1-2 siguen funcionando completas; solo se pierde la capa de memoria. El catálogo permite reconstruirla en cualquier otro sistema de memoria MCP. |

Reglas operativas que garantizan esto:

1. Pin de versión: el VPS fija la versión de Engram y se actualiza deliberadamente, no por
   accidente (`brew pin` / binario versionado).
2. Prohibido en el Bibliotecario: `sqlite3 ~/.engram/engram.db`, imports de paquetes de
   Engram, parsear archivos internos de `~/.engram/`.
3. Smoke test tras cada update de Engram: el agente corre
   `mem_save` + `mem_search` de prueba sobre un proyecto `smoke` antes de la siguiente
   corrida programada.

---

## 6. Roadmap

- [ ] **Semana 1 — Fundación**: service account de Google con acceso lector a la unidad
      compartida; `/srv/bibliotecario/` con estructura; rclone configurado; primer espejo.
- [ ] **Semana 1 — Reglas**: redactar `_REGLAS.md` v1 con los dueños de la bóveda
      (apéndice A como plantilla); crear `_inbox/`, `_revision/`.
- [ ] **Semanas 2-3 — Triage**: inventario completo; lotes de plan→aprobación→ejecución
      hasta vaciar el desorden histórico; `_REGLAS.md` v2 con lo aprendido.
- [ ] **Semana 3 — Mantenimiento**: cron del bibliotecario (inbox + deriva + catálogo +
      reporte semanal); permiso de escritura a la service account para los moves.
- [ ] **Semana 4 — Derivados**: pipeline post-sync (pdftotext/tesseract/xlsx2csv;
      whisper nocturno si hay videos).
- [ ] **Después — Engram**: recorrido inicial del catálogo → memorias-índice; flujo de
      consulta del agente; `engram sync --cloud`. Revisar a las 2 semanas si la búsqueda
      léxica alcanza o si algún caso pide embeddings.

---

## Apéndice A — Plantilla de `_REGLAS.md`

```markdown
# Reglas de la Bóveda

> Este documento es leído por humanos y por el agente bibliotecario antes de cada corrida.
> Si una regla genera dudas repetidas, se corrige AQUÍ (no en la cabeza de nadie).

## Cómo contribuir (humanos)
- Suelta cualquier archivo en `_inbox/`. No necesitas clasificarlo ni renombrarlo.
- No crees carpetas nuevas de nivel 1 o 2 sin actualizar este documento.

## Taxonomía
| Carpeta | Qué va aquí | Ejemplos |
|---|---|---|
| 01-administracion/contratos | Contratos firmados o en firma | contrato ACME |
| 01-administracion/facturas | Facturas emitidas y recibidas | factura proveedor |
| 02-proyectos/{proyecto} | Todo lo específico de un proyecto | specs, entregables |
| 03-referencia | Material externo de consulta | manuales, normativas |
| 04-media/imagenes · videos | Media que no pertenece a un proyecto | fotos de eventos |

## Nomenclatura
`YYYY-MM-DD_tipo_descripcion-corta.ext`
- Fecha: del documento, no del upload.
- Tipo: contrato | factura | spec | acta | manual | foto | video | otro.
- Descripción: minúsculas, guiones, sin acentos, ≤ 6 palabras.

## Desambiguación
- Factura DE un proyecto → va al proyecto, no a administración.
- Documento que aplica a varios proyectos → 03-referencia, con el nombre de los
  proyectos en la descripción.
- Duda real → `_revision/`, nunca adivinar en silencio.

## Intocables
- Carpetas personales de trabajo en curso marcadas con `_wip-` al inicio.
- Archivos modificados hace menos de 48 h (alguien puede estar trabajándolos).
```

## Apéndice B — Prompt base del agente bibliotecario (mantenimiento)

```text
Eres el bibliotecario de la bóveda compartida. Tu única fuente de reglas es _REGLAS.md
en la raíz; léelo antes de actuar.

En cada corrida:
1. Lista el contenido de _inbox/.
2. Para cada archivo: clasifica según taxonomía y nomenclatura.
   - Confianza alta → renombra y mueve vía API de Drive. Registra en el log.
   - Cualquier duda → mueve a _revision/ y anota la razón en el log.
3. Revisa archivos creados fuera de _inbox/ desde la última corrida: si violan las
   reglas, repórtalo (no muevas sin aprobación archivos que otros usuarios colocaron
   deliberadamente).
4. Actualiza el catálogo (ruta, file ID, tipo, fecha, dueño, resumen de una línea).
5. Nunca borres nada. Nunca toques carpetas _wip-* ni archivos con < 48 h de modificados.
6. Si una regla te generó duda más de una vez, propón el ajuste a _REGLAS.md en el
   reporte (no lo edites tú).
```

---

*Documento de planificación — el Bibliotecario es un sistema paralelo: ninguna parte de
este plan modifica el código, el esquema o los datos internos de Engram.*
