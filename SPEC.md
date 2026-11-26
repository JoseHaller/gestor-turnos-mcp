# Especificación del Sistema: Gestor de Turnos y Consultas

## 1. Objetivo
Sistema backend en Python con servidor MCP que permite consultar servicios/precios de un comercio o taller y gestionar reservas de turnos sin solapamientos horarios.

## 2. Entidades (Base de Datos SQLite)
- **Servicio (`servicios`)**: `id` (PK), `nombre` (texto único), `duracion_minutos` (entero), `precio` (real).
- **Turno (`turnos`)**: `id` (PK), `cliente_nombre` (texto), `cliente_telefono` (texto), `servicio_id` (FK), `fecha` (YYYY-MM-DD), `hora_inicio` (HH:MM), `hora_fin` (HH:MM), `estado` ('confirmado' | 'cancelado').

## 3. Reglas de Negocio
- Horario de atención: Lunes a Viernes de 08:00 a 18:00.
- No pueden existir dos turnos con estado `'confirmado'` cuya franja `[hora_inicio, hora_fin)` se superponga en la misma `fecha`.
- `hora_fin` se calcula automáticamente sumando `duracion_minutos` del servicio a `hora_inicio`.
- Todo turno debe terminar antes o exactamente a las 18:00.

## 4. Herramientas MCP a exponer (`@mcp.tool`)
1. `listar_servicios()`: Devuelve todos los servicios disponibles con su duración y precio.
2. `consultar_disponibilidad(fecha: str, servicio_id: int)`: Devuelve los horarios libres disponibles para ese servicio en esa fecha.
3. `reservar_turno(cliente_nombre: str, cliente_telefono: str, servicio_id: int, fecha: str, hora_inicio: str)`: Valida disponibilidad y guarda el turno en SQLite.
4. `cancelar_turno(turno_id: int)`: Cambia el estado del turno a `'cancelado'`.