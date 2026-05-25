# Service

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Service | The ability for a Delivery Organisation to carry out one or more predetermined methods designed to deliver an OUTCOME. |

![Service](../../entities/66373b7a414aa327d3d3b5db/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The name of the Service. | line | once |
| Identifier | An Identifier that can be looked up, to provide more information about the Service, such as contact information, eligibility, opening times and so on. | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | once |
| Type | A categorisation of the type of Service | [Type](../../structures/6632051e414aa327d3d37b8e/index.html) | many |
| URL | A URL to a web page to give more information about a Service | line | once |

## Relationships

- [Service referral from Referral](../../relationships/669e2c5a802c88db048af7db/index.html) → [Referral](../../entities/669e29e7802c88db048af009/index.html)
- [Delivery Organisation provides Service](../../relationships/66373e69414aa327d3d3b886/index.html) ← [Organisation](../../entities/6633b04b414aa327d3d3a420/index.html)
