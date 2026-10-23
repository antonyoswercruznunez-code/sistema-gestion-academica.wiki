# Arquitectura

El sistema es una aplicación web estática organizada por módulos. Cada módulo vive en su propia carpeta dentro de `src/` y se desarrolló en una rama independiente.

## Estructura del proyecto

| Carpeta | Contenido |
|---|---|
| `src/estudiantes/` | Registro, listado y búsqueda de estudiantes |
| `src/cursos/` | Creación, listado y eliminación de cursos |
| `src/matriculas/` | Matrícula de estudiantes en cursos |
| `src/reportes/` | Reportes académicos |
| `docs/` | Requisitos y arquitectura |
| `tests/` | Plan de pruebas |

## Flujo de trabajo
- `main`: versiones estables, protegida mediante Pull Requests.
- `feature/estudiantes`, `feature/cursos`, `feature/matriculas`, `feature/reportes`: una rama por funcionalidad.
- Cada rama se integra a `main` mediante un Pull Request.

## Automatización
GitHub Actions valida la estructura del proyecto en cada cambio en `main` y en cada Pull Request.