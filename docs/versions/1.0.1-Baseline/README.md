# logical model: SAVVI Logical Model

> ## Version: 1.0.1 - Baseline
>
> *Created: 25 March 2026*
>
> For publication by the Government Digital Service as the baseline for the Vulnerability Working Group to continue to test and develop.
>
> improved definition of 'Extent' in the Place entity.
>

**Namespace:** `http://def.savviuk.org/logical#`  
**Default Prefix:** `savviL`  

![SAVVI Logical Model](./image.svg)

## Renditions

| Format | Link |
|--------|------|
| Graphviz DOT | [viz.dot](./viz.dot) |
| DSD JSON | [dsd.json](./dsd.json) |
| CSV | [logicalmodel.csv](./logicalmodel.csv) |
| RDF Schema (Turtle) | [logicalmodel.ttl](./logicalmodel.ttl) |
| XSD | [SAVVI_Logical_Model.xsd](./SAVVI_Logical_Model.xsd) |

## Index

### Entities

| Entity | Description |
|--------|-------------|
| [Action](#action) | _Implements Concepts_<br>• Action — An action that has been carried out as a part of responding to a NEED. |
| [Assessment](#assessment) | _Implements Concepts_<br>• Assessment — An understanding of NEEDs and circumstances. |
| [Attribute](#attribute) | _Implements Concepts_<br>• Risk Factor — A single fact about a Person or Household that can be combined with others to ca… |
| [Case](#case) | _Implements Concepts_<br>• Case — A container for information established to manage one or more NEEDs for a PERSON… |
| [Contact Event](#contact-event) | _Implements Concepts_<br>• Contact Event — A record of an event in which the situation of a person or household was sought. |
| [Household](#household) | _Implements Concepts_<br>• Household — A collection of PERSONs who live together at the same RESIDENCE. |
| [Need](#need) | _Implements Concepts_<br>• Need — An unmet requirement of a Person or Household that can be addressed. |
| [Organisation](#organisation) | _Implements Concepts_<br>• Lead Organisation — An organisation responsible for coordinating a vulnerability initiative, and wit…<br>• Responsible Organisation — An organisation who is made responsible for a CASE.<br>• Delivery Organisation — A service provider who delivers actions that respond to a NEED. |
| [Outcome](#outcome) | _Implements Concepts_<br>• Outcome — A result that has been achieved by addressing the NEEDs of a Person or Household… |
| [Person](#person) | _Implements Concepts_<br>• Person — An Individual who may be vulnerable. |
| [Place](#place) | Can mean a one-of polygon a street a neighbourhood an existing statistical or administrative geography<br><br>_Implements Concepts_<br>• Place — A geographic area. |
| [Plan](#plan) | _Implements Concepts_<br>• Plan — A set of planned actions designed to respond to a NEED over a period. |
| [Referral](#referral) | _Implements Concepts_<br>• Referral — A decision to direct a NEED to a support SERVICE. |
| [Residence](#residence) | _Implements Concepts_<br>• Residence — A home of a PERSON |
| [Service](#service) | _Implements Concepts_<br>• Service — The ability for a Delivery Organisation to carry out one or more predetermined m… |
| [Vulnerability](#vulnerability) | _Implements Concepts_<br>• Vulnerability — The increased risk of a poor outcome. |

### Structures in SAVVI Dictionary

| Structure | Description |
|-----------|-------------|
| [Type](#type) | To tag a thing with a type. |
| [Case Outcome](#case-outcome) |  |
| [Identifier](#identifier) |  |
| [Contact Point](#contact-point) | Details for all kinds of technology-mediated contact points for a person or organisation, including telephone, email, etc. |
| [Person Name](#person-name) |  |
| [Birth Date](#birth-date) | The date that a Person was born. |
| [Property Address](#property-address) |  |
| [Characteristic](#characteristic) | To describe a feature of a thing. |
| [Coordinate](#coordinate) | The absolute geographic location of a Location, expressed using the WGS84 datum. |

### Relationships

| Label | Entity from | Entity to | Cardinality |
|-------|-------------|-----------|-------------|
| [Responsible Organisation responsible for Case](#responsible-organisation-responsible-for-case) | [Organisation](#organisation) | [Case](#case) | one to many |
| [Residence residence of Person](#residence-residence-of-person) | [Residence](#residence) | [Person](#person) | many to many |
| [Service referral from Referral](#service-referral-from-referral) | [Service](#service) | [Referral](#referral) | one to many |
| [Residence contained in Place](#residence-contained-in-place) | [Residence](#residence) | [Place](#place) | many to many |
| [Case contains Contact Event](#case-contains-contact-event) | [Case](#case) | [Contact Event](#contact-event) | one to many |
| [Case contains Assessment](#case-contains-assessment) | [Case](#case) | [Assessment](#assessment) | one to many |
| [Plan addresses Need](#plan-addresses-need) | [Plan](#plan) | [Need](#need) | many to many |
| [Delivery Organisation determines Plan](#delivery-organisation-determines-plan) | [Organisation](#organisation) | [Plan](#plan) | one to many |
| [Need has referral Referral](#need-has-referral-referral) | [Need](#need) | [Referral](#referral) | many to many |
| [Delivery Organisation provides Service](#delivery-organisation-provides-service) | [Organisation](#organisation) | [Service](#service) | one to many |
| [Need addressed by Action](#need-addressed-by-action) | [Need](#need) | [Action](#action) | one to many |
| [Delivery Organisation performs Action](#delivery-organisation-performs-action) | [Organisation](#organisation) | [Action](#action) | one to many |
| [Household composed from Person](#household-composed-from-person) | [Household](#household) | [Person](#person) | many to many |
| [Case manages Need](#case-manages-need) | [Case](#case) | [Need](#need) | one to many |
| [Case about Vulnerability](#case-about-vulnerability) | [Case](#case) | [Vulnerability](#vulnerability) | one to many |
| [Need has Outcome](#need-has-outcome) | [Need](#need) | [Outcome](#outcome) | one to many |
| [Household has need Need](#household-has-need-need) | [Household](#household) | [Need](#need) | one to many |
| [Person has need Need](#person-has-need-need) | [Person](#person) | [Need](#need) | one to many |
| [Household has vulnerability Vulnerability](#household-has-vulnerability-vulnerability) | [Household](#household) | [Vulnerability](#vulnerability) | one to many |
| [Person has vulnerability Vulnerability](#person-has-vulnerability-vulnerability) | [Person](#person) | [Vulnerability](#vulnerability) | one to many |
| [Household described by Risk Factor](#household-described-by-risk-factor) | [Household](#household) | [Attribute](#attribute) | one to many |
| [Person described by Risk Factor](#person-described-by-risk-factor) | [Person](#person) | [Attribute](#attribute) | one to many |
| [Residence residence of Household](#residence-residence-of-household) | [Residence](#residence) | [Household](#household) | one to many |

## Entities

### Action

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Action | An action that has been carried out as a part of responding to a NEED. |

![Action](./entities/6633b710414aa327d3d3b091/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | The type of action - e.g.  * food parcel * debt advice | [Type](#type) | once |
| Date | The date of the Action. | date | once |
| Description | A description of the Action. | text | once |

#### Relationships

- [Need addressed by Action](#need-addressed-by-action) ← [Need](#need)
- [Delivery Organisation performs Action](#delivery-organisation-performs-action) ← [Organisation](#organisation)

---

### Assessment

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Assessment | An understanding of NEEDs and circumstances. |

![Assessment](./entities/66374207414aa327d3d3c36f/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Situation | A record of the situation to be assessed. | text | once |
| Findings | A judgement of the Needs arising from the Situation. | text | once |
| Date | The date of the Assessment | date | once |

#### Relationships

- [Case contains Assessment](#case-contains-assessment) ← [Case](#case)

---

### Attribute

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Risk Factor | A single fact about a Person or Household that can be combined with others to categorise the risk of a VULNERABILITY , and predict NEEDs. |

![Attribute](./entities/66320d12414aa327d3d3852b/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | To describe the Attribute. e.g. In receipt of Universal Credit, Living Alone. | [Type](#type) | once |
| Set | To indicate if the presence of the Attribute is true or false.  | yes/no | once |
| Value | An optional value associated with an Attribute, e.g. if the Type is '% attendance', the Value may be 60. | line | once |
| DateFrom | The date from which the Attribute is true. | date | once |
| DateTo | The date from which the Attribute may no longer be true, or is expected to end. | date | once |

#### Relationships

- [Household described by Risk Factor](#household-described-by-risk-factor) ← [Household](#household)
- [Person described by Risk Factor](#person-described-by-risk-factor) ← [Person](#person)

---

### Case

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Case | A container for information established to manage one or more NEEDs for a PERSON or HOUSEHOLD, through which events, evidence, activities, and decisions are recorded and tracked over time in order to achieve an intended OUTCOME. |

![Case](./entities/66324d26414aa327d3d39841/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Reference | The Case Reference. | line | once |
| Status |  | lookup | once |
| Date Raised | The date that the Case was started. | date | once |
| Date Closed | The date that the Case was closed. | date | once |
| Case Outcome |  | [Case Outcome](#case-outcome) | once |

#### Relationships

- [Responsible Organisation responsible for Case](#responsible-organisation-responsible-for-case) ← [Organisation](#organisation)
- [Case contains Contact Event](#case-contains-contact-event) → [Contact Event](#contact-event)
- [Case contains Assessment](#case-contains-assessment) → [Assessment](#assessment)
- [Case manages Need](#case-manages-need) → [Need](#need)
- [Case about Vulnerability](#case-about-vulnerability) → [Vulnerability](#vulnerability)

---

### Contact Event

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Contact Event | A record of an event in which the situation of a person or household was sought. |

![Contact Event](./entities/6637475f414aa327d3d3c84d/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Date | The date of the contact. | date | once |
| Person | The name of the contacted person | line | once |
| Role | The role of the contacted person e.g.  * Vulnerable Person * Friend * Relative * Public * Professional * Community Group * Elected Representative | lookup | once |
| Method | The method used to make the contact e.g.  * phone * home visit * digital | line | once |
| Contact Direction | To indicate who initiated the contact. | lookup | once |
| Notes | Notes of the Contact Event | text | once |

#### Relationships

- [Case contains Contact Event](#case-contains-contact-event) ← [Case](#case)

---

### Household

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Household | A collection of PERSONs who live together at the same RESIDENCE. |

![Household](./entities/663201f2414aa327d3d37a59/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Identifier |  | [Identifier](#identifier) | many |
| FromDate | A date from which the Household is known to be formed. | date | once |
| ToDate | A date after which the Household may not be formed. | date | once |

#### Relationships

- [Household composed from Person](#household-composed-from-person) → [Person](#person)
- [Household has need Need](#household-has-need-need) → [Need](#need)
- [Household has vulnerability Vulnerability](#household-has-vulnerability-vulnerability) → [Vulnerability](#vulnerability)
- [Household described by Risk Factor](#household-described-by-risk-factor) → [Attribute](#attribute)
- [Residence residence of Household](#residence-residence-of-household) ← [Residence](#residence)

---

### Need

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Need | An unmet requirement of a Person or Household that can be addressed. |

![Need](./entities/66324959414aa327d3d390c4/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type |  | [Type](#type) | once |
| Rationale | The reasoning for the Need. | text | once |
| Date | The date that the Need is established. | date | once |
| End Date | The date that the Need was resolved. | date | once |
| Target Date | The date that the Need should be resolved by, for it to be effective. | date | once |

#### Relationships

- [Plan addresses Need](#plan-addresses-need) ← [Plan](#plan)
- [Need has referral Referral](#need-has-referral-referral) → [Referral](#referral)
- [Need addressed by Action](#need-addressed-by-action) → [Action](#action)
- [Case manages Need](#case-manages-need) ← [Case](#case)
- [Need has Outcome](#need-has-outcome) → [Outcome](#outcome)
- [Household has need Need](#household-has-need-need) ← [Household](#household)
- [Person has need Need](#person-has-need-need) ← [Person](#person)

---

### Organisation

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Lead Organisation | An organisation responsible for coordinating a vulnerability initiative, and with remit for the PURPOSE. |
| Responsible Organisation | An organisation who is made responsible for a CASE. |
| Delivery Organisation | A service provider who delivers actions that respond to a NEED. |

![Organisation](./entities/6633b04b414aa327d3d3a420/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name |  | line | once |
| Department |  | line | once |
| Contact Person |  | line | once |
| Contact Point |  | [Contact Point](#contact-point) | many |
| Identifier | Reference by which the organisation is known, e.g.  * GDS Register of Local Authorities * Companies House Number * Charity Number | [Identifier](#identifier) | many |

#### Relationships

- [Responsible Organisation responsible for Case](#responsible-organisation-responsible-for-case) → [Case](#case)
- [Delivery Organisation determines Plan](#delivery-organisation-determines-plan) → [Plan](#plan)
- [Delivery Organisation provides Service](#delivery-organisation-provides-service) → [Service](#service)
- [Delivery Organisation performs Action](#delivery-organisation-performs-action) → [Action](#action)

---

### Outcome

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Outcome | A result that has been achieved by addressing the NEEDs of a Person or Household. |

![Outcome](./entities/66324be3414aa327d3d394e1/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type |  | [Type](#type) | once |
| Description | A description of the Outcome. | text | once |
| Date | The date that the Outcome was achieved. | date | once |

#### Relationships

- [Need has Outcome](#need-has-outcome) ← [Need](#need)

---

### Person

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Person | An Individual who may be vulnerable. |

![Person](./entities/6631f95a414aa327d3d371cf/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The official name of a person. | [Person Name](#person-name) | once |
| BirthDate | The date that a person was born. | [Birth Date](#birth-date) | once |
| RegisteredSex | The sex recorded for a person in an official civil registration or legal record, such as the sex recorded at birth. | lookup | once |
| Gender | A social category for the sex that a person self-presents as. | lookup | once |
| Identifier | References by which a person is known, in various schemes. e.g. NiNo, Health Number, a local reference. | [Identifier](#identifier) | many |
| PreviousName | Names that a person has previously been known as. | [Person Name](#person-name) | many |
| Alias | An assumed or additional name that a Person sometimes uses, or a shortened diminutive version of a name, e.g. Betty, Smithy, by which a Person is generally known by family and friends, or to a Service. | line | many |

#### Relationships

- [Residence residence of Person](#residence-residence-of-person) ← [Residence](#residence)
- [Household composed from Person](#household-composed-from-person) ← [Household](#household)
- [Person has need Need](#person-has-need-need) → [Need](#need)
- [Person has vulnerability Vulnerability](#person-has-vulnerability-vulnerability) → [Vulnerability](#vulnerability)
- [Person described by Risk Factor](#person-described-by-risk-factor) → [Attribute](#attribute)

---

### Place

Can mean

* a one-of polygon
* a street
* a neighbourhood
* an existing statistical or administrative geography

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Place | A geographic area. |

![Place](./entities/6637541e414aa327d3d3e927/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The name of the Place | line | once |
| Extent | A geographic shape expressed using an established data standard such as  * the OGC Well-Known Text (WKT) geometry format (`POLYGON`). * GeoJSON | line | once |
| Identifier |  | [Identifier](#identifier) | once |

#### Relationships

- [Residence contained in Place](#residence-contained-in-place) ← [Residence](#residence)

---

### Plan

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Plan | A set of planned actions designed to respond to a NEED over a period. |

![Plan](./entities/66373fd1414aa327d3d3bbc2/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Start Date | The date that the plan starts from. | date | once |
| End Date | The date when the plan has ended, or is expected to end. | date | once |
| Description | A description of the plan. | text | once |
| Activity Type | The Activities that the Plan includes.  | [Type](#type) | many |

#### Relationships

- [Plan addresses Need](#plan-addresses-need) → [Need](#need)
- [Delivery Organisation determines Plan](#delivery-organisation-determines-plan) ← [Organisation](#organisation)

---

### Referral

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Referral | A decision to direct a NEED to a support SERVICE. |

![Referral](./entities/669e29e7802c88db048af009/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Date | The date that a decision was made to make the referral. | date | once |
| End Date | The date that the referral ended. | date | once |
| Type | * direct * recommended * signposted | lookup | once |
| Service Reference | The reference assigned by the Service | line | once |

#### Relationships

- [Service referral from Referral](#service-referral-from-referral) ← [Service](#service)
- [Need has referral Referral](#need-has-referral-referral) ← [Need](#need)

---

### Residence

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Residence | A home of a PERSON |

![Residence](./entities/66320883414aa327d3d37e53/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Address |  | [Property Address](#property-address) | once |
| Characteristic | Information about the residence such as the number or bedrooms, condition. | [Characteristic](#characteristic) | many |
| Identifier | Properties are known by Identifiers such as the UPRN from GeoPlace. | [Identifier](#identifier) | many |
| Map Pin |  | [Coordinate](#coordinate) | once |

#### Relationships

- [Residence residence of Person](#residence-residence-of-person) → [Person](#person)
- [Residence contained in Place](#residence-contained-in-place) → [Place](#place)
- [Residence residence of Household](#residence-residence-of-household) → [Household](#household)

---

### Service

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Service | The ability for a Delivery Organisation to carry out one or more predetermined methods designed to deliver an OUTCOME. |

![Service](./entities/66373b7a414aa327d3d3b5db/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Name | The name of the Service. | line | once |
| Identifier | An Identifier that can be looked up, to provide more information about the Service, such as contact information, eligibility, opening times and so on. | [Identifier](#identifier) | once |
| Type | A categorisation of the type of Service | [Type](#type) | many |
| URL | A URL to a web page to give more information about a Service | line | once |

#### Relationships

- [Service referral from Referral](#service-referral-from-referral) → [Referral](#referral)
- [Delivery Organisation provides Service](#delivery-organisation-provides-service) ← [Organisation](#organisation)

---

### Vulnerability

#### Implements Concepts from SAVVI Concept Model

| Concept | Description |
|---------|-------------|
| Vulnerability | The increased risk of a poor outcome. |

![Vulnerability](./entities/66324545414aa327d3d38a4a/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type |  | [Type](#type) | once |
| Risk Category |  | [Type](#type) | many |

#### Relationships

- [Case about Vulnerability](#case-about-vulnerability) ← [Case](#case)
- [Household has vulnerability Vulnerability](#household-has-vulnerability-vulnerability) ← [Household](#household)
- [Person has vulnerability Vulnerability](#person-has-vulnerability-vulnerability) ← [Person](#person)

## Structures in SAVVI Dictionary

### Type

To tag a thing with a type.

![Type](./structures/6632051e414aa327d3d37b8e/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Scheme | To define the scheme that that the type is taken from. e.g. 'LG Inform Circumstance List' | lookup | once |
| Term | A term that represents a type. e.g. 'unemployed'.  Where a scheme has been defined, this should be a term from that scheme. | line | once |
| URI | A persistent identifier for the Term. This should be an HTTP Resolvable Identifier - see [Persistent resolvable identifiers - GOV.UK (www.gov.uk)](https://www.gov.uk/government/publications/open-standards-for-government/persistent-resolvable-identifiers) | line | once |

#### Used by Entities

- [Action](#action)
- [Attribute](#attribute)
- [Need](#need)
- [Outcome](#outcome)
- [Plan](#plan)
- [Service](#service)
- [Vulnerability](#vulnerability)

#### Used by Structures

- [Characteristic](#characteristic)

---

### Case Outcome

![Case Outcome](./structures/66324f6c414aa327d3d39a6b/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Code |  | lookup | once |
| Description |  | text | once |

#### Used by Entities

- [Case](#case)

---

### Identifier

![Identifier](./structures/66320049414aa327d3d37720/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Scheme | The name of a controlled set of identifiers. | lookup | once |
| Reference | A reference to uniquely identify a thing | line | once |
| Pseudonymised? | To indicate that the reference is pseudonymised | yes/no | once |

#### Used by Entities

- [Household](#household)
- [Organisation](#organisation)
- [Person](#person)
- [Place](#place)
- [Residence](#residence)
- [Service](#service)

---

### Contact Point

Details for all kinds of technology-mediated contact points for a person or organisation, including telephone, email, etc.

![Contact Point](./structures/6633b216414aa327d3d3aa28/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| System | Telecommunications form for contact point | lookup | once |
| value |  | line |  |

#### Used by Entities

- [Organisation](#organisation)

---

### Person Name

![Person Name](./structures/6631fb90414aa327d3d372b2/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Title |  | line | once |
| Family Name |  | line | once |
| Given Name |  | line | many |
| Unstructured Name | A rendition of the name that does not attempt to indicate meaning of the parts in the name. e.g. Mr Bert Smith. | line | once |

#### Used by Entities

- [Person](#person)

---

### Birth Date

The date that a Person was born.

![Birth Date](./structures/6631fecd414aa327d3d373db/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Date |  | date | once |
| Estimated | To indicate that the date is an estimate.  If false, or absent, then the date is not at estimate. | yes/no | once |

#### Used by Entities

- [Person](#person)

---

### Property Address

![Property Address](./structures/66320808414aa327d3d37c21/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Line |  | line | many |
| Postcode |  | line | once |

#### Used by Entities

- [Residence](#residence)

---

### Characteristic

To describe a feature of a thing.

![Characteristic](./structures/66aba108802c88db048b0b3c/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Type | The Type of the Characteristic. | [Type](#type) | once |
| Value | An optional value that quantifies the Characteristic. e.g. if the Type is 'number of bedrooms', the Value may be 3. Many Types will not need a value. | line | once |
| Date From | The date from which the Characteristic is true. | date | once |
| Date To | The date from which the Characteristic may no longer be true, or is expected to end. | date | once |

#### Used by Entities

- [Residence](#residence)

---

### Coordinate

The absolute geographic location of a Location, expressed using the WGS84 datum.

![Coordinate](./structures/66320abf414aa327d3d38104/image.svg)

#### Attributes

| Attribute | Description | Data type /<br>Structure /<br>Enumeration | Occurs |
|-----------|-------------|------------------------------------------|--------|
| Latitude | The latitude of a position expressed using the WGS84 datum. | number | once |
| Longitude | The longitude of a position expressed using the WGS84 datum. | number | once |

#### Used by Entities

- [Residence](#residence)

## Relationships

### Responsible Organisation responsible for Case

**Entity from:** [Organisation](#organisation)  
**Entity to:** [Case](#case)  
**Cardinality:** one to many  

---

### Residence residence of Person

**Entity from:** [Residence](#residence)  
**Entity to:** [Person](#person)  
**Cardinality:** many to many  

---

### Service referral from Referral

**Entity from:** [Service](#service)  
**Entity to:** [Referral](#referral)  
**Cardinality:** one to many  

---

### Residence contained in Place

**Entity from:** [Residence](#residence)  
**Entity to:** [Place](#place)  
**Cardinality:** many to many  

---

### Case contains Contact Event

**Entity from:** [Case](#case)  
**Entity to:** [Contact Event](#contact-event)  
**Cardinality:** one to many  

---

### Case contains Assessment

**Entity from:** [Case](#case)  
**Entity to:** [Assessment](#assessment)  
**Cardinality:** one to many  

---

### Plan addresses Need

**Entity from:** [Plan](#plan)  
**Entity to:** [Need](#need)  
**Cardinality:** many to many  

---

### Delivery Organisation determines Plan

**Entity from:** [Organisation](#organisation)  
**Entity to:** [Plan](#plan)  
**Cardinality:** one to many  

---

### Need has referral Referral

**Entity from:** [Need](#need)  
**Entity to:** [Referral](#referral)  
**Cardinality:** many to many  

---

### Delivery Organisation provides Service

**Entity from:** [Organisation](#organisation)  
**Entity to:** [Service](#service)  
**Cardinality:** one to many  

---

### Need addressed by Action

**Entity from:** [Need](#need)  
**Entity to:** [Action](#action)  
**Cardinality:** one to many  

---

### Delivery Organisation performs Action

**Entity from:** [Organisation](#organisation)  
**Entity to:** [Action](#action)  
**Cardinality:** one to many  

---

### Household composed from Person

**Entity from:** [Household](#household)  
**Entity to:** [Person](#person)  
**Cardinality:** many to many  

---

### Case manages Need

**Entity from:** [Case](#case)  
**Entity to:** [Need](#need)  
**Cardinality:** one to many  

---

### Case about Vulnerability

**Entity from:** [Case](#case)  
**Entity to:** [Vulnerability](#vulnerability)  
**Cardinality:** one to many  

---

### Need has Outcome

**Entity from:** [Need](#need)  
**Entity to:** [Outcome](#outcome)  
**Cardinality:** one to many  

---

### Household has need Need

**Entity from:** [Household](#household)  
**Entity to:** [Need](#need)  
**Cardinality:** one to many  

---

### Person has need Need

**Entity from:** [Person](#person)  
**Entity to:** [Need](#need)  
**Cardinality:** one to many  

---

### Household has vulnerability Vulnerability

**Entity from:** [Household](#household)  
**Entity to:** [Vulnerability](#vulnerability)  
**Cardinality:** one to many  

---

### Person has vulnerability Vulnerability

**Entity from:** [Person](#person)  
**Entity to:** [Vulnerability](#vulnerability)  
**Cardinality:** one to many  

---

### Household described by Risk Factor

**Entity from:** [Household](#household)  
**Entity to:** [Attribute](#attribute)  
**Cardinality:** one to many  

---

### Person described by Risk Factor

**Entity from:** [Person](#person)  
**Entity to:** [Attribute](#attribute)  
**Cardinality:** one to many  

---

### Residence residence of Household

**Entity from:** [Residence](#residence)  
**Entity to:** [Household](#household)  
**Cardinality:** one to many  
