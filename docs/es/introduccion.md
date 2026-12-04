# Introducción y Arquitectura de Git

## ¿Qué es el control de versiones?

Imagina que estás haciendo un trabajo de clase. Cada vez que haces un cambio importante, guardas una copia nueva "por si acaso". Al final tu carpeta acaba así:

```text
trabajo_final.docx
trabajo_final_v2.docx
trabajo_final_v2_BUENO.docx
trabajo_final_v2_BUENO_ahora_si.docx
```

Es un lío: no sabes qué cambió en cada copia, ocupan espacio y, si trabajas con un compañero, es fácil que uno borre lo que hizo el otro.

Un **sistema de control de versiones** soluciona esto. Es un programa que:

* **Guarda un historial** de todos los cambios, como un álbum de fotos de tu proyecto.
* Te deja **volver atrás** a cualquier versión anterior.
* Apunta **quién** cambió **qué** y **cuándo**.
* Permite que **varias personas** trabajen en lo mismo sin pisarse.

Con Git tienes **una sola carpeta** y, dentro, todo el historial de cambios.

### Tipos de sistemas de control de versiones

No hace falta que te los aprendas; es solo para que veas dónde encaja Git:

| Tipo | Cómo funciona (explicado fácil) | Ejemplos |
| :--- | :--- | :--- |
| **Local** | El historial está solo en tu ordenador. Si se rompe, lo pierdes. | RCS |
| **Centralizado** | Hay un único ordenador "jefe" (servidor) con el historial. Si se cae, nadie puede trabajar. | Subversion (SVN), CVS |
| **Distribuido** | **Cada persona tiene una copia completa** del historial. Si un ordenador falla, los demás siguen teniéndolo todo. | **Git**, Mercurial |

## ¿Qué es Git?

**Git** es un programa gratuito de control de versiones. Lo creó **Linus Torvalds en 2005** (el mismo creador de Linux) y hoy lo usan casi todas las empresas de informática del mundo.

¿Por qué es tan popular?

* :material-lightning-bolt: **Es rápido:** trabaja en tu propio ordenador, sin esperar a Internet.
* :material-source-branch: **Permite probar cosas sin miedo:** puedes crear una "copia de pruebas" (rama) en un segundo.
* :material-shield-check: **Es seguro:** Git pone a cada versión un código único, como una huella dactilar. Si alguien intentara modificar el historial a escondidas, Git lo notaría.
* :material-lan-disconnect: **Funciona sin Internet:** puedes guardar versiones en el tren o sin wifi.
* :material-license: **Es libre y gratuito.**

## Conceptos clave

Estas son las palabras que más vas a oír. No te preocupes si no las entiendes todas ahora; las verás en práctica más adelante.

| Palabra | Qué significa (con un ejemplo) |
| :--- | :--- |
| **Repositorio** (o "repo") | La carpeta de tu proyecto vigilada por Git. Dentro tiene una carpeta oculta llamada `.git` donde guarda el historial. |
| **Commit** | Una "foto" de tu proyecto en un momento concreto, con una nota que explica qué hiciste. Como un punto de guardado en un videojuego. |
| **Rama** (*branch*) | Una copia paralela del proyecto para probar algo sin tocar la versión buena. La rama principal se llama `main`. |
| **HEAD** | Una marca que indica "estás aquí": en qué rama y en qué foto estás trabajando ahora. |
| **Remoto** (*remote*) | Una copia de tu repositorio guardada en Internet (por ejemplo, en GitHub). Normalmente se llama `origin`. |
| **Clonar** | Descargarte a tu ordenador un repositorio que está en Internet. |
| **Merge** (fusionar) | Juntar los cambios de una rama con otra. |

## Los tres estados principales de Git

Esta es la idea más importante de Git. Tus cambios pasan por **tres zonas** antes de quedar guardados. Piensa en ello como **enviar un paquete**:

1. **Directorio de trabajo** (*Working Directory*): es tu carpeta normal, donde escribes y editas archivos. Es como tu **mesa**, donde preparas las cosas.
2. **Área de preparación** (*Staging Area*): es una zona intermedia donde eliges qué cambios quieres guardar. Es como **meter cosas en la caja** antes de cerrarla.
3. **Repositorio local** (carpeta `.git`): es donde Git guarda las fotos (commits) para siempre. Es como **cerrar la caja y ponerle una etiqueta** con la fecha y una nota.

¿Por qué existe la zona intermedia? Porque así puedes elegir: si has cambiado cinco archivos pero solo tres están listos, metes solo esos tres en la caja.

## Esquema del flujo de trabajo

Este dibujo muestra el camino que siguen tus cambios, desde tu ordenador hasta Internet:

![Arquitectura y flujo de trabajo de Git](img/arquitectura.svg)

El ciclo de todos los días es:

1. **Editas** tus archivos en tu carpeta (directorio de trabajo).
2. **Eliges** qué cambios guardar con `git add` → van a la zona de preparación.
3. **Guardas** la foto con `git commit` → queda en tu historial.
4. **Subes** tus fotos a Internet con `git push` → tus compañeros ya pueden verlas.
5. **Descargas** lo que han hecho tus compañeros con `git pull`.

## Ciclo de vida de un archivo

Git pone una "etiqueta" a cada archivo según cómo esté:

![Ciclo de vida de un archivo en Git](img/ciclo-vida.svg)

* **Sin seguimiento** (*untracked*): un archivo nuevo que Git todavía no vigila. Git sabe que existe, pero no lo guarda.
* **Sin modificar** (*unmodified*): un archivo que Git vigila y que no has tocado desde la última foto.
* **Modificado** (*modified*): has cambiado el archivo, pero todavía no lo has metido en la caja.
* **Preparado** (*staged*): el cambio ya está en la caja y saldrá en la próxima foto.

??? note "¿Git y GitHub son lo mismo? No."
    * **Git** es el **programa** que instalas en tu ordenador. Guarda el historial en tu carpeta.
    * **GitHub** es una **página web** donde puedes subir tus repositorios para tenerlos en Internet, compartirlos y trabajar en equipo.

    Una comparación: Git es como la cámara de fotos y GitHub es como un álbum en la nube donde las compartes. Hay otras webs parecidas a GitHub, como **GitLab** o **Bitbucket**, y todas usan Git.

Si más adelante quieres saber más, existe un libro oficial gratuito: [Pro Git en español](https://git-scm.com/book/es/v2).

[Siguiente: Instalación :material-arrow-right:](instalacion.md){ .md-button }
