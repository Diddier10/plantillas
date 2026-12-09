# Guía práctica de Git y GitHub: `main`, `develop` y `feature/*`

Esta guía utiliza un flujo de trabajo habitual para proyectos frontend:

-   `main`: versión estable del proyecto.
-   `develop`: rama donde se integran las funcionalidades terminadas.
-   `feature/*`: ramas para desarrollar nuevas funcionalidades.
-   `fix/*`: ramas para corregir errores.

``` text
main
  └── develop
        ├── feature/navbar
        ├── feature/login
        ├── feature/product-cards
        └── fix/navbar-responsive
```

Cada rama `feature/*` nace desde `develop`. Al terminar, se sube a
GitHub y se crea un Pull Request (PR) hacia `develop`. Cuando `develop`
está lista para una entrega, se crea un PR de `develop` hacia `main`.

> Esta es una convención de trabajo, no una obligación de Git. Sigue
> siempre las reglas del equipo o de la prueba.

------------------------------------------------------------------------

## 1. Conceptos básicos

  Concepto             Significado
  -------------------- -------------------------------------------------
  Repositorio local    Proyecto Git de tu computador.
  Repositorio remoto   Repositorio alojado en GitHub.
  `main`               Rama estable.
  `develop`            Rama de integración.
  `feature/*`          Rama para una funcionalidad.
  Commit               Registro de cambios en el historial local.
  Staging              Área donde preparas los cambios para el commit.
  Merge                Integración de una rama en otra.
  Pull Request         Solicitud de revisión e integración en GitHub.

### Los tres espacios de Git

``` text
Working Directory --git add--> Staging Area --git commit--> Repositorio local
                                                               |
                                                            git push
                                                               |
                                                               v
                                                        GitHub (remoto)
```

-   `git status`: muestra el estado de los archivos.
-   `git add`: prepara cambios.
-   `git commit`: registra los cambios localmente.
-   `git push`: envía commits al remoto.

## 2. Configuración inicial (una sola vez por computador)

``` bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@example.com"
git config --global --list
git --version
```

Configura el nombre y correo que quieras asociar a tus commits. Si el
equipo te proporciona una identidad específica, utiliza esa.

## 3. Obtener o preparar el repositorio

### Opción A: el repositorio ya está en GitHub

Clónalo:

``` bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
```

Comprueba que todo esté bien:

``` bash
git status
git remote -v
git branch
```

### Opción B: ya tienes una carpeta local y quieres conectarla a GitHub

Entra en la carpeta del proyecto:

``` bash
cd "C:\ruta\de\tu\proyecto"
```

Comprueba si ya es un repositorio:

``` bash
git status
```

Si Git indica que no es un repositorio y realmente necesitas
inicializarlo:

``` bash
git init
git add .
git commit -m "chore: initial commit"
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
git remote -v
```

Si GitHub ya contiene commits (por ejemplo, un README inicial) y tu
carpeta local también tiene historial, no fuerces un `push`. Primero
revisa cómo integrar ambos historiales.

**Cuidado con repositorios anidados:** no ejecutes `git init` dentro de
una carpeta que ya pertenece a otro repositorio, salvo que quieras crear
un submódulo. Si al hacer `git add .` aparece
`adding embedded git repository`, revisa si una subcarpeta contiene otro
directorio `.git`.

## 4. Crear la rama `develop`

Si `develop` todavía no existe y `main` ya está en GitHub:

``` bash
git switch main
git pull origin main
git switch -c develop
git push -u origin develop
```

Explicación: 1. Cambia a `main`. 2. Actualiza `main` desde GitHub. 3.
Crea `develop` a partir de la versión actual de `main` y cambia a ella.
4. Publica `develop` y configura su seguimiento remoto.

Si `develop` **ya existe en GitHub**, no la crees de nuevo desde `main`.
Descarga referencias y crea tu rama local siguiendo la remota:

``` bash
git fetch origin
git switch --track origin/develop
```

Si ya existe localmente:

``` bash
git switch develop
git pull origin develop
```

Consultar ramas:

``` bash
git branch       # ramas locales
git branch -a    # ramas locales y remotas
```

## 5. Flujo normal para cada tarea

Ejemplo: desarrollar una barra de navegación.

### Paso 1. Actualiza `develop`

