# Reglas del Proyecto para Asistentes de IA

## Stack Tecnológico Obligatorio
- Lenguaje: Python 3.11+ con type hints estrictos en todas las funciones.
- Base de datos: SQLite estándar (`sqlite3` nativo de Python). No instalar ORMs (prohibido SQLAlchemy).
- Servidor Agéntico: `fastmcp` (v4+).
- Testing: `pytest`.

## Reglas de Trabajo (Anti-Vibe Coding)
1. Antes de escribir código, explicar brevemente qué archivo se va a crear o modificar y por qué.
2. Implementar una sola funcionalidad pequeña por turno.
3. No inventar reglas de negocio que no estén escritas en `SPEC.md`.
4. Toda función de lógica o base de datos debe incluir docstrings claros (FastMCP los usa para que el LLM entienda cómo llamar a cada herramienta).
5. Cada módulo nuevo debe acompañarse de tests unitarios en la carpeta `tests/`.