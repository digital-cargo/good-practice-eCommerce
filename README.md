# Good Practice: eCommerce

This good practice describes piece-level data sharing for eCommerce air cargo using ONE Record.

License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

## Abstract

eCommerce air cargo requires timely, consistent information about parcels, their contents, transport and customs status. Fragmented data formats and bilateral integrations create avoidable reconciliation and maintenance work. ONE Record provides a shared data model and API for exchanging this information across organizational boundaries.

This guide describes a practical sequence for publishing, linking, accessing and updating eCommerce data. Its technical baseline is ONE Record API 2.2.0 and Cargo Data Model 3.2.0, corresponding to the July 2025 specification release. It does not claim compatibility with every later release.

This good practice is an outcome of the German Digital Testbed Air Cargo (DTAC) consortium, supported by federal funding. Lufthansa Cargo and Fraunhofer IML led the work on this use case.

## Introduction

DTAC brought logistics companies and research institutions together to develop and test digital air cargo processes. This use case addresses information exchange between shippers, forwarders, handling agents, carriers and customs.

ONE Record, developed under the governance of the International Air Transport Association (IATA), supports a distributed approach: organizations publish Logistics Objects on their own endpoints and share authorized links instead of repeatedly copying complete datasets.

The purpose of this document is to help business and technical teams implement a consistent eCommerce data-sharing process, with clear responsibilities for data quality, access and operational decisions.

### Scope

This good practice covers an illustrative air cargo import process, from the shipper's parcel and item data through consolidation, transport, customs screening and delivery. It combines selected participant roles to keep the process readable; these simplifications do not transfer legal responsibilities.

#### What this document covers

- The business process, participant responsibilities and data ownership.

- Mapping parcel, item, product, shipment and transport information to ONE Record.

- Access delegation, subscriptions, notifications and customs Check objects.

- Implementation recommendations and illustrative JSON-LD examples.

#### What this document does not cover

- A complete software implementation or a full reproduction of the ONE Record specifications.

- Vendor-specific interfaces, commercial agreements or a comparison with other standards.

- Statutory customs filings, regulatory approval or replacement of existing authority systems.

Examples use fictitious data and reserved example domains. Object identifiers illustrate linking; implementations use the resource URIs returned by their servers. Separate objects require separate publication and access control. Examples are not batch-upload contracts.

#### Target audience

This guide is intended for logistics and customs process specialists, solution architects and developers implementing eCommerce data exchange.

#### General definitions within eCommerce data sharing

A Shipment groups cargo transported under a transport contract. A Waybill represents the associated air waybill information. Neither a shipment nor an air waybill is a physical container.

A Piece represents a physical handling unit. A parcel and a consolidation box can both be Pieces; their containment relationship must reflect the actual packaging hierarchy. An Item describes goods inside a Piece, while a Product describes the product to which an Item belongs.

CHA means Cargo Handling Agent and GHA means Ground Handling Agent. In this scenario, export handling is shown separately; the Carrier role also covers coordinated import handling and apron transport. Actual responsibilities remain with the appointed parties.

#### Geographical coverage

The data-sharing pattern can be used across regions. Its application remains subject to local customs, aviation security, privacy and contractual requirements.

### Implementation variants

Organizations may operate their own ONE Record server or use an authorized service provider, such as a Cargo Community System (CCS). The logical data holder and access responsibilities must remain identifiable in either case. The baseline process below uses the shipper as holder of parcel data and the forwarder as coordinator.

## Background

### ONE Record Standard

