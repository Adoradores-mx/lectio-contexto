# lectio-contexto

Contexto de las lecturas de la misa para la app **Mi Lectio Divina**.

Cada madrugada (4:52 a. m., hora de Matamoros) la tarea diaria de Claude prepara el contexto del día
siguiente a partir del misal, lo envía por correo en PDF y lo publica aquí como
`contexto/AAAA-MM-DD.json`. La app lo descarga sola y lo guarda en el teléfono para usarlo sin conexión.

Formato: `encabezado` (día litúrgico, celebración y citas), `lema`, `secciones` (cada una con `etiqueta`,
`subtitulo` opcional y `parrafos` o `vinetas`, con **negritas** y *cursivas*) y `pregunta` para la oración.

## Homilía del día

Carpeta `homilia/`, para la app **Homilía del día**. Cada madrugada (cerca de la 1 a. m., hora de Matamoros)
la tarea de las «Pautas para la homilía» publica aquí lo del día:

- `homilia/AAAA-MM-DD.json`: las pautas (Contexto / Pautas por versículos / Notas), con el mismo contenido
  que el PDF del correo. Campos: `titulo`, `celebracion`, `lecturas`, `lema`, `fecha`,
  `contexto{titulo, subtitulo, parrafos[], divisiones[], intro_lineas, lineas[]}`,
  `pautas{titulo, subtitulo, secciones[{titulo, versiculos, citas[], puntos[]}]}` y `notas[]`.
- Los domingos, además, `homilia/AAAA-MM-DD-ninos.json` y `homilia/AAAA-MM-DD-adolescentes.json`: guiones
  para leer en voz alta (`tipo`, `titulo`, `celebracion`, `lecturas`, `fecha`, `destinatarios`, `duracion`,
  `idea_central`, `material`, `consejo` y `partes[{titulo, tiempo, bloques[]}]`; cada bloque es `texto`,
  `indicacion` (no se lee), `frase`, `lista` o `numerada`).

Los textos pueden llevar `<b>`, `<i>` y `<br/>`. La app descarga los archivos sola y los guarda en el teléfono
para usarlos sin conexión.
