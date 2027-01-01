# GitHub Guide

Una guía práctica, gratuita y en español para aprender a usar **GitHub** desde cero: crear repositorios, guardar proyectos, trabajar con Git, colaborar con otras personas y mantener el código seguro.

> **Objetivo:** que puedas pasar de no conocer GitHub a publicar y mantener un proyecto propio con un flujo de trabajo ordenado.

## ¿Qué aprenderás?

- Qué son Git y GitHub, y en qué se diferencian.
- Cómo preparar tu cuenta y crear tu primer repositorio.
- Cómo escribir un buen README y organizar los archivos.
- Cómo guardar cambios con commits y sincronizarlos con GitHub.
- Cómo utilizar ramas, Issues y Pull Requests.
- Cómo colaborar sin sobrescribir el trabajo de otras personas.
- Cómo proteger tus repositorios, tokens y contraseñas.
- Cómo descubrir GitHub Actions, Releases y GitHub Pages.

## Ruta de aprendizaje

| Paso | Tema | Guía |
|---|---|---|
| 1 | Primeros pasos y primer repositorio | [docs/primeros-pasos.md](docs/primeros-pasos.md) |
| 2 | Git en la terminal: comandos y ejemplos | [docs/git-basico.md](docs/git-basico.md) |
| 3 | Colaboración, Issues y Pull Requests | [docs/colaboracion.md](docs/colaboracion.md) |
| 4 | Seguridad de cuentas y repositorios | [docs/seguridad.md](docs/seguridad.md) |
| 5 | Términos importantes | [docs/glosario.md](docs/glosario.md) |

Puedes leer las guías en orden o ir directamente al tema que necesites.

---

## 1. Git y GitHub: ¿son lo mismo?

No.

- **Git** es un sistema de control de versiones. Registra los cambios de tus archivos y permite volver a versiones anteriores.
- **GitHub** es una plataforma para alojar repositorios Git en Internet y colaborar con otras personas.

Puedes utilizar Git sin GitHub. GitHub, por su parte, utiliza Git para gestionar el historial de los repositorios.

## 2. Crear tu primer repositorio

1. Inicia sesión en [github.com](https://github.com/).
2. Pulsa **New repository**.
3. Escribe un nombre claro, por ejemplo `mi-primer-proyecto`.
4. Añade una descripción breve.
5. Elige **Public** si quieres que cualquiera pueda verlo, o **Private** si quieres limitar el acceso.
6. Marca **Add a README file** para empezar con una página de presentación.
7. Pulsa **Create repository**.

Un repositorio es el espacio donde se guardan los archivos y el historial de un proyecto.

**Consejo:** antes de publicar, comprueba que no estás incluyendo contraseñas, claves API, tokens, datos privados o archivos personales.

## 3. Tu primer flujo de trabajo con Git

Después de instalar Git y configurar tu nombre y correo, puedes clonar el repositorio, editar los archivos y publicar los cambios.

```bash
# Descargar una copia del repositorio
git clone https://github.com/USUARIO/REPOSITORIO.git

# Entrar en la carpeta
cd REPOSITORIO

# Comprobar qué ha cambiado
git status

# Preparar los cambios
git add README.md

# Guardar una versión en el historial
git commit -m "docs: actualizar README"

# Enviar los cambios a GitHub
git push
```

Sustituye `USUARIO` y `REPOSITORIO` por los datos reales. Para una explicación completa, consulta [Git básico](docs/git-basico.md).

## 4. Organiza bien tus proyectos

Un repositorio claro suele tener:

- Un `README.md` que explique qué hace el proyecto y cómo utilizarlo.
- Carpetas con nombres descriptivos.
- Instrucciones de instalación y configuración.
- Una licencia, cuando hayas decidido cómo permites reutilizar el contenido.
- Un `.gitignore` para excluir archivos locales o generados.
- Instrucciones para informar de errores y contribuir, si aceptas colaboraciones.

No necesitas crear todos estos archivos desde el primer día. Añade los que tengan sentido para tu proyecto.

## 5. Colabora con ramas y Pull Requests

Una forma segura de trabajar es:

1. Crear una rama para una tarea.
2. Realizar cambios en esa rama.
3. Guardar los cambios en uno o varios commits.
4. Subir la rama a GitHub.
5. Abrir un Pull Request para explicar y revisar los cambios.
6. Corregir lo que sea necesario y fusionar el Pull Request cuando esté listo.

Así puedes revisar una modificación antes de incorporarla a la rama principal. La guía de [colaboración](docs/colaboracion.md) explica el proceso.

## 6. Protege tu cuenta y tus proyectos

- Activa la autenticación en dos pasos (2FA) o utiliza una passkey cuando esté disponible.
- No publiques tokens, contraseñas ni claves privadas.
- Concede únicamente los permisos necesarios.
- Revisa las dependencias y las alertas de seguridad.
- Comprueba los permisos de los workflows de GitHub Actions.
- Mantén actualizados Git, tus herramientas y las dependencias del proyecto.

Lee [Seguridad](docs/seguridad.md) antes de compartir un proyecto.

---

## Herramientas útiles

| Herramienta | Para qué sirve |
|---|---|
| [Git](https://git-scm.com/) | Controlar versiones desde tu ordenador. |
| [GitHub Desktop](https://desktop.github.com/) | Usar Git con una interfaz gráfica. |
| [GitHub CLI](https://cli.github.com/) | Gestionar repositorios, Issues y Pull Requests desde la terminal. |
| [Visual Studio Code](https://code.visualstudio.com/) | Editar código y trabajar con Git. |
| [Documentación oficial de GitHub](https://docs.github.com/) | Consultar las funciones y guías oficiales. |
| [Git Book](https://git-scm.com/book/es/v2) | Aprender Git con explicaciones detalladas. |

## Preguntas frecuentes

### ¿Necesito pagar para crear repositorios?

No. GitHub ofrece cuentas y repositorios gratuitos. Algunas funciones y servicios tienen límites o planes de pago; consulta la página oficial de [precios](https://github.com/pricing).

### ¿Puedo usar GitHub sin saber programar?

Sí. Puedes utilizarlo para documentos, apuntes, guías, páginas web y otros archivos de texto, además de proyectos de programación.

### ¿Publicar un repositorio significa que cualquiera puede modificarlo?

No. En un repositorio público cualquiera puede consultar el contenido, pero para enviar cambios directamente necesita los permisos correspondientes. Otras personas pueden proponer modificaciones mediante Pull Requests.

### ¿Qué diferencia hay entre guardar un archivo y hacer un commit?

Guardar un archivo modifica tu copia de trabajo. Un commit registra un conjunto de cambios en el historial de Git. Después puedes enviar esos commits a GitHub con `git push`.

### ¿Cómo puedo corregir un error?

Consulta [Git básico](docs/git-basico.md) y, antes de ejecutar comandos destructivos como `git reset --hard` o forzar un push, asegúrate de entender qué cambios podrías perder.

---

## Contribuir

Las mejoras, correcciones y ejemplos son bienvenidos. Lee [CONTRIBUTING.md](CONTRIBUTING.md) antes de enviar una propuesta.

## Aviso

Esta guía es un recurso educativo independiente y comunitario. No está afiliada, patrocinada ni respaldada oficialmente por GitHub, Inc. Los nombres y marcas pertenecen a sus respectivos propietarios.

---

**Empieza aquí:** [Primeros pasos con GitHub](docs/primeros-pasos.md).
