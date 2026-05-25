# Plan

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Plan | A set of planned actions designed to respond to a NEED over a period. |

![Plan](../../entities/66373fd1414aa327d3d3bbc2/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Start Date | The date that the plan starts from. | date | once |
| End Date | The date when the plan has ended, or is expected to end. | date | once |
| Description | A description of the plan. | text | once |
| Activity Type | The Activities that the Plan includes.  | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | many |

## Relationships

- [Plan addresses Need](../../relationships/66374179414aa327d3d3c087/index.html) → [Need](../../entities/66324959414aa327d3d390c4/index.html)
- [Delivery Organisation determines Plan](../../relationships/66374156414aa327d3d3bfc4/index.html) ← [Organisation](../../entities/6633b04b414aa327d3d3a420/index.html)
