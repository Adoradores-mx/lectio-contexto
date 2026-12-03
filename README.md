# lectio-contexto

Contexto de las lecturas de la misa para la app **Mi Lectio Divina**.

Cada madrugada (4:52 a. m., hora de Matamoros) la tarea diaria de Claude prepara el contexto del día
siguiente a partir del misal, lo envía por correo en PDF y lo publica aquí como
`contexto/AAAA-MM-DD.json`. La app lo descarga sola y lo guarda en el teléfono para usarlo sin conexión.

Formato: `encabezado` (día litúrgico, celebración y citas), `lema`, `secciones` (cada una con `etiqueta`,
`subtitulo` opcional y `parrafos` o `vinetas`, con **negritas** y *cursivas*) y `pregunta` para la oración.
