# Evidencias — TP01 Git colaborativo

Capturas de los cuatro momentos irrepetibles de la guía.

## 1. Push directo a `main` rechazado

![Push directo a main rechazado por la protección de rama](img/01-push-rechazado.png)

Intento de pushear un commit directamente a `main` desde la terminal, siendo el dueño y administrador del repositorio. El servidor lo rechaza antes de aceptar los objetos:

```
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote:
remote: - Changes must be made through a pull request.
 ! [remote rejected] main -> main (protected branch hook declined)
error: failed to push some refs to 'https://github.com/NicolasBono/ingsoft3-tp01.git'
```

Los objetos llegaron a subirse (`Writing objects: 100% (3/3)`), pero el hook del lado del servidor rechazó la actualización de la referencia. La regla alcanza también al administrador porque está activado *Do not allow bypassing the above settings*: sin eso, GitHub me habría dejado saltearla y la protección sería de adorno.

## 2. El Pull Request de la rama B no se puede mergear: conflicto

![GitHub avisa que el PR tiene conflictos que deben resolverse](img/02-conflicto-pr.png)

El PR #3 (`Rama B prueba`) trae un cambio sobre la misma línea del `README.md` que ya había entrado a `main` con el PR de la rama A. GitHub deshabilita el botón *Merge pull request*, avisa **"This branch has conflicts that must be resolved"**, lista el archivo en conflicto (`README.md`) y ofrece *Resolve conflicts*.

Es el punto de control funcionando: el conflicto se detecta **antes** de tocar `main`, no después.

## 3. Los marcadores del conflicto

![Editor de conflictos de GitHub mostrando los marcadores <<<<<<< ======= >>>>>>>](img/03-marcadores-conflicto.png)

El editor web de resolución muestra el archivo con las tres fronteras que pone Git:

```
<<<<<<< NicolasBono-patch-1   (Current change)
prueba rama B
=======
Pruebarama a
>>>>>>> main                  (Incoming change)
```

- Entre `<<<<<<<` y `=======` está la versión de mi rama (rama B).
- Entre `=======` y `>>>>>>>` está la versión que ya vive en `main` (rama A, mergeada primero).

Resolver es decidir el contenido y borrar las tres líneas de marcadores: el botón *Mark as resolved* queda deshabilitado mientras quede alguno.

## 4. La release publicada

![Release v1.0.0 publicada en el repositorio](img/04-release-publicada.png)

Tag `v1.0.0` creado sobre `main` y publicado como release, siguiendo versionado semántico (`MAJOR.MINOR.PATCH`). Es la primera versión estable de la entrega, así que arranca en `1.0.0`.
