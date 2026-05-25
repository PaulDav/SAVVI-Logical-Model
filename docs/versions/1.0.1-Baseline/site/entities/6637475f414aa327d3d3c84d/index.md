# Contact Event

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Contact Event | A record of an event in which the situation of a person or household was sought. |

![Contact Event](../../entities/6637475f414aa327d3d3c84d/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Date | The date of the contact. | date | once |
| Person | The name of the contacted person | line | once |
| Role | The role of the contacted person e.g.  * Vulnerable Person * Friend * Relative * Public * Professional * Community Group * Elected Representative | lookup | once |
| Method | The method used to make the contact e.g.  * phone * home visit * digital | line | once |
| Contact Direction | To indicate who initiated the contact. | lookup | once |
| Notes | Notes of the Contact Event | text | once |

## Relationships

- [Case contains Contact Event](../../relationships/66374d2e414aa327d3d3d079/index.html) ← [Case](../../entities/66324d26414aa327d3d39841/index.html)
