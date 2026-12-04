# Uso y Funcionamiento

Ya tienes Git instalado. Ahora vas a aprender a usarlo. Cada comando se escribe en la terminal, **dentro de la carpeta de tu proyecto**.

!!! tip "Cómo leer los bloques de código"
    Todo lo que va detrás de una almohadilla `#` es un **comentario**: una explicación para ti. El ordenador lo ignora, así que puedes copiarlo sin problema.

## 1. Crear u obtener un repositorio

Lo primero es tener un **repositorio**, es decir, una carpeta vigilada por Git. Hay dos formas:

=== "Crear un repositorio nuevo"

    Si empiezas un proyecto desde cero:

    ```bash
    mkdir mi-proyecto    # Crea una carpeta llamada mi-proyecto
    cd mi-proyecto       # Entra en esa carpeta
    git init             # Le dice a Git que empiece a vigilarla
    ```

    Git crea dentro una carpeta oculta llamada `.git`. Ahí guardará todo el historial. **No la borres ni la toques.**

=== "Clonar un repositorio existente"

    Si el proyecto ya existe en GitHub (por ejemplo, lo ha creado un compañero), lo descargas con `git clone`:

    ```bash
    git clone git@github.com:usuario/mi-proyecto.git   # Descarga el proyecto
    cd mi-proyecto                                     # Entra en la carpeta
    ```

    Te bajas el proyecto entero, **con todo su historial**.

## 2. Guardar cambios: `status`, `add` y `commit`

Guardar una versión en Git siempre tiene dos pasos: **elegir** qué cambios guardar (`add`) y **guardarlos** con una nota (`commit`). Recuerda el ejemplo del paquete: primero metes cosas en la caja y después la cierras.

### Consultar el estado

`git status` te dice cómo están tus archivos. Úsalo siempre que tengas dudas: no cambia nada, solo informa.

```bash
git status
```

![Salida del comando git status](img/terminal-status.svg)

* En **verde**: cambios que ya están en la caja y se guardarán en la próxima foto.
* En **rojo**: cambios o archivos nuevos que todavía no has metido en la caja.

### Preparar cambios

Con `git add` eliges qué cambios meter en la caja:

```bash
git add archivo.txt      # Mete un archivo concreto
git add docs/            # Mete una carpeta entera
git add .                # Mete todos los cambios (el punto significa "todo lo de aquí")
```

### Confirmar cambios (commit)

Con `git commit` cierras la caja y guardas la foto. Detrás de `-m` escribes, entre comillas, una frase corta que explique qué has hecho:

```bash
git commit -m "Añadir la página de inicio"
```

!!! tip "Escribe mensajes que se entiendan"
    Dentro de un mes no recordarás qué hiciste. "Añadir la página de inicio" ayuda; "cambios" no ayuda nada.

### Ver las diferencias antes de confirmar

Si quieres ver exactamente qué líneas has cambiado antes de guardar:

```bash
git diff             # Cambios que todavía NO están en la caja
git diff --staged    # Cambios que YA están en la caja
```

Las líneas que añadiste salen con `+` (en verde) y las que quitaste con `-` (en rojo).

## 3. Consultar el historial

El historial es la lista de todas las fotos (commits) que has guardado:

```bash
git log                          # Historial completo, con autor y fecha
git log --oneline                # Versión corta: una línea por commit
git log --oneline --graph --all  # Historial en forma de dibujo, con todas las ramas
git show a3f9c21                 # Detalle de un commit concreto
```

![Historial en forma de grafo con git log](img/terminal-log.svg)

Cada commit tiene un **código** (por ejemplo `a3f9c21`), que funciona como su DNI. Lo usarás para referirte a él. Los nombres entre paréntesis te dicen dónde está cada rama y dónde estás tú (`HEAD`).

!!! tip "Para salir del historial"
    Si el historial es largo, la terminal te deja moverte con las flechas. Para salir, pulsa la tecla ++q++.

## 4. Trabajar con ramas

Una **rama** es una copia paralela de tu proyecto para probar cosas sin estropear la versión buena. Es como hacer un borrador aparte: si sale bien, lo pasas a limpio; si sale mal, lo tiras y no ha pasado nada.

La rama principal se llama `main`. Lo normal es crear una rama nueva para cada cosa que quieras hacer y, cuando funcione, **fusionarla** (juntarla) con `main`.

![Diagrama de creación y fusión de ramas](img/ramas.svg)

```bash
git branch                       # Muestra las ramas (la tuya lleva un *)
git switch -c feature/login      # Crea una rama llamada feature/login y entra en ella
# ... aquí trabajas normal: editas, haces add y commit ...
git switch main                  # Vuelves a la rama principal
git merge feature/login          # Juntas los cambios de la rama en main
git branch -d feature/login      # Borras la rama, que ya no hace falta
```

??? note "En otros tutoriales verás `git checkout`"
    `git checkout -b rama` hace lo mismo que `git switch -c rama`. Es la forma antigua; hoy se recomienda `switch` porque su nombre deja más claro lo que hace ("cambiar de rama").

### Resolver conflictos

A veces Git no sabe juntar dos ramas sola. Pasa cuando **las dos han cambiado la misma línea** de un archivo: Git no sabe con cuál quedarse, así que te pregunta. A esto se le llama **conflicto**, y es normal: no has roto nada.

Git marca en el archivo las dos versiones así:

```text
<<<<<<< HEAD
Título: Guía de Git
=======
Título: Manual de Git
>>>>>>> feature/login
```

