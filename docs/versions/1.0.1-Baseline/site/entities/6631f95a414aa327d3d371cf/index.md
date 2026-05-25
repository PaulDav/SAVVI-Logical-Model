# Person

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Person | An Individual who may be vulnerable. |

![Person](../../entities/6631f95a414aa327d3d371cf/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The official name of a person. | [Person Name](../../structures/6631fb90414aa327d3d372b2/index.html) | once |
| BirthDate | The date that a person was born. | [Birth Date](../../structures/6631fecd414aa327d3d373db/index.html) | once |
| RegisteredSex | The sex recorded for a person in an official civil registration or legal record, such as the sex recorded at birth. | lookup | once |
| Gender | A social category for the sex that a person self-presents as. | lookup | once |
| Identifier | References by which a person is known, in various schemes. e.g. NiNo, Health Number, a local reference. | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | many |
| PreviousName | Names that a person has previously been known as. | [Person Name](../../structures/6631fb90414aa327d3d372b2/index.html) | many |
| Alias | An assumed or additional name that a Person sometimes uses, or a shortened diminutive version of a name, e.g. Betty, Smithy, by which a Person is generally known by family and friends, or to a Service. | line | many |

## Relationships

- [Residence residence of Person](../../relationships/6734678016d33080f7eccc4d/index.html) ← [Residence](../../entities/66320883414aa327d3d37e53/index.html)
- [Household composed from Person](../../relationships/6632022c414aa327d3d37a79/index.html) ← [Household](../../entities/663201f2414aa327d3d37a59/index.html)
- [Person has need Need](../../relationships/66324b15414aa327d3d39245/index.html) → [Need](../../entities/66324959414aa327d3d390c4/index.html)
- [Person has vulnerability Vulnerability](../../relationships/663248d6414aa327d3d38e54/index.html) → [Vulnerability](../../entities/66324545414aa327d3d38a4a/index.html)
- [Person described by Risk Factor](../../relationships/66320e3b414aa327d3d38672/index.html) → [Attribute](../../entities/66320d12414aa327d3d3852b/index.html)
