# Guía de importación · plazos Grado D Canarias
Dataset histórico 2026-27 (fixture), CC0-1.0, zona Atlantic/Canary. No es suscripción: importar CSV/JSON es una foto; actualizar = volver a importar y reconciliar por `window_id`.
1. Importa `deadlines.csv` (una fila por ventana) o `deadlines.json` (agrupado por `deadline_id`).
2. Clave estable: `window_id`. Reimportar la misma versión no duplica: actualiza la fila con ese ID.
3. Una corrección cambia la misma ventana y sube `revision`; un día aparte es una ventana nueva (ej. 27/04 es `#2`, 25–26/04 quedan cerrados).
4. Públicos distintos nunca se combinan: matrícula continuidad/repetidor y nuevo ingreso son plazos separados.
5. Horas vacías = la fuente no las publica; no inferir cierre. `fuente_url` por ventana sobrevive a la importación: consérvala. `fuente_complementaria_url` (si existe) respalda el registro; en 27/04 la nota da cita y horas, la Resolución 202/2026 habilita el día.
Ejemplo abril: baseline 9–24/04 (sin hora) → actualización añade solo 27/04 00:00–23:59 → repetir actualización deja 4 ventanas, sin duplicados.

## Estado y validación

Versión 0.3.0 BORRADOR pendiente de revisión formal y OK de Iván, beta histórica (fixture 2026-27), no un feed en tiempo real. tipo_cierre distingue cierre confirmado, apertura sin cierre conocido (fin/hora_fin null) y condicionado a vacantes. Importación validada el 2027-01-01 en un calendario Google desechable vía API (iCalUID = `window_id`): baseline 3 → delta 27/04 → 4 → repetición → 4, sin duplicados. No se validó la carga de ficheros ICS desde la interfaz de Google Calendar.

No interpretes `fin: null` como abierto indefinidamente: disponibilidad posterior a la apertura desconocida. `condicionado_a_vacantes` exige comprobar plazas; no es abierto sin más.
