# Glosario Git y GitHub

| Término | Significado |
|---|---|
| **Git** | Sistema de control de versiones distribuido. |
| **GitHub** | Plataforma para alojar repositorios Git y colaborar. |
| **Repositorio (repo)** | Proyecto con sus archivos y su historial de cambios. |
| **Commit** | Registro de un conjunto de cambios en el historial. |
| **Branch (rama)** | Línea de trabajo independiente dentro del historial. |
| **Main** | Nombre habitual de la rama principal. |
| **Clone** | Copia local de un repositorio remoto con su historial. |
| **Fork** | Copia de un repositorio en otra cuenta o espacio de GitHub. |
| **Remote (remoto)** | Referencia a un repositorio alojado en otro lugar, como GitHub. |
| **Origin** | Nombre convencional del remoto principal. |
| **Push** | Envía commits locales al repositorio remoto. |
| **Pull** | Descarga e integra cambios del remoto en la rama actual. |
| **Fetch** | Descarga referencias y objetos remotos sin integrarlos automáticamente en la rama actual. |
| **Merge** | Integra cambios de una rama en otra. |
| **Rebase** | Reaplica commits sobre otra base, modificando el historial resultante. |
| **Pull Request (PR)** | Propuesta para revisar e integrar cambios entre ramas. |
| **Issue** | Registro de un error, tarea, pregunta o propuesta. |
| **Review** | Revisión de los cambios de un Pull Request. |
| **Conflict (conflicto)** | Situación en la que Git necesita que se decida cómo combinar cambios incompatibles. |
| **README** | Documento de presentación e instrucciones de un repositorio. |
| **.gitignore** | Archivo que indica qué archivos no debe añadir Git cuando aún no están siendo seguidos. |
| **Release** | Publicación de una versión del proyecto, normalmente asociada a una etiqueta. |
| **Tag (etiqueta)** | Referencia con nombre a un punto del historial, a menudo una versión. |
| **GitHub Actions** | Servicio de automatización de tareas mediante workflows. |
| **Workflow** | Proceso automatizado definido normalmente en un archivo YAML. |
| **Artifact** | Archivo generado o conservado por un workflow. |
| **GitHub Pages** | Servicio para publicar sitios web estáticos desde un repositorio. |
| **Token** | Credencial que permite autenticar o autorizar determinadas operaciones. Debe mantenerse en secreto. |
| **SSH key** | Par de claves utilizado para autenticación segura; la clave privada no debe compartirse. |
| **2FA** | Autenticación en dos pasos: añade una segunda comprobación al inicio de sesión. |
| **Dependabot** | Herramienta de GitHub para ayudar a mantener dependencias actualizadas y detectar vulnerabilidades. |
| **CODEOWNERS** | Archivo que permite asignar responsables de revisión a partes del repositorio. |

## Diferencias que conviene recordar

### Git vs. GitHub

Git es la herramienta de control de versiones. GitHub es una plataforma que aloja repositorios Git y añade funciones de colaboración.

### Fork vs. Clone

Un fork crea una copia de un repositorio dentro de GitHub, normalmente bajo otra cuenta. Un clone descarga una copia del repositorio en tu ordenador.

### Fetch vs. Pull

`git fetch` descarga información del remoto, pero no integra automáticamente esos cambios en la rama actual. `git pull` realiza una descarga y después integra los cambios según la configuración y estrategia elegidas.

### Commit vs. Push

Un commit guarda cambios en el historial local. Push envía esos commits a un repositorio remoto.

### Issue vs. Pull Request

Un Issue describe trabajo o una conversación. Un Pull Request propone cambios concretos y permite revisarlos antes de fusionarlos.

## Sigue aprendiendo

- [Git Book en español](https://git-scm.com/book/es/v2)
- [Documentación de GitHub](https://docs.github.com/)
