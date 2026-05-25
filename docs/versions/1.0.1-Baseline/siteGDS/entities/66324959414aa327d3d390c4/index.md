# Need

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Need | An unmet requirement of a Person or Household that can be addressed. |

![Need](../../entities/66324959414aa327d3d390c4/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type |  | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | once |
| Rationale | The reasoning for the Need. | text | once |
| Date | The date that the Need is established. | date | once |
| End Date | The date that the Need was resolved. | date | once |
| Target Date | The date that the Need should be resolved by, for it to be effective. | date | once |

## Relationships

- [Plan addresses Need](../../relationships/66374179414aa327d3d3c087/index.html) ← [Plan](../../entities/66373fd1414aa327d3d3bbc2/index.html)
- [Need has referral Referral](../../relationships/66373ecb414aa327d3d3b939/index.html) → [Referral](../../entities/669e29e7802c88db048af009/index.html)
- [Need addressed by Action](../../relationships/6633b846414aa327d3d3b366/index.html) → [Action](../../entities/6633b710414aa327d3d3b091/index.html)
- [Case manages Need](../../relationships/663251ee414aa327d3d39de4/index.html) ← [Case](../../entities/66324d26414aa327d3d39841/index.html)
- [Need has Outcome](../../relationships/66324c98414aa327d3d3969b/index.html) → [Outcome](../../entities/66324be3414aa327d3d394e1/index.html)
- [Household has need Need](../../relationships/66324b3c414aa327d3d392a4/index.html) ← [Household](../../entities/663201f2414aa327d3d37a59/index.html)
- [Person has need Need](../../relationships/66324b15414aa327d3d39245/index.html) ← [Person](../../entities/6631f95a414aa327d3d371cf/index.html)
