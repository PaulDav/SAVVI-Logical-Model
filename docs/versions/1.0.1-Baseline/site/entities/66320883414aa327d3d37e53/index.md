# Residence

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Residence | A home of a PERSON |

![Residence](../../entities/66320883414aa327d3d37e53/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Address |  | [Property Address](../../structures/66320808414aa327d3d37c21/index.html) | once |
| Characteristic | Information about the residence such as the number or bedrooms, condition. | [Characteristic](../../structures/66aba108802c88db048b0b3c/index.html) | many |
| Identifier | Properties are known by Identifiers such as the UPRN from GeoPlace. | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | many |
| Map Pin |  | [Coordinate](../../structures/66320abf414aa327d3d38104/index.html) | once |

## Relationships

- [Residence residence of Person](../../relationships/6734678016d33080f7eccc4d/index.html) → [Person](../../entities/6631f95a414aa327d3d371cf/index.html)
- [Residence contained in Place](../../relationships/663760d2414aa327d3d3ff0a/index.html) → [Place](../../entities/6637541e414aa327d3d3e927/index.html)
- [Residence residence of Household](../../relationships/66320c21414aa327d3d3831a/index.html) → [Household](../../entities/663201f2414aa327d3d37a59/index.html)