``` bash
git switch develop
git pull origin develop
git status
```

Antes de cambiar de rama, revisa si tienes cambios pendientes. No los
descartes accidentalmente.

### Paso 2. Crea una rama para la tarea

``` bash
git switch -c feature/navbar
```

Convenciones recomendadas:

``` text
feature/navbar
feature/login
feature/product-cards
feature/footer
feature/contact-form
fix/navbar-responsive
fix/form-validation
docs/update-readme
```

Usa nombres descriptivos, en minúsculas y separados por guiones.

### Paso 3. Desarrolla y revisa los cambios

Modifica tus archivos y ejecuta:

``` bash
git status
git diff
```

`git diff` muestra los cambios que todavía no están preparados.

### Paso 4. Prepara los archivos

Todos los cambios de la carpeta:

``` bash
git add .
```

Un archivo específico:

``` bash
git add index.html
```

Varios archivos:

``` bash
git add index.html src/styles.css
```

Revisa lo que irá al commit:

``` bash
git diff --staged
git status
```

### Paso 5. Crea el commit

``` bash
git commit -m "feat: agregar barra de navegación"
```

Haz commits pequeños y coherentes. Cada mensaje debe explicar qué cambio
se registró.

### Paso 6. Sube tu rama a GitHub

La primera vez:

``` bash
git push -u origin feature/navbar
```

En siguientes envíos desde esa misma rama:

``` bash
git push
```

### Paso 7. Abre el Pull Request

En GitHub: 1. Abre el repositorio y entra a **Pull requests**. 2.
Selecciona **New pull request**. 3. Configura `base: develop` y
`compare: feature/navbar`. 4. Revisa los archivos modificados. 5.
Escribe un título y una descripción. 6. Selecciona **Create pull
request**. 7. Atiende comentarios y solicitudes de cambios. 8. Cuando
esté aprobado, integra el PR según las reglas del equipo.

**En este flujo, las funcionalidades se solicitan hacia `develop`, no
directamente hacia `main`.**

## 6. Ejemplo completo para una tarea

Puedes copiarlo y cambiar el nombre de la rama y los mensajes:

``` bash
# Actualizar la rama de integración
git switch develop
git pull origin develop

# Crear rama para la tarea
git switch -c feature/navbar

# Desarrollar los archivos...

# Revisar cambios
git status
git diff

# Preparar cambios y revisar el staging
git add .
git diff --staged

# Crear commit
git commit -m "feat: agregar barra de navegación"

# Publicar rama por primera vez
git push -u origin feature/navbar
```

En GitHub crea el PR con:

``` text
base:    develop
compare: feature/navbar
```

Si haces más cambios mientras el PR sigue abierto:

``` bash
git add .
git commit -m "fix: ajustar estilos responsive del navbar"
git push
```

Los nuevos commits aparecerán en el mismo PR porque pertenecen a la
misma rama.

## 7. Actualizar tu feature con los cambios recientes de `develop`

Si otro compañero integró cambios en `develop` mientras trabajabas:

``` bash
git fetch origin
git switch feature/navbar
git merge origin/develop
```

Esto integra los cambios remotos de `develop` en tu rama actual. Si
resuelves conflictos, después sube la rama:

``` bash
git push
```

También puedes ejecutar `git pull origin develop` estando en
`feature/navbar`; descarga e integra `develop` en la rama actual. Para
controlar mejor el proceso, aprende primero `fetch` + `merge`.

## 8. Comandos para ramas

  -----------------------------------------------------------------------
  Comando                             Uso
  ----------------------------------- -----------------------------------
  `git branch`                        Lista ramas locales.

  `git branch -a`                     Lista ramas locales y remotas.

  `git switch develop`                Cambia a `develop`.

  `git switch -c feature/login`       Crea y cambia a una rama.

  `git branch nombre`                 Crea una rama sin cambiar a ella.

  `git branch -d feature/login`       Elimina una rama local integrada.

  `git branch -D feature/login`       Fuerza la eliminación local;
                                      cuidado.

  `git branch -m nuevo-nombre`        Renombra la rama actual.

  `git branch --show-current`         Muestra la rama actual.

  `git branch -vv`                    Muestra ramas y seguimiento remoto.
  -----------------------------------------------------------------------