* Lo que hay entre `<<<<<<<` y `=======` es **tu versión** (la de la rama en la que estás).
* Lo que hay entre `=======` y `>>>>>>>` es **la versión de la otra rama**.

Para resolverlo:

1. Abre el archivo, deja el texto que quieras y **borra las tres líneas de marcas** (`<<<<<<<`, `=======` y `>>>>>>>`).
2. Mete el archivo arreglado en la caja: `git add archivo.md`
3. Guarda la fusión: `git commit`

!!! tip "Visual Studio Code te ayuda"
    VS Code muestra los conflictos con botones: **Accept Current Change** (quedarte con lo tuyo), **Accept Incoming Change** (quedarte con lo de la otra rama) y **Accept Both Changes** (quedarte con las dos).

## 5. Trabajar con repositorios remotos (GitHub)

Hasta ahora todo estaba en tu ordenador. Para trabajar en equipo, usamos una copia en Internet (en GitHub) que hace de **punto de encuentro**: cada persona **sube** sus cambios (`push`) y **descarga** los de los demás (`pull`).

![Flujo colaborativo entre dos compañeros y GitHub](img/flujo-colaborativo.svg)

### Vincular un repositorio local con GitHub

Si creaste el proyecto en tu ordenador con `git init` y ahora quieres subirlo a GitHub:

1. En GitHub, pulsa **New repository** y crea uno vacío (sin marcar la opción de README).
2. Copia estas órdenes, cambiando la dirección por la de tu repositorio:

```bash
git remote add origin git@github.com:usuario/mi-proyecto.git   # Conecta tu carpeta con GitHub
git branch -M main                                             # Se asegura de que tu rama se llama main
git push -u origin main                                        # Sube tu trabajo por primera vez
```

Solo la primera vez hace falta escribir todo eso. A partir de entonces basta con `git push` y `git pull`.

### Sincronizar el trabajo diario

```bash
git pull         # Descarga los cambios de tus compañeros y los junta con los tuyos
git push         # Sube tus commits a GitHub
git fetch        # Solo mira si hay cambios nuevos, sin juntarlos todavía
git remote -v    # Muestra a qué repositorio de Internet estás conectado
```

!!! warning "Haz siempre `pull` antes de `push`"
    Acostúmbrate a hacer **`git pull` al empezar a trabajar y antes de subir tus cambios**. Si tu compañero ha subido algo y tú no lo tienes, GitHub no te dejará subir lo tuyo y verás el error *«Updates were rejected»*. Se arregla haciendo `git pull` y volviendo a hacer `git push`.

## 6. Deshacer cambios

Todos nos equivocamos. Busca en la tabla lo que te ha pasado:

| Me ha pasado esto... | Solución |
| :--- | :--- |
| He estropeado un archivo y quiero dejarlo como estaba en la última foto | `git restore archivo.txt` |
| He metido un archivo en la caja (`add`) y no quería | `git restore --staged archivo.txt` |
| Me he equivocado en el mensaje del último commit (y aún no lo he subido) | `git commit --amend -m "mensaje correcto"` |
| Quiero deshacer el último commit pero conservar mis cambios | `git reset --soft HEAD~1` |
| Quiero anular un commit que ya subí a GitHub | `git revert a3f9c21` |

!!! danger "Cuidado con `git reset --hard`"
    Este comando borra los cambios que no has guardado **y no se pueden recuperar**. Si un commit ya está en GitHub, usa siempre `git revert`: en lugar de borrar la historia, crea un commit nuevo que deshace el anterior, así tus compañeros no tienen problemas.

## 7. Ignorar archivos con `.gitignore`

Hay archivos que **no quieres guardar nunca** en Git: contraseñas, archivos temporales, carpetas que se generan solas... Para eso se crea un archivo llamado `.gitignore` en la carpeta principal del proyecto y se escribe en él lo que Git debe ignorar, una cosa por línea:

```gitignore
# Carpetas de programas y librerías descargadas
venv/
node_modules/

# Carpeta que genera MkDocs al crear la web
site/

# Contraseñas y claves (¡nunca deben subirse!)
.env
*.key

# Archivos que crea el sistema operativo solo
.DS_Store
Thumbs.db
```

El asterisco `*` significa "cualquier cosa": `*.key` ignora todos los archivos que terminen en `.key`.

## 8. Otras utilidades

### Guardar cambios temporalmente (`stash`)

Imagina que estás a mitad de algo y tienes que cambiar de rama urgentemente, pero tu trabajo no está listo para un commit. `stash` lo guarda en un "cajón" temporal:

```bash
git stash         # Guarda tu trabajo a medias en el cajón y deja la carpeta limpia
git stash list    # Muestra lo que hay en el cajón
git stash pop     # Saca del cajón lo último que guardaste
```

### Etiquetas de versión (`tag`)

Una etiqueta es un nombre fácil de recordar para un commit importante, por ejemplo la primera versión terminada:

```bash
git tag -a v1.0 -m "Primera versión terminada"   # Crea la etiqueta v1.0
git push origin v1.0                             # La sube a GitHub
```

### Publicar esta documentación en GitHub Pages

Esta misma web se publica con una sola orden:

```bash
mkdocs gh-deploy
```

MkDocs crea la web y la sube a GitHub, que la publica gratis en Internet.

[Siguiente: Conclusiones :material-arrow-right:](conclusiones.md){ .md-button }
