# Changelog · versión 0.2

- v0.1 · evento 1 · alta · `cnr-admision-fp-grado-d:2026-27:solicitud:solicitantes#1`: Calendario oficial (Anexo I). No se infiere hora de cierre: la fuente no la da. Fuente: https://www.gobiernodecanarias.org/boc/2026/039/642.html. Revisión: codex; decisión: aprobada, ok de Iván.
- v0.1 · evento 2 · alta · `cnr-matricula-fp-grado-d:2026-27:matricula:continuidad-repetidor-1#1`: Calendario oficial (Anexo I). Público distinto del nuevo ingreso: nunca se combina. Fuente: https://www.gobiernodecanarias.org/boc/2026/039/642.html. Revisión: codex; decisión: aprobada, ok de Iván.
- v0.1 · evento 3 · alta · `cnr-matricula-fp-grado-d:2026-27:matricula:nuevo-ingreso#1`: Calendario oficial (Anexo I). Fuente: https://www.gobiernodecanarias.org/boc/2026/039/642.html. Revisión: codex; decisión: aprobada, ok de Iván.
- v0.2 · evento 4 · alta · `cnr-admision-fp-grado-d:2026-27:solicitud:solicitantes#2`: Día adicional por mantenimiento de servidores el 24/04. Ventana aparte: el 25 y 26/04 siguen cerrados. Fuente: nota oficial de la Consejería (23/04/2026); no se ha encontrado resolución en el BOC. Fuente: https://www3.gobiernodecanarias.org/noticias/educacion-habilita-el-27-de-abril-como-jornada-adicional-para-la-admision-en-fp-artes-y-ensenanzas-deportivas/. Revisión: codex; decisión: aprobada, ok de Iván.

- 0.2.1 · 2027-01-01 · corrección de fuente ventana #2 (27/04): Resolución 202/2026, folio 3, «Habilitar el día 27 de abril de 2026 como periodo extraordinario de solicitud de plazas». Horas 00:00–23:59: nota oficial Consejería 23/04/2026 (la resolución no da horas). Sin cambio de fechas. Evento 5 aprobado en el registro (dictamen APROBAR, ok Iván 2027-01-01).

- Licencia: CC0-1.0, como el registro (decisión Iván 2027-01-01, si los términos Mozilla son compatibles — por confirmar). IDs: se mantienen los del registro (cnr-…#n). Fuente complementaria en revisión nueva, sin reescribir v0.2.

- Corrección PR #2 · 2027-01-01 · ventana #2: `fuente_url` vuelve a la nota oficial 23/04 (cita y horas 00:00–23:59 verificables desde el CSV); Resolución 202/2026 pasa a `fuente_complementaria_url` en JSON y CSV.

- v0.2.1 · beta histórica, no feed en tiempo real. Validación de importación vía API de Google Calendar (3 → 4 → 4 sin duplicados); carga ICS por interfaz no validada.