Después de integrar el PR, puedes eliminar la rama local:

``` bash
git switch develop
git pull origin develop
git branch -d feature/navbar
```

Para eliminar una rama remota:

``` bash
git push origin --delete feature/navbar
```

También puedes borrar la rama desde GitHub con **Delete branch** después
de integrar el PR. No elimines una rama que aún necesites.

## 9. Resolver conflictos

Un conflicto aparece cuando Git no puede combinar automáticamente
cambios, por ejemplo, si dos ramas editaron la misma parte de un
archivo.

Git puede insertar marcadores:

``` text
<<<<<<< HEAD
<h1>Mi versión</h1>
=======
<h1>La otra versión</h1>
>>>>>>> origin/develop
```

Para resolverlo: 1. Abre el archivo indicado por Git. 2. Compara las
versiones. 3. Decide qué contenido conservar o combina ambas. 4. Elimina
los marcadores `<<<<<<<`, `=======` y `>>>>>>>`. 5. Guarda el archivo.

Si el conflicto ocurrió durante un **merge**:

``` bash
git status
git add archivo-resuelto.html
git merge --continue
```

Si Git indica que solo falta registrar el merge, también puedes terminar
con:

``` bash
git commit
```

Para cancelar un merge:

``` bash
git merge --abort
```

Si el conflicto ocurrió durante un **rebase**:

``` bash
git add archivo-resuelto.html
git rebase --continue
```

Para cancelar el rebase:

``` bash
git rebase --abort
```

No mezcles los comandos de continuación: `merge` y `rebase` son
operaciones distintas.

## 10. Diferencias entre `fetch`, `pull`, `push`, `merge` y PR

  -----------------------------------------------------------------------
  Comando o concepto                  Qué hace
  ----------------------------------- -----------------------------------
  `git fetch origin`                  Descarga referencias y commits
                                      remotos; no integra
                                      automáticamente.

  `git pull origin develop`           Descarga e integra cambios de
                                      `develop` en la rama actual.

  `git push origin rama`              Envía commits de tu rama local al
                                      remoto.

  `git merge origin/develop`          Integra los cambios de
                                      `origin/develop` en la rama actual.

  Pull Request                        Solicita revisión e integración en
                                      GitHub. No es un comando de Git.
  -----------------------------------------------------------------------

## 11. Guardar cambios temporalmente: `git stash`

Si modificaste archivos, pero todavía no quieres hacer un commit:

``` bash
git stash
```

Ver los cambios guardados:

``` bash
git stash list
```

Recuperar el último stash y quitarlo de la lista:

``` bash
git stash pop
```

Recuperarlo sin quitarlo de la lista:

``` bash
git stash apply
```

Incluir también archivos nuevos no seguidos por Git:

``` bash
git stash -u
```

`stash` es temporal; no sustituye los commits que documentan el trabajo
terminado.

## 12. Deshacer cambios con cuidado

Antes de deshacer algo, revisa:

``` bash
git status
git diff
git log --oneline
```

Quitar un archivo del staging sin borrar su contenido:

``` bash
git restore --staged index.html
```

Descartar modificaciones locales no confirmadas de un archivo:

``` bash
git restore index.html
```

Esto último elimina los cambios locales de ese archivo. No lo uses si
necesitas conservarlos.

Revertir un commit ya registrado mediante un nuevo commit inverso:

``` bash
git revert ID_DEL_COMMIT
```

Evita estos comandos salvo que entiendas exactamente sus consecuencias:

``` bash
git reset --hard
git push --force
```

`reset --hard` puede descartar trabajo local. `push --force` puede
sobrescribir historia remota y afectar a otros. En ramas compartidas,
evita reescribir historia. Si el equipo requiere actualizar una rama
reescrita, consulta su política; `--force-with-lease` es más seguro que
`--force`, pero también requiere cuidado.

## 13. Convención para mensajes de commit

  ----------------------------------------------------------------------------------------
  Prefijo                 Cuándo usarlo           Ejemplo
  ----------------------- ----------------------- ----------------------------------------
  `feat`                  Nueva funcionalidad     `feat: agregar sección de productos`

  `fix`                   Corrección              `fix: corregir menú responsive`

  `docs`                  Documentación           `docs: actualizar README`

  `style`                 Formato o presentación  `style: ajustar espaciado del header`
                          sin cambio funcional    

  `refactor`              Reorganización interna  `refactor: simplificar tarjetas`

  `test`                  Pruebas                 `test: agregar pruebas del formulario`

  `chore`                 Mantenimiento           `chore: actualizar configuración`
  ----------------------------------------------------------------------------------------

