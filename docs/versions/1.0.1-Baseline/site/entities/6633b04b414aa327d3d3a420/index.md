# Organisation

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Lead Organisation | An organisation responsible for coordinating a vulnerability initiative, and with remit for the PURPOSE. |
| Responsible Organisation | An organisation who is made responsible for a CASE. |
| Delivery Organisation | A service provider who delivers actions that respond to a NEED. |

![Organisation](../../entities/6633b04b414aa327d3d3a420/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name |  | line | once |
| Department |  | line | once |
| Contact Person |  | line | once |
| Contact Point |  | [Contact Point](../../structures/6633b216414aa327d3d3aa28/index.html) | many |
| Identifier | Reference by which the organisation is known, e.g.  * GDS Register of Local Authorities * Companies House Number * Charity Number | [Identifier](../../structures/66320049414aa327d3d37720/index.html) | many |

## Relationships

- [Responsible Organisation responsible for Case](../../relationships/6633b3be414aa327d3d3add0/index.html) → [Case](../../entities/66324d26414aa327d3d39841/index.html)
- [Delivery Organisation determines Plan](../../relationships/66374156414aa327d3d3bfc4/index.html) → [Plan](../../entities/66373fd1414aa327d3d3bbc2/index.html)
- [Delivery Organisation provides Service](../../relationships/66373e69414aa327d3d3b886/index.html) → [Service](../../entities/66373b7a414aa327d3d3b5db/index.html)
- [Delivery Organisation performs Action](../../relationships/6633b7f8414aa327d3d3b2c7/index.html) → [Action](../../entities/6633b710414aa327d3d3b091/index.html)
