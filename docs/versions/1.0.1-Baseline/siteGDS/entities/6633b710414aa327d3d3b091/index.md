# Action

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Action | An action that has been carried out as a part of responding to a NEED. |

![Action](../../entities/6633b710414aa327d3d3b091/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | The type of action - e.g.  * food parcel * debt advice | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | once |
| Date | The date of the Action. | date | once |
| Description | A description of the Action. | text | once |

## Relationships

- [Need addressed by Action](../../relationships/6633b846414aa327d3d3b366/index.html) ← [Need](../../entities/66324959414aa327d3d390c4/index.html)
- [Delivery Organisation performs Action](../../relationships/6633b7f8414aa327d3d3b2c7/index.html) ← [Organisation](../../entities/6633b04b414aa327d3d3a420/index.html)
