# Place

Can mean

* a one-of polygon
* a street
* a neighbourhood
* an existing statistical or administrative geography

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Place | A geographic area. |

![Place](../../entities/6637541e414aa327d3d3e927/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The name of the Place | line | once |
| Extent | A geographic shape expressed using an established data standard such as  * the OGC Well-Known Text (WKT) geometry format (`POLYGON`). * GeoJSON | line | once |
| Identifier |  | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | once |

## Relationships

- [Residence contained in Place](../../relationships/663760d2414aa327d3d3ff0a/index.html) ← [Residence](../../entities/66320883414aa327d3d37e53/index.html)
