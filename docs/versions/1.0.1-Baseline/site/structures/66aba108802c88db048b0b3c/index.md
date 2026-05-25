# Characteristic

To describe a feature of a thing.

![Characteristic](../../structures/66aba108802c88db048b0b3c/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | The Type of the Characteristic. | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | once |
| Value | An optional value that quantifies the Characteristic. e.g. if the Type is 'number of bedrooms', the Value may be 3. Many Types will not need a value. | line | once |
| Date From | The date from which the Characteristic is true. | date | once |
| Date To | The date from which the Characteristic may no longer be true, or is expected to end. | date | once |

## Used by Entities

- [Residence](../../entities/66320883414aa327d3d37e53/index.html)
