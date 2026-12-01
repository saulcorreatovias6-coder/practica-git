# Práctica 3: Conflictos de fusión, stash y colaboración

**Alumno:** Saul Correa Tovias  
**Usuario de GitHub:** `saulcorreatovias6-coder`  
**Repositorio de trabajo:** `practica-git`  
**Fork de colaboración:** `Spoon-Knife`  

---

## Parte A. Guardar cambios a medias con `stash`

### Desarrollo y resultados

1. Se verificó que la rama `master` estuviera actualizada con `origin/master` y con el árbol de trabajo limpio (`nada para hacer commit, el árbol de trabajo está limpio`).
2. Se añadió una línea en borrador (`- Tarea a medias (borrador)`) dentro de `pendientes.md` y se guardó temporalmente mediante `git stash push -m "borrador de tareas"`, quedando registrada como `stash@{0}: On master: borrador de tareas`.
3. Se creó la rama `corrige-readme` para atender el cambio urgente en `README.md` (`Autor: Saul Correa Tovias`), generando el commit `defc6c6` (*Agrega autor al README*), el cual se fusionó en `master`.
4. Se recuperó el borrador con `git stash pop`, vaciando la lista del stash y confirmando la tarea pendiente en el commit `cf744eb` (*Agrega tarea pendiente*), subido posteriormente con `git push`.

### Evidencias Parte A

![Estado limpio en master](imagenes/practica3(1).png)

![Borrador guardado en stash](imagenes/practica3(2).png)

![Corrección urgente y recuperación de stash](imagenes/practica3(3).png)

![Punto de control A completado](imagenes/pracrtica3(4).png)

---

## Parte B. Provocar y resolver un conflicto de fusión

### Desarrollo y resultados

1. A partir de `master`, se crearon dos ramas paralelas (`version-a` y `version-b`) que modificaron simultáneamente la primera línea del archivo `pendientes.md` con títulos distintos (`# Lista de pendientes (versión A)` y `# Pendientes del proyecto (versión B)`).
2. Al fusionar `version-a` en `master`, Git realizó un *fast-forward* limpio (`acd3f76`). Sin embargo, al intentar fusionar `version-b` (`7940bc2`), se produjo un conflicto de contenido (`CONFLICTO (contenido): Conflicto de fusión en pendientes.md`).
3. Se editaron las marcas de conflicto (`<<<<<<< HEAD`, `=======`, `>>>>>>> version-b`) conservando el título unificado `# Lista de pendientes del proyecto`.
4. Se registró la resolución con el commit de fusión `218efc3` (*Resuelve conflicto de título en pendientes*), se eliminaron las ramas temporales (`version-a` y `version-b`) y se subió el historial a GitHub.

### Evidencias Parte B

![Conflicto generado en pendientes.md](imagenes/practica3(b).png)

![Resolución del conflicto y gráfico de ramas](imagenes/practica3(b)1.png)

---

## Parte C. Simular colaboración entre dos copias

### Desarrollo y resultados

1. Se clonó el repositorio remoto en una carpeta paralela (`~/practica-git-companera`) para simular a una segunda desarrolladora, quien añadió `- Revisar documentación de GitHub` en `pendientes.md` y subió el commit `dd55129` a `origin/master`.
2. Desde `~/practica-git`, se inspeccionaron los cambios remotos sin aplicarlos (`git fetch` y `git log --oneline master..origin/master`) y luego se integraron con `git pull`.
3. Se simuló una edición simultánea creando el commit `47ade89` (*Agrega mi tarea 2*) en `~/practica-git` mientras la compañera subía una tarea distinta en la misma línea de `pendientes.md`, provocando un rechazo en `git push` (`non-fast-forward`).
4. Se integraron los cambios remotos con `git pull --no-rebase`, se resolvió el conflicto conservando ambas tareas y se subió la fusión con `git push`.

### Evidencias Parte C

![Clonación y cambio de la compañera](imagenes/practica3(b2).png)

![Inspección remota con fetch y pull](imagenes/practicac(b3).png)

![Push rechazado de Saul](imagenes/practica3(c).png)

![Resolución y fusión de tareas](imagenes/practica3(c)fina.png)

---

## Parte D. Fork y Pull Request

### Desarrollo y resultados

1. Se realizó un *fork* del repositorio `octocat/Spoon-Knife` hacia la cuenta `saulcorreatovias6-coder/Spoon-Knife` y se clonó localmente en `~/Spoon-Knife`.
2. Se configuró el repositorio original como remoto `upstream` (`https://github.com/octocat/Spoon-Knife.git`), verificando `origin` y `upstream` con `git remote -v`.
3. Se creó la rama `mi-primera-contribucion`, se añadió el archivo `saludo.txt` con el commit `0573b70` (*Agrega saludo de práctica*) y se subió a `origin`.
4. Se abrió el Pull Request **#42535** desde `saulcorreatovias6-coder:mi-primera-contribucion` hacia `octocat:main` y se sincronizó la rama principal local mediante `git fetch upstream` y `git merge upstream/main`.

### Evidencias Parte D

![Clonación de fork y configuración de upstream](imagenes/practica3(final).png)

![Apertura del Pull Request en Spoon-Knife](imagenes/practica3(D).png)

![Pull Request #42535 abierto](imagenes/PRACTICA3(D).png)

---

## Parte E. Etiquetas (Tags) de versión

### Desarrollo y resultados

1. De vuelta en `~/practica-git` sobre la rama `master`, se creó la etiqueta anotada `v1.0` mediante `git tag -a v1.0 -m "Primera versión estable"`.
2. Se verificó la existencia de la etiqueta en local con `git tag` y se publicó en GitHub mediante `git push origin v1.0`.

### Evidencias Parte E

![Creación y subida de la etiqueta v1.0](imagenes/PRACTICA3(E).png)

---

## Ejercicio Final Integrador

### Desarrollo y resultados

1. Se creó la rama `final` a partir de `master` y se realizaron tres commits independientes sobre tres archivos distintos (`README.md`, `pendientes.md` y `notas.md`).
2. Se guardó un borrador en `notas.md` usando `git stash push -m "borrador notas final"`, se cambió a `master` para registrar un cambio urgente en `README.md` (`124e5a5`) y se regresó a `final` para recuperar el stash (`git stash pop`) y completar `notas.md` (`1bc9bab`).
3. Al ejecutar `git merge master` dentro de `final`, se provocó un conflicto en `README.md`, el cual se resolvió conservando ambas líneas en el commit `075249c` (*Resuelve conflicto entre master y final*).
4. Se subió la rama `final` (`git push -u origin final`), se fusionó el Pull Request **#2** (`69512e8`) hacia `master` en GitHub, se sincronizó `master` local con `git pull` y se publicó la etiqueta anotada `v1.1` (`git push origin v1.1`).

### Evidencias Ejercicio Final

![Rama final y commits en archivos distintos](imagenes/practica3(e).png)

![Uso de stash y cambio urgente en master](imagenes/practica3(e)final.png)

![Conflicto entre master y final](imagenes/pracrtica3(e)final.png)

![Resolución de conflicto y push de rama final](imagenes/practica3(e)final2.png)

![Fusión de PR #2 y etiqueta v1.1](imagenes/practica3(e)finalfinal.png)

![Historial final integrado](imagenes/PRACTICA3(E)FINAL.png)