Ejemplos:

``` bash
git commit -m "feat: crear formulario de contacto"
git commit -m "fix: corregir alineación del navbar"
git commit -m "docs: documentar instalación del proyecto"
```

## 14. PR de `develop` hacia `main`

Cuando las funcionalidades estén integradas y `develop` esté lista para
una entrega:

1.  Abre un Pull Request en GitHub.
2.  Selecciona `base: main` y `compare: develop`.
3.  Revisa y valida los cambios.
4.  Espera las aprobaciones requeridas.
5.  Integra el PR según las reglas del equipo.

``` text
feature/navbar ─────┐
feature/login ──────┼── PR ──> develop
feature/products ───┘             |
                                 PR
                                  |
                                  v
                                 main
```

No hagas merge directo a `main` si el equipo exige que todo pase primero
por `develop`.

## 15. Comandos de consulta para el día a día

``` bash
git status                              # Estado de archivos
git diff                                # Cambios no preparados
git diff --staged                       # Cambios preparados
git log --oneline                       # Historial compacto
git log --oneline --graph --decorate --all  # Historial con ramas
git branch                              # Ramas locales
git branch -a                           # Ramas locales y remotas
git remote -v                           # Remotos configurados
git branch --show-current               # Rama actual
git branch -vv                          # Seguimiento de ramas
```

## 16. Checklist antes de abrir un PR

-   [ ] Estoy trabajando en una rama `feature/*`, `fix/*` o similar, no
    directamente en `main`.
-   [ ] Mi rama nació desde la versión actualizada de `develop`.
-   [ ] Revisé `git status` y `git diff`.
-   [ ] No incluí contraseñas, tokens, archivos `.env` ni información
    privada.
-   [ ] Preparé únicamente los archivos relacionados con mi tarea.
-   [ ] Mis commits tienen mensajes descriptivos.
-   [ ] Probé la funcionalidad.
-   [ ] Publiqué la rama con `git push`.
-   [ ] El PR tiene `develop` como base y mi rama como compare.
-   [ ] La descripción explica qué hice y qué debe revisarse.
-   [ ] Atendí los comentarios y resolví conflictos si aparecieron.

## 17. Receta rápida: lo que harás todos los días

### Empezar una tarea

``` bash
git switch develop
git pull origin develop
git switch -c feature/nombre-de-la-tarea
```

### Guardar avances

``` bash
git status
git add .
git diff --staged
git commit -m "feat: describir el cambio"
```

### Subir la rama por primera vez

``` bash
git push -u origin feature/nombre-de-la-tarea
```

### Subir nuevos commits de esa rama

``` bash
git add .
git commit -m "fix: describir el ajuste"
git push
```

### Actualizar tu feature con lo último de develop

``` bash
git fetch origin
git switch feature/nombre-de-la-tarea
git merge origin/develop
git push
```

### Después de integrar el PR

``` bash
git switch develop
git pull origin develop
git branch -d feature/nombre-de-la-tarea
```

------------------------------------------------------------------------

## 18. Ejemplo final para copiar y adaptar

Para una tarea llamada `product-cards`:

``` bash
# Actualizar develop
git switch develop
git pull origin develop

# Crear la rama de trabajo
git switch -c feature/product-cards

# Desarrollar los archivos...

# Revisar cambios
git status
git diff

# Preparar y revisar
git add .
git diff --staged

# Crear commit
git commit -m "feat: agregar tarjetas de productos"

# Publicar rama
git push -u origin feature/product-cards
```

En GitHub, crea el PR:

``` text
base:    develop
compare: feature/product-cards
```

Después de integrar el PR:

``` bash
git switch develop
git pull origin develop
git branch -d feature/product-cards
```

**Qué debes memorizar:** actualiza `develop`, crea una rama por tarea,
trabaja y haz commits en esa rama, súbela a GitHub y abre un PR hacia
`develop`. Reserva `main` para las versiones estables.
