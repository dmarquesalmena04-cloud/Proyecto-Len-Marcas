# Guía de comandos de Git y GitHub

> **Git** es el programa que corre en tu ordenador y guarda el historial de tu proyecto.
> **GitHub** es un servicio web donde se aloja una copia remota del repositorio para compartirla con otras personas.
> Casi todos los comandos de esta guía son de Git; GitHub es el sitio al que haces `push` y del que haces `pull`.

---

## Índice

1. [Configuración inicial](#1-configuración-inicial)
2. [Crear y clonar repositorios](#2-crear-y-clonar-repositorios)
3. [Ciclo básico de trabajo](#3-ciclo-básico-de-trabajo)
4. [Ramas (branches)](#4-ramas-branches)
5. [Repositorios remotos](#5-repositorios-remotos)
6. [Ver el historial y los cambios](#6-ver-el-historial-y-los-cambios)
7. [Deshacer cambios](#7-deshacer-cambios)
8. [Guardar trabajo a medias (stash)](#8-guardar-trabajo-a-medias-stash)
9. [Fusionar ramas (merge y rebase)](#9-fusionar-ramas-merge-y-rebase)
10. [Etiquetas (tags)](#10-etiquetas-tags)
11. [.gitignore](#11-gitignore)
12. [Autenticación con GitHub](#12-autenticación-con-github)
13. [Flujo de trabajo en equipo](#13-flujo-de-trabajo-en-equipo)
14. [Errores comunes y soluciones](#14-errores-comunes-y-soluciones)
15. [Chuleta rápida](#15-chuleta-rápida)

---

## 1. Configuración inicial

Solo se hace una vez por ordenador. Git usa estos datos para firmar tus commits.

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
git config --global init.defaultBranch main   # rama por defecto al crear repos
git config --global core.editor "nano"        # editor para mensajes de commit
git config --list                             # ver toda la configuración
```

**Por qué importa:** si el email no coincide con el de tu cuenta de GitHub, tus commits no aparecerán asociados a tu perfil.

---

## 2. Crear y clonar repositorios

| Comando | Qué hace |
|---|---|
| `git init` | Convierte la carpeta actual en un repositorio nuevo |
| `git clone URL` | Descarga una copia completa de un repositorio remoto |
| `git clone URL carpeta` | Clona en una carpeta con otro nombre |

### Clonar solo una rama

```bash
git clone --single-branch --branch nombre-rama URL
```

- `--branch`: deja esa rama como la activa.
- `--single-branch`: solo descarga el historial de esa rama (sin ella, Git descarga las referencias de todas).

### Clonar sin todo el historial (repos grandes)

```bash
git clone --depth 1 URL
```

Descarga solo el último commit. Es más rápido, pero tendrás un historial limitado.

---

## 3. Ciclo básico de trabajo

Git trabaja en **tres zonas**:

```
Directorio de trabajo  --git add-->  Staging (preparado)  --git commit-->  Repositorio local  --git push-->  GitHub
```

```bash
git status                 # ver qué ha cambiado y qué está preparado
git add fichero.txt        # preparar un fichero concreto
git add carpeta/           # preparar una carpeta
git add .                  # preparar todo lo nuevo y modificado
git commit -m "Mensaje"    # guardar los cambios preparados en el historial local
git push                   # enviar tus commits a GitHub
git pull                   # traer y fusionar los cambios de GitHub
git fetch                  # traer cambios de GitHub sin fusionarlos
```

### Buenas prácticas para los mensajes de commit

- Escribe en imperativo y de forma concreta: `Añade validación al formulario`, no `cambios`.
- Un commit = un cambio con sentido propio.
- Primera línea de menos de 70 caracteres.

### Atajos útiles

```bash
git commit -am "Mensaje"       # add + commit de ficheros ya rastreados (no incluye ficheros nuevos)
git commit --amend             # modificar el último commit (mensaje o contenido)
```

> **Cuidado:** no uses `--amend` en un commit que ya hayas subido con `push` si otras personas pueden haberlo descargado.

---

## 4. Ramas (branches)

Una rama es una línea independiente de trabajo. Te permite desarrollar sin tocar `main`.

```bash
git branch                       # listar ramas locales (la activa lleva *)
git branch -a                    # listar locales y remotas
git branch nueva-rama            # crear una rama (sin cambiarte a ella)
git switch nueva-rama            # cambiarte a una rama
git switch -c nueva-rama         # crear y cambiarte en un solo paso
git checkout nueva-rama          # forma antigua de cambiar de rama
git checkout -b nueva-rama       # forma antigua de crear y cambiar
git branch -m nuevo-nombre       # renombrar la rama actual
git branch -d rama               # borrar una rama ya fusionada
git branch -D rama               # borrar una rama a la fuerza (aunque no esté fusionada)
git push origin --delete rama    # borrar una rama en GitHub
```

### Subir una rama nueva por primera vez

```bash
git push -u origin nueva-rama
```

`-u` (`--set-upstream`) enlaza tu rama local con la remota. Después te bastará con `git push` y `git pull` a secas.

---

## 5. Repositorios remotos

Un *remoto* es una copia del repositorio en otro sitio (normalmente GitHub). Por convención se llama `origin`.

```bash
git remote -v                          # ver los remotos y sus URLs
git remote add origin URL              # añadir un remoto
git remote set-url origin NUEVA_URL    # cambiar la URL de un remoto
git remote remove origin               # eliminar un remoto
git remote show origin                 # ver información detallada del remoto
```

### Conectar un repositorio local con uno nuevo de GitHub

```bash
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin https://github.com/usuario/repo.git
git push -u origin main
```

---

## 6. Ver el historial y los cambios

```bash
git log                          # historial completo
git log --oneline                # una línea por commit
git log --oneline --graph --all  # historial con ramas dibujadas
git log -p fichero.txt           # historial de un fichero con sus cambios
git log --author="Nombre"        # commits de una persona
git show COMMIT                  # detalles de un commit concreto

git diff                         # cambios sin preparar (working vs. staging)
git diff --staged                # cambios preparados (staging vs. último commit)
git diff rama1..rama2            # diferencias entre dos ramas
git blame fichero.txt            # quién modificó cada línea y cuándo
```

---

## 7. Deshacer cambios

Elige el comando según **dónde** está el cambio que quieres deshacer.

| Situación | Comando |
|---|---|
| Descartar cambios en un fichero (aún sin `add`) | `git restore fichero.txt` |
| Sacar un fichero del staging (conservando los cambios) | `git restore --staged fichero.txt` |
| Deshacer el último commit pero conservar los cambios preparados | `git reset --soft HEAD~1` |
| Deshacer el último commit y conservar los cambios sin preparar | `git reset HEAD~1` |
| Deshacer el último commit **y borrar los cambios** | `git reset --hard HEAD~1` |
| Crear un commit nuevo que revierte otro (seguro en ramas compartidas) | `git revert COMMIT` |
| Borrar ficheros sin seguimiento (primero prueba con `-n`) | `git clean -n` y luego `git clean -f` |

**Cuándo usar `reset` y cuándo `revert`:**

- `reset` **reescribe el historial**. Úsalo solo en commits que aún no has subido.
- `revert` **añade un commit nuevo** que anula al anterior. Es lo seguro si el commit ya está en GitHub y otras personas lo tienen.

> **Peligro:** `git reset --hard` y `git clean -f` eliminan trabajo de forma que no siempre se puede recuperar. Revisa con `git status` antes.

### Recuperar algo que creías perdido

```bash
git reflog
```

Muestra todos los movimientos recientes de `HEAD`, incluso commits que ya no aparecen en `git log`. Puedes volver a uno con `git reset --hard ID` o `git switch -c rescate ID`.

---

## 8. Guardar trabajo a medias (stash)

Sirve cuando tienes cambios sin terminar y necesitas cambiar de rama.

```bash
git stash                  # guardar los cambios y dejar el directorio limpio
git stash -u               # incluir también ficheros nuevos sin seguimiento
git stash list             # ver lo guardado
git stash pop              # recuperar el último stash y borrarlo de la lista
git stash apply            # recuperarlo sin borrarlo de la lista
git stash drop             # borrar el último stash
```

---

## 9. Fusionar ramas (merge y rebase)

### Merge

Une una rama con la actual. Primero te colocas en la rama que **recibe** los cambios.

```bash
git switch main
git merge nueva-rama
```

### Resolver conflictos

Un conflicto aparece cuando dos ramas modifican las mismas líneas. Git marca el fichero así:

```
<<<<<<< HEAD
tu versión
=======
versión de la otra rama
>>>>>>> nueva-rama
```

Pasos:

1. Abre el fichero y deja el texto final que quieres (borra las marcas `<<<<<<<`, `=======`, `>>>>>>>`).
2. `git add fichero.txt`
3. `git commit` (o `git merge --continue`)

Para cancelar la fusión: `git merge --abort`

### Rebase

Reaplica tus commits encima de otra rama, dejando un historial lineal.

```bash
git switch mi-rama
git rebase main
```

> **Regla de oro:** no hagas `rebase` de ramas que otras personas ya han descargado, porque reescribe el historial.

---

## 10. Etiquetas (tags)

Marcan puntos concretos del historial, normalmente versiones.

```bash
git tag                          # listar etiquetas
git tag v1.0                     # etiqueta ligera
git tag -a v1.0 -m "Versión 1.0" # etiqueta anotada
git push origin v1.0             # subir una etiqueta
git push origin --tags           # subir todas las etiquetas
git tag -d v1.0                  # borrar una etiqueta local
```

---

## 11. .gitignore

Fichero en la raíz del repo que indica qué ficheros Git debe ignorar (contraseñas, dependencias, ficheros temporales...).

```gitignore
# Dependencias
node_modules/

# Variables de entorno y secretos
.env

# Ficheros del sistema
.DS_Store
Thumbs.db

# Compilados y logs
*.log
dist/
```

Si ya subiste un fichero y luego lo añadiste al `.gitignore`, Git seguirá rastreándolo. Hay que quitarlo del seguimiento:

```bash
git rm --cached fichero.txt
git commit -m "Deja de rastrear fichero.txt"
```

> **Importante:** si subiste una contraseña o un token por error, borrarlo en un commit posterior **no basta**: queda en el historial. Debes revocar esa credencial y generar una nueva.

---

## 12. Autenticación con GitHub

GitHub ya no acepta la contraseña de tu cuenta al hacer `push` por HTTPS. Tienes dos opciones:

### Opción A: Personal Access Token (HTTPS)

1. GitHub → *Settings* → *Developer settings* → *Personal access tokens*.
2. Genera un token con permiso `repo`.
3. Úsalo como contraseña cuando Git te la pida.

### Opción B: Clave SSH (recomendada)

```bash
ssh-keygen -t ed25519 -C "tu@correo.com"   # generar la clave
cat ~/.ssh/id_ed25519.pub                  # copiar la clave pública
```

Pega esa clave en GitHub → *Settings* → *SSH and GPG keys*. Después clona con la URL SSH:

```bash
git clone git@github.com:usuario/repo.git
ssh -T git@github.com                      # probar la conexión
```

---

## 13. Flujo de trabajo en equipo

Un flujo habitual con ramas y *Pull Requests*:

```bash
# 1. Actualiza main
git switch main
git pull

# 2. Crea tu rama de trabajo
git switch -c mi-funcionalidad

# 3. Trabaja y haz commits
git add .
git commit -m "Añade mi funcionalidad"

# 4. Sube tu rama
git push -u origin mi-funcionalidad

# 5. En GitHub: abre un Pull Request hacia main
# 6. Tras revisarlo y fusionarlo, limpia
git switch main
git pull
git branch -d mi-funcionalidad
```

### Mantener tu rama al día con main

```bash
git fetch origin
git merge origin/main      # o: git rebase origin/main
```

### Fork (contribuir a un repo ajeno)

```bash
git remote add upstream URL_DEL_REPO_ORIGINAL
git fetch upstream
git merge upstream/main
```

---

## 14. Errores comunes y soluciones

| Error | Causa | Solución |
|---|---|---|
| `rejected ... non-fast-forward` | Alguien subió cambios a esa rama antes que tú | `git pull` y luego `git push` |
| `fatal: not a git repository` | No estás dentro de una carpeta con repo | `cd` a la carpeta correcta o `git init` |
| `Authentication failed` | Contraseña normal en HTTPS | Usa un token o SSH (sección 12) |
| `Your local changes would be overwritten` | Cambios sin guardar chocan con el `pull`/`switch` | `git commit` o `git stash` antes |
| `detached HEAD` | Te has colocado en un commit, no en una rama | `git switch -c nueva-rama` para conservar el trabajo |
| `refusing to merge unrelated histories` | Los dos repos no comparten historial | `git pull --allow-unrelated-histories` (solo si sabes lo que haces) |
| Commit con el autor equivocado | Config incorrecta | Corrige con `git config` y `git commit --amend --reset-author` |

---

## 15. Chuleta rápida

```bash
# Empezar
git clone URL
git clone --single-branch --branch rama URL

# Día a día
git status
git add .
git commit -m "Mensaje"
git push
git pull

# Ramas
git switch -c rama
git switch rama
git merge rama
git branch -d rama

# Deshacer
git restore fichero
git restore --staged fichero
git reset --soft HEAD~1
git revert COMMIT

# Información
git log --oneline --graph --all
git diff
git remote -v
```

---

### Recursos para seguir aprendiendo

- Documentación oficial: <https://git-scm.com/doc>
- Libro *Pro Git* (gratis, en español): <https://git-scm.com/book/es/v2>
- Documentación de GitHub: <https://docs.github.com/es>
