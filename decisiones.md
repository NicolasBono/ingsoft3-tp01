# Decisiones — TP01 Git colaborativo

## 1. Por qué Git no pudo resolver el conflicto solo

Git integra con un **merge de 3 vías**: compara las dos puntas (mi rama y `main`) contra el **ancestro común** de ambas. Cuando los cambios de cada lado caen en regiones distintas del archivo, Git puede combinarlos sin ambigüedad y lo hace solo, sin preguntar nada.

Acá eso no era posible. Las ramas A y B salieron **del mismo commit de `main`** y las dos modificaron **exactamente la misma línea** del `README.md`. Frente a esa línea Git tiene tres versiones —la del ancestro, la de A y la de B— y ninguna regla para elegir: la información que hace falta para decidir no está en el repositorio, está en la intención del autor. Cualquier resolución automática sería adivinar, y adivinar mal significa borrar el trabajo de alguien en silencio.

Por eso Git hace lo único razonable: se detiene, escribe las tres versiones en el archivo delimitadas por `<<<<<<<`, `=======` y `>>>>>>>`, y delega la decisión. **El conflicto no es un error de Git: es Git negándose a tomar una decisión que no le corresponde.**

### Qué habría tenido que pasar para que nunca apareciera

Tres caminos, de más superficial a más de fondo:

1. **Que las ramas tocaran líneas distintas.** Si A hubiera editado el título y B una sección más abajo, el merge de 3 vías las combinaba sin intervención. Es el caso normal del trabajo en equipo, y es la razón por la que la mayoría de los merges no generan conflicto.

2. **Que B se hubiera sincronizado con `main` antes de terminar.** El conflicto existió porque B siguió trabajando sobre una foto vieja de `main`, sin enterarse de que A ya había entrado. Un `git pull` de `main` sobre la rama B después del merge de A habría traído el choque **antes**, en mi máquina, con una sola línea de diferencia — en vez de bloquear el PR.

3. **La causa estructural: dos ramas vivas en paralelo sobre el mismo archivo.** Cuanto más viven las ramas sin integrarse, más divergen y más grandes son los conflictos (el *merge hell*). La estrategia de branching de este TP —GitHub Flow, ramas cortas que entran a `main` seguido— existe justamente para que los conflictos sean chicos, raros y triviales cuando aparecen.

Aclaración importante: en este TP el conflicto fue **fabricado a propósito** (§4.6 de la guía). Las dos ramas nacieron del mismo commit y tocaron la misma línea porque el objetivo era producirlo en un entorno controlado, no evitarlo.

## 2. Problemas que encontré y cómo los solucioné

### 2.1 El `>>` de PowerShell me corrompió el `README.md`

Para probar la protección de rama usé el comando de la guía, `echo "test" >> README.md`. El commit salió, pero con una salida rara:

```
1 file changed, 0 insertions(+), 0 deletions(-)
```

Un archivo cambiado y cero líneas: eso no tiene sentido en un archivo de texto. Al inspeccionar los bytes apareció la causa: PowerShell escribe con `>>` en **UTF-16LE**, mientras que el `README.md` original estaba en ASCII/UTF-8. El archivo quedó con dos encodings mezclados, Git lo detectó como **binario** y por eso no pudo contar líneas:

```
0000000   #       i   n   g   s   o   f   t   3   -   t   p   0   1   t
0000020  \0   e  \0   s  \0   t  \0  \r  \0  \n  \0
```

**Solución:** `git reset --hard HEAD~1`, que además de descartar el commit de prueba (que ya no servía, porque su único propósito era ser rechazado) restauró el archivo sano. **Aprendizaje:** en Windows no uso `>>` para editar archivos de texto versionados; edito desde el editor o desde la web de GitHub.

### 2.2 Las ramas no siguieron la convención de nombres de la materia

La guía pide `feature/<descripcion>` (§4.9), pero al editar archivos desde la web de GitHub el nombre de rama viene **presugerido** como `NicolasBono-patch-1` y lo acepté sin cambiarlo. Las ramas quedaron con ese nombre en los PRs ya mergeados.

**Solución:** no se puede corregir hacia atrás — la rama ya está mergeada y borrada, y renombrarla reescribiría historia compartida. Lo dejo declarado acá y corregí el criterio de ahí en adelante: el PR de esta entrega usa `feature/entrega-tp01`. **Aprendizaje:** el campo del nombre de rama en el editor web es editable, pero es fácil pasarlo por alto porque ya viene lleno.

### 2.3 El PR del conflicto se mergeó con merge commit en vez de squash

La estrategia acordada para este TP es *Squash and merge* (§3.4), pero el PR #3 entró con el merge por defecto, y quedó en el historial de `main` como `Merge pull request #3 from NicolasBono/NicolasBono-patch-1`.

**Solución:** igual que el punto anterior, no se revierte sin reescribir historia. Queda declarado, y los PRs siguientes usan squash. **Aprendizaje:** el tipo de merge se elige en la **flechita ▾** al lado del botón verde, no en el botón; si no la abrís, se usa el default del repositorio. Se puede fijar el default en *Settings → General → Pull Requests*, dejando habilitado solo *Allow squash merging* — así deja de depender de que me acuerde.

### 2.4 `<url-del-repo>` desaparecía al renderizar el README

La línea `git clone <url-del-repo>` se veía en GitHub como `git clone`, sin la URL. Markdown interpreta `<url-del-repo>` como una etiqueta HTML desconocida y no la muestra.

**Solución:** encerrar los comandos en un bloque de código con triple backtick, que además es lo correcto para un comando de terminal.

## 3. Declaración de uso de inteligencia artificial

Usé **Claude (Claude Code, integrado en VS Code)** como asistente. Detallo qué hizo la IA y qué hice yo:

### Qué hice con ayuda de IA

| Parte | Qué aportó la IA |
| --- | --- |
| `README.md` | Redacción completa: estructura, tabla de contenido del repositorio, secciones de flujo de trabajo, branching, protecciones y versionado. |
| `decisiones.md` y `evidencias.md` | Redacción y organización a partir de las capturas y de lo que fue pasando durante el TP. |

### Qué NO hizo la IA

Toda la ejecución fue mía: crear el repositorio, configurar las protecciones de rama, crear las ramas, abrir y mergear los Pull Requests, provocar y resolver el conflicto, crear el tag y publicar la release, y sacar las capturas.

### Cómo verifiqué lo que me devolvió

- **Contrasté cada instrucción contra la guía de la cátedra** antes de ejecutarla. Donde la IA y la guía diferían, seguí la guía.
- **Verifiqué el diagnóstico del encoding con evidencia, no con la explicación.** El volcado de bytes del archivo (`od -c`) muestra los `\0` intercalados del UTF-16: es comprobable, no hay que creerle.
- **Verifiqué cada comando por su efecto observable**, no porque lo dijera la IA: `git status` y `git log --oneline` después de cada operación, y la interfaz web de GitHub para confirmar el estado de los PRs, las ramas, el tag y la release.
- **Revisé el render final** de los tres archivos `.md` en GitHub, que es donde se ven los errores de markdown (fue así como detecté el problema 2.5).
- **Corregí afirmaciones incorrectas.** La IA describió el contenido de mi `README.md` sin haberlo leído bien y se equivocó; lo detecté comparando contra el archivo real. Es la razón por la que verifico todo contra la salida de los comandos y no contra lo que la herramienta afirma.
