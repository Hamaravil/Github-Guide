# Seguridad en GitHub

La seguridad empieza antes de publicar el código. Una contraseña, un token o una clave API incluidos en un repositorio pueden terminar en manos de otras personas.

## 1. Protege tu cuenta

- Utiliza una contraseña única y robusta.
- Activa la autenticación en dos pasos (2FA).
- Considera utilizar una passkey o una llave de seguridad compatible.
- Guarda los códigos de recuperación en un lugar privado.
- Revisa periódicamente las sesiones y aplicaciones autorizadas.
- Desconfía de mensajes que te pidan iniciar sesión desde enlaces inesperados.

Nunca compartas códigos de autenticación ni códigos de recuperación.

## 2. No publiques secretos

Ejemplos de información que nunca debe subirse al repositorio:

- Contraseñas.
- Tokens de acceso.
- Claves privadas SSH.
- Claves API.
- Credenciales de bases de datos.
- Archivos de configuración con secretos.
- Códigos de recuperación.

Un archivo `.gitignore` ayuda a evitar que ciertos archivos se añadan accidentalmente, pero no protege un secreto que ya fue incluido en un commit.

### Utiliza variables de entorno

En un proyecto local puedes guardar valores sensibles en un archivo `.env` que no se publique:

```dotenv
API_KEY=valor_local_privado
```

Incluye la regla correspondiente en `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

El archivo `.env.example` puede mostrar los nombres de las variables necesarias, pero debe contener valores ficticios o vacíos, nunca credenciales reales.

### Si publicaste un token por accidente

1. **Revoca o elimina inmediatamente el token** desde el servicio que lo emitió. No basta con borrar el texto del archivo.
2. Genera una nueva credencial si todavía la necesitas.
3. Revisa los registros de actividad y el posible uso no autorizado.
4. Elimina el secreto de los archivos y revisa el historial Git. Una modificación nueva no borra el secreto de los commits anteriores.
5. Si fuera necesario, sigue el procedimiento oficial para limpiar el historial y coordina el cambio con quienes tengan una copia del repositorio.

No pegues el token filtrado en un Issue para pedir ayuda.

## 3. Concede solo los permisos necesarios

Antes de invitar a una persona o una aplicación:

- Comprueba qué cuenta recibirá el acceso.
- Elige el nivel mínimo de permisos que permita realizar la tarea.
- Evita conceder administración si no es necesario.
- Retira los accesos cuando dejen de ser necesarios.
- Revisa las aplicaciones OAuth y GitHub Apps autorizadas.

En proyectos compartidos, protege la rama principal con reglas que requieran revisión o comprobaciones cuando tenga sentido.

## 4. Protege GitHub Actions

Los workflows pueden ejecutar código y utilizar permisos del repositorio. Trátalos como parte de la superficie de seguridad.

- Utiliza `permissions` para conceder únicamente los permisos necesarios.
- Guarda credenciales en GitHub Actions Secrets o en un gestor de secretos adecuado.
- No imprimas secretos en los registros.
- Revisa cuidadosamente workflows que ejecutan código de Pull Requests externos.
- Fija acciones de terceros a versiones revisadas; para entornos de alta seguridad, considera fijarlas a un SHA completo.
- No ejecutes comandos privilegiados sobre código no confiable.
- Revisa las dependencias y las acciones que utiliza cada workflow.

Ejemplo de permisos limitados para un workflow que solo necesita leer el repositorio:

```yaml
name: Comprobacion
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  comprobar:
    runs-on: ubuntu-latest
    steps:
      - name: Descargar el repositorio
        uses: actions/checkout@v4
      - name: Mostrar mensaje
        run: echo "Workflow ejecutado"
```

Es un ejemplo educativo mínimo, no una configuración universal. Revisa la versión de cada acción y los permisos que necesita tu proyecto antes de utilizarlo en producción.

## 5. Revisa dependencias y alertas

Las dependencias pueden introducir vulnerabilidades incluso cuando tu propio código está bien escrito.

Según el repositorio y las funciones disponibles, puedes utilizar:

- **Dependabot alerts:** avisos sobre dependencias vulnerables.
- **Dependabot security updates:** propuestas automáticas para actualizar dependencias vulnerables compatibles.
- **Dependency graph:** información sobre dependencias detectadas.
- **Secret scanning:** detección de determinados secretos publicados accidentalmente.
- **Code scanning:** análisis de código para localizar posibles vulnerabilidades.

Activa y configura estas funciones según las necesidades del proyecto. Ninguna herramienta garantiza detectar todos los problemas.

## 6. Publicar código con cuidado

Antes de cambiar un repositorio privado a público:

1. Revisa todos los archivos actuales.
2. Examina el historial de commits.
3. Busca claves, contraseñas y datos personales.
4. Comprueba que tienes derecho a publicar el código, imágenes y recursos incluidos.
5. Revisa la licencia y las contribuciones de terceros.
6. Comprueba los workflows y los permisos configurados.

Recuerda que eliminar un archivo en el commit más reciente no elimina necesariamente su contenido del historial.

## 7. Informar de una vulnerabilidad

No publiques detalles explotables de una vulnerabilidad en un Issue público antes de que exista una solución.

Comprueba si el repositorio ofrece **Private vulnerability reporting** o un archivo `SECURITY.md` con instrucciones para comunicar problemas de forma privada. Si no existen, contacta con las personas responsables mediante un canal privado adecuado.

## Fuentes oficiales

- [Protección de la cuenta](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure)
- [Mantener los datos de autenticación seguros](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-authentication-to-github)
- [Secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning)
- [Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts)
- [Seguridad de GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions)
- [Política de seguridad de un repositorio](https://docs.github.com/en/code-security/getting-started/adding-a-security-policy-to-your-repository)
