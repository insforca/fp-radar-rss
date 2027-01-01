# Guía de importación · plazos Grado D Canarias
Dataset histórico 2026-27 (fixture), versión 0.2.1, CC0-1.0, zona Atlantic/Canary. No es suscripción: importar CSV/JSON es una foto; actualizar = volver a importar y reconciliar por `window_id`.
1. Importa `deadlines.csv` (una fila por ventana) o `deadlines.json` (agrupado por `deadline_id`).
2. Clave estable: `window_id`. Para no duplicar, el importador debe actualizar la fila con ese ID; una importación genérica que añade filas no garantiza esto.
3. Una corrección cambia la misma ventana y sube `revision`; un día aparte es una ventana nueva (ej. 27/04 es `#2`, 25–26/04 quedan cerrados).
4. Públicos distintos nunca se combinan: matrícula continuidad/repetidor y nuevo ingreso son plazos separados.
5. Horas vacías = la fuente no las publica; no inferir cierre. `fuente_url` por ventana sobrevive a la importación: consérvala. `fuente_complementaria_url` (si existe) respalda el registro; en 27/04 la nota da cita y horas, la Resolución 202/2026 habilita el día.
Ejemplo abril: baseline 9–24/04 (sin hora) → actualización añade solo 27/04 00:00–23:59 → repetir actualización deja 4 ventanas, sin duplicados.
