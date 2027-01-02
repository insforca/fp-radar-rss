# Schema y diccionario de campos (1.0, borrador)

Schema máquina: `schema.json` (JSON Schema 2020-12). La exportación 0.2.1
valida contra él; ejemplo inválido (cierre inventado) es rechazado.

## Modelo
`programa` (qué se ofrece) → `edicion` (oferta concreta; puede cambiar su
inicio sin cambiar el plazo) → `plazos` (inscripción/matrícula, con
ventanas). FPE/SEPE son ediciones con inicio continuo, no ventanas anuales.

Ejes ortogonales, no excluyentes: `grado` A–E o null (sin grado oficial;
C = certificado profesional, sinónimo buscable certificado de
profesionalidad) × `financiador` / `gestor` / `entidad_formadora` (campos
separados: Educación, SCE, SEPE…) × público (empleados/desempleados/ambos)
× `ambito_territorial` (ccaa/provincia; los IDs llevan prefijo territorial,
`cnr-` = Canarias). IDs estables: un cambio de fecha/hora/entidad genera
`revision`, nunca un ID nuevo.

## tipo_cierre (obligatorio desde que entren julio/septiembre)
- `confirmado` — la fuente publica apertura y cierre (`fin` obligatorio).
- `apertura_sin_cierre_conocido` — apertura publicada, cierre no consta:
  `fin: null` declarado (p. ej. matrícula septiembre, abre 08/09 08:00).
- `condicionado_a_vacantes` — solo si hay vacantes y sin lista de reserva,
  con `condicion` en texto (p. ej. julio 10–28/07 fuera de plazo;
  septiembre recogida 1–4/09). Distinto de confirmar peticiones en reserva.

Horas vacías = la fuente no las publica. `tramite_url: null` si no hay
trámite confirmado; nunca un enlace muerto.

## Versiones inmutables y checksum
`plazos-grado-d/0.2.1/` no cambia nunca; una corrección es una versión
nueva. `0.2.1/SHA256SUMS` permite verificar cada fichero
(`sha256sum -c SHA256SUMS`). Licencia junto a los datos: `CC0.txt`.
