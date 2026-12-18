---
lang: es
lang-ref: home
layout: home
title: PNN-Col sitio de prueba
description: Hosted Portal de prueba para PNN Colombia
background: /assets/images/placeholders/templates/w1600h800.png
imageLicense: None for this image
height: 70vh
cta:
  - text: Registros biológicos
    href: /occurrence/search
    isPrimary: true # this will break as it is illegal yaml
  - text: Ver mapa de registros biológicos
    href: /occurrence/search?view=map
permalink: /
---

Configuración mínima para sitio de prueba en dos idiomas (es/en)

Filtro para registros biológicos:

1. Todos los registros en GBIF.org donde el país (`country`) sea Colombia (`CO`)
2. _Y_ `occurrenceStatus` sea `PRESENT`
3. _Y_ `hasGeospatialIssue` sea `false` (Todos los registros biológicos tienen una coordenada válida en Colombia)
4. _O_ los registros biológicos estan dentro un área PNN (RUNAP 2024)

Para los registros biológicos de PNN dentro de Colombia, se pueden utilizar dos estrategias:

1. Los datos deben incluir un término DwC para el área protegida, y se deben aplicar filtros a ese campo. Esto es difícil de implementar, ya que se deben modificar los conjuntos de datos y, dado el alcance de la consulta (Colombia), varios publicadores tendrían que actualizar sus conjuntos de datos.
2. Por coordenadas. Este es el método más rápido y el que se implementó en este portal. Consulta los registros biológicos que se encuentran dentro de cada una de las 66 áreas, según el RUNAP 2024, las cuales están definidas mediante WKT. Presenta el “problema” de que depende de las coordenadas del registro.
