# Referral

## Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Referral | A decision to direct a NEED to a support SERVICE. |

![Referral](../../entities/669e29e7802c88db048af009/image.svg)

## Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Date | The date that a decision was made to make the referral. | date | once |
| End Date | The date that the referral ended. | date | once |
| Type | * direct * recommended * signposted | lookup | once |
| Service Reference | The reference assigned by the Service | line | once |

## Relationships

- [Service referral from Referral](../../relationships/669e2c5a802c88db048af7db/index.html) ← [Service](../../entities/66373b7a414aa327d3d3b5db/index.html)
- [Need has referral Referral](../../relationships/66373ecb414aa327d3d3b939/index.html) ← [Need](../../entities/66324959414aa327d3d390c4/index.html)
