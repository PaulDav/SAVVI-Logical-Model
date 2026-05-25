# Case

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Case | A container for information established to manage one or more NEEDs for a PERSON or HOUSEHOLD, through which events, evidence, activities, and decisions are recorded and tracked over time in order to achieve an intended OUTCOME. |

![Case](../../entities/66324d26414aa327d3d39841/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Reference | The Case Reference. | line | once |
| Status |  | lookup | once |
| Date Raised | The date that the Case was started. | date | once |
| Date Closed | The date that the Case was closed. | date | once |
| Case Outcome |  | [Case Outcome](../../structures/66324f6c414aa327d3d39a6b/index.html) | once |

## Relationships

- [Responsible Organisation responsible for Case](../../relationships/6633b3be414aa327d3d3add0/index.html) ← [Organisation](../../entities/6633b04b414aa327d3d3a420/index.html)
- [Case contains Contact Event](../../relationships/66374d2e414aa327d3d3d079/index.html) → [Contact Event](../../entities/6637475f414aa327d3d3c84d/index.html)
- [Case contains Assessment](../../relationships/663744f4414aa327d3d3c59f/index.html) → [Assessment](../../entities/66374207414aa327d3d3c36f/index.html)
- [Case manages Need](../../relationships/663251ee414aa327d3d39de4/index.html) → [Need](../../entities/66324959414aa327d3d390c4/index.html)
- [Case about Vulnerability](../../relationships/66325168414aa327d3d39d5d/index.html) → [Vulnerability](../../entities/66324545414aa327d3d38a4a/index.html)
