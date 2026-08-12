# Proyecto IngSoft3 — TP01: Git colaborativo

Repositorio del **Trabajo Práctico 01** de Ingeniería de Software 3 (UCC, 2026).

El objetivo del TP no es escribir código de producción, sino **dejar funcionando el flujo de trabajo con el que un equipo integra código**: ramas cortas, Pull Requests, revisión, protecciones sobre `main` y versionado de la entrega.

- **Autor:** Nicolás Bono
- **Repositorio:** https://github.com/NicolasBono/ingsoft3-tp01
- **Versión actual:** `v1.0.0`

## Contenido del repositorio

| Archivo | Qué contiene |
| --- | --- |
| `README.md` | Este archivo: descripción del proyecto y del flujo de trabajo acordado. |
| `.gitignore` | Reglas base de exclusión: dependencias, artefactos de build, secretos y basura del SO/editor. |
| `decisiones.md` | Por qué Git no pudo resolver el conflicto solo, problemas encontrados y declaración de uso de IA. |
| `evidencias.md` | Las cuatro capturas obligatorias del TP. |
| `img/` | Imágenes referenciadas desde `evidencias.md`. |

> La aplicación del semestre se elige en el TP2. Por eso todavía no hay código de producción, y el `.gitignore` es el base genérico: cuando se defina el stack se amplía con el archivo correspondiente de [github/gitignore](https://github.com/github/gitignore).

## Instalación

```bash
git clone https://github.com/NicolasBono/ingsoft3-tp01.git
cd ingsoft3-tp01
```

No hay dependencias que instalar: por ahora el repositorio solo contiene documentación y configuración del flujo de trabajo.

## Flujo de trabajo

### Estrategia de branching: GitHub Flow

`main` es la única rama permanente y siempre tiene que estar en estado integrable. Todo cambio nace en una rama corta que sale de `main`, entra por Pull Request y se borra después del merge. Las ramas son descartables, no mascotas.

```
main ●───●───────●─────●──→
      \         /     /
       ●───●───●     /
     feature/a      /
             ●───●─●
           feature/b
```

### Convención de nombres de rama

| Prefijo | Para qué se usa |
| --- | --- |
| `feature/<descripcion>` | Funcionalidad nueva. |
| `fix/<descripcion>` | Correcciones. |

### Tipo de merge: Squash and merge

Cada Pull Request entra a `main` como un único commit. El historial de `main` queda lineal y legible —un commit por cambio con sentido, fácil de revertir—, a costa de perder el paso a paso interno de la rama. Ese detalle igual queda registrado en la conversación y los commits del PR.

### Convención de mensajes de commit

Prefijo de tipo y descripción en imperativo, porque el historial es documentación:

```
chore: agrega .gitignore base del proyecto
docs: agrega evidencias y decisiones del TP
fix: corrige el título duplicado del README
```

### Protecciones sobre `main`

| Regla activada | Para qué |
| --- | --- |
| Require a pull request before merging | Nada entra a `main` sin pasar por un PR. |
| Required approvals = **0** | El TP es individual y GitHub nunca permite aprobar el propio PR. Con una aprobación obligatoria el merge sería imposible; en un equipo real acá iría 1 o más. |
| Do not allow bypassing the above settings | La regla alcanza también al dueño del repositorio. Una protección que el administrador puede saltear es de adorno. |

El push directo a `main` es rechazado por el servidor, incluso para el administrador del repositorio. La captura del rechazo está en [`evidencias.md`](evidencias.md).

## Versionado

Se usa **versionado semántico** (SemVer), con el formato `MAJOR.MINOR.PATCH`:

- **MAJOR** — cambios incompatibles: si actualizás, algo tuyo puede romperse.
- **MINOR** — funcionalidad nueva compatible hacia atrás.
- **PATCH** — corrección de bugs, sin cambios de comportamiento esperado.

La entrega está marcada con el tag `v1.0.0` sobre `main` y publicada como release, con notas de qué incluye esa versión.

## Documentación del TP

- [`decisiones.md`](decisiones.md) — análisis del conflicto de merge, problemas encontrados y declaración de uso de IA.
- [`evidencias.md`](evidencias.md) — capturas del push rechazado, el aviso de conflicto en el PR, los marcadores del conflicto y la release publicada.

---

Ingeniería de Software 3 — Universidad Católica de Córdoba — 2026
