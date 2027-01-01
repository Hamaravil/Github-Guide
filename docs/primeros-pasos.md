# Primeros pasos con GitHub

Esta guía te acompaña desde la creación de una cuenta hasta la publicación de tu primer repositorio.

## 1. Crear y preparar tu cuenta

1. Abre [github.com](https://github.com/) y crea una cuenta.
2. Elige un nombre de usuario que te resulte cómodo compartir.
3. Verifica tu dirección de correo siguiendo las instrucciones de GitHub.
4. Activa la autenticación en dos pasos desde los ajustes de seguridad.
5. Guarda los códigos de recuperación en un lugar seguro y privado.

No compartas tu contraseña, códigos de recuperación ni códigos de autenticación con nadie.

## 2. Crear un repositorio

1. Inicia sesión en GitHub.
2. Abre el menú **+** y selecciona **New repository**, o utiliza [github.com/new](https://github.com/new).
3. Escribe un nombre corto y descriptivo. Usa guiones para separar palabras, por ejemplo `mi-juego-roblox`.
4. Añade una descripción que explique el propósito del proyecto.
5. Decide la visibilidad:
   - **Public:** cualquier persona puede ver el contenido.
   - **Private:** solo las personas autorizadas pueden acceder.
6. Puedes marcar **Add a README file** para crear la presentación inicial.
7. Si lo necesitas, selecciona una plantilla de `.gitignore` y una licencia.
8. Pulsa **Create repository**.

### ¿Público o privado?

Haz público un proyecto cuando quieras compartir su contenido. Utiliza un repositorio privado para trabajar con material que no quieras mostrar. Recuerda que hacer público un repositorio puede exponer todo su historial, no solo los archivos actuales.

Un repositorio público tampoco concede a cualquiera permiso para modificar directamente el proyecto.

## 3. Crear un buen README

El archivo `README.md` suele ser la primera página que ve una persona al abrir un repositorio.

Una estructura sencilla:

```markdown
# Nombre del proyecto

Una frase que explique qué hace.

## Características
- Función principal.
- Otra función importante.

## Instalación
Explica cómo preparar el proyecto.

## Uso
Incluye instrucciones y ejemplos.

## Contribuir
Explica cómo proponer mejoras.

## Licencia
Indica la licencia elegida.
```

No afirmes que una función está terminada si todavía no funciona. Incluye capturas o demostraciones solo cuando sean reales y útiles.

## 4. Subir archivos desde la web

Para un archivo pequeño puedes:

1. Abrir el repositorio.
2. Seleccionar **Add file** y después **Create new file** o **Upload files**.
3. Escribir un nombre y una ruta, por ejemplo `docs/guia.md`.
4. Añadir el contenido o seleccionar los archivos.
5. Escribir un mensaje de commit que describa el cambio.
6. Confirmar el commit.

Para proyectos con muchos archivos suele ser más cómodo utilizar Git, GitHub Desktop o GitHub CLI.

## 5. Instalar Git

Descarga Git desde [git-scm.com/downloads](https://git-scm.com/downloads) y sigue las instrucciones de tu sistema operativo.

Comprueba la instalación:

```bash
git --version
```

Configura el nombre y el correo que aparecerán en tus commits:

```bash
git config --global user.name "Tu nombre"
git config --global user.email "tu-correo@example.com"
```

Utiliza un correo que puedas asociar a tu cuenta o la dirección privada que GitHub proporciona en los ajustes de correo. No tienes que publicar tu dirección personal.

## 6. Clonar tu repositorio

En la página del repositorio, pulsa **Code**, copia la dirección HTTPS y ejecuta:

```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
```

Sustituye los nombres de ejemplo por los de tu repositorio. La clonación crea una copia local con el historial de Git.

## 7. Editar y publicar cambios

Después de modificar un archivo:

```bash
git status
git add README.md
git commit -m "docs: mejorar la presentación"
git push
```

- `status` muestra el estado de los archivos.
- `add` prepara los cambios que quieres incluir.
- `commit` registra los cambios en el historial local.
- `push` envía los commits a GitHub.

Para conocer más comandos, consulta [Git básico](git-basico.md).

## 8. Alternativa gráfica: GitHub Desktop

[GitHub Desktop](https://desktop.github.com/) permite clonar repositorios, revisar cambios, crear commits y sincronizarlos sin escribir todos los comandos.

Flujo básico:

1. Instala GitHub Desktop desde su web oficial.
2. Inicia sesión en tu cuenta.
3. Clona un repositorio o añade uno local.
4. Edita los archivos con tu editor habitual.
5. Revisa la lista de cambios.
6. Escribe un resumen y crea el commit.
7. Pulsa **Push origin** para subirlo.

## 9. Próximo paso

Cuando ya puedas crear y actualizar repositorios, aprende a trabajar con ramas y Pull Requests en [Colaboración](colaboracion.md).

## Fuentes oficiales

- [Crear un repositorio](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
- [Acerca de los README](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Configurar Git](https://docs.github.com/en/get-started/git-basics/set-up-git)
- [GitHub Desktop](https://docs.github.com/en/desktop)
