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
| [Action](./entities/6633b710414aa327d3d3b091/index.html) | _Implements Concepts_<br>• Action — An action that has been carried out as a part of responding to a NEED. |
| [Assessment](./entities/66374207414aa327d3d3c36f/index.html) | _Implements Concepts_<br>• Assessment — An understanding of NEEDs and circumstances. |
| [Attribute](./entities/66320d12414aa327d3d3852b/index.html) | _Implements Concepts_<br>• Risk Factor — A single fact about a Person or Household that can be combined with others to ca… |
| [Case](./entities/66324d26414aa327d3d39841/index.html) | _Implements Concepts_<br>• Case — A container for information established to manage one or more NEEDs for a PERSON… |
| [Contact Event](./entities/6637475f414aa327d3d3c84d/index.html) | _Implements Concepts_<br>• Contact Event — A record of an event in which the situation of a person or household was sought. |
| [Household](./entities/663201f2414aa327d3d37a59/index.html) | _Implements Concepts_<br>• Household — A collection of PERSONs who live together at the same RESIDENCE. |
| [Need](./entities/66324959414aa327d3d390c4/index.html) | _Implements Concepts_<br>• Need — An unmet requirement of a Person or Household that can be addressed. |
| [Organisation](./entities/6633b04b414aa327d3d3a420/index.html) | _Implements Concepts_<br>• Lead Organisation — An organisation responsible for coordinating a vulnerability initiative, and wit…<br>• Responsible Organisation — An organisation who is made responsible for a CASE.<br>• Delivery Organisation — A service provider who delivers actions that respond to a NEED. |
| [Outcome](./entities/66324be3414aa327d3d394e1/index.html) | _Implements Concepts_<br>• Outcome — A result that has been achieved by addressing the NEEDs of a Person or Household… |
| [Person](./entities/6631f95a414aa327d3d371cf/index.html) | _Implements Concepts_<br>• Person — An Individual who may be vulnerable. |
| [Place](./entities/6637541e414aa327d3d3e927/index.html) | Can mean a one-of polygon a street a neighbourhood an existing statistical or administrative geography<br><br>_Implements Concepts_<br>• Place — A geographic area. |
| [Plan](./entities/66373fd1414aa327d3d3bbc2/index.html) | _Implements Concepts_<br>• Plan — A set of planned actions designed to respond to a NEED over a period. |
| [Referral](./entities/669e29e7802c88db048af009/index.html) | _Implements Concepts_<br>• Referral — A decision to direct a NEED to a support SERVICE. |
| [Residence](./entities/66320883414aa327d3d37e53/index.html) | _Implements Concepts_<br>• Residence — A home of a PERSON |
| [Service](./entities/66373b7a414aa327d3d3b5db/index.html) | _Implements Concepts_<br>• Service — The ability for a Delivery Organisation to carry out one or more predetermined m… |
| [Vulnerability](./entities/66324545414aa327d3d38a4a/index.html) | _Implements Concepts_<br>• Vulnerability — The increased risk of a poor outcome. |

### Structures in SAVVI Dictionary

| Structure | Description |
|-----------|-------------|
| [Type](./structures/6632051e414aa327d3d37b8e/index.html) | To tag a thing with a type. |
| [Case Outcome](./structures/66324f6c414aa327d3d39a6b/index.html) |  |
| [Identifier](./structures/66320049414aa327d3d37720/index.html) |  |
| [Contact Point](./structures/6633b216414aa327d3d3aa28/index.html) | Details for all kinds of technology-mediated contact points for a person or organisation, including telephone, email, etc. |
| [Person Name](./structures/6631fb90414aa327d3d372b2/index.html) |  |
| [Birth Date](./structures/6631fecd414aa327d3d373db/index.html) | The date that a Person was born. |
| [Property Address](./structures/66320808414aa327d3d37c21/index.html) |  |
| [Characteristic](./structures/66aba108802c88db048b0b3c/index.html) | To describe a feature of a thing. |
| [Coordinate](./structures/66320abf414aa327d3d38104/index.html) | The absolute geographic location of a Location, expressed using the WGS84 datum. |

### Relationships