The technical baseline is [ONE Record July 2025](https://iata-cargo.github.io/ONE-Record/2025-07/), including API 2.2.0 and Cargo Data Model 3.2.0. Use the ontology and code lists distributed with that release. Confirm compatibility through ServerInformation before exchanging data; do not mix terms from different releases.

### Related Good Practices

The [Shipment Tracking Good Practice](https://github.com/digital-cargo/good-practice-shipment-tracking) complements this guide with tracking-related patterns.

### Piece-centricity and physical relationships

ONE Record models physical objects and activities explicitly. Piece-level links make individual parcels visible even when they travel inside boxes or ULDs. Shipment and waybill references provide contractual context, while Loading and TransportMovement describe physical transport. Customs results must remain associated with the specific objects assessed.

## Business Process and Data Sharing

### Business Process overview

Each participant below represents both its operational role and its ONE Record endpoint. Data remains distributed among the participants; there is no shared central database. Subscriptions and permissions must be established before relying on notifications.

1. The Shipper publishes Products, Items and parcel Pieces, links them and makes the data available to the Forwarder.

2. The Forwarder validates the data, creates consolidation Pieces, Shipments and Waybills, and coordinates authorized access and subscriptions for Customs, the Carrier and handling agents.

3. Customs retrieves the relevant data, performs pre-loading screening and publishes a Check and its result. A change request adds the Check reference to the assessed Piece.

4. The Shipper's server notifies authorized subscribers after the Piece backlink is applied. Consumers retrieve the Check from the Customs endpoint.

5. The Forwarder consolidates the freight. Export handling records acceptance and handover events; the Carrier publishes loading and flight information.

6. During arrival, apron transport and warehouse receipt, the responsible parties publish LogisticsEvents. Customs and the Carrier retrieve the information needed for their next decisions.

7. Customs communicates any inspection requirement and subsequent outcome through separate, identifiable Checks. The Carrier coordinates presentation or inspection where required and delivers only when all applicable release conditions are satisfied.

#### Remarks

- Statutory declarations and authority messages remain in their designated systems. ONE Record supports data exchange and visibility alongside those processes.

- The Carrier role combines air transport, import handling and apron coordination for this scenario only.

- A parcel, box and ULD retain distinct identities. Contractual grouping does not establish physical containment.

- Corrections are handled through the relevant data holder. Subscribers are notified after a change is applied.

- Access rights cover the linked objects needed for the task; an accessible Piece does not automatically make every linked object accessible.

- Operational event codes and customs outcome labels must be agreed by the participants; illustrative labels in this guide are not additions to the IATA code lists.

### Shipper's process and data

The Shipper creates the parcel and goods information in its operational system, publishes the corresponding ONE Record objects and remains responsible for their quality. Source files may arrive as spreadsheets, CSV files or bilateral interfaces; they must be reconciled before publication.

#### Source data and mapping decisions

- Product description and a validated commodity classification belong to Product information. Do not copy an unvalidated source HS code into a regulatory dataset.

- Item quantity, production country, weight and unit price describe the goods. Parcel dimensions and parcel gross weight belong to the Piece when they describe the packaging unit.

- Order, invoice, customer, parcel and tracking identifiers use OtherIdentifier with explicit identifier types. Preserve leading zeros and do not treat identifiers as numeric measurements.

- For conflicting source fields, define an authoritative field and unit before conversion. For example, 650 g becomes 0.65 KGM; a price of 22.73 EUR must not be confused with a source amount expressed in cents.

- An unknown dangerous-goods indicator is not equivalent to a negative declaration. Apply the relevant operational validation before accepting the shipment.

#### Basic objects: organizations and locations

Reuse Organization and Location URIs where reliable master data exists. Link the parties involved in a Piece through Party information and appropriate roles. Publish the associated Location and Address data needed by authorized consumers; do not assume that a company name alone identifies a party.

#### Product

A Product describes the nature of the goods, independently of a particular parcel. Use description and, where validated, hsCode as a CodeListElement. Keep commercial product identifiers in otherIdentifiers.

Reuse a Product only when the source data supports a stable product identity. Otherwise, separate Product objects are acceptable for this scenario; do not infer that items are identical from a similar description alone.

#### Item

An Item links to its Product through ofProduct and to its containing Piece through inPiece. Record quantity with its unit, unit price, production country and identifiers where available. Use the data types and property names of the selected ontology, including Value.numericalValue for numeric measurements.

The example below shows only the core links. Additional commercial and measurement data must be published under the corresponding ontology properties. Quantity and price must use a consistent basis, especially when an Item represents more than one article.

#### Pieces

A parcel is a Piece containing one or more Items. Publish its parcel identifier, goods description, gross weight and relevant handling information. Special handling codes must describe the actual shipment; do not copy a fixed code list to every parcel.

The following illustrative graph shows one Product, one Item and one parcel Piece. It shows the resulting relationships, not a single POST request. Publish each independent Logistics Object and use the returned URIs when establishing links.

```json
{
  "@context": {"@vocab": "https://onerecord.iata.org/ns/cargo#"},
  "@graph": [
    {
      "@id": "https://shipper.example/logistics-objects/product-1",
      "@type": "Product",
      "description": "Alarm clock"
    },
    {
      "@id": "https://shipper.example/logistics-objects/item-1",
      "@type": "Item",
      "ofProduct": {
        "@id": "https://shipper.example/logistics-objects/product-1"
      },
      "inPiece": {
        "@id": "https://shipper.example/logistics-objects/parcel-1"
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/parcel-1",
      "@type": "Piece",
      "goodsDescription": "Alarm clock in retail packaging",
      "containedItems": [{
        "@id": "https://shipper.example/logistics-objects/item-1"
      }],
      "otherIdentifiers": [{
        "@type": "OtherIdentifier",
        "otherIdentifierType": "parcel ID",
        "textualValue": "HWMMEVJMXX3Y"
      }]
    }
  ]
}
```

#### Shipper workflow

1. Validate source data and publish Products, Items and Pieces with unique, stable URIs. Establish containment and product links without creating duplicate objects on retries.

2. Grant the Forwarder the agreed access and establish subscriptions. Notify authorized subscribers when relevant data is available or changes.

3. Process authorized change requests for backlinks to Customs Checks. The Piece links to the Check; the authoritative outcome remains on the Customs endpoint.

4. Align physical parcel labels with the Piece identifiers and hand over the freight to the Forwarder.

5. Notify subscribers after accepted changes are applied. Keep previous Check links available for traceability and let consumers select the applicable result by check purpose and assessment time.

### Forwarder's process and data

#### Consolidation Pieces

The Forwarder may pack parcel Pieces into a box represented by another Piece. Use containedPieces on the box and inPiece on each parcel. Each contained Piece must be a separate object reference; duplicate @id keys in one JSON object would overwrite data.

#### Shipment and Waybill

The Forwarder coordinates the transport contract with the Carrier, publishes the agreed Shipment and Waybill information and links the relevant Pieces through Shipment.pieces and Piece.ofShipment. The Shipment and Waybill reference one another through waybill and shipment.

House and master air waybill information must remain distinguishable where required. A one-MAWB-per-ULD arrangement may be an operational simplification in a particular setup, but it does not replace house-level information or physical ULD links. A Waybill is not a packing list or a physical container.

#### Physical transport links

Maintain the actual parcel-to-box and box-to-ULD relationships. Link the loaded units or Pieces to the relevant Loading and TransportMovement. A change in flight or consolidation must update the physical links rather than relying on an unchanged waybill number to imply where the parcel is located.

#### Subscriptions and notifications

The Forwarder coordinates subscriptions for Customs and other consumers. Customs can subscribe directly on the data holder's server; a third-party request is used only where supported and authorized. A subscription does not grant data access.

The publisher sends notifications to the subscriber's notification endpoint. Consumers then retrieve the required authorized objects. Notifications are triggers; consumers must not rely on an embedded snapshot as the sole authoritative data source.

Use the [API 2.2.0 subscription flow](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/subscriptions/) and retain the returned ActionRequest URI. HTTP 201 means that the request was created; check its acceptance before relying on delivery.

Relevant subscription events are LOGISTICS_OBJECT_CREATED, LOGISTICS_OBJECT_UPDATED and, when needed, LOGISTICS_EVENT_RECEIVED. Object-level subscriptions cover identified objects. Discovery of future objects requires an appropriate supported topic and authorization policy.

#### Access delegation

The Forwarder requests access for Customs from the Shipper as data holder. Only the holder grants the permissions. Under the [API 2.2.0 access-delegation flow](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/access-delegations/), POST the AccessDelegation to /access-delegations, retain the returned request URI and monitor its status. Creation of the request does not establish access.

Request GET_LOGISTICS_OBJECT for the Piece and each linked object needed for screening. The following example requests read access for one Piece; related Items, Products and party data require corresponding authorization.

```json
{
  "@context": {"api": "https://onerecord.iata.org/ns/api#"},
  "@type": "api:AccessDelegation",
  "api:hasDescription": "Read parcel data for screening",
  "api:hasPermission": [{"@id": "api:GET_LOGISTICS_OBJECT"}],
  "api:isRequestedFor": [{
    "@id": "https://customs.example/logistics-objects/organization"
  }],
  "api:hasLogisticsObject": [{
    "@id": "https://shipper.example/logistics-objects/parcel-1"
  }],
  "api:notifyRequestStatusChange": true
}
```

Read access is separate from permission to submit changes. The backlink workflow also needs PATCH_LOGISTICS_OBJECT on the assessed Piece. Recipients need read access to the Customs-hosted Check and result. A notification alone is not proof of any of these permissions.

### Carrier's process and data

In this scenario, the Carrier provides the air transport data and coordinates import handling and apron transport. Where a handling agent publishes its own data, it remains the holder of that information.

#### TransportMovement and Loading

The Carrier publishes a TransportMovement for the air leg, with the transport identifier, departure and arrival locations, applicable times and operating TransportMeans. Loading describes what was physically loaded for that movement.

Use Loading.loadedUnits for ULD references and Loading.loadedPieces for directly loaded Pieces, as applicable. Loading.servedActivity references the TransportMovement; TransportMovement.loadingActions provides the corresponding reverse link. Use code-list references for coded properties, not untyped labels.

When a handling agent has no ONE Record endpoint, the Carrier may publish the relevant information under an agreed responsibility model. The URI of a Loading must identify its actual hosting endpoint; do not publish a Carrier-hosted object under a fictitious handling-agent address.

#### Handling and transport events

Publish milestones as LogisticsEvents through the relevant object's /logistics-events endpoint. Do not describe event creation as a PATCH of an arbitrary status field on Piece. Associate each event with the relevant object, event time, location and agreed code. Link flight and handling information so that consumers can determine which leg and physical unit an event concerns.

#### Interaction with customs presentation status

Before loading or delivery, the Carrier retrieves the relevant Customs Checks and their results. It distinguishes pre-loading screening from inspection requirements and inspection outcomes; these are different decisions.

The Carrier subscribes to relevant Piece or Check updates and retrieves the current result when needed. It verifies the issuer, assessed Piece, check purpose and assessment time. Absence of a Check, an inaccessible result or a stale result is not evidence of release.

If an inspection is required, the Carrier coordinates the physical movement and waits for the authority outcome. A presentation or inspection step alone does not authorize delivery. The Carrier releases freight only after all applicable customs, security and operational conditions are satisfied.

Together, Piece containment, Loading and TransportMovement links, LogisticsEvents and Customs Checks provide a traceable view of each parcel's physical progress and assessment status.

## Customs process and data

### Data access and notifications

Customs retrieves authorized data from the relevant holder. A CCS or another service provider may perform the technical exchange under the agreed authority and responsibility model. Subscriptions identify new or changed data; the retrieval step verifies that the required objects are accessible and complete.

### Pre-loading screening data

Pre-Loading Advance Cargo Information (PLACI) supports aviation security risk assessment before loading. This good practice describes how supporting data can be made available through ONE Record. It does not replace statutory submissions, national system interfaces or official authority messages.

For the EU context, the [ICS2 operational guidance for air cargo](https://www.bmf.gv.at/dam/jcr%3Ab6c1c452-b3c9-4d22-8085-d0b374df1f58/ICS2-Operational%20guidance%20for%20air%20cargo%20general%20%282024-02-29%29-v1.21.pdf) describes the pre-loading minimum dataset and filing process. The applicable filing determines required fields and aggregation. A piece-centric operational view does not remove consignment- or house-level requirements.

#### Data retrieval and mapping

- Consignor and consignee: follow Piece.involvedParties, the Party role and partyDetails to the relevant Organization and its linked location/address information.

- Goods description: use Piece.goodsDescription and, where needed, follow containedItems to Item and Product descriptions.

- Package count: derive it from the relevant consignment and actual packaging hierarchy. Do not assume one Piece always equals one declared package.

- Gross weight: use the measurement for the correct physical unit and aggregation level, with explicit units. Do not add a box weight to the weights of its contained parcels.

- House and master air waybill references: follow the Shipment and Waybill relationships and retain the applicable waybill level.

- Transport information: follow the physical containment and Loading links to the relevant TransportMovement. Select the applicable leg and distinguish planned from actual information.

- Production country, dispatch country and destination country are distinct concepts. Do not infer the origin of goods solely from the shipper's address.

If required data is missing, inconsistent or inaccessible, obtain a correction or clarification through the responsible party and prescribed process. Do not silently substitute defaults or interpret a technical failure as a satisfactory screening result.

### Check objects for pre-loading screening

Use Check and CheckTotalResult to share an assessment and its outcome. Customs, or the authorized assessment provider, hosts the authoritative result. Check.checkedObject references the assessed Piece; Check.checkTotalResult links the result and CheckTotalResult.resultOfCheck links back to the Check.

This good practice uses a separate Check/result pair for each completed assessment and purpose. Identify the purpose in the agreed result description and provide an assessment time. Keep previous assessments available. For a repeated assessment, create a new pair rather than overwriting the earlier result.

The following graph illustrates one completed screening. The label is an example of a bilateral convention, not a standardized IATA or authority status. A boolean passed is not sufficient to encode all possible authority outcomes.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "actionEndTime": {"@type": "http://www.w3.org/2001/XMLSchema#dateTime"}
  },
  "@graph": [
    {
      "@id": "https://customs.example/logistics-objects/check-1",
      "@type": "Check",
      "checkedObject": {
        "@id": "https://shipper.example/logistics-objects/parcel-1"
      },
      "checker": {
        "@id": "https://customs.example/logistics-objects/actor-1"
      },
      "actionEndTime": "2025-10-06T08:30:00Z",
      "checkTotalResult": {
        "@id": "https://customs.example/logistics-objects/result-1"
      }
    },
    {
      "@id": "https://customs.example/logistics-objects/result-1",
      "@type": "CheckTotalResult",
      "resultOfCheck": {
        "@id": "https://customs.example/logistics-objects/check-1"
      },
      "checkRemark": "PLACI assessment: no loading restriction reported"
    }
  ]
}
```

For each purpose and issuer, consumers select the applicable completed assessment by time and confirm that it still applies to the data version being used. Store the assessed revision or snapshot reference in the assessment system for traceability. A later data correction may require reassessment under the applicable business rules.

### Linking a Check to the assessed Piece

After creating the Check and result, submit a Change to the holder of the assessed Piece to add the Check URI to cargo:checks. The PATCH target, hasLogisticsObject and operation subject must all identify that same Piece. The operation value identifies the Check, not the result or a different Piece.

The [API 2.2.0 Change format](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-objects/#change-a-logistics-object) uses the linked object's class URI for the operation datatype. The example uses cargo:Check. Fetch the target's current revision first; the value 0 below is illustrative and must be replaced with that revision.

PATCH https://shipper.example/logistics-objects/parcel-1

Content-Type: application/ld+json

Accept: application/ld+json

```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "api:hasDatatype": {"@type": "xsd:anyURI"},
    "api:p": {"@type": "xsd:anyURI"}
  },
  "@type": "api:Change",
  "api:hasLogisticsObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-1"
  },
  "api:hasRevision": 0,
  "api:notifyRequestStatusChange": true,
  "api:hasOperation": [{
    "@type": "api:Operation",
    "api:op": {"@id": "api:ADD"},
    "api:s": "https://shipper.example/logistics-objects/parcel-1",
    "api:p": "https://onerecord.iata.org/ns/cargo#checks",
    "api:o": [{
      "@type": "api:OperationObject",
      "api:hasDatatype": "https://onerecord.iata.org/ns/cargo#Check",
      "api:hasValue": "https://customs.example/logistics-objects/check-1"
    }]
  }]
}
```

Track the returned ChangeRequest until completion, then retrieve the Piece to confirm the backlink. Request acceptance alone is not proof that the backlink was applied. Ensure authorized recipients can also retrieve the linked Check and result.

### Inspection requirement and outcome

Use distinct Check/result pairs for an inspection requirement and the subsequent inspection outcome. State the purpose explicitly and link both assessments to the same Piece. Keep requirement, physical presentation and release decisions separate.

Participants must agree how official outcomes are represented and interpreted. An illustrative description may state that inspection is required, that an inspection was completed, or that release was granted or withheld. These descriptions do not create new IATA status codes or replace the authoritative decision in the designated customs system.

## Implementation recommendations

- Confirm compatible API, ontology and code-list versions before integration. Validate JSON syntax, unique property names, property capitalization and reference URIs.

- Establish authentication, object-specific permissions and subscriptions independently. Verify access to linked objects as well as root objects.

- Preserve the returned URIs for objects and ActionRequests. Monitor acceptance, failure and revocation where applicable; log the request and outcome without exposing credentials.

- On an authorization failure, check the authenticated organization and the required permission. Read access does not imply PATCH access. For revision conflicts, retrieve the current object, re-evaluate the intended change and submit only if it is still needed.

- Process repeated notifications and retries without duplicating objects, events or backlinks. Reconcile after outages by retrieving the authoritative objects.

- Test cross-server links, access revocation, late updates and the complete Check-to-Piece workflow before relying on the exchange operationally.

## Further optimization potential

ONE Record can make richer product, item and transport information available earlier in the process. Additional data may support risk assessment or reduce manual clarification where the recipients are authorized to use it. Collect only information appropriate to the purpose and keep ownership and quality responsibilities clear.

This baseline represents assessment outcomes through Check and CheckTotalResult. It does not introduce a separate PLACI LogisticsEvent. LogisticsEvents remain the mechanism for physical and operational milestones; subscriptions notify consumers when relevant data or results change.

## Glossary and references

- ONE Record: IATA standard for sharing air cargo data through a linked data model and API.

- Logistics Object (LO): an identifiable resource representing cargo, an activity, an actor or another modeled entity.

- Data holder: the organization controlling the hosted resource and its access permissions.

- PLACI: Pre-Loading Advance Cargo Information.

- ULD: Unit Load Device.

- CCS: Cargo Community System.

- [ONE Record July 2025 specification and release notes](https://iata-cargo.github.io/ONE-Record/2025-07/General/release-note/).

- [ONE Record Cargo Data Model concepts](https://iata-cargo.github.io/ONE-Record/2025-07/Data-Model/concepts/).

- [ONE Record API glossary](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/glossary/).

- [ICS2 guidance and operational information](https://taxation-customs.ec.europa.eu/customs/customs-security/import-control-system-2_en).

## Acknowledgements

Special thanks to Niclas Scheiber of CHAMP Cargosystems, Davide Alocci and colleagues at IATA for their contributions and technical exchange.

## Community

### Contribute

Contributions can be proposed through the [good-practice-eCommerce repository](https://github.com/digital-cargo/good-practice-eCommerce).

### Issues

Issues related to this good practice are tracked on GitHub

- [View open issues](https://github.com/digital-cargo/good-practice-eCommerce/issues)

- [Create a new issue](https://github.com/digital-cargo/good-practice-eCommerce/issues/new)

### Maintainers

- [Philipp Billion](https://github.com/DrPhilippBillion), Lufthansa Cargo

- [Oliver Ditz](https://github.com/oditz), Fraunhofer IML

### Contributors

Main contributions were provided by:

- [Philipp Billion](https://github.com/DrPhilippBillion) of Lufthansa Cargo,

- [Oliver Ditz](https://github.com/oditz) of Fraunhofer IML,

- [Christopher Enriquez Urban](https://github.com/Chrisenur) of Fraunhofer IML,

- [Milfat Mendoughe](https://github.com/Milfat-M) of CHI Cargo

- [Oliver Meschkov](https://github.com/Meschkov) of CHI Cargo

- [Matthias Hupka](https://github.com/Matthias-allivate) of Allivate, as well as

- [Torben Niese](https://github.com/toniese) of Allivate
