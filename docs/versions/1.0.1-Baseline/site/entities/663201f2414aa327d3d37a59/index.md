# Household

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Household | A collection of PERSONs who live together at the same RESIDENCE. |

![Household](../../entities/663201f2414aa327d3d37a59/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Identifier |  | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | many |
| FromDate | A date from which the Household is known to be formed. | date | once |
| ToDate | A date after which the Household may not be formed. | date | once |

## Relationships

- [Household composed from Person](../../relationships/6632022c414aa327d3d37a79/index.html) → [Person](../../entities/6631f95a414aa327d3d371cf/index.html)
- [Household has need Need](../../relationships/66324b3c414aa327d3d392a4/index.html) → [Need](../../entities/66324959414aa327d3d390c4/index.html)
- [Household has vulnerability Vulnerability](../../relationships/66324907414aa327d3d38ea1/index.html) → [Vulnerability](../../entities/66324545414aa327d3d38a4a/index.html)
- [Household described by Risk Factor](../../relationships/66320e71414aa327d3d386b3/index.html) → [Attribute](../../entities/66320d12414aa327d3d3852b/index.html)
- [Residence residence of Household](../../relationships/66320c21414aa327d3d3831a/index.html) ← [Residence](../../entities/66320883414aa327d3d37e53/index.html)