| Label | Entity from | Entity to | Cardinality |
|-------|-------------|-----------|-------------|
| [Responsible Organisation responsible for Case](./relationships/6633b3be414aa327d3d3add0/index.html) | [Organisation](./entities/6633b04b414aa327d3d3a420/index.html) | [Case](./entities/66324d26414aa327d3d39841/index.html) | one to many |
| [Residence residence of Person](./relationships/6734678016d33080f7eccc4d/index.html) | [Residence](./entities/66320883414aa327d3d37e53/index.html) | [Person](./entities/6631f95a414aa327d3d371cf/index.html) | many to many |
| [Service referral from Referral](./relationships/669e2c5a802c88db048af7db/index.html) | [Service](./entities/66373b7a414aa327d3d3b5db/index.html) | [Referral](./entities/669e29e7802c88db048af009/index.html) | one to many |
| [Residence contained in Place](./relationships/663760d2414aa327d3d3ff0a/index.html) | [Residence](./entities/66320883414aa327d3d37e53/index.html) | [Place](./entities/6637541e414aa327d3d3e927/index.html) | many to many |
| [Case contains Contact Event](./relationships/66374d2e414aa327d3d3d079/index.html) | [Case](./entities/66324d26414aa327d3d39841/index.html) | [Contact Event](./entities/6637475f414aa327d3d3c84d/index.html) | one to many |
| [Case contains Assessment](./relationships/663744f4414aa327d3d3c59f/index.html) | [Case](./entities/66324d26414aa327d3d39841/index.html) | [Assessment](./entities/66374207414aa327d3d3c36f/index.html) | one to many |
| [Plan addresses Need](./relationships/66374179414aa327d3d3c087/index.html) | [Plan](./entities/66373fd1414aa327d3d3bbc2/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | many to many |
| [Delivery Organisation determines Plan](./relationships/66374156414aa327d3d3bfc4/index.html) | [Organisation](./entities/6633b04b414aa327d3d3a420/index.html) | [Plan](./entities/66373fd1414aa327d3d3bbc2/index.html) | one to many |
| [Need has referral Referral](./relationships/66373ecb414aa327d3d3b939/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | [Referral](./entities/669e29e7802c88db048af009/index.html) | many to many |
| [Delivery Organisation provides Service](./relationships/66373e69414aa327d3d3b886/index.html) | [Organisation](./entities/6633b04b414aa327d3d3a420/index.html) | [Service](./entities/66373b7a414aa327d3d3b5db/index.html) | one to many |
| [Need addressed by Action](./relationships/6633b846414aa327d3d3b366/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | [Action](./entities/6633b710414aa327d3d3b091/index.html) | one to many |
| [Delivery Organisation performs Action](./relationships/6633b7f8414aa327d3d3b2c7/index.html) | [Organisation](./entities/6633b04b414aa327d3d3a420/index.html) | [Action](./entities/6633b710414aa327d3d3b091/index.html) | one to many |
| [Household composed from Person](./relationships/6632022c414aa327d3d37a79/index.html) | [Household](./entities/663201f2414aa327d3d37a59/index.html) | [Person](./entities/6631f95a414aa327d3d371cf/index.html) | many to many |
| [Case manages Need](./relationships/663251ee414aa327d3d39de4/index.html) | [Case](./entities/66324d26414aa327d3d39841/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | one to many |
| [Case about Vulnerability](./relationships/66325168414aa327d3d39d5d/index.html) | [Case](./entities/66324d26414aa327d3d39841/index.html) | [Vulnerability](./entities/66324545414aa327d3d38a4a/index.html) | one to many |
| [Need has Outcome](./relationships/66324c98414aa327d3d3969b/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | [Outcome](./entities/66324be3414aa327d3d394e1/index.html) | one to many |
| [Household has need Need](./relationships/66324b3c414aa327d3d392a4/index.html) | [Household](./entities/663201f2414aa327d3d37a59/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | one to many |
| [Person has need Need](./relationships/66324b15414aa327d3d39245/index.html) | [Person](./entities/6631f95a414aa327d3d371cf/index.html) | [Need](./entities/66324959414aa327d3d390c4/index.html) | one to many |
| [Household has vulnerability Vulnerability](./relationships/66324907414aa327d3d38ea1/index.html) | [Household](./entities/663201f2414aa327d3d37a59/index.html) | [Vulnerability](./entities/66324545414aa327d3d38a4a/index.html) | one to many |
| [Person has vulnerability Vulnerability](./relationships/663248d6414aa327d3d38e54/index.html) | [Person](./entities/6631f95a414aa327d3d371cf/index.html) | [Vulnerability](./entities/66324545414aa327d3d38a4a/index.html) | one to many |
| [Household described by Risk Factor](./relationships/66320e71414aa327d3d386b3/index.html) | [Household](./entities/663201f2414aa327d3d37a59/index.html) | [Attribute](./entities/66320d12414aa327d3d3852b/index.html) | one to many |
| [Person described by Risk Factor](./relationships/66320e3b414aa327d3d38672/index.html) | [Person](./entities/6631f95a414aa327d3d371cf/index.html) | [Attribute](./entities/66320d12414aa327d3d3852b/index.html) | one to many |
| [Residence residence of Household](./relationships/66320c21414aa327d3d3831a/index.html) | [Residence](./entities/66320883414aa327d3d37e53/index.html) | [Household](./entities/663201f2414aa327d3d37a59/index.html) | one to many |
