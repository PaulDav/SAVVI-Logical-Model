# Attribute

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Risk Factor | A single fact about a Person or Household that can be combined with others to categorise the risk of a VULNERABILITY , and predict NEEDs. |

![Attribute](../../entities/66320d12414aa327d3d3852b/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | To describe the Attribute. e.g. In receipt of Universal Credit, Living Alone. | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | once |
| Set | To indicate if the presence of the Attribute is true or false.  | yes/no | once |
| Value | An optional value associated with an Attribute, e.g. if the Type is '% attendance', the Value may be 60. | line | once |
| DateFrom | The date from which the Attribute is true. | date | once |
| DateTo | The date from which the Attribute may no longer be true, or is expected to end. | date | once |

## Relationships

- [Household described by Risk Factor](../../relationships/66320e71414aa327d3d386b3/index.html) ← [Household](../../entities/663201f2414aa327d3d37a59/index.html)
- [Person described by Risk Factor](../../relationships/66320e3b414aa327d3d38672/index.html) ← [Person](../../entities/6631f95a414aa327d3d371cf/index.html)
