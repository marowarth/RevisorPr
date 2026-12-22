# RevisorPr · Revisión de pull requests con Ollama

Revisa pull requests de GitHub con un modelo que se ejecuta en tu equipo. La aplicación, escrita en C# con .NET 11, descarga el diff, le pide a Ollama un resumen en español y publica una revisión con sugerencias para comprobar el cambio. La inferencia se ejecuta localmente y no requiere una API de IA de pago.

## Requisitos

- Docker con contenedores Linux y Docker Compose v2. En Windows puedes usar Docker Desktop. Las imágenes de compilación y ejecución incluyen .NET 11.
- Acceso a GitHub y a los registros de imágenes y modelos durante la instalación.
- Un repositorio de GitHub donde puedas abrir una PR de prueba y publicar una revisión.

## Puesta en marcha

### 1. Crea un token de GitHub

En GitHub, abre **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**. Elige el propietario del repositorio en **Resource owner**. En **Only select repositories**, añade los repositorios que quieras revisar. Concede **Pull requests → Read and write** y pon una fecha de caducidad.

Guarda el token como una credencial. Evita pegarlo en archivos, comandos guardados en el historial o capturas de pantalla. Compose lo entrega al agente como secreto en `/run/secrets/github_token`.

### 2. Configura y arranca los contenedores

Desde la raíz del código descargado, abre PowerShell 7.2 o posterior y entra en la carpeta que contiene `compose.yaml`. Sustituye `tu-usuario/tu-repo` por el repositorio o repositorios(separados por coma) que va a revisar el agente.

```powershell
cd RevisorPr
docker compose version

$env:PR_REPOSITORIES = "tu-usuario/tu-repo,tu-usuario/tu-repo-2"
$env:PR_GITHUB_TOKEN = Read-Host "Token de GitHub" -MaskInput

docker compose up -d --wait ollama
docker compose exec -e OLLAMA_HOST=127.0.0.1:11434 ollama ollama pull qwen2.5-coder:1.5b
docker compose up -d --build --wait
docker compose ps
```

Para vigilar la revisión, abre los registros del agente.

```powershell
docker compose logs -f agente
```

### 3. Comprueba el resultado

Abre una PR con un cambio pequeño en el repositorio que configuraste. En la conversación debería aparecer **Revisión automática con Ollama**, publicada desde la cuenta asociada al token. Si subes un commit nuevo a la misma PR, el agente puede publicar una revisión para ese nuevo commit.

El agente deja dos minutos entre ciclos normales de consulta. La espera total también depende de la descarga del diff, el modelo, el equipo y las PR en cola. `docker compose ps` indica si los contenedores están en ejecución. Los registros del agente indican si la revisión llegó a publicarse.

## Configuración

| Variable | Uso |
| --- | --- |
| `PR_REPOSITORIES` | Lista de repositorios en formato `propietario/repo`, separados por comas. Compose admite `PR_REPOSITORY` para un solo repositorio. |
| `PR_GITHUB_TOKEN` | Token de GitHub. Compose lo usa como origen del secreto del agente. |
| `PR_MODEL` | Modelo de Ollama. El predeterminado es `qwen2.5-coder:1.5b`. |
| `PR_OLLAMA_URL` | Dirección local de Ollama. Compose fija `http://ollama:11434/`. La ejecución fuera de Docker usa `http://127.0.0.1:11434/` por defecto. |

Para probar otro modelo, indica su etiqueta, descárgalo y recrea el agente. Un modelo más capaz puede mejorar las revisiones, con más consumo de memoria o mayor tiempo de respuesta según el equipo.

```powershell
$env:PR_MODEL = "qwen2.5-coder:7b"
docker compose exec -e OLLAMA_HOST=127.0.0.1:11434 ollama ollama pull $env:PR_MODEL
docker compose up -d agente
```

Para cambiar el enfoque del comentario, edita el mensaje con `role = "system"` dentro de `ReviewAsync` en [Program.cs](RevisorPr/Program.cs). El prompt incluye cuatro apartados, **Resumen**, **Cambios**, **Efecto** y **Comprobación**. Reconstruye el agente con `docker compose up -d --build agente`. Usa un commit nuevo para comparar el resultado.

## Cómo funciona y qué límites tiene

1. Consulta hasta las diez PR abiertas con actividad más reciente de cada repositorio.
2. Usa el repositorio, el número de la PR y el último commit para detectar cambios. Busca sus revisiones previas en GitHub para evitar duplicados tras un reinicio.
3. Envía el diff a Ollama en local. Omite diffs vacíos o de más de 4.000 caracteres.
4. Antes de publicar comprueba que la PR sigue abierta y que el commit coincide. Crea una revisión de tipo `COMMENT`.

GitHub sigue siendo necesario para leer las PR y publicar los comentarios. El texto generado queda visible para quienes tengan acceso a la PR. Revisa las sugerencias antes de aplicarlas. La aplicación publica comentarios y deja la comprobación, la aprobación y la integración del código en manos del equipo.

## Diagnóstico rápido

| Síntoma | Qué comprobar |
| --- | --- |
| GitHub devuelve 401, 403 o 404 | Vigencia del token, propietario, repositorio, permiso **Pull requests → Read and write** y aprobación de la organización si procede. |
| Ollama no encuentra el modelo | Que hayas descargado la misma etiqueta que usa `PR_MODEL`. Compruébalo con `docker compose exec -e OLLAMA_HOST=127.0.0.1:11434 ollama ollama list`. |
| La PR no recibe un comentario | Comprueba los registros, el tamaño del diff y si ese commit ya tiene una revisión del agente. |

Para detener el proyecto, ejecuta `docker compose down` desde la carpeta de `compose.yaml`. El volumen de modelos se conserva para el siguiente arranque. Cuando acabes de usar el token en la terminal, elimínalo de la sesión con `Remove-Item Env:PR_GITHUB_TOKEN`.

## Aviso sobre la prueba de concepto

RevisorPr es una prueba de concepto pensada para quienes quieren revisar su código con IA sin enviar el diff a un proveedor externo de IA. Ollama procesa el código en tu PC. GitHub se sigue usando para leer la pull request y publicar el comentario, que puede incluir fragmentos del cambio.

Puedes ajustar el prompt en `ReviewAsync` para adaptar la revisión a tu proyecto. Si quieres revisar aspectos específicos, como legibilidad, gestión de errores o cobertura de pruebas, puedes modificar el agente para que ejecute varios prompts, uno por aspecto. También puedes elegir el modelo de Ollama que prefieras mediante `PR_MODEL`, una vez descargado.
