# Colaborar en GitHub

GitHub incluye herramientas para organizar tareas, revisar propuestas y colaborar con otras personas. Esta guía explica un flujo sencillo y seguro.

## 1. Issues: organizar el trabajo

Un **Issue** sirve para describir un error, una tarea o una idea.

Un Issue útil incluye:

- Un título claro.
- Qué ocurre o qué se quiere conseguir.
- Pasos para reproducir un error, cuando corresponda.
- El resultado esperado y el resultado actual.
- Capturas o registros sin datos privados, si ayudan.
- Etiquetas para clasificar el trabajo.

Ejemplo de reporte:

```markdown
## Problema
El botón de guardar no responde.

## Pasos para reproducirlo
1. Abrir la pantalla de ajustes.
2. Cambiar una opción.
3. Pulsar Guardar.

## Resultado esperado
La opción se guarda.

## Resultado actual
La pantalla no muestra confirmación.
```

No publiques contraseñas, tokens, datos personales ni información sensible en Issues públicos.

## 2. Crear una rama para una tarea

Evita trabajar directamente en `main` cuando estás desarrollando una función o corrección importante.

```bash
git switch main
git pull
git switch -c fix/boton-guardar
```

Utiliza nombres descriptivos, por ejemplo:

- `feature/inventario`
- `fix/error-de-carga`
- `docs/instalacion`

## 3. Realizar y publicar cambios

Edita los archivos, comprueba los resultados y guarda un commit:

```bash
git status
git diff
git add .
git diff --staged
git commit -m "fix: corregir boton de guardado"
git push -u origin fix/boton-guardar
```

Revisa lo que has preparado antes de utilizar `git add .`: podrías incluir archivos que no querías compartir.

## 4. Abrir un Pull Request

Un **Pull Request (PR)** propone integrar los cambios de una rama en otra.

1. Abre el repositorio en GitHub después de publicar tu rama.
2. Pulsa **Compare & pull request** si aparece, o entra en **Pull requests** y selecciona **New pull request**.
3. Comprueba la rama de origen (**compare**) y la rama de destino (**base**).
4. Escribe un título claro.
5. Explica qué has cambiado y por qué.
6. Relaciona el Issue correspondiente cuando proceda, por ejemplo con `Closes #12`.
7. Crea el Pull Request.

Plantilla orientativa para la descripción:

```markdown
## ¿Qué cambia?
Describe la modificación.

## ¿Por qué?
Explica el problema que resuelve.

## Cómo se ha probado
Indica las pruebas realizadas y sus resultados.

## Capturas
Añade imágenes si ayudan a revisar el cambio.

## Lista de comprobación
- [ ] He revisado los cambios.
- [ ] He probado lo que he modificado.
- [ ] No he incluido secretos ni archivos privados.
```

No marques pruebas como realizadas si no las has ejecutado.

## 5. Revisar un Pull Request

Una revisión busca mejorar el proyecto, no atacar a quien ha contribuido.

Como persona revisora:

- Comprueba que el cambio resuelve el objetivo.
- Revisa los efectos secundarios y los casos límite.
- Comprueba las pruebas y los resultados de automatización.
- Señala problemas concretos y explica por qué importan.
- Sugiere una alternativa cuando sea posible.
- Evita aprobar cambios que no hayas revisado.

Como autora o autor del PR:

- Responde a los comentarios con respeto.
- Realiza las correcciones necesarias.
- Publica nuevos commits en la misma rama.
- Explica cualquier decisión que no siga una sugerencia.

## 6. Fusionar el Pull Request

Cuando el cambio esté revisado y cumpla los requisitos del proyecto, una persona con permiso puede fusionarlo.

GitHub ofrece métodos como:

- **Merge commit:** conserva los commits de la rama y crea un commit de fusión.
- **Squash and merge:** reúne los cambios de la rama en un solo commit.
- **Rebase and merge:** aplica los commits sobre la rama de destino sin crear un commit de merge tradicional.

La opción adecuada depende del historial que quiera mantener el proyecto. No existe una única elección correcta para todos los equipos.

Después de fusionar, puedes actualizar tu copia local:

```bash
git switch main
git pull
```

Elimina ramas terminadas cuando ya no sean necesarias, siempre que no contengan trabajo pendiente.

## 7. Mantener una colaboración saludable

- Define cómo nombrar ramas y commits.
- Utiliza Issues para registrar tareas.
- Mantén los Pull Requests centrados en un objetivo.
- Añade una descripción clara a cada cambio.
- No compartas credenciales ni datos privados en comentarios.
- Protege la rama principal con reglas adecuadas al tamaño del proyecto.
- Usa una plantilla de Pull Request para recordar las comprobaciones importantes.

## 8. Otras herramientas de colaboración

- **Discussions:** conversaciones abiertas sobre ideas y preguntas.
- **Projects:** tableros para planificar y seguir tareas.
- **Milestones:** agrupan Issues y Pull Requests para un objetivo o versión.
- **Releases:** presentan versiones publicadas del proyecto.
- **CODEOWNERS:** permite designar responsables de revisar determinadas rutas del repositorio.

## Documentación oficial

- [Acerca de los Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)
- [Acerca de los Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Revisar cambios propuestos](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
- [Fusionar un Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges)
