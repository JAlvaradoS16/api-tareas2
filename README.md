# API de tareas

Aplicación de laboratorio del curso SOFT-756 (Implementación de CI/CD y Prácticas DevOps). Es una
API pequeña en Python (Flask) que guarda tareas en memoria. El código de la aplicación casi no
cambia durante el curso: lo que crece es el **pipeline** que la construye, la prueba, la empaqueta
y la despliega.

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/health` | `{"estado": "ok"}` si la API está viva |
| GET | `/version` | Versión desplegada y ambiente (`APP_VERSION`, `APP_ENV`) |
| GET | `/tareas` | Lista de tareas |
| GET | `/tareas/<id>` | Una tarea, o 404 |
| POST | `/tareas` | Crea una tarea con `{"titulo": "..."}`; 201, o 400 si el título no es válido |

Si la variable `API_TOKEN` tiene valor, `POST /tareas` exige el encabezado
`Authorization: Bearer <token>`. Las lecturas no lo exigen.

## Configuración

| Variable | Para qué sirve | Valor por defecto |
|---|---|---|
| `APP_ENV` | Nombre del ambiente (desarrollo, staging, produccion) | `desarrollo` |
| `APP_VERSION` | Versión que reporta `/version` | `dev` |
| `API_TOKEN` | Token que protege `POST /tareas` | sin valor (no se exige) |

## Correr en local

Requisitos: Python 3.10 o posterior, Git y una terminal Bash (en Windows, **Git Bash**).

```bash
python -m venv .venv
source .venv/bin/activate          # en Windows (Git Bash): source .venv/Scripts/activate
python -m pip install -r requirements-dev.txt
bash scripts/pruebas.sh            # corre las pruebas
python -m flask --app app run --port 8000
```

Con la API en marcha, en otra terminal:

```bash
bash scripts/smoke.sh http://localhost:8000
```

Resultado esperado:

```text
Smoke test contra http://localhost:8000
OK /health
OK /version -> {"ambiente":"desarrollo","version":"dev"}
OK /tareas
Smoke test superado
```

## Estructura

```text
app/            código de la API (config.py lee las variables de entorno)
tests/          pruebas con pytest
scripts/        pruebas.sh y smoke.sh: los mismos comandos en local y en el pipeline
docs/           documentación del flujo de entrega
requirements.txt       dependencias de la aplicación, con versión fija
requirements-dev.txt   dependencias para desarrollar y probar
```

## Imagen de contenedor

En cada push a `main`, el workflow CI/CD ejecuta las pruebas antes de construir la imagen y publicar en GHCR. El tag de la imagen es el SHA completo del commit. La etiqueta OCI `org.opencontainers.image.revision` conserva ese SHA incluso si la imagen se vuelve a etiquetar. Para leerla en una imagen local, usa `docker image inspect --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}' IMAGEN`. Si ejecutas el contenedor, `/version` también devuelve el SHA.

### Qué excluye .dockerignore

| Entrada | Qué pasaría si entrara a la imagen |
| --- | --- |
| `.git` | Añadiría el historial y podría exponer datos de versiones anteriores. |
| `.github` | Añadiría la configuración de CI/CD, que la API no necesita para arrancar. |
| `.venv` | Duplicaría dependencias y podría incluir binarios de otro sistema operativo. |
| `venv` | Añadiría otro entorno virtual local con el mismo riesgo de incompatibilidad. |
| `**/__pycache__` | Añadiría cachés de bytecode generadas fuera del contenedor. |
| `**/*.pyc` | Añadiría archivos compilados que pueden corresponder a otra versión de Python. |
| `.pytest_cache` | Incluiría resultados de ejecuciones locales de pytest. |
| `.ruff_cache` | Incluiría datos temporales del análisis de código. |
| `.coverage` | Incluiría los datos de cobertura de las pruebas. |
| `htmlcov` | Incluiría el informe HTML de cobertura y aumentaría el tamaño. |
| `reportes` | Incluiría reportes de CI que pueden mostrar rutas y datos de prueba. |
| `tests` | Incluiría código y datos de pruebas que la API desplegada no usa. |
| `docs` | Aumentaría el tamaño con documentación que la API no necesita en ejecución. |
| `.env` | Podría exponer credenciales y configuración local a quien descargue la imagen. |

### Comparación de las bases de Python

Mediciones de la imagen de la API realizadas con `docker image ls` en GitHub Actions.

| Base | Disco | Contenido | Ejecución |
| --- | ---: | ---: | --- |
| `python:3.12` | 1,61 GB | 414 MB | [GitHub Actions](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46346143688) |
| `python:3.12-slim` | 188 MB | 45,5 MB | [GitHub Actions](https://github.com/JAlvaradoS16/api-tareas2/actions/runs/46346013719) |

La imagen final usa `python:3.12-slim` porque ocupa menos espacio y puede ejecutar la API con sus dependencias de producción.
