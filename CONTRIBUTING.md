# Cómo contribuir

¡Gracias por ayudar a mejorar GitHub Guide! Las correcciones, ejemplos y explicaciones más claras son bienvenidas.

## Antes de enviar cambios

1. Busca si ya existe un Issue o Pull Request sobre el mismo tema.
2. Para cambios grandes, abre primero un Issue y describe la propuesta.
3. Trabaja en una rama con un nombre descriptivo.
4. Mantén cada Pull Request centrado en un objetivo.
5. Comprueba los enlaces y los bloques de código que hayas modificado.

## Estilo de la documentación

- Escribe en español claro y natural.
- Explica los términos técnicos cuando aparezcan por primera vez.
- Utiliza títulos que describan el contenido.
- Incluye ejemplos que se puedan adaptar fácilmente.
- No presentes una suposición como si fuera una función confirmada.
- Evita comandos destructivos sin una advertencia visible.
- No incluyas contraseñas, tokens, datos personales ni credenciales reales.
- Prefiere enlaces a documentación oficial cuando hables de funciones de GitHub.

## Flujo recomendado

```bash
git switch main
git pull
git switch -c docs/descripcion-del-cambio

# Edita y revisa tus archivos
git status
git diff

git add ARCHIVO.md
git diff --staged
git commit -m "docs: describir el cambio"
git push -u origin docs/descripcion-del-cambio
```

Después abre un Pull Request y explica:

- Qué has cambiado.
- Por qué es útil.
- Qué pruebas o comprobaciones has realizado.
- Qué queda pendiente, si corresponde.

## Revisiones

Las revisiones deben ser respetuosas, específicas y centradas en el contenido. Agradecemos que se compruebe la exactitud de los comandos y de los enlaces oficiales.

## Alcance del proyecto

Esta es una guía educativa independiente en español. No representa oficialmente a GitHub ni sustituye su documentación oficial.
