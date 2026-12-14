<p align="center"><img src="assets/readme/buscador-de-pala.svg" alt="Buscador de Pala: de la vacante a tu hoja de vida, con Claude Code" width="100%"></p>

# Buscador de Pala

**Tu asistente de búsqueda de empleo con [Claude Code](https://claude.com/claude-code).** Busca vacantes, mide tu afinidad con cada una, te pregunta qué habilidades tienes, arma una hoja de vida a la medida (LaTeX, 1 página, lista para ATS), lleva el historial de tus postulaciones en un tablero privado y revisa tu Gmail para anotar lo que responden las empresas.

Pensado para buscar empleo en **Colombia y en español** (portales como Computrabajo, elempleo, Magneto y LinkedIn; empresas en Bogotá), y funciona también con vacantes en inglés.

> Basado en **[ai-job-search](https://github.com/ai-job-search-dev/ai-job-search)** de Mads Lorentzen (licencia MIT), como un fork: conserva su flujo `/setup` → `/scrape` → `/apply` y le agrega todo lo de abajo.

**Nunca envía una postulación por ti.** Prepara todo; el clic final en "Postular" siempre es tuyo.

---

## Empieza aquí: díselo a tu IA

Clona el repo, ábrelo con Claude Code (o tu agente de código) y escribe:

```text
Configura este proyecto para mí
```

El agente lee [`CLAUDE.md`](CLAUDE.md) / [`AGENTS.md`](AGENTS.md), revisa qué te falta instalar, te entrevista para crear tu perfil (`/setup`) y te guía con el tablero y Gmail. La guía paso a paso para personas está en **[docs/primeros-pasos.md](docs/primeros-pasos.md)**.

```bash
git clone https://github.com/Juand2021/buscador-de-pala.git
cd buscador-de-pala
claude
```

## Qué hace

| | |
|---|---|
| **Busca vacantes** | `/scrape-navegador` recorre portales colombianos y las páginas de empleo de empresas objetivo con el navegador integrado de Claude; `/scrape` y `/rank` usan búsqueda web y CLIs de portales. |
| **Evalúa tu afinidad** | Puntaje 0-100 en habilidades, experiencia, cultura, trayectoria y salario, con tus filtros (cargo, nivel, salario mínimo, modalidad). |
| **Te pregunta antes de escribir** | `/postular` lista cada requisito de la vacante que no está claro en tu perfil y te pregunta si lo tienes y dónde lo usaste. Meta: **afinidad de 90 o más, sin inventar nada.** Lo que confirmas se queda en tu perfil para la próxima. |
| **Hoja de vida a la medida** | En el idioma de la vacante, desde tu hoja maestra del perfil correcto (por ejemplo Ingeniero de IA o Ingeniero de Software), compilada a PDF, revisada visualmente y verificada para ATS. Carta de presentación solo si la vacante la pide. |
| **Tablero privado "Mis postulaciones"** | `/tablero` lo crea como artefacto privado de Claude (lo abres en el PC y en el celular): historial de vacantes con su enlace, casilla "Ya apliqué", etapas, embudo y panel de **Novedades**. |
| **Respuestas de Gmail** | Una tarea programada lee tu Gmail cada 2 horas y anota rechazos, "vieron tu hoja de vida", pruebas técnicas, entrevistas y ofertas en el tablero, con el enlace al correo. |
| **Formularios y entrevistas** | `/llenar-formulario` deja el formulario del portal lleno en el navegador (sin enviarlo); `/interview` prepara la entrevista. |

## Qué necesitas

| | |
|---|---|
| **Claude Code** | Terminal, app de escritorio o [claude.ai/code](https://claude.ai/code). Plan Pro o superior (o créditos de API). |
| **Python 3.10+ y Git** | Para las herramientas de `tools/`. |
| **LaTeX** | Para compilar las hojas de vida: [MiKTeX](https://miktex.org/) en Windows; en Linux `texlive-luatex texlive-latex-extra fonts-crosextra-carlito`; en Mac [MacTeX](https://www.tug.org/mactex/) o TinyTeX. Detalles en [SETUP.md](SETUP.md#latex-for-compiling-cvs-and-cover-letters). |
| **pypdf** *(opcional)* | `pip install pypdf` para la verificación ATS. |
| **Gmail + conectores de Claude** *(opcional)* | Para el tablero y la revisión automática de respuestas. Ver [docs/tablero-y-gmail.md](docs/tablero-y-gmail.md). |

## Uso diario

```text
/setup                       una vez: crea tu perfil y tus hojas maestras
/tablero                     una vez: crea tu tablero privado
/scrape-navegador            buscar vacantes nuevas (quedan en el tablero)
/postular <enlace o texto>   evaluar, preguntarte tus habilidades y crear la hoja de vida
                             (tú envías la postulación y marcas "Ya apliqué")
/outcome <empresa>           registrar qué pasó después
/sincronizar                 unir el registro de tu PC con el tablero
/interview <empresa>         preparar una entrevista
```

<details>
<summary>Todos los comandos</summary>

| Comando | Qué hace |
|---|---|
| `/setup` | Entrevista o lectura de tu hoja de vida en `documents/`; llena el perfil y las hojas maestras. |
| `/postular <enlace>` | De la vacante a la hoja de vida en un paso, con la revisión de habilidades. `/postular buscar` toma la mejor de tu lista de `/rank`. Guía: [docs/postular.md](docs/postular.md). |
| `/apply <enlace>` | El flujo original paso a paso (redactor + revisor), con confirmación en cada etapa. |
| `/scrape-navegador` | Búsqueda en portales colombianos con el navegador integrado. |
| `/scrape`, `/rank` | Búsqueda web / CLIs de portales y clasificación de resultados. |
| `/tablero` | Crea o actualiza tu tablero privado. |
| `/sincronizar` | Une `job_search_tracker.csv` de tu PC con el tablero (sirve con varios PCs). |
| `/gmail-sync` | Revisión manual de Gmail desde tu PC (la tarea programada lo hace sola). |
| `/outcome` | Registra envío, entrevista, oferta o rechazo. |
| `/llenar-formulario` | Llena el formulario del portal en el navegador y se detiene antes de enviar. |
| `/interview` | Preparación de entrevista para una postulación. |
| `/upskill` | Brechas de habilidades frente a las vacantes que sigues, con plan de estudio. |
| `/expand` | Amplía tu perfil desde documentos o tu presencia en línea. |
| `/add-portal`, `/add-template` | Agrega un portal de empleo o una plantilla propia de hoja de vida. |
| `/reset` | Vuelve el perfil a la plantilla. |

</details>

## Tus datos no se suben

El repositorio es público y no tiene datos de nadie: el perfil viene con espacios para llenar y las hojas maestras traen una **persona ficticia** (Valentina Ríos Cárdenas) solo como ejemplo de formato.

Cuando corres `/setup`, tus datos se guardan en la carpeta **`personal/`**, que git ignora. [`tools/datos_personales.py`](tools/datos_personales.py) se encarga del resto:

| Cuando... | Corre (`python3` en Linux/Mac) |
|---|---|
| Editaste tu perfil | `python tools/datos_personales.py guardar` |
| Cambias de computador | copia `personal/` a la raíz del repo y corre `python tools/datos_personales.py aplicar` |
| Vas a actualizar con `git pull` | `quitar`, luego `git pull`, luego `aplicar` |
| Quieres confirmar que nada personal se sube | `python tools/datos_personales.py revisar` |

Además instala un *pre-commit hook* que bloquea cualquier commit con tu nombre, correo o teléfono (los que pongas en `personal/frases-privadas.txt`). Haz respaldo de `personal/` en tu nube privada.

## Estructura

```text
CLAUDE.md              instrucciones para Claude + tu perfil (plantilla en el repo)
AGENTS.md              lo mismo para otros agentes (Codex, Cursor, Antigravity, Gemini CLI)
.claude/commands/      los comandos (/postular, /tablero, /setup, ...)
.claude/skills/        evaluación, plantillas de hoja de vida, búsqueda, entrevistas
cv/                    hojas maestras (main_example*.tex) y hojas por vacante (ignoradas)
cover_letters/         plantilla de carta de presentación
dashboard/             plantilla del tablero "Mis postulaciones" y sus permisos
docs/                  guías en español: primeros pasos, tablero y Gmail, /postular
job_scraper/           empresas objetivo (Bogotá) y estado de búsqueda
templates/             plantillas de hoja de vida (activa: minimal-word, 1 página)
tools/                 herramientas en Python (verificación de PDF, tracker, datos personales)
personal/              TUS datos (no existe en el repo; git la ignora)
```

## Diferencias con el proyecto original

- Flujo en español para Colombia: `/postular`, `/scrape-navegador`, `/llenar-formulario`, `/sincronizar`, `/tablero`.
- Revisión de habilidades antes de redactar, con meta de afinidad 90+.
- Plantilla de hoja de vida `minimal-word` de 1 página y dos perfiles objetivo con hojas maestras en español e inglés.
- Tablero privado con historial de vacantes y revisión automática de Gmail.
- Datos personales separados en `personal/` en vez de escritos en archivos versionados.

La documentación completa del framework original (en inglés) está en [SETUP.md](SETUP.md) y en el [README de ai-job-search](https://github.com/ai-job-search-dev/ai-job-search#readme).

## Créditos y licencia

- Proyecto original: [ai-job-search](https://github.com/ai-job-search-dev/ai-job-search), © 2026 Mads Lorentzen y colaboradores.
- Adaptación para Colombia: [Juand2021](https://github.com/Juand2021).
- Hecho con [Claude Code](https://claude.com/claude-code).

Licencia [MIT](LICENSE).
