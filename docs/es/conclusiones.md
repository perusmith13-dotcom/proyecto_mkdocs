# Conclusiones y Buenas Prácticas

Con Git se acabaron las carpetas llenas de copias como `trabajo_final_v2_BUENO.docx`. Tienes una sola carpeta con todo el historial, puedes volver atrás cuando quieras y trabajar en equipo sin perder nada.

## Ventajas principales comprobadas

* :material-history: **Sabes qué pasó en cada momento:** cada cambio queda apuntado con su autor, su fecha y una nota que lo explica.
* :material-account-group: **Trabajo en equipo sin líos:** cada persona trabaja en su ordenador y luego se juntan los cambios.
* :material-source-branch: **Puedes probar cosas sin miedo:** las ramas te dejan experimentar sin estropear lo que ya funciona.
* :material-backup-restore: **Los errores tienen arreglo:** puedes volver a cualquier versión anterior en segundos.
* :material-rocket-launch: **Publicar es fácil:** con GitHub Pages puedes poner tu proyecto en Internet gratis, como esta web.

## Beneficios para la empresa

Git no es solo para programadores. En una empresa marca la diferencia:

| Situación | Sin Git | Con Git |
| :--- | :--- | :--- |
| **Copias de seguridad** | Hay que acordarse de hacerlas a mano | Cada commit es una copia, y además está en GitHub |
| **Trabajo en equipo** | Enviarse archivos por correo o USB | Todos trabajan sobre el mismo proyecto compartido |
| **Algo deja de funcionar** | Nadie sabe qué se cambió | Se busca el cambio exacto y se deshace |
| **Saber quién hizo qué** | Imposible | Cada cambio tiene autor y fecha |
| **Precio** | — | Gratis |

## Buenas prácticas recomendadas

Estos hábitos te ahorrarán muchos problemas:

* **Haz commits pequeños y a menudo:** mejor guardar cada paso por separado que todo de golpe al final del día.
* **Escribe mensajes claros:** que expliquen qué has hecho. Evita mensajes como *"cambios"* o *"cosas"*.
* **Usa `.gitignore`:** para no subir nunca contraseñas ni archivos basura.
* **Una rama para cada tarea:** no trabajes directamente en `main`; así la versión buena siempre está a salvo.
* **Sincroniza a menudo:** haz `git pull` al empezar y antes de cada `git push`.

### Convención de mensajes de commit

Muchos equipos empiezan el mensaje con una palabra que indica **qué tipo de cambio** es. Así, con un vistazo al historial se entiende todo:

| Palabra | Cuándo usarla | Ejemplo |
| :--- | :--- | :--- |
| `feat:` | Añades algo nuevo | `feat: añadir pantalla de login` |
| `fix:` | Arreglas un error | `fix: corregir enlace roto en el menú` |
| `docs:` | Cambias la documentación | `docs: completar sección de instalación` |
| `style:` | Cambias el aspecto o el formato, no lo que hace | `style: ajustar sangría del YAML` |
| `refactor:` | Reorganizas el código sin cambiar lo que hace | `refactor: separar funciones de validación` |
| `chore:` | Tareas de mantenimiento | `chore: actualizar .gitignore` |

## Chuleta de comandos esenciales

Los comandos que más vas a usar, en una sola tabla:

| Comando | Para qué sirve |
| :--- | :--- |
| `git init` | Empezar a usar Git en una carpeta. |
| `git clone <dirección>` | Descargar un proyecto de GitHub. |
| `git status` | Ver cómo están tus archivos. |
| `git add <archivo>` | Elegir qué cambios guardar (meterlos en la caja). |
| `git commit -m "mensaje"` | Guardar la foto con una nota. |
| `git diff` | Ver qué líneas has cambiado. |
| `git log --oneline` | Ver el historial resumido. |
| `git switch -c <rama>` | Crear una rama nueva y entrar en ella. |
| `git merge <rama>` | Juntar otra rama con la tuya. |
| `git pull` | Descargar los cambios de tus compañeros. |
| `git push` | Subir tus cambios a GitHub. |
| `git restore <archivo>` | Deshacer los cambios de un archivo. |
| `git revert <código>` | Anular un commit ya subido. |
| `git stash` | Guardar el trabajo a medias en un cajón temporal. |

## Conclusión final

Git es una herramienta imprescindible en informática, y no solo para programar: los administradores de sistemas lo usan para guardar sus scripts y configuraciones, y los equipos de documentación para escribir guías como esta. Al principio cuesta un poco acostumbrarse a los comandos, pero con unos días de práctica se vuelve algo natural, y la tranquilidad de no perder nunca tu trabajo lo compensa con creces.

[Volver al inicio :material-home:](index.md){ .md-button .md-button--primary }
