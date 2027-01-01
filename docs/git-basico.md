# Git básico: comandos y ejemplos

Git registra el historial de los archivos de un proyecto. Esta guía presenta los comandos más habituales y formas prudentes de corregir errores.

> Los comandos se ejecutan en una terminal abierta dentro de la carpeta del proyecto. Sustituye los nombres de ejemplo por los tuyos.

## 1. Comprobar la instalación

```bash
git --version
```

Configura tu identidad una sola vez en el ordenador:

```bash
git config --global user.name "Tu nombre"
git config --global user.email "tu-correo@example.com"
```

Consulta la configuración:

```bash
git config --global --list
```

## 2. Crear o descargar un proyecto

Crear un repositorio Git en la carpeta actual:

```bash
git init
```

Clonar uno que ya existe en GitHub:

```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
```

Comprueba la dirección remota:

```bash
git remote -v
```

Si has creado el repositorio localmente y necesitas conectarlo con uno remoto:

```bash
git remote add origin https://github.com/USUARIO/REPOSITORIO.git
```

No repitas `remote add origin` si ya existe un remoto llamado `origin`. Utiliza `git remote -v` para comprobarlo.

## 3. El ciclo básico: status, add, commit y push

```bash
# Ver archivos modificados
git status

# Preparar un archivo concreto
git add README.md

# Preparar todos los cambios actuales de la carpeta
git add .

# Revisar exactamente qué está preparado
git diff --staged

# Crear un commit
git commit -m "docs: añadir instrucciones"

# Descargar e integrar cambios remotos
git pull

# Enviar commits a GitHub
git push
```

Es buena práctica revisar `git status` y `git diff --staged` antes de cada commit. No incluyas archivos privados o generados accidentalmente.

### Escribir buenos mensajes de commit

Describe el cambio de forma breve y concreta:

- `feat: añadir sistema de inventario`
- `fix: corregir cálculo de puntuación`
- `docs: actualizar instrucciones`
- `refactor: separar módulos de interfaz`
- `test: añadir pruebas de validación`

El prefijo es una convención útil, no una obligación de Git.

## 4. Ramas

Una rama permite trabajar en una modificación sin cambiar inmediatamente la rama principal.

```bash
# Ver ramas locales
git branch

# Crear una rama y cambiar a ella
git switch -c feature/nueva-funcion

# Cambiar a otra rama existente
git switch main

# Publicar la rama por primera vez
git push -u origin feature/nueva-funcion
```

El nombre `main` es habitual, pero tu repositorio puede utilizar otro nombre. Compruébalo con `git branch`.

Cuando el trabajo esté listo, abre un Pull Request en GitHub para revisarlo y fusionarlo.

## 5. Actualizar tu copia local

Antes de empezar a trabajar, puedes traer los cambios de la rama principal:

```bash
git switch main
git pull
```

Si Git avisa de conflictos, no sobrescribas archivos a ciegas. Abre los archivos indicados, decide cómo combinar los cambios, guarda el resultado y continúa el proceso.

## 6. Revisar cambios

```bash
# Resumen de estado
git status

# Cambios que aún no están preparados
git diff

# Cambios preparados para el siguiente commit
git diff --staged

# Historial resumido
git log --oneline --graph --decorate -10

# Archivos incluidos en el último commit
git show --stat
```

## 7. Corregir errores con cuidado

### Quitar un archivo del área de preparación

Si ejecutaste `git add` por error y todavía no has hecho commit:

```bash
git restore --staged ARCHIVO
```

Esto lo quita de la preparación, pero mantiene los cambios de tu archivo.

### Descartar cambios locales de un archivo

```bash
git restore ARCHIVO
```

**Precaución:** descarta los cambios locales no guardados en ese archivo. Comprueba antes que no necesitas conservarlos.

### Cambiar el último mensaje de commit

Si el commit todavía no se ha compartido:

```bash
git commit --amend -m "docs: mensaje corregido"
```

Modificar un commit ya publicado puede complicar el trabajo de otras personas. Coordina cualquier reescritura del historial antes de hacerlo.

### Consultar antes de borrar o reescribir

Comandos como `git reset --hard`, `git clean -fd` y `git push --force` pueden eliminar trabajo o sobrescribir cambios remotos. No los ejecutes como solución automática a un error. Lee primero la documentación y conserva una copia de seguridad.

## 8. Archivos que no deberían subirse

Crea un archivo llamado `.gitignore` en la raíz del proyecto. Ejemplo genérico:

```gitignore
# Archivos temporales
*.tmp
*.log

# Variables de entorno y secretos
.env
.env.*

# Dependencias y salidas generadas (ajusta según tu proyecto)
node_modules/
dist/
build/

# Archivos del editor
.vscode/
.DS_Store
```

Adapta las reglas: algunas carpetas como `.vscode/` pueden contener configuraciones que tu equipo sí quiera compartir. Un `.gitignore` no elimina archivos que ya están siendo seguidos por Git y no sustituye una gestión segura de secretos.

## 9. Autenticación con GitHub

Para operaciones Git por HTTPS, utiliza un método de autenticación compatible, como Git Credential Manager o el inicio de sesión de GitHub CLI:

```bash
gh auth login
```

No pegues tokens en el código, en el README, en capturas de pantalla ni en comandos que queden guardados en el historial de la terminal. Consulta [Seguridad](seguridad.md).

## 10. Problemas frecuentes

| Mensaje o problema | Qué comprobar |
|---|---|
| `not a git repository` | Estás en la carpeta correcta y existe un repositorio Git. |
| `Author identity unknown` | Configura `user.name` y `user.email`. |
| `remote origin already exists` | Revisa `git remote -v`; no añadas el mismo remoto otra vez. |
| `rejected (non-fast-forward)` | El remoto tiene cambios que tu copia todavía no incluye. Revisa el historial y sincroniza antes de volver a publicar. |
| Conflicto de merge | Abre los archivos indicados, resuelve los conflictos y comprueba el resultado antes de continuar. |
| Error de autenticación | Comprueba que has iniciado sesión y que tu cuenta tiene permisos para el repositorio. |

## Referencias

- [Git Book en español](https://git-scm.com/book/es/v2)
- [Comandos de Git](https://git-scm.com/docs)
- [Guardar cambios con commits](https://docs.github.com/en/get-started/using-git/about-git)
- [Ignorar archivos](https://docs.github.com/en/get-started/git-basics/ignoring-files)
