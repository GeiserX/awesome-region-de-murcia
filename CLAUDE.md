# CLAUDE.md — awesome-region-de-murcia

## Propósito

Selección de software open source que da **soporte específico a la Región de Murcia** — su gobierno autonómico (CARM), ayuntamientos, universidades, empresas, infraestructuras y patrimonio. Todo el contenido en español. El foco es la Región de Murcia: el software debe dirigirse específicamente a esta comunidad autónoma o a sus municipios.

## Ámbito

- **45 municipios** de la Región de Murcia están dentro del ámbito.
- Principales ciudades: Murcia (capital), Cartagena, Lorca, Molina de Segura, Alcantarilla, Cieza, Águilas, Yecla, Jumilla, Totana, Mazarrón, Caravaca de la Cruz, San Javier, Torre-Pacheco, San Pedro del Pinatar, Las Torres de Cotillas, Archena, Cehegín, Santomera, Alhama de Murcia, La Unión, Fuente Álamo, Mula, Abanilla, Bullas, Calasparra, Puerto Lumbreras, Beniel, Librilla, Fortuna, Blanca, Abarán, Moratalla, Los Alcázares, Alguazas, Lorquí, Ceutí, Campos del Río, Pliego, Ulea, Villanueva del Río Segura, Ojós, Ricote.
- **Universidades**: UMU (Universidad de Murcia), UPCT (Universidad Politécnica de Cartagena), UCAM (Universidad Católica San Antonio de Murcia).
- **Instituciones**: CARM (Comunidad Autónoma de la Región de Murcia), IMIDA, CHS (Confederación Hidrográfica del Segura), SMS (Servicio Murciano de Salud), CREM (Centro Regional de Estadística de Murcia).

## Criterios de inclusión

### Incluir

- Software que interactúa con la **CARM** o sus organismos (Sede Electrónica, Portal de Transparencia, datos abiertos).
- Herramientas para **ayuntamientos** de la Región de Murcia.
- Software de **universidades murcianas** (UMU, UPCT, UCAM) cuando sea específico de la región o la universidad.
- Herramientas de **datos abiertos** de la Región de Murcia (datosabiertos.regiondemurcia.es, CREM).
- Software relacionado con el **Mar Menor** (monitorización, calidad del agua, medio ambiente).
- Herramientas de **agricultura e IMIDA** (Instituto Murciano de Investigación y Desarrollo Agrario).
- Software de **transporte** murciano (tranvía de Murcia, autobuses LAT, puerto de Cartagena).
- Herramientas de **cartografía y SIG** específicas de la Región de Murcia (IDERM, Cartomur).
- Software sobre **playas y costa** murciana.
- Herramientas de **turismo y patrimonio** de la región.
- Software de **energía y agua** regional (CHS, desaladoras, ESAMUR).
- Proyectos de **smart cities** para ciudades murcianas.
- Software sobre **deportes** murcianos (Real Murcia, FC Cartagena, UCAM Murcia CB/CF).
- Proyectos del **sistema sanitario murciano** (SMS, hospitales).
- Software **educativo** específico de la región (Educarm, centros educativos).
- Herramientas de **meteorología** regional.
- Proyectos de **industria y empresa** murciana.

### No incluir

- Software **genérico** que funciona en toda España sin funcionalidad específica de Murcia — eso pertenece a awesome-spain.
- Software de **ámbito europeo** — eso pertenece a awesome-europe.
- Software de **otras comunidades autónomas** españolas.
- Software creado por murcianos que **no tiene funcionalidad específica** de la región.
- Repositorios **archivados o de solo lectura**. Si uno ya está en la lista, se decide con «Permanencia».
- Repos donde el autor indica que el proyecto está **roto, sin mantenimiento o deprecado**.
- Repos **sin README significativo** o que son claramente repos de test/experimento.
- Ejercicios de clase o trabajos académicos sin utilidad real.

### Zona gris — usar criterio

- Proyectos de universidades murcianas que podrían ser genéricos — incluir si tienen datos o configuración específica de Murcia.
- Software que cubre Murcia junto con otras regiones — incluir si Murcia es un foco principal.

## Estándares de calidad

**Mismo listón que [awesome-spain](https://github.com/GeiserX/awesome-spain):**

- **No repos archivados**: si una entrada resulta estar archivada, se propone retirarla y pasa a `DELETED.md` cuando Sergio lo aprueba (ver «Permanencia»).
- **Nada viejo sin comprobar**. Si no hay ningún commit en la rama por defecto en los últimos 12 meses, se propone retirar la entrada salvo que cumpla una de las dos excepciones de «Permanencia».
- **No repos rotos**: si el README dice «deprecated», «broken», «no longer maintained», «use X instead» o similar, no se incluye. Si ya está listado, se decide con «Permanencia»: «use X instead» con X mantenido en la lista cuenta como sustituido, y «no longer maintained» por sí solo no demuestra que esté roto.
- **Mínimo para entrar**. Se piden 5 estrellas, 3 meses de historia y un commit en la rama por defecto en los últimos 12 meses. A los organismos oficiales solo se les exige el último de estos tres requisitos.
- **Verificar cada repo** antes de añadir: comprobar `archived`, `stargazers_count` y `created_at` vía `gh api repos/owner/name`, y la fecha del último commit de la rama por defecto (no `pushed_at`).

## Formato de entrada

```markdown
- [Nombre](https://github.com/owner/repo) [![Stars](...)](stargazers) [![Last Commit](...)](commits) [![Language](...)](repo) [![License](...)](LICENSE) [![Tag](...)](url) - Descripción que empieza en mayúscula y termina con punto.
```

Las insignias se generan automáticamente con `scripts/transform-readme.py`. Para contribuir, basta con añadir la entrada en formato simple:

```markdown
- [Nombre](https://github.com/owner/repo) - Descripción que empieza en mayúscula y termina con punto.
```

- La descripción **no debe empezar con el nombre** del proyecto.
- Máximo una línea por entrada.
- Validar con awesome-lint-extra: `python3 lint.py` o mediante el workflow de CI.
- Entradas en **orden alfabético** dentro de cada categoría.
- Categorías en **orden alfabético** en el índice y en el cuerpo del documento.
- Entradas en `DELETED.md` también en **orden alfabético** dentro de cada sección.

## Mínimo para entrar: rechazo directo

La lista recoge software con recorrido. Se cierra una PR de alta sin más revisión si, el día en que se abre, el repositorio cumple **cualquiera** de estas condiciones.

- Tiene **menos de 5 estrellas**.
- Tiene **menos de 3 meses**. Cuenta la fecha del primer commit; si el autor lo movió desde otro repositorio, cuenta la del original.
- No tiene **ningún commit en la rama por defecto en los últimos 12 meses**.
- Es **un volcado**: uno o dos commits del mismo día, o una copia de los datos de otra web sin el código que los genera.

El software publicado por un organismo oficial (un ministerio, una comunidad autónoma, un ayuntamiento, `ctt-gob-es`) solo está exento del mínimo de estrellas y de los 3 meses de historia. También necesita un commit en la rama por defecto en los últimos 12 meses.

Para comprobar la actividad, busca en el historial de la rama por defecto un commit fechado entre la fecha de apertura de la PR menos 12 meses y el momento de abrirla, incluidos ambos extremos. Usa la fecha del committer. Si el último commit cae fuera del plazo, revisa los anteriores antes de rechazar la propuesta. Para un alta directa, cuenta los 12 meses desde la fecha de alta hacia atrás.

```bash
gh api repos/<owner>/<repo> --jq '{estrellas: .stargazers_count, creado: .created_at}'
# Fecha del primer commit: la última página de commits, de uno en uno.
# Las dos llamadas leen el mismo SHA, así un commit nuevo no mueve la última página.
# Para con error si una llamada falla, si hay más páginas sin enlace a la última o si no sale una fecha,
# en vez de leer la página 1, que tiene el commit más reciente.
# Solo lee la rama por defecto de este repositorio, ordenada por fecha de commit.
# Si el proyecto se movió, o su historia se reescribió o une varios repositorios, busca a mano el primer commit, en el original si lo hay.
(
  h=$(gh api "repos/<owner>/<repo>/commits?per_page=1" -i --jq '.[0].sha') || exit 1
  sha=$(printf '%s\n' "$h" | tail -n 1)
  n=$(printf '%s\n' "$h" | sed -n 's/.*[?&]page=\([0-9]*\)>; rel="last".*/\1/p')
  if [ -z "$n" ] && printf '%s\n' "$h" | grep -q 'rel="next"'; then
    echo "No hay enlace a la última página: no se puede saber el primer commit." >&2; exit 1
  fi
  d=$(gh api "repos/<owner>/<repo>/commits?sha=$sha&per_page=1&page=${n:-1}" --jq '.[0].commit.author.date // empty') || exit 1
  [ -n "$d" ] || { echo "No sale ninguna fecha: no se puede saber el primer commit." >&2; exit 1; }
  echo "$d"
)
```

Respuesta al cerrar, en pocas líneas y sin pedir estrella:

> Gracias por la propuesta. La cierro porque el repositorio todavía no llega al mínimo de la lista: 5 estrellas y 3 meses de historia. Lo que falta: <las estrellas, la historia o las dos cosas>. Hoy tiene <N> estrellas y su primer commit es del <fecha>. Cuando llegue al mínimo, vuelve a mandarlo y lo miro.

Si no hubo actividad en los últimos 12 meses antes de abrir la PR, indica la fecha del último commit anterior a la propuesta.

> Gracias por la propuesta. La cierro porque cuando abriste la PR el <fecha> no había ningún commit en la rama por defecto en los últimos 12 meses. El último hasta entonces era del <fecha>. Si el proyecto ya cumple el mínimo, vuelve a mandarlo y lo miro.

Si el motivo es que copia los datos de otro sitio sin el código que los genera, dilo en su lugar:

> Gracias por la propuesta. La cierro porque el repositorio es una copia de datos publicados en otro sitio, sin el código que los genera, y la lista no recoge copias de datos sin ese código. Si publicas ese código, vuelve a mandarlo y lo miro.

Si el motivo es que toda su historia son uno o dos commits del mismo día:

> Gracias por la propuesta. La cierro porque toda la historia del repositorio son uno o dos commits del mismo día, y la lista solo recoge proyectos con algo de recorrido. Cuando tenga más historia, vuelve a mandarlo y lo miro.

## Verificación antes de añadir

Si pasa el mínimo, comprobar:

- **Existe y es público**: el enlace de GitHub funciona y el repo no es privado.
- **No está archivado ni en solo lectura**: si lo está, la PR se cierra sin añadirlo a ningún sitio; `DELETED.md` solo recoge lo que estuvo en la lista.
- **Funciona hoy**: si **consume un servicio** (una API, una sede electrónica, una web que raspa), sigue haciéndolo. Si **no consume ninguno** (un validador, un formato, un dataset), su lógica o sus datos siguen siendo correctos. Antes de fusionar, se ejecuta o se coteja con la fuente oficial.
- **No es un duplicado**: cruzar con `README.md` y `DELETED.md`. Si ya hay una entrada mantenida que hace lo mismo, la nueva tiene que aportar algo más.
- **Calidad mínima**: tiene documentación (README) y no es un repositorio vacío o de pruebas.
- **La descripción es fiel**: el lenguaje, el alcance y las etiquetas de servicio coinciden con lo que hace el repositorio.

## Permanencia: qué se queda y qué se retira

Para quedarse hace falta un commit en la rama por defecto en los últimos 12 meses, salvo en los dos casos que se indican abajo. Nada se retira sin que Sergio lo apruebe.

- **Archivado, en solo lectura o desaparecido**: se retira siempre.
- **Roto**: se retira, tenga la edad que tenga. Hay que enseñar el fallo: ejecutar el proyecto, comprobar que el servicio que consume ya no responde como espera o, si es un dataset, cotejar sus datos con la fuente oficial y señalar dónde no coinciden.
- **Sustituido**: si otra entrada mantenida de la lista hace lo mismo, la vieja se retira. Va a `DELETED.md` con el enlace a la que la sustituye.
- **Sirve a un sistema retirado**: se retira aunque sea oficial.
- **Sin commits en la rama por defecto en los últimos 12 meses**. Se retira. Mira la fecha del último commit de esa rama porque las ramas de bots pueden actualizar `pushed_at`. Las dos únicas excepciones se aplican cuando no se da ninguno de los casos anteriores.
  - Lo publica un **organismo oficial** y sigue dando soporte a un sistema en servicio.
  - Tiene **uso extendido** (unas 100 estrellas o más, o descargas o dependientes reales en su registro de paquetes), se ha comprobado que funciona hoy y ninguna entrada mantenida de la lista hace lo mismo. Para comprobarlo, ejecútalo o contrástalo con el servicio o los datos que utiliza.

Busca un sucesor mantenido antes de retirar una entrada por inactividad. Si cumple el mínimo para entrar, sustitúyela y enlaza el sucesor en `DELETED.md`. Justifica en la PR cada excepción que mantengas. En caso de duda, retira la entrada.

La revisión es trimestral. Lista las entradas archivadas y las que no tienen ningún commit en la rama por defecto en los últimos 12 meses. Revisa cada una con estos criterios y enseña la tabla con la propuesta a Sergio antes de mover nada a `DELETED.md`. Si una entrada está rota, sirve a un sistema retirado o tiene un sustituto mantenido en la lista, propón retirarla en cuanto lo detectes.

## Pull requests y contribuciones

- Las PRs deben usar la plantilla en `.github/PULL_REQUEST_TEMPLATE.md`.
- **Obligatorio**: incluir en la PR la **URL del servicio, API o institución murciana** a la que el software da soporte.
- Plantillas de issues disponibles para sugerir proyectos (`anadir-proyecto.md`) y solicitar retirada (`retirar-proyecto.md`).

## Respuesta a quien abre una PR

Quien añade su proyecto a la lista quiere que se vea. Cuantas más estrellas tiene awesome-region-de-murcia, más arriba sale en GitHub y más gente llega a cada entrada, así que darle una estrella también beneficia a quien contribuye. Toda respuesta a una PR de otra persona lo aprovecha:

- **Antes de responder, comprueba si ya le ha dado una estrella:**
  ```bash
  gh api --paginate repos/GeiserX/awesome-region-de-murcia/stargazers --jq '.[].login' | grep -qix '<login>' && echo "ya tiene estrella"
  ```
  Si no sale nada (o `gh` falla), usa la frase condicional «si no le has dado ya una estrella».
- **PR fusionada:** da las gracias e invita a dar la estrella explicando qué gana con ello. Si ya la tiene, agradécela en vez de pedirla.
  > ¡Gracias, ya está en la lista! Si no le has dado ya una estrella ⭐ a awesome-region-de-murcia, te animo a hacerlo: cuantas más estrellas tiene la lista, más arriba sale en GitHub y más gente descubre tu proyecto.
- **PR cerrada por no llegar al mínimo:** usa la respuesta de «Mínimo para entrar». No hace falta revisar el código ni los datos.
- **PR cerrada sin fusionar:** no se pide estrella por defecto, porque es pedir algo a cambio de un no. Solo se pide cuando le beneficia de verdad: la entrada pasa a otra de nuestras listas, o le invitas a volver cuando el proyecto cumpla los criterios.
- Responde en el idioma en que escribió el autor (castellano por defecto), tuteando y en pocas líneas.

## Estructura

- Secciones con `##`, subsecciones con `###`.
- Índice de contenido al principio entre comentarios `<!--lint disable/enable awesome-list-item-->`.
- Al final: sección Contribuir, Nota y Descargo de responsabilidad (como párrafos en negrita, no encabezados ##).

## Temas prohibidos

No se aceptan proyectos relacionados con: pornografía, contenido NSFW, loterías o apuestas, religión, política partidista.

## Difusión

- Notificar a los propietarios de repos abriendo un issue titulado «Listado en awesome-region-de-murcia» con un breve mensaje en español (tuteo) ofreciendo retirar si lo prefieren. Solo 1 issue por organización/usuario — no spamear repos del mismo propietario.
- Publicar en comunidades murcianas (Reddit, foros de la UMU/UPCT, Telegram de devs murcianos) tras alcanzar masa crítica.
- Enviar PR a [sindresorhus/awesome](https://github.com/sindresorhus/awesome) tras 30 días desde la creación del repo.

## Aprendizajes

- Las búsquedas en GitHub con `"region de murcia"` dan resultados muy limitados. Es más efectivo buscar por instituciones concretas (CARM, UMU, UPCT, UCAM, CHS, IMIDA) y por ciudades principales (Murcia, Cartagena, Lorca).
- Muchos repos de universidades murcianas son ejercicios de clase sin utilidad real — filtrar con criterio.
- La CARM tiene organización GitHub `carm-es` con repos de utilidad real (también 4 archivados en DELETED.md).
- `ffis` es una organización con el proyecto SICI CARM (dashboard de indicadores de cartas de servicios).
- El IMIDA y la CHS no tienen presencia significativa en GitHub.
- La UPCT tiene presencia mínima: `UPCTmakers` (repos de 2015, obsoletos), `ppavon/smartEcoRutas` (Reto-UPCT activo). La mayoría de repos con "UPCT" son ejercicios de clase.
- La UMU tampoco tiene organización oficial en GitHub. Los repos son de estudiantes/profesores individuales. Excepciones útiles: `weso/hercules-sync` (HÉRCULES), `AnaAguilarI/Plantilla-TFG-FIUM`.
- La UCAM no tiene presencia significativa en GitHub.
- El topic `murcia` en GitHub tiene ~8 repos, la mayoría de bajo interés.
- `MurciaDev` es una comunidad de devs murcianos con `murcia-tech-hub` (directorio de empresas tech) como repo más útil.
- `KikeOnRails` tiene 2 apps de transporte en tiempo real para Murcia (buses urbanos y aeropuerto).
- Buscar también en GitLab y Bitbucket para instituciones que no usan GitHub.
- **Rate limits**: con 14 agentes paralelos, el API de búsqueda de GitHub (30 req/min) se agota inmediatamente. Estrategia efectiva: usar `gh api repos/...` (core API, 5000/h) para verificar repos conocidos, y WebFetch o curl desde distintas IPs (watchtower, geiserback) para búsquedas.
- **Cartagena**: la mayoría de resultados de búsqueda son sobre Cartagena de Indias (Colombia). Filtrar siempre.
- Repos de deportes de Real Murcia: `ManuelFranco/contadorAbonados` (scraper abonados, activo), `Renilla/checklist-real-murcia` (cromos, activo). FC Cartagena y ElPozo sin presencia.
- GitLab no tiene repos significativos sobre la Región de Murcia.
- **CenticMurcia**: Centro Tecnológico de las TIC de la Región de Murcia. Tiene repos pero son cursos/charlas genéricas (no específicas de Murcia). curso-ciencia-datos (59★) y charla-mcp (11★) descartados por contenido genérico.
- **MurciaLab**: Laboratorio de innovación del Ayuntamiento de Murcia. Repos útiles: ICA_Diario_2025 (calidad del aire CARM), seguimiento (propuestas urbanas), PMP (proyectos anunciados).
- **editum**: Servicio de Publicaciones de la UMU. JATSWizard y docxtojats-pipeline son herramientas activas y específicas de EDITUM.
- **SMARTLAGOON**: Proyecto H2020 con boya de monitorización ambiental en el Mar Menor. SMLG_Buoy_Data con datos de alta frecuencia.
- **pedrosc1967/diccionario_panocho**: Diccionario del panocho (dialecto de la Huerta de Murcia). Sin actividad desde 2021 pero es proyecto estable/completo. 3★.
- **TabErrans/sierra-minera-spatial-dataset**: Datos geoquímicos de la Sierra Minera de Cartagena-La Unión. Muy reciente, con DOI en Zenodo.
- **aconesac/molino-lo-negrete**: Sitio web del patrimonio del Molino de Viento Lo Negrete en Cartagena. Proyecto de restauración catalogado en el Plan Director de Molinos de Viento de la Región de Murcia.
- **SoniaRuiz/marine-forecast**: Previsión marítima para La Manga y Cartagena (también Torrevieja, que es Alicante — incluido porque 2 de 3 zonas son murcianas).

---

*Generated by [LynxPrompt](https://lynxprompt.com) CLI*

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:6cd5cc61 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Agent Context Profiles

The managed Beads block is task-tracking guidance, not permission to override repository, user, or orchestrator instructions.

- **Conservative (default)**: Use `bd` for task tracking. Do not run git commits, git pushes, or Dolt remote sync unless explicitly asked. At handoff, report changed files, validation, and suggested next commands.
- **Minimal**: Keep tool instruction files as pointers to `bd prime`; use the same conservative git policy unless active instructions say otherwise.
- **Team-maintainer**: Only when the repository explicitly opts in, agents may close beads, run quality gates, commit, and push as part of session close. A current "do not commit" or "do not push" instruction still wins.

## Session Completion

This protocol applies when ending a Beads implementation workflow. It is subordinate to explicit user, repository, and orchestrator instructions.

1. **File issues for remaining work** - Create beads for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **Handle git/sync by active profile**:
   ```bash
   # Conservative/minimal/default: report status and proposed commands; wait for approval.
   git status

   # Team-maintainer opt-in only, unless current instructions forbid it:
   git pull --rebase
   git push
   git status
   ```
5. **Hand off** - Summarize changes, validation, issue status, and any blocked sync/commit/push step

**Critical rules:**
- Explicit user or orchestrator instructions override this Beads block.
- Do not commit or push without clear authority from the active profile or the current user request.
- If a required sync or push is blocked, stop and report the exact command and error.
<!-- END BEADS INTEGRATION -->

## Where the tracker syncs

This repo is public, so its tracker syncs only to the private remote named by `sync.remote` in `.beads/config.yaml`. The block above says sync uses "your git remote". Here that never means this GitHub repo. Don't add it as a Dolt remote and don't push `refs/dolt/*` to it.
