<!--
---
title: good-practice-eCommerce
repository: https://github.com/digital-cargo/good-practice-eCommerce
version: 1.0.0
maintainers: []
ontologies:
- https://onerecord.iata.org/ns/cargo/3.2
- https://onerecord.iata.org/ns/api/2.2.0
- https://onerecord.iata.org/ns/code-lists/1.1.0
data-classes:
- https://onerecord.iata.org/ns/cargo#Waybill
- https://onerecord.iata.org/ns/cargo#Shipment
- https://onerecord.iata.org/ns/cargo#Piece
- https://onerecord.iata.org/ns/cargo#Item
- https://onerecord.iata.org/ns/cargo#Product
- https://onerecord.iata.org/ns/cargo#TransportMovement
- https://onerecord.iata.org/ns/cargo#Organization
- https://onerecord.iata.org/ns/cargo#LogisticsEvent
- https://onerecord.iata.org/ns/cargo#Location
- https://onerecord.iata.org/ns/cargo#Company
- https://onerecord.iata.org/ns/cargo#Value
- https://onerecord.iata.org/ns/cargo#Loading
- https://onerecord.iata.org/ns/cargo#Check
- https://onerecord.iata.org/ns/cargo#CheckTotalResult
- https://onerecord.iata.org/ns/cargo#CheckTemplate
- https://onerecord.iata.org/ns/cargo#ULD
- https://onerecord.iata.org/ns/cargo#UnitComposition
- https://onerecord.iata.org/ns/cargo#Composing
data-properties:
- https://onerecord.iata.org/ns/cargo#arrivalLocation
- https://onerecord.iata.org/ns/cargo#departureLocation
- https://onerecord.iata.org/ns/cargo#involvedInActions
- https://onerecord.iata.org/ns/cargo#shipment
- https://onerecord.iata.org/ns/cargo#ofShipment
- https://onerecord.iata.org/ns/cargo#transportIdentifier
- https://onerecord.iata.org/ns/cargo#loadedPieces
- https://onerecord.iata.org/ns/cargo#loadedUnits
- https://onerecord.iata.org/ns/cargo#servedActivity
- https://onerecord.iata.org/ns/cargo#pieces
- https://onerecord.iata.org/ns/cargo#checks
- https://onerecord.iata.org/ns/cargo#checkedObject
- https://onerecord.iata.org/ns/cargo#waybillNumber
- https://onerecord.iata.org/ns/cargo#waybillType
api-version:
- 2.2.0
api-endpoints:
- method: GET
  path: /logistics-objects/{logisticsObjectId}
- method: POST
  path: /logistics-objects
- method: HEAD
  path: /logistics-objects/{logisticsObjectId}
- method: PATCH
  path: /logistics-objects/{logisticsObjectId}
- method: GET
  path: /logistics-objects/{logisticsObjectId}/logistics-events
- method: POST
  path: /logistics-objects/{logisticsObjectId}/logistics-events
- method: GET
  path: /logistics-objects/{logisticsObjectId}/logistics-events/{logisticsEventId}
- method: POST
  path: /notifications
- method: GET
  path: /subscriptions
- method: POST
  path: /subscriptions
- method: POST
  path: /access-delegations
- method: GET
  path: /action-requests/{actionRequestId}
- method: DELETE
  path: /action-requests/{actionRequestId}
---
-->

# Good Practice: eCommerce
[![Made with love for Digital Cargo](https://img.shields.io/badge/Made%20with%20%E2%9D%A4%20for-Digital%20Cargo-dce435)](https://digital-cargo.org)
![Made with support of the German Federal Ministry for Digital Transformation and Government Modernisation](https://img.shields.io/badge/Made%20with%20support%20of%20the-%20German%20Federal%20Ministry%20for%20Digital%20Transformation%20and%20Government%20Modernisation-dce435)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-dce435)](https://creativecommons.org/licenses/by/4.0/)
[![Releases](https://img.shields.io/github/v/release/digital-cargo/good-practice-eCommerce)](https://github.com/digital-cargo/good-practice-eCommerce/releases)

This repository contains a good practice for implementing ONE Record-based data exchange in the context of eCommerce air cargo.

## Abstract

eCommerce cargo creates demanding requirements for physical handling and data management, particularly for compliance, safety and efficiency. Data exchange across the supply chain often relies on bilateral integrations and incompatible formats. Reconciling these datasets adds cost, creates ambiguity and increases maintenance work. ONE Record provides a shared data model and API to address this fragmentation. This good practice describes the steps for sharing eCommerce data through that standard.

Based on the ONE Record API version 2.2.0 and the ONE Record Data Model version 3.2.0, this document provides guidance on how to share eCommerce data in an easy-to-use and standardized manner.

This good practice is an outcome of the collaboration of major stakeholders within the German "Digital Testbed Air Cargo"-Consortium, sponsored by the German Federal Ministry for Digital Transformation and Government Modernisation. Lufthansa Cargo and Fraunhofer IML were in the lead.

## Introduction

The German Digital Testbed Air Cargo (DTAC) brought together logistics companies and research institutions to develop and test digital air cargo processes. This good practice documents the eCommerce data-sharing use case, led by Lufthansa Cargo and Fraunhofer IML, and translates its process and modeling decisions into implementation guidance.

In the dynamic world of logistics and cargo, eCommerce shipments set new challenges for both, the physical handling of goods and the sharing and management of data. Yet, as businesses expand and systems diversify, the industry faces a challenge: the myriad of non-standardized tracking systems, each requiring unique integration and understanding. This fragmentation not only complicates operations but also escalates costs and reduces efficiency.

Developed under the governance of the International Air Transport Association (IATA), ONE Record enables data sharing through a common data model and API. It supports integration across organizational boundaries while allowing each data holder to retain control over its information.

This standardization reduces the need for bespoke mappings and helps participants interpret shipment data consistently. Transparent links between physical objects, transport activities and assessment results improve collaboration without requiring all data to be copied into a single system.

The purpose of this document is to explain how eCommerce data can be shared most efficiently by using ONE Record. Among other things, the goal is to highlight ONE Record's unique value proposition and motivate technical and business audiences to move to this standardized approach.

### Scope

This good practice applies ONE Record to eCommerce data sharing from shipper data preparation through consolidation, transport, customs screening and import handling. Some participant roles are combined to keep the scenario manageable; these simplifications are identified and do not transfer legal responsibilities.

**What this document covers:**

- **Business context**: Assumptions, prerequisites, and the broader business scenario where this good practice is applicable.
- **Technical examples**: Detailed descriptions and examples of the API calls, data model classes, data mappings, and their applications in the context of eCommerce.
- **Transition recommendations**: Recommendations and guidelines that businesses should consider for a smooth and effective transition to ONE Record.

**What this document does not cover:**

- **Complete implementations**: The guide provides illustrative data structures and API examples, not ready-to-run software or a complete system implementation.
- **Comparison with other standards**: This good practice describes the implementation with the ONE Record Standard. A comparison with other standards in the industry is not covered.
- **Vendor-specific implementations**: This document focuses on the standard itself and does not address specific third-party tools or solutions.
- **Complete technical specifications**: This document focuses solely on the ONE Record aspects pertinent to eCommerce data sharing and doesn't encompass the entire technical breadth of the standard.
- **Organizational change management and statutory filings**: The guide reflects an agreed operational scenario. It does not replace customs declarations, prescribed authority interfaces or other legal obligations.


The technical baseline is the [July 2025 ONE Record release](https://iata-cargo.github.io/ONE-Record/2025-07/General/release-note/): API 2.2.0 and Cargo Data Model 3.2.0. Before implementation, agree compatible versions with all participants and check ServerInformation. Later releases may require adaptations.

For reproducible vocabulary checks, the examples use the [Cargo 3.2 ontology](https://github.com/IATA-Cargo/ONE-Record/blob/49e8ac1bfdc24d76fddf307e87f36e381b6941b1/2025-07-standard/Data-Model/IATA-1R-DM-Ontology.ttl), [code lists 1.1.0](https://github.com/IATA-Cargo/ONE-Record/blob/49e8ac1bfdc24d76fddf307e87f36e381b6941b1/2025-07-standard/Data-Model/IATA-1R-CL-Ontology.ttl) and [API 2.2.0 ontology](https://github.com/IATA-Cargo/ONE-Record/blob/49e8ac1bfdc24d76fddf307e87f36e381b6941b1/2025-07-standard/API-Security/ONE-Record-API-Ontology.ttl) from the July 2025 release directory at commit `49e8ac1bfdc24d76fddf307e87f36e381b6941b1`. These fixed files, rather than a redirecting namespace page, identify the vocabulary used here. The Cargo file reports `owl:versionInfo "3.2"`; the release documentation calls the release 3.2.0.

All JSON examples are illustrative, not evidence of a successful live API exchange. The accompanying example files are extracted from this document. Deployment still requires authenticated identities, published resources, agreed code-list mappings and tests against the participating servers.

All sample identifiers, companies and data are illustrative. Example URIs must be replaced with actual resource URIs returned by the relevant servers. JSON-LD graphs show the resulting relationships, not a standardized batch-publication request.

**Target audience**

This document is intended for anyone interested in this topic. This can range from logistics professionals, supply chain managers, software developers, and other stakeholders involved in shipment tracking and data exchange within the logistics and cargo industry. It is designed to cater to both technical and business-oriented individuals interested in adopting standardized practices for efficient eCommerce data sharing.

**General definitions within eCommerce data sharing**

A `Shipment` groups cargo transported under a transport contract; a `Waybill` represents the related air waybill information. Neither object is a physical container. ONE Record also supports multimodal modeling, although this scenario focuses on air cargo.

A `Piece` represents a physical handling unit. A parcel and a consolidation box may both be Pieces. `Item` describes the goods inside a Piece; `Product` describes the product to which an Item belongs. Physical containment and contractual grouping must remain distinguishable.

`CHA`: Cargo Handling Agent - a specialized agent to manage, process, and secure freight at transportation hubs. They act on behalf of airlines, shipping lines, or operators to facilitate the physical and administrative flow of goods. Can include the ground handling processes. For the use cases described in this good practice, there are two parties (e.g. at Frankfurt Airport) that provide the service in the supply chain. CHA (cargo handling agent) and GHA (ground handling agent) for apron transportation of goods. When needed we split this role further on.

**Geographical coverage**

This data-sharing pattern can be used across regions. Adoption remains subject to applicable customs, aviation security, privacy and contractual requirements; this good practice does not establish regulatory approval in any jurisdiction.

### Variants

The scenario uses separate stakeholder endpoints, with the shipper as holder of parcel data and the forwarder coordinating access for other participants. A stakeholder may operate its own ONE Record server or use an authorized service provider, such as a Cargo Community System (CCS). The logical data holder and access responsibilities remain identifiable in either case.

## Background

### ONE Record Standard

This good practice uses the [ONE Record Cargo Data Model 3.2.0 and associated code lists](https://iata-cargo.github.io/ONE-Record/2025-07/Data-Model/concepts/) and the [ONE Record API 2.2.0 specification](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/). Use the vocabulary distributed with that release. Examples use `cargo:` or `@vocab` for Cargo terms and `api:` for API terms; namespace names are case-sensitive.

#### Code-list references in the examples

Code-list values are identified by stable IRIs, not anonymous embedded definitions. This follows the [ONE Record code-list guidance](https://iata-cargo.github.io/ONE-Record/2025-07/Data-Model/code-lists/). The examples use existing IATA individuals for KGM, CMT, EAW, SHP and CNE. H87 and EUR are not defined individuals in the pinned IATA code-list file, so no IATA URI is invented for them: quantity uses [UN/CEFACT UnitMeasureCode#H87](https://vocabulary.uncefact.org/UnitMeasureCode), currency uses [CurrencyCodeList#EUR](https://vocabulary.uncefact.org/CurrencyCodeList), and country references use [CountryId](https://vocabulary.uncefact.org/CountryId). The receiving systems must support these external lists and their mapping to the required ONE Record code-list types. Custom code definitions belong in a published code-list resource, not a Logistics Object endpoint.

For Address, the exact property in the pinned Cargo file is `textualPostCode` (a string). The examples use that spelling, not `textualPostalCode`, and do not repurpose the deprecated object-valued `postalCode` property.

### Related Good Practices

The [ShipmentTracking](https://github.com/digital-cargo/good-practice-shipment-tracking) use case is related. However, the eCommerce Data Sharing use case is focused to the exchange of eCommerce related information with other parties.

### Piece-centricity and physics-orientation

Air cargo tracking traditionally aggregates information at shipment level. ONE Record also makes individual Pieces and their physical relationships visible. This is especially useful for eCommerce parcels consolidated into boxes and ULDs: participants can follow a parcel through its containment links, transport activities and events without losing its identity. Customs assessments must remain linked to the objects actually assessed.


## Business Process and Data Sharing

### Business Process overview

The sequence diagram shows each participant together with its ONE Record endpoint; it does not represent a central server. The forwarder coordinates access requests and subscriptions, but the holder of each object controls the permission decision. Notifications presume accepted subscriptions and the corresponding access rights. Solid arrows indicate information exchange; dashed arrows indicate physical flow.

```mermaid
sequenceDiagram

    autonumber

    %% Each participant includes its own ONE Record endpoint
    participant Shipper 
    participant Forwarder
    participant CHA as CHA Export
    participant Customs
    participant Carrier
    participant Consignee

    activate Shipper
    Shipper->>Shipper: CREATE Pieces, Items
    Shipper->>Forwarder: Notification for creation of Pieces
    deactivate Shipper
    activate Forwarder
    Forwarder->>Shipper: GET Pieces, Items, Products
    Forwarder->>Forwarder: Check data, perform planning (updates)
    Forwarder->>Forwarder: CREATE or PATCH Waybill(MAWB/HAWB), ULDs
       rect rgb(230,245,255)
        Forwarder->>Shipper: POST AccessDelegation request for Customs
        Shipper->>Forwarder: Request URI, monitor acceptance
        Customs->>Shipper: POST Subscription for Pieces and linked topics
        Shipper->>Customs: SubscriptionRequest URI, monitor acceptance
    end
    deactivate Forwarder
    Forwarder->>CHA: Notification for creation of Waybills, ULDs
    Forwarder->>Customs: Notification for creation of Waybills, ULDs
    Forwarder->>Carrier: Notification for creation of Waybills, ULDs
    CHA->>Forwarder: GET Waybills, ULDs
    CHA->>Shipper: GET Pieces, Items, Products
    CHA->>CHA: Check data, perform planning (updates)
    Customs->>Forwarder: GET Waybills, ULDs
    Customs->>Shipper: GET Pieces, Items, Products
    Carrier->>Forwarder: GET Waybills, ULDs
    Carrier->>Shipper: GET Pieces, Items, Products
    Carrier->>Carrier: Check data, perform planning (updates)
    Customs->>Customs: CREATE PLACI Check and CheckTotalResult
    Customs->>Shipper: PATCH Piece.checks with Check URI
    Customs->>Customs: Grant consumers read access to Check and result
    Shipper->>Forwarder: Notification after Piece backlink update
    Shipper->>CHA: Notification after Piece backlink update
    Shipper->>Carrier: Notification after Piece backlink update
    Shipper-->>Forwarder: Provide physical freight (Pieces)
    activate Forwarder
    Forwarder-->>Forwarder: Build up ULDs
    Forwarder-->>CHA: Provide physical freight (ULDs)
    deactivate Forwarder
    activate CHA
    CHA-->>CHA: Perform physical acceptance check
    CHA->>Shipper: POST LogisticsEvent for RCS on Piece
    CHA-->>Carrier: Hand over physical freight (ULDs)
    CHA->>Shipper: POST LogisticsEvent for FOW on Piece
    Shipper->>Customs: Notification for new logistics event
    deactivate CHA
    activate Customs
    Customs->>Customs: CREATE Check for inspection requirement
    Customs->>Shipper: PATCH Piece.checks with requirement Check URI
    deactivate Customs
    Shipper->>Carrier: Notification for update of customs presentation status
    activate Carrier
    Carrier->>Shipper: POST LogisticsEvent for DEP on Piece
    Carrier-->>Carrier: Perform flight and unload (DEP, ARR)
    Carrier-->>Carrier: Transport freight from aircraft to warehouse
    Carrier->>Shipper: POST LogisticsEvents for apron and warehouse milestones
    Customs->>Shipper: GET arrival, apron and warehouse information
    Carrier->>Customs: GET latest applicable inspection requirement
    deactivate Carrier

    %% Inspection and release
    alt Presentation not required
        Carrier-->>Consignee: Deliver shipment
    else Presentation required
        Carrier-->>Customs: Present boxes 
        Customs->>Customs: CREATE Check and result for inspection outcome
        Customs->>Shipper: PATCH Piece.checks with outcome Check URI
        Shipper->>Carrier: Notification for update of customs presentation status
        Carrier-->>Consignee: Deliver shipment
    end 

```

#### Remarks
* The statutory customs declaration process remains in its prescribed systems; ONE Record supports the supporting data exchange and visibility.
* The Carrier role includes coordinated import cargo handling and apron transport in this scenario. Separate providers retain their actual responsibilities.
* Object names may appear in the plural even where only one instance is involved. Parcels, boxes and ULDs retain distinct identities.
* Corrections can occur throughout the process. Authorized participants may submit Change or Verification requests; the holder decides on them and publishes notifications after applicable changes.
* Solid arrows show information flow; dashed arrows show physical flow. Request responses do not themselves represent physical handover.
* The diagram emphasizes essential notifications. Other authorized subscriptions may improve transparency for additional stakeholders.
* Event labels such as RCS, FOW and apron milestones illustrate the scenario. Participants must agree their meaning and code-list representation; this guide does not introduce new IATA event codes.
* Access rights must cover all objects needed by a consumer, including linked objects. A subscription alone grants no permission to read or change data.

### Shipper's process and data

The process starts with the Shipper providing data on the goods and parcels to be transported. An order from the consignee may precede this step, but commercial order management remains outside the transport management system (TMS) scope described here.

Today, the following source fields may arrive through CSV, spreadsheets, bilateral APIs or email. The table retains a representative source record; source values require validation before use in a regulatory or operational dataset:

| **Field**                             | **Value**                                      |
|--------------------------------------|------------------------------------------------|
| customer id                          | f147c4d1-a91d-49a3-a00e-74893cc9b7f8           |
| consignee id                         | 113493c5-8b04-4836-b7d8-c2fb54bb78d4           |
| shipping order id                    | d193bb65-61fa-402a-b5cf-71cd02476070           |
| external tracking code               | 63300065206929301280429                        |
| destination airport iata             | MAD                                            |
| amount                               | 22.73                                          |
| currency                             | EUR                                            |
| parcel id                            | HWMMEVJMXX3Y                                   |
| has milk powder                      | FALSE                                          |
| invoice number                       | YE21771201                                     |
| weight in g                          | 650                                              |
| has dangerous goods                  | FALSE                                          |
| width in cm                          | 9                                              |
| height in cm                         | 20                                             |
| length in cm                         | 15                                             |
| final weight in g                | 800                                            |
| dangerous goods regulations type     |                                                |
| postal code                          | 28042                                          |
| region                               |                                                |
| country                              | ES                                             |
| special handling codes               | BUP,CSL,EAW,ECC,GEN,SLY                        |
| article_sku                          | YEP_MT_01_002                                  |
| article_name                         | ALARM CLOCKS                                |
| article\_price\_amount               | 2273 |
| article\_price\_currency               | EUR |
| article_hsCode                       | 7754859                                        |
| article_quantity                     | 1                                              |
| article_articleId                    | d193bb65-61fa-402a-b5cf-71cd02476070-0         |
| article_weightInGrams               | 650                                              |
| article_countryOfOrigin             | KR                                             |

Some source fields duplicate or overlap with others, including amount/currency and article_price_amount/article_price_currency. Define which source is authoritative and reconcile the monetary unit before publication. In this example, 22.73 EUR is the selected price; 2273 may represent cents and must not be interpreted as 2273 EUR without source confirmation. The source HS code is retained for mapping illustration but is not treated as a validated classification.

Conceptually, distribute this information among Product (a product definition), Item (goods of that product, with quantity where appropriate) and Piece (the physical parcel). Place measurements on the object they actually describe: parcel dimensions are not necessarily Item dimensions.

**Basic Logistic objects (places, organizations)**

Publish or reuse the Organization and Location objects needed to identify the consignor, consignee and other parties. Link party roles to the corresponding Organization through `Party.partyDetails`; Organization location and address data must be available to authorized consumers. Reuse trusted master-data URIs and avoid creating duplicate companies for each parcel. The consolidated JSON-LD graph below illustrates these links.


**Product**

A Product describes the nature of the goods. Relevant data includes `description`, a validated `hsCode` and product identifiers in `otherIdentifiers`.

| ONE Record property | Source field | Example / mapping rule |
|---|---|---|
| `Product.description` | article_name | ALARM CLOCKS |
| `Product.hsCode` | article_hsCode | Use a validated CodeListElement; the raw sample 7754859 is not validated here. |
| `Product.otherIdentifiers` | article_sku | YEP_MT_01_002 |

The source record does not establish a reusable product master reliably. For this scenario, one Product per Item is acceptable; reuse a Product only when stable product identity is established. Article instance IDs remain on the Item rather than being presented as product master identifiers.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@type": "Product",
  "@id": "https://shipper.example/logistics-objects/product-1",
  "description": "ALARM CLOCKS",
  "otherIdentifiers": [
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "SKU",
      "textualValue": "YEP_MT_01_002"
    }
  ],
  "describedObjects": [
    {
      "@id": "https://shipper.example/logistics-objects/item-1"
    }
  ]
}
```

Remarks:

- Identifiers need not follow a universal naming pattern, but each resource URI must be stable and unique within its hosting endpoint. Type-prefixed names aid readability and do not replace the server's returned URI.
- `describedObjects` links Product to its Items; the corresponding Item link is `ofProduct`.
- An HS code, when used, is a CodeListElement identifying the validated code and classification scheme. The example omits the unvalidated source code rather than publishing it as confirmed data.


**Item**

In this example, Item provides goods-level information:
- unit price and currency;
- commercial and tracking identifiers;
- item quantity and weight;
- production and target country where available;
- dimensions only when the source measurements describe the goods rather than the parcel.

Dangerous-goods and handling declarations require their specific operational and data-model treatment; they must not be inferred from a missing flag.
In our data example, only the following data fields exist: 

| ONE Record property | Source field | Example / rule |
|---|---|---|
| `otherIdentifiers` | customer id | f147c4d1-a91d-49a3-a00e-74893cc9b7f8 |
| `otherIdentifiers` | consignee id | 113493c5-8b04-4836-b7d8-c2fb54bb78d4 |
| `otherIdentifiers` | shipping order id | d193bb65-61fa-402a-b5cf-71cd02476070 |
| `otherIdentifiers` | external tracking code | 63300065206929301280429 |
| `unitPrice.numericalValue` | amount | 22.73 |
| `unitPrice.currencyUnit` | currency | EUR |
| `otherIdentifiers` | parcel id | HWMMEVJMXX3Y; also identify the containing Piece |
| `otherIdentifiers` | invoice number | YE21771201 |
| `weight` | article_weightInGrams | 650 g becomes 0.65 KGM |
| `Piece.dimensions` | width / height / length | 9 / 20 / 15 CMT when these are parcel measurements |
| `targetCountry` | country | ES |
| `otherIdentifiers` | article_sku | YEP_MT_01_002 |
| `otherIdentifiers` | article_articleId | d193bb65-61fa-402a-b5cf-71cd02476070-0 |
| `itemQuantity` | article_quantity | 1 H87 in this example |
| `productionCountry` | article_countryOfOrigin | KR |


The Item example links the Product and physical parcel, preserves the identifiers and converts the goods weight to kilograms. Parcel dimensions are shown with Piece rather than Item.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@type": "Item",
  "@id": "https://shipper.example/logistics-objects/item-1",
  "ofProduct": {
    "@id": "https://shipper.example/logistics-objects/product-1"
  },
  "inPiece": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "itemQuantity": {
    "@type": "Value",
    "numericalValue": 1,
    "unit": {
      "@id": "https://vocabulary.uncefact.org/UnitMeasureCode#H87"
    }
  },
  "weight": {
    "@type": "Value",
    "numericalValue": 0.65,
    "unit": {
      "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
    }
  },
  "unitPrice": {
    "@type": "CurrencyValue",
    "numericalValue": 22.73,
    "currencyUnit": {
      "@id": "https://vocabulary.uncefact.org/CurrencyCodeList#EUR"
    }
  },
  "productionCountry": {
    "@id": "https://vocabulary.uncefact.org/CountryId#KR"
  },
  "targetCountry": {
    "@id": "https://vocabulary.uncefact.org/CountryId#ES"
  },
  "otherIdentifiers": [
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "customer id",
      "textualValue": "f147c4d1-a91d-49a3-a00e-74893cc9b7f8"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "consignee id",
      "textualValue": "113493c5-8b04-4836-b7d8-c2fb54bb78d4"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "shipping order id",
      "textualValue": "d193bb65-61fa-402a-b5cf-71cd02476070"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "external tracking code",
      "textualValue": "63300065206929301280429"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "parcel id",
      "textualValue": "HWMMEVJMXX3Y"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "invoice number",
      "textualValue": "YE21771201"
    },
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "article_articleId",
      "textualValue": "d193bb65-61fa-402a-b5cf-71cd02476070-0"
    }
  ]
}
```


Remarks:

- Quantity is 1 in this source record. Other records may contain multiple articles; preserve their quantity and unit instead of assuming that every Item represents exactly one unit.
- `ofProduct` links the Product, and `inPiece` links the containing parcel. Establish the corresponding reverse links consistently.
- Convert 650 g to 0.65 KGM for this example. Units must be explicit, and the conversion must preserve the physical meaning and precision of the source measurement.

**Pieces** 

Parcels form an additional physical handling level and may contain one or more Items. In ONE Record each parcel is a Piece. When several parcels are packed into a consolidation box, that box is also a Piece and links its contained Pieces.

| ONE Record property | Source field | Example |
|---|---|---|
| `otherIdentifiers` | parcel id | HWMMEVJMXX3Y |
| `specialHandlingCodes` | special handling codes | Use only the applicable, validated codes from the source record. |
| `grossWeight` | final weight in g | 800 g becomes 0.80 KGM, if confirmed as parcel gross weight. |
| `dimensions.width / height / length` | width / height / length in cm | 9 / 20 / 15 CMT |

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@type": "Piece",
  "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y",
  "goodsDescription": "Alarm clocks",
  "grossWeight": {
    "@type": "Value",
    "numericalValue": 0.8,
    "unit": {
      "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
    }
  },
  "dimensions": {
    "@type": "Dimensions",
    "width": {
      "@type": "Value",
      "numericalValue": 9,
      "unit": {
        "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#CMT"
      }
    },
    "height": {
      "@type": "Value",
      "numericalValue": 20,
      "unit": {
        "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#CMT"
      }
    },
    "length": {
      "@type": "Value",
      "numericalValue": 15,
      "unit": {
        "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#CMT"
      }
    }
  },
  "specialHandlingCodes": [
    {
      "@id": "https://onerecord.iata.org/ns/code-lists/SpecialHandlingCode#EAW"
    }
  ],
  "containedItems": [
    {
      "@id": "https://shipper.example/logistics-objects/item-1"
    }
  ],
  "otherIdentifiers": [
    {
      "@type": "OtherIdentifier",
      "otherIdentifierType": "parcel ID",
      "textualValue": "HWMMEVJMXX3Y"
    }
  ]
}
```

The illustrative URI includes the physical function, `parcel`, for readability. It remains a Piece URI rather than a separate Parcel class. The EAW code is shown only as an example and must be applied only when its operational conditions are satisfied.

Set `Item.inPiece` to the actual containing Piece. A backlink is not created merely by inserting the forward reference: create it with the original object where possible or submit an authorized Change request to its holder.
 
The Shipper workflow below complements the Product, Item and Piece mappings and the sequence diagram.
 
The process starts with the Shipper providing the information on the items to be transported in its WMS / operational system. Based on this data, the Shipper creates the corresponding ONE Record logistics objects and exposes them to the other stakeholders.
 
The process description for the Shipper is as follows:
 
1. The Shipper creates the commercial order data for the e-commerce shipment in its WMS / operational system.  
   On this basis, the Shipper generates ONE Record `Product`, `Item` and `Piece` logistics objects according to the mappings described above:  
   - Product with description, validated classification where available, and product identifiers;
   - Item with quantity, price, goods weight, identifiers, production and target country;
   - Piece with parcel ID, gross weight, parcel dimensions, applicable handling codes and `containedItems` links.
   Publish independent Logistics Objects separately, retain their returned URIs and establish corresponding links such as `Item.ofProduct` and `Item.inPiece`.
 
2. After creation, the Shipper exposes these logistics objects on its ONE Record endpoint and sends a notification to the Forwarder that new `Pieces` (and related `Items` / `Products`) are available.  
   The Forwarder then retrieves (`GET`) the relevant logistics objects from the Shipper, as reflected in the sequence diagram (“Notification for creation of Pieces” and subsequent `GET Pieces, Items`).
 
3. Customs publishes a PLACI Check and CheckTotalResult on its own endpoint, grants the relevant consumers read access, and submits a Change request adding the Check URI to the assessed Piece's `checks` property.
   The Shipper's server notifies accepted subscribers after the backlink change is applied. The Forwarder, CHA Export and Carrier retrieve the authoritative outcome from the Customs endpoint.
4. In parallel to the digital process, the Shipper prepares the physical parcels corresponding to the `Piece` objects and hands over the physical freight (Pieces) to the Forwarder (“Provide physical freight (Pieces)”).  
   The physical handover is aligned with the digital `Piece` representation so that each parcel can be traced back to its corresponding ONE Record `Piece`.
 
5. Customs shares an inspection requirement and any subsequent inspection outcome through separate Check/result pairs linked to the assessed Piece. The Shipper processes the corresponding authorized backlink requests and notifies subscribers. The Carrier distinguishes inspection requirements from actual release and checks the applicable result before delivery.

The consolidated graph below illustrates the wider party, address, Waybill, Shipment, Piece, Item and Product relationships. It is a separate synthetic example, not a continuation of the alarm-clock source record. Each standalone Logistics Object must be published through its actual holder; embedded value objects are not independent publication requests.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@graph": [
    {
      "@id": "https://shipper.example/logistics-objects/company-consignor",
      "@type": "Company",
      "name": "Example Seller GmbH",
      "basedAtLocation": {
        "@id": "https://shipper.example/logistics-objects/location-consignor"
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/location-consignor",
      "@type": "Location",
      "address": {
        "@type": "Address",
        "streetAddressLines": [
          "Example Street 1"
        ],
        "cityName": "Hamburg",
        "textualPostCode": "20095",
        "country": {
          "@id": "https://vocabulary.uncefact.org/CountryId#DE"
        }
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/company-buyer",
      "@type": "Company",
      "name": "Example Buyer GmbH",
      "basedAtLocation": {
        "@id": "https://shipper.example/logistics-objects/location-buyer"
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/location-buyer",
      "@type": "Location",
      "address": {
        "@type": "Address",
        "streetAddressLines": [
          "Example Avenue 10"
        ],
        "cityName": "Berlin",
        "textualPostCode": "10115",
        "country": {
          "@id": "https://vocabulary.uncefact.org/CountryId#DE"
        }
      }
    },
    {
      "@id": "https://forwarder.example/logistics-objects/waybill-020-12345675",
      "@type": "Waybill",
      "waybillPrefix": "020",
      "waybillNumber": "12345675",
      "waybillType": {
        "@id": "https://onerecord.iata.org/ns/cargo#MASTER"
      },
      "shipment": {
        "@id": "https://forwarder.example/logistics-objects/shipment-1"
      }
    },
    {
      "@id": "https://forwarder.example/logistics-objects/shipment-1",
      "@type": "Shipment",
      "waybill": {
        "@id": "https://forwarder.example/logistics-objects/waybill-020-12345675"
      },
      "pieces": [
        {
          "@id": "https://shipper.example/logistics-objects/parcel-example-2"
        }
      ],
      "totalGrossWeight": {
        "@type": "Value",
        "numericalValue": 3.704,
        "unit": {
          "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
        }
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/parcel-example-2",
      "@type": "Piece",
      "ofShipment": {
        "@id": "https://forwarder.example/logistics-objects/shipment-1"
      },
      "grossWeight": {
        "@type": "Value",
        "numericalValue": 3.704,
        "unit": {
          "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
        }
      },
      "containedItems": [
        {
          "@id": "https://shipper.example/logistics-objects/item-shirts"
        },
        {
          "@id": "https://shipper.example/logistics-objects/item-earbuds"
        }
      ],
      "involvedParties": [
        {
          "@type": "Party",
          "partyRole": {
            "@id": "https://onerecord.iata.org/ns/code-lists/ParticipantIdentifier#SHP"
          },
          "partyDetails": {
            "@id": "https://shipper.example/logistics-objects/company-consignor"
          }
        },
        {
          "@type": "Party",
          "partyRole": {
            "@id": "https://onerecord.iata.org/ns/code-lists/ParticipantIdentifier#CNE"
          },
          "partyDetails": {
            "@id": "https://shipper.example/logistics-objects/company-buyer"
          }
        }
      ]
    },
    {
      "@id": "https://shipper.example/logistics-objects/item-shirts",
      "@type": "Item",
      "inPiece": {
        "@id": "https://shipper.example/logistics-objects/parcel-example-2"
      },
      "itemQuantity": {
        "@type": "Value",
        "numericalValue": 2,
        "unit": {
          "@id": "https://vocabulary.uncefact.org/UnitMeasureCode#H87"
        }
      },
      "weight": {
        "@type": "Value",
        "numericalValue": 1.2,
        "unit": {
          "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
        }
      },
      "unitPrice": {
        "@type": "CurrencyValue",
        "numericalValue": 19.99,
        "currencyUnit": {
          "@id": "https://vocabulary.uncefact.org/CurrencyCodeList#EUR"
        }
      },
      "ofProduct": {
        "@id": "https://shipper.example/logistics-objects/product-shirts"
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/product-shirts",
      "@type": "Product",
      "description": "Cotton T-shirt, black, size M",
      "describedObjects": [
        {
          "@id": "https://shipper.example/logistics-objects/item-shirts"
        }
      ]
    },
    {
      "@id": "https://shipper.example/logistics-objects/item-earbuds",
      "@type": "Item",
      "inPiece": {
        "@id": "https://shipper.example/logistics-objects/parcel-example-2"
      },
      "itemQuantity": {
        "@type": "Value",
        "numericalValue": 1,
        "unit": {
          "@id": "https://vocabulary.uncefact.org/UnitMeasureCode#H87"
        }
      },
      "weight": {
        "@type": "Value",
        "numericalValue": 2.504,
        "unit": {
          "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
        }
      },
      "unitPrice": {
        "@type": "CurrencyValue",
        "numericalValue": 49.9,
        "currencyUnit": {
          "@id": "https://vocabulary.uncefact.org/CurrencyCodeList#EUR"
        }
      },
      "ofProduct": {
        "@id": "https://shipper.example/logistics-objects/product-earbuds"
      }
    },
    {
      "@id": "https://shipper.example/logistics-objects/product-earbuds",
      "@type": "Product",
      "description": "Wireless earbuds",
      "describedObjects": [
        {
          "@id": "https://shipper.example/logistics-objects/item-earbuds"
        }
      ]
    }
  ]
}
```
### Forwarder's process and data


**Pieces**

The forwarder puts the parcels into boxes. In a ONE Record environment, boxes are pieces including the parcels, that are also represented as pieces.


```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@type": "Piece",
  "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN44",
  "containedPieces": [
    {
      "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
    },
    {
      "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXdd3"
    }
  ]
}
```

Set each contained parcel's `inPiece` backlink to the consolidation box through the relevant holder. Each reference in `containedPieces` is a separate JSON object; repeated `@id` keys in one object would overwrite one another.


**Shipment**

The Forwarder agrees the air waybill information with the Carrier, assigns the relevant Pieces to a Shipment and coordinates physical handover. The original operational scenario uses one Master AWB per ULD as a simplifying arrangement. This is not a ONE Record constraint and must not suppress house-level information where required. Preserve HAWB/MAWB distinctions and model physical Piece/ULD relationships directly, rather than deriving containment solely from a waybill number.

A Shipment groups the Pieces associated with a transport contract, as illustrated below:


```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://forwarder.example/logistics-objects/shipment-020-22222222",
  "@type": "Shipment",
  "totalGrossWeight": {
    "@type": "Value",
    "numericalValue": 19,
    "unit": {
      "@id": "https://onerecord.iata.org/ns/code-lists/MeasurementUnitCode#KGM"
    }
  },
  "pieces": [
    {
      "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN44"
    },
    {
      "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN45"
    }
  ],
  "waybill": {
    "@id": "https://forwarder.example/logistics-objects/waybill-020-22222222"
  }
}
```

It is also necessary to set a backlink in the pieces, in the "ofShipment"-data field.


**Waybill**

The Waybill - as the contract - links the Shipment with the AWB-Number and Origin / Destination of the contract: 

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://forwarder.example/logistics-objects/waybill-020-22222222",
  "@type": "Waybill",
  "waybillType": {
    "@id": "https://onerecord.iata.org/ns/cargo#MASTER"
  },
  "waybillPrefix": "020",
  "waybillNumber": "22222222",
  "shipment": {
    "@id": "https://forwarder.example/logistics-objects/shipment-020-22222222"
  },
  "departureLocation": {
    "@id": "https://carrier.example/logistics-objects/HKG"
  },
  "arrivalLocation": {
    "@id": "https://carrier.example/logistics-objects/FRA"
  }
}
```

The backward link in the shipment must be set in the "waybill"-data field.

The WaybillLO-data can also be provided by the Carrier, but here we follow the established process.

#### Subscription flow (Forwarder-initiated)

The subscription flow complements Access Delegation by providing a **publish/subscribe (PUB/SUB) notification mechanism**. While Access Delegation enables Customs to pull data on demand, subscriptions ensure that Customs is **proactively informed** when relevant data changes occur. This allows Customs to react in a timely manner without continuously polling the Shipper’s ONE Record server.

In this model, the **Forwarder acts as the orchestrator** of the process. The Forwarder ensures that Customs is correctly registered as a subscriber to the relevant logistics objects (typically `Piece` objects) hosted on the Shipper’s ONE Record server. This reflects the Forwarder’s operational role in coordinating regulatory compliance while avoiding duplication of data ownership.

Once the subscription is accepted, the Shipper publishes notifications for the agreed object or event changes. These notifications are triggers, not a substitute for retrieving the authorized authoritative resources. On receipt, Customs performs GET requests for the Piece and linked objects as needed.

This separation of **notification (push)** and **data retrieval (pull)** improves scalability, avoids redundant data transmission, and lets Customs retrieve the current authorized data state when processing a notification.

---

##### Process Overview

| # | Actor | Action/Object | Technical detail (API focus) |
|---|-------|---------------|------------------------------|
| 1 | Forwarder | Coordinates Customs subscription | Arrange a direct Customs subscription or an authorized third-party request supported by the publisher. |
| 2 | Customs or authorized requestor | Submit subscription | `POST /subscriptions` on the Shipper server, identifying topic, subscriber and event types. |
| 3 | Shipper | Creates SubscriptionRequest | `201 Created` returns the ActionRequest URI. Monitor acceptance; creation alone does not establish an active subscription. |
| 4 | Shipper | Publishes notifications | Send `POST /notifications` to the subscriber endpoint after acceptance, according to the agreed event types. |
| 5 | Customs | Pulls required data | Customs retrieves the required data via `GET /logistics-objects/{id}` for the `Piece` and linked logistics objects as needed. |

---

##### Example: Forwarder subscribes Customs on a Shipper `Piece`

The example registers Customs as subscriber to a Shipper Piece. It can be submitted by Customs directly or by the Forwarder where third-party subscriptions are supported and authorized. The publisher validates the recipient. A subscription does not grant data access; combine it with the appropriate permission decision. The [API 2.2.0 third-party subscription rules](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/subscriptions/#subscriptions-with-3rd-parties) permit this pattern, but a publisher may refuse third-party registration. `hasSubscriber` identifies the receiving Organization; its server information determines the notification endpoint. Compact IRIs such as `api:LOGISTICS_OBJECT_IDENTIFIER` in `@id` expand through the declared `api` prefix; they are valid JSON-LD.

```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#"
  },
  "@type": "api:Subscription",
  "api:hasContentType": "application/ld+json",
  "api:hasSubscriber": {
    "@id": "https://customs.example/logistics-objects/organization-customs"
  },
  "api:hasTopicType": {
    "@id": "api:LOGISTICS_OBJECT_IDENTIFIER"
  },
  "api:includeSubscriptionEventType": [
    {
      "@id": "api:LOGISTICS_OBJECT_UPDATED"
    },
    {
      "@id": "api:LOGISTICS_OBJECT_CREATED"
    },
    {
      "@id": "api:LOGISTICS_EVENT_RECEIVED"
    }
  ],
  "api:hasTopic": {
    "@type": "http://www.w3.org/2001/XMLSchema#anyURI",
    "@value": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "api:notifyRequestStatusChange": true,
  "api:sendLogisticsObjectBody": false
}
```


#### Access Delegation

Access Delegation allows Customs to retrieve authorized data directly from the Shipper server. The Forwarder is the requestor in this scenario; the Shipper, as holder, decides whether to grant the permissions. The party receiving access is the delegate. The Forwarder cannot unilaterally grant rights to objects it does not control.

Access Delegation is shown here as an example because it represents the **central process step** enabling Customs to retrieve PLACI-relevant data directly from the authoritative source. The same mechanism is **not limited to this use case** and can be applied to other processes and actors wherever controlled, pull-based access to ONE Record logistics objects is required (e.g. security screening, ground handling, regulatory reporting, or partner data sharing).

This model reflects common eCommerce and PLACI setups where the PLACI-relevant data is hosted in the pieceLO by the Shipper, but operational responsibility and coordination with Customs sits with the Forwarder.


##### Process Overview

| # | Actor | Action/Object | Technical Detail (API Focus) |
|---|----------------------|------------------------------|--------------------------------------------------------------|
| 1 | Forwarder (requestor) | POST /access-delegations on Shipper server | Submit an AccessDelegation identifying Customs, the relevant objects and requested permissions. |
| 2 | Shipper (holder) | 201 Created | Return the AccessDelegationRequest URI, normally initially pending. Evaluate the request and expose its status; creation is not authorization. |
| 3 | Customs (delegate) | GET the authorized objects | After acceptance, retrieve the Piece and each linked resource within the granted scope. |


##### Key Characteristics

The access delegation is **initiated by the Forwarder**, who requests access on behalf of the overall transport and compliance process. While the Forwarder coordinates the interaction with Customs, it does not host the data itself and therefore does not act as the authoritative data source.

The **authoritative source for the parcel data remains the Shipper**. Customs retrieves those objects from the Shipper, transport objects from their respective holders, and Check results from the assessment provider. A notification triggers retrieval; it does not guarantee that data has remained unchanged since notification.

The read-access example grants only `GET_LOGISTICS_OBJECT` for the referenced resources. It does not automatically cover all linked Items, Products or party data. Request the required scope explicitly.

For the Check backlink workflow described below, Customs also needs `PATCH_LOGISTICS_OBJECT` on the assessed Piece. Read access is not sufficient. Separately, Customs grants authorized consumers read access to its Check and CheckTotalResult. A notification alone proves none of these permissions.

Controlled data retrieval can reduce repeated data copies while preserving the responsibilities of the statutory PLACI filing process.

---

##### Example: Access Delegation Request  

The following JSON example requests read access for Customs to a specific Shipper object. The Forwarder submits the request to the Shipper server; Customs can retrieve the object only after the holder accepts the request and applies the permission.

```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#",
    "cargo": "https://onerecord.iata.org/ns/cargo#"
  },
  "@type": "api:AccessDelegation",
  "api:hasDescription": "Require read access for pre-loading assessment",
  "api:hasPermission": [
    {
      "@id": "api:GET_LOGISTICS_OBJECT"
    }
  ],
  "api:isRequestedFor": [
    {
      "@id": "https://customs.example/logistics-objects/organization-customs"
    }
  ],
  "api:notifyRequestStatusChange": true,
  "api:hasLogisticsObject": [
    {
      "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
    }
  ]
}
```



##### Example: Authorization for the Check backlink

Submit the following additional request to `POST https://shipper.example/access-delegations`. It requests permission to read and submit a Change on this Piece only. It does not grant access until accepted by the Shipper, does not transfer ownership and does not authorize Customs to accept its own Change. Linked Items, Products, Organizations and results need separate read scope. An event publisher additionally needs `POST_LOGISTICS_EVENT`; reading event history requires `GET_LOGISTICS_EVENT` where access control is enforced.

```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#"
  },
  "@type": "api:AccessDelegation",
  "api:hasDescription": "Request read access and permission to submit Check backlink changes for the assessed Piece",
  "api:hasPermission": [
    {
      "@id": "https://onerecord.iata.org/ns/api#GET_LOGISTICS_OBJECT"
    },
    {
      "@id": "https://onerecord.iata.org/ns/api#PATCH_LOGISTICS_OBJECT"
    }
  ],
  "api:isRequestedFor": [
    {
      "@id": "https://customs.example/logistics-objects/organization-customs"
    }
  ],
  "api:notifyRequestStatusChange": true,
  "api:hasLogisticsObject": [
    {
      "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
    }
  ]
}
```

### Carrier's process and data

In this good practice, the carrier is responsible for the core air transport and – in our scenario – also executes the import-side handling up to and including the completion of the customs presentation process.

The carrier’s ONE Record responsibilities in this context are:

- providing the air `TransportMovement` (flight segment),
- providing the corresponding `Loading` activity (linking `ULDs` and `flight`),
- providing the corresponding `LogisticsEvents` for apron transports and import handling warehouse arrival
- consuming and acting on customs-related `Checks` (PLACI and customs presentation).


**TransportMovement**

The `TransportMovement` logistics object represents the execution of the air leg. It is provided by the carrier and connects the operating aircraft, the departure and arrival locations, and the loading activities that belong to this leg.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://carrier.example/logistics-objects/LH797-2025-10-06",
  "@type": "TransportMovement",
  "transportIdentifier": "LH797",
  "departureLocation": {
    "@id": "https://carrier.example/logistics-objects/HKG"
  },
  "arrivalLocation": {
    "@id": "https://carrier.example/logistics-objects/FRA"
  },
  "loadingActions": [
    {
      "@id": "https://carrier.example/logistics-objects/loading-LH797-2025-10-06"
    }
  ],
  "operatingTransportMeans": {
    "@id": "https://carrier.example/logistics-objects/D-AIHF"
  }
}
```

Key aspects:

- departureLocation and arrivalLocation reference the airports (as Location LOs).
- operatingTransportMeans references the aircraft (e.g. registration).
- loadingActions links to one or more Loading activities that describe which ULDs (and thus which pieces) are actually loaded on this flight.

**Loading activity**

This scenario assumes that the responsible handling agent does not yet operate its own ONE Record server. Under an agreed responsibility model, the Carrier publishes the Loading activity on its own endpoint. The URI identifies the actual holder; it is not placed under a fictitious GHA domain.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://carrier.example/logistics-objects/loading-LH797-2025-10-06",
  "@type": "Loading",
  "loadedUnits": [
    {
      "@id": "https://carrier.example/logistics-objects/AKE-4711"
    }
  ],
  "servedActivity": {
    "@id": "https://carrier.example/logistics-objects/LH797-2025-10-06"
  },
  "loadingType": {
    "@id": "https://onerecord.iata.org/ns/cargo#LOADING"
  }
}
```
Key aspects:

- `loadedUnits` references the ULDs, while `loadedPieces` can identify directly loaded Pieces. Maintain the actual containment links to determine which parcels are involved.
- `servedActivity` links the Loading activity to the flight's TransportMovement.
- `loadingType` is an object reference to the appropriate LoadingType individual, here `cargo:LOADING`.

In a more advanced setup, the GHA itself would expose these `loadings` via its own ONE Record endpoint; in this good practice, the carrier hosts them to reflect today’s operational reality.


#### Interaction with customs presentation status

During the process step customs presentation check, the carrier needs to know whether a physical customs presentation is required for a given piece or whether the piece can proceed directly to delivery.

This is achieved by:

1. Consuming customs `Check` logistics objects  
   Customs creates Check and CheckTotalResult objects for a specific purpose. Separate assessments distinguish the PLACI outcome, inspection requirement and subsequent inspection result; each Check links the Piece actually assessed.

2. Receiving updates via PUB/SUB or pull
   The carrier can obtain the latest customs status in two ways:
   - by subscribing to updates on the `piece` or on the relevant `check` (recommended for real-time updates), and/or  
   - by actively pulling the most recent customs-related `Check` at the relevant process step.  
   
   Both mechanisms may be combined for higher robustness and to support different system landscapes.

3. Acting on the result  
   - If no inspection is required, the Carrier continues the normal delivery process only after all applicable customs, security and operational release conditions are satisfied.
   - If inspection is required, the Carrier coordinates physical presentation, using local TransportMovement and handling information where needed.
   - Customs records the subsequent outcome in a new Check/result pair. The Carrier retrieves the applicable decision and either continues delivery after release or coordinates the prescribed next action with the responsible parties.
   - An unavailable Check or a missing result is not evidence that the Piece may be released.

The combination of
- piece-level logistics objects,  
- physical handling links (`Piece` → ULD → `Loading` → `TransportMovement`), and  
- customs `CheckLOs`

creates a consistent, piece-centric digital twin of the shipment. This enables all actors—carrier, forwarder, customs, and consignee—to interpret the regulatory and physical status of each piece accurately and reliably throughout the process.


## Customs process and data

### Pub/Sub (Publish & Subscribe) for Customs

In a ONE Record architecture, Customs typically consumes data by pulling it from the data owner’s endpoint, while notifications (PUB/SUB) are used to learn when relevant data is available or has changed.  
For this scenario, the Forwarder coordinates the subscription and authorization arrangements so that Customs can receive updates about the relevant Shipper Pieces. Customs can subscribe directly; requests on its behalf depend on publisher support and authorization.

This reflects the Forwarder's coordination role while retaining the Shipper as holder of parcel data. A Cargo Community System (CCS) may provide the technical integration under the agreed responsibility model; it does not change the required data-holder permission decisions.

#### Recommended subscription topics

Customs data screening is commonly performed at piece level. Therefore the recommended subscription topic is the Shipper’s `Piece` URI(s). Alternatively or additionally, customs could subscribe on `Shipment` or `Waybill` URIs.

Typical event types to include:

- `api:LOGISTICS_OBJECT_CREATED`

Indicates that a new logistics object (e.g. Shipment, Piece, Waybill) has been created and is now available in the publisher’s ONE Record server.

- `api:LOGISTICS_OBJECT_UPDATED`

Indicates that an existing logistics object has been modified.

- Optional: `api:LOGISTICS_EVENT_RECEIVED` (if the process relies heavily on events)

Indicates that a logistics event related to an object has been received or recorded (e.g. FOH, RCS).

### Pre-Loading Data Elements (7 + 1)

PLACI supports aviation security risk assessment before loading. Several jurisdictions operate pre-loading advance-information programs. This good practice explains supporting data sharing through ONE Record, not replacement of statutory filings or authority messages.

The commonly used “7 + 1” structure comprises consignor name, consignor address, consignee name, consignee address, number of packages, gross weight and goods description, plus the relevant air waybill identifier. The “+1” is not the flight information. See the [WCO explanation of the PLACI data elements](https://mag.wcoomd.org/magazine/wco-news-84/pre-loading-advance-cargo-information-latest-status-update/).

The applicable jurisdiction and filing type determine the required level of detail, identifiers, timing and aggregation. In the EU context, the [ICS2 operational guidance for air cargo](https://www.bmf.gv.at/dam/jcr%3Ab6c1c452-b3c9-4d22-8085-d0b374df1f58/ICS2-Operational%20guidance%20for%20air%20cargo%20general%20%282024-02-29%29-v1.21.pdf) describes the pre-loading minimum dataset and filing process.

ONE Record can make richer data available earlier, but the receiving authority's prescribed process remains authoritative. Piece-level visibility must not discard house- or consignment-level information required for a filing.

**Data pull**

The table below retains the operational mapping of data needed for screening and transport context. It is not a complete legal filing specification. Country of production/origin, dispatch country and destination country are distinct concepts; origin of goods must not be inferred solely from the shipper's address.

Customs operates at `piece` level in this scenario, which aligns with the operational reality and the design principles of ONE Record.

Upon receiving a notification that new or updated data is available, customs pulls the relevant Logistics Objects and extracts the following fields:


| # | Data field | ONE Record mapping | Example | Implementation note |
|---|---|---|---|---|
| 1 | Consignor name | `Piece.involvedParties` → `Party.partyDetails` → `Organization.name`, role SHP | Example Seller GmbH | Use the actual consignor for the applicable filing. |
| 2 | Consignor address | Same Party → Organization location → Location.address | Hamburg, DE | Retrieve the linked address fields and authorize access. |
| 3 | Consignee name | `Piece.involvedParties` → `Party.partyDetails` → `Organization.name`, role CNE | Example Buyer GmbH | Do not infer identity from a free-text label alone. |
| 4 | Consignee address | Same Party → Organization location → Location.address | Berlin, DE | Preserve the complete address required by the filing. |
| 5 | Number of packages | Relevant Shipment/Piece hierarchy | 1 parcel in this example | Determine the declared aggregation level; a Piece does not always equal one declared package. |
| 6 | Gross weight | `Piece.grossWeight` or applicable consignment total | 0.80 KGM | Do not add a box weight to the weights of its contents. |
| 7 | Goods description | `Piece.goodsDescription` and `containedItems` → `Item.ofProduct` → `Product.description` | Alarm clocks | Use a clear description; resolve inconsistent descriptions. |
| +1 | Air waybill identifier | `Piece.ofShipment` → `Shipment.waybill` → Waybill prefix, number and type | 020-12345675 | Preserve HAWB/MAWB distinctions and applicable references. |
| Context | Transport leg | Physical containment → Loading.servedActivity → TransportMovement | LH797, HKG–FRA | Select the applicable leg and distinguish planned from actual information. |
| Context | Production / destination country | `Item.productionCountry`, `Item.targetCountry` and relevant routing/party data | KR / ES | These supplement the dataset and are not substitutes for the defined 7+1 fields. |


#### Assessment purpose and controlled result conventions

Cargo 3.2 provides `Check.usedTemplate`, `CheckTemplate.templatePurpose` and `CheckTotalResult.passed`. These are used here instead of inferring purpose from a Check URI or interpreting arbitrary prose. Publish each of the following templates separately on the Customs endpoint before linking it; the graph is a compact illustration, not a batch POST format.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#"
  },
  "@graph": [
    {
      "@id": "https://customs.example/logistics-objects/placi-template-v1",
      "@type": "CheckTemplate",
      "name": "Pre-loading assessment",
      "templatePurpose": "PLACI",
      "version": "1.0"
    },
    {
      "@id": "https://customs.example/logistics-objects/inspection-requirement-template-v1",
      "@type": "CheckTemplate",
      "name": "Customs inspection requirement",
      "templatePurpose": "INSPECTION_REQUIREMENT",
      "version": "1.0"
    },
    {
      "@id": "https://customs.example/logistics-objects/inspection-outcome-template-v1",
      "@type": "CheckTemplate",
      "name": "Customs inspection outcome",
      "templatePurpose": "INSPECTION_OUTCOME",
      "version": "1.0"
    }
  ]
}
```

The following exact, case-sensitive strings form a local implementation profile, not new IATA enumerations or official authority messages. `usedTemplate` identifies the purpose and template version. `checkRemark` retains the exact profile string; it must not contain additional prose. Unknown strings or templates require clarification, not a release decision. A deployment needing interoperable categorical statuses beyond this local profile must agree a structured extension; this guide does not invent a Cargo status property.

| Template purpose | Allowed `checkRemark` values | `passed` convention |
|---|---|---|
| PLACI | `PLACI: OK_TO_LOAD`, `PLACI: REQUEST_FOR_INFORMATION`, `PLACI: DO_NOT_LOAD` | `true` only for OK_TO_LOAD; `false` for DO_NOT_LOAD; omit while a referral remains unresolved. |
| INSPECTION_REQUIREMENT | `INSPECTION_REQUIREMENT: PRESENTATION_REQUIRED`, `INSPECTION_REQUIREMENT: NO_PRESENTATION_REQUIRED` | Omit: a requirement is not a pass/fail assessment. |
| INSPECTION_OUTCOME | `INSPECTION_OUTCOME: RELEASED`, `INSPECTION_OUTCOME: NOT_RELEASED` | `true` for RELEASED; `false` for NOT_RELEASED, scoped to this inspection only. |

`passed` does not replace the categorical result, resolve a pending referral or establish overall customs release. Preserve the authoritative authority message and legal process independently.

**CheckLO for PLACI**

Pre-loading screening produces an assessment and an outcome. This good practice represents them with Check and CheckTotalResult objects. Customs, or the authorized assessment provider, hosts the authoritative result.

`Check.checkedObject` references the assessed Piece, `checkTotalResult` references the result, and `CheckTotalResult.resultOfCheck` links back to the Check. `checker` references an Actor URI, not a bare domain string. The examples below show the resulting separately published resources.

Example `Check` LO (PLACI):

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "actionEndTime": {
      "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
    }
  },
  "@id": "https://customs.example/logistics-objects/PLACI-2399393-check",
  "@type": "Check",
  "checkedObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "checkTotalResult": {
    "@id": "https://customs.example/logistics-objects/PLACI-2399393-result"
  },
  "checker": {
    "@id": "https://customs.example/logistics-objects/customs-actor"
  },
  "actionEndTime": "2025-10-06T08:30:00Z",
  "usedTemplate": {
    "@id": "https://customs.example/logistics-objects/placi-template-v1"
  }
}
```

The corresponding CheckTotalResult carries the outcome. The controlled remark below carries the profile outcome, while the Check identifies the purpose through `usedTemplate`. This is not an IATA code-list extension or an official authority message:

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://customs.example/logistics-objects/PLACI-2399393-result",
  "@type": "CheckTotalResult",
  "resultOfCheck": {
    "@id": "https://customs.example/logistics-objects/PLACI-2399393-check"
  },
  "checkRemark": "PLACI: OK_TO_LOAD",
  "passed": true
}
```
Illustrative PLACI outcome labels used in this scenario are:

- `OK_TO_LOAD`
- `REQUEST_FOR_INFORMATION`
- `DO_NOT_LOAD`

These are agreed scenario labels, not a universal or exhaustive authority status catalogue. Participants must map the actual authority outcomes, including other referral types where applicable, without losing their meaning.

Recommended rules for this good practice:
- Create one Check and a corresponding CheckTotalResult for each completed assessment and purpose. This is the scenario's modeling convention, not a universal cardinality rule for every ONE Record use case.
- If assessment is repeated, create a new pair and retain the earlier pair for traceability.
- Record the assessment time and retain the assessed revision or snapshot reference in the assessment system. A change to underlying data may require reassessment under the applicable business rules.
- Consumers identify the applicable result by purpose, issuer and assessment time. Do not mix PLACI outcomes with inspection requirements or select an unrelated Check merely because its timestamp is later.
- Missing or inconsistent data requires clarification through the responsible process. A failed data retrieval or an absent Check must not be interpreted as an affirmative screening outcome.

#### Applicability, reassessment and supersession

Consumers must determine applicability for the tuple `(checkedObject, assessment purpose/template version, issuing organization)`, not for all Checks on a Piece together. Resolve `checker` through `Actor.associatedOrganization` to its issuing Organization and verify it against the authorized authority for that purpose. `actionEndTime` is the assessment time, not the notification receipt time.

For this implementation profile, the assessment provider maintains an authoritative assessment register with: Check URI, result URI, assessed object URI and revision, template URI/version, issuing Organization URI, effective time, withdrawal state and any explicitly superseded Check URI. These are register fields, not invented Cargo properties. Provide the register through an agreed authenticated integration or retain it in the assessment system; where a consumer cannot obtain the necessary applicability information, automated release must stop for clarification. No standard supersession property is asserted by these examples.

- A later Check supersedes an earlier Check only when the register explicitly says so within the same object, purpose and authorized issuer scope. An inspection requirement does not supersede a PLACI outcome; an inspection outcome does not erase the requirement history.
- Bind each assessment to the revision or snapshot of the data actually reviewed. If relevant content changes, require reassessment or an explicit authority decision that the existing outcome remains applicable. The backlink-only revision increment is not itself a change to the assessed goods data.
- Resolve ties, competing authorities, withdrawals and incomplete referrals through the responsible authority. Do not select by timestamp alone or treat missing data as permission to proceed.
- Preserve older Check/result pairs and the register history. This profile does not use deletion of old links as a substitute for supersession evidence.

**CheckLO for customs inspection status**

Customs inspection information follows the same Check/result pattern. Use separate purposes for the inspection requirement and the outcome after inspection. These examples show alternative assessments rather than a mandatory sequence for every Piece; “no presentation required” is not itself an import-release decision.

The check for the **inspection requirement** (no presentation required in this example):
```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "actionEndTime": {
      "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
    }
  },
  "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399394-check",
  "@type": "Check",
  "checkedObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "checkTotalResult": {
    "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399394-result"
  },
  "checker": {
    "@id": "https://customs.example/logistics-objects/customs-actor"
  },
  "actionEndTime": "2025-10-06T09:00:00Z",
  "usedTemplate": {
    "@id": "https://customs.example/logistics-objects/inspection-requirement-template-v1"
  }
}
```

The corresponding CheckTotalResult records the outcome of this assessment.  

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399394-result",
  "@type": "CheckTotalResult",
  "resultOfCheck": {
    "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399394-check"
  },
  "checkRemark": "INSPECTION_REQUIREMENT: NO_PRESENTATION_REQUIRED"
}
```
The check for the **result of the presentation** status:
```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "actionEndTime": {
      "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
    }
  },
  "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399395-check",
  "@type": "Check",
  "checkedObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "checkTotalResult": {
    "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399395-result"
  },
  "checker": {
    "@id": "https://customs.example/logistics-objects/customs-actor"
  },
  "actionEndTime": "2025-10-06T12:00:00Z",
  "usedTemplate": {
    "@id": "https://customs.example/logistics-objects/inspection-outcome-template-v1"
  }
}
```

The corresponding CheckTotalResult records the outcome of this assessment.  

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#",
    "numericalValue": {
      "@type": "http://www.w3.org/2001/XMLSchema#double"
    }
  },
  "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399395-result",
  "@type": "CheckTotalResult",
  "resultOfCheck": {
    "@id": "https://customs.example/logistics-objects/Customs-Presentation-2399395-check"
  },
  "checkRemark": "INSPECTION_OUTCOME: RELEASED",
  "passed": true
}
```

### Linking the Check back to the assessed Piece

Create the Check and result on the assessment provider's endpoint, grant the intended consumers read access, then submit an authorized Change adding the Check URI to the assessed Piece's `checks` property. The PATCH target, `hasLogisticsObject` and operation subject must identify the same Piece. The operation value is the Check URI, not the result URI.

Fetch the Piece's current revision immediately before PATCH using GET or HEAD on its current URI, without a historical `at` query. Read `Revision` / `Latest-Revision` (or the corresponding API properties), and re-read if they do not identify the same current state. The example revision 1 is illustrative and must be replaced by the holder's current value; never increment or guess it locally. Under the [API 2.2.0 Change format](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-objects/#change-a-logistics-object), the object-property operation uses the referenced class URI, here `cargo:Check`, as `hasDatatype`.

`PATCH https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y`

`Content-Type: application/ld+json; version=2.2.0` and `Accept: application/ld+json; version=2.2.0`
```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "api:hasDatatype": {
      "@type": "xsd:anyURI"
    },
    "api:p": {
      "@type": "xsd:anyURI"
    },
    "api:hasRevision": {
      "@type": "xsd:positiveInteger"
    }
  },
  "@type": "api:Change",
  "api:hasLogisticsObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "api:hasRevision": 1,
  "api:notifyRequestStatusChange": true,
  "api:hasOperation": [
    {
      "@type": "api:Operation",
      "api:op": {
        "@id": "api:ADD"
      },
      "api:s": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y",
      "api:p": "https://onerecord.iata.org/ns/cargo#checks",
      "api:o": [
        {
          "@type": "api:OperationObject",
          "api:hasDatatype": "https://onerecord.iata.org/ns/cargo#Check",
          "api:hasValue": "https://customs.example/logistics-objects/PLACI-2399393-check"
        }
      ]
    }
  ]
}
```

Retain the returned ChangeRequest URI and monitor its outcome. HTTP 201 confirms creation of a request, not execution of the change. Retrieve the Piece after completion to confirm that the backlink was applied. On authorization failure, check the authenticated organization and PATCH permission; on a revision conflict, retrieve and re-evaluate the current object before retrying. Avoid duplicating Checks or links when requests or notifications are retried.
## API exchange examples and execution checks

These are illustrative exchanges, not recorded server responses. Use the actual authenticated identity and `Authorization` header required by the participating server. All URIs under `.example` must be replaced with resources actually published and returned by their holders. Request API 2.2.0 explicitly. Referenced linked objects must already exist and be accessible; publishing a reference does not create its target.

### Create and retrieve a Logistics Object

Publish independent Logistics Objects separately with `POST /logistics-objects`; omit a new object's `@id` unless the server explicitly supports a client-supplied identifier. This minimal Piece demonstrates the exchange; the earlier Product/Item/Piece examples provide the richer data model. See [Logistics Object creation](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-objects/#create-a-logistics-object).

```http
POST /logistics-objects HTTP/1.1
Host: shipper.example
Content-Type: application/ld+json; version=2.2.0
Accept: application/ld+json; version=2.2.0
```

```json
{
  "@context": {
    "cargo": "https://onerecord.iata.org/ns/cargo#"
  },
  "@type": "cargo:Piece",
  "cargo:goodsDescription": "Alarm clocks"
}
```

```http
HTTP/1.1 201 Created
Location: https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y
Type: https://onerecord.iata.org/ns/cargo#Piece
```

The Location above is illustrative. Store the server's actual returned URI and use it in all subsequent references. GET that URI with the same Accept header; verify the `@id`, type, published values and revision. Create result/template objects and their required links in the same manner. If a pair cannot be published with both directions immediately, add the missing reference through an authorized Change after both objects exist; do not assume inverse links are generated automatically.

### Access-delegation and subscription lifecycle

POST an AccessDelegation body from the earlier examples to the Shipper's `/access-delegations` endpoint with the JSON-LD headers above. A representative creation response is:

```http
HTTP/1.1 201 Created
Location: https://shipper.example/action-requests/customs-piece-access
Type: https://onerecord.iata.org/ns/api#AccessDelegationRequest
```

GET that Location to inspect `hasRequestStatus`; the holder, not the external requestor, decides acceptance. The [ActionRequest lifecycle](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/action-requests/) uses `REQUEST_PENDING`, `REQUEST_ACCEPTED`, `REQUEST_REJECTED`, `REQUEST_FAILED` and `REQUEST_REVOKED`. Acceptance can still be followed by execution failure. Verify effective permission with the intended operation as the delegate, not as the Forwarder. For subscriptions, POST the earlier Subscription body to `/subscriptions`, retain the returned SubscriptionRequest Location, and confirm acceptance before relying on update notifications. Do not expose a holder's internal ActionRequest approval endpoint to external stakeholders.

### Receive a backlink-update notification

After the backlink change is applied, the Shipper posts a [Notification](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/notifications/) to the subscriber's `/notifications` endpoint. The illustrative `isTriggeredBy` identifies the accepted subscription request; retain actual request URIs from earlier responses.

```http
POST /notifications HTTP/1.1
Host: customs.example
Content-Type: application/ld+json; version=2.2.0
Accept: application/ld+json; version=2.2.0
```

```json
{
  "@context": {
    "api": "https://onerecord.iata.org/ns/api#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "api:hasChangedProperty": {
      "@type": "xsd:anyURI"
    },
    "api:hasLogisticsObjectType": {
      "@type": "xsd:anyURI"
    }
  },
  "@type": "api:Notification",
  "api:hasEventType": {
    "@id": "https://onerecord.iata.org/ns/api#LOGISTICS_OBJECT_UPDATED"
  },
  "api:hasLogisticsObject": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "api:hasLogisticsObjectType": "https://onerecord.iata.org/ns/cargo#Piece",
  "api:hasChangedProperty": [
    "https://onerecord.iata.org/ns/cargo#checks"
  ],
  "api:isTriggeredBy": {
    "@id": "https://shipper.example/action-requests/customs-piece-subscription"
  }
}
```

```http
HTTP/1.1 204 No Content
```

Then GET the Piece and follow its `checks` references to the authorized assessment endpoint. A 204 acknowledges receipt, not a customs decision or completed downstream processing. Authenticate the sender and deduplicate retries. For a specific-URI subscription the subscriber must know that URI first; an initial `LOGISTICS_OBJECT_AVAILABLE` announcement or another agreed discovery step can provide it. A subscription to an existing Piece is not a mechanism to discover unrelated newly created Pieces.

### Publish an actual handling event

An authorized handling agent posts an [RCS LogisticsEvent](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-events/#create-a-logistics-event) to the assessed Piece's event endpoint; it does not PATCH a generic status property. The recording Organization must represent the authenticated publisher or its authorized principal.

```http
POST /logistics-objects/parcel-HWMMEVJMXX3Y/logistics-events HTTP/1.1
Host: shipper.example
Content-Type: application/ld+json; version=2.2.0
Accept: application/ld+json; version=2.2.0
```

```json
{
  "@context": {
    "cargo": "https://onerecord.iata.org/ns/cargo#",
    "cargo:eventDate": {
      "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
    },
    "cargo:creationDate": {
      "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
    }
  },
  "@type": "cargo:LogisticsEvent",
  "cargo:creationDate": "2025-10-06T09:10:00Z",
  "cargo:eventDate": "2025-10-06T09:05:00Z",
  "cargo:eventCode": {
    "@id": "https://onerecord.iata.org/ns/code-lists/StatusCode#RCS"
  },
  "cargo:eventName": "Consignment received from shipper",
  "cargo:eventTimeType": {
    "@id": "https://onerecord.iata.org/ns/cargo#ACTUAL"
  },
  "cargo:eventFor": {
    "@id": "https://shipper.example/logistics-objects/parcel-HWMMEVJMXX3Y"
  },
  "cargo:recordingOrganization": {
    "@id": "https://handling.example/logistics-objects/organization-cha"
  }
}
```

A successful response is `201 Created` with the event URI in Location and Type `https://onerecord.iata.org/ns/cargo#LogisticsEvent`. Retain that URI. Notifications for event receipt use `LOGISTICS_EVENT_RECEIVED`; event publication and a Logistics Object update are distinct operations.

### Represent the ULD and its contents

Loading.loadedUnits identifies the ULD. Its build-up is represented by UnitComposition and Composing, rather than placing a `containedPieces` property on ULD. The graph below shows separately hosted objects and the corresponding reverse links; publish and update them through their actual holders. An identifier in a URI is illustrative; it does not replace the physical ULD identifier or a published code definition.

```json
{
  "@context": {
    "@vocab": "https://onerecord.iata.org/ns/cargo#"
  },
  "@graph": [
    {
      "@id": "https://carrier.example/logistics-objects/AKE-4711",
      "@type": "ULD",
      "uldSerialNumber": "4711",
      "otherIdentifiers": [
        {
          "@type": "OtherIdentifier",
          "otherIdentifierType": "ULD identification",
          "textualValue": "AKE4711LH"
        }
      ],
      "inUnitComposition": {
        "@id": "https://forwarder.example/logistics-objects/unit-composition-4711"
      }
    },
    {
      "@id": "https://forwarder.example/logistics-objects/unit-composition-4711",
      "@type": "UnitComposition",
      "loadingUnit": {
        "@id": "https://carrier.example/logistics-objects/AKE-4711"
      },
      "compositionActions": [
        {
          "@id": "https://forwarder.example/logistics-objects/composing-4711-build"
        }
      ]
    },
    {
      "@id": "https://forwarder.example/logistics-objects/composing-4711-build",
      "@type": "Composing",
      "servedActivity": {
        "@id": "https://forwarder.example/logistics-objects/unit-composition-4711"
      },
      "compositionType": {
        "@id": "https://onerecord.iata.org/ns/cargo#COMPOSITION"
      },
      "composedPieces": [
        {
          "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN44"
        },
        {
          "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN45"
        }
      ]
    },
    {
      "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN44",
      "@type": "Piece",
      "involvedInActions": [
        {
          "@id": "https://forwarder.example/logistics-objects/composing-4711-build"
        }
      ]
    },
    {
      "@id": "https://forwarder.example/logistics-objects/piece-box-MXJJFNWN45",
      "@type": "Piece",
      "involvedInActions": [
        {
          "@id": "https://forwarder.example/logistics-objects/composing-4711-build"
        }
      ]
    }
  ]
}
```

The two Piece nodes are partial views of the earlier boxes, not replacement payloads that discard their existing contents. Validate both directions after applying each link: Shipment.pieces / Piece.ofShipment, Product.describedObjects / Item.ofProduct, Piece.containedItems / Item.inPiece, Piece.containedPieces / Piece.inPiece, Check.checkedObject / assessed-object.checks, and Check.checkTotalResult / CheckTotalResult.resultOfCheck. UnitComposition and Composing link the boxes to the ULD used in the carrier's Loading action. Include event times and subsequent decompositions when reconstructing historical physical containment.

### Handle failures without masking them

| Stage | Observable outcome | Required handling |
|---|---|---|
| Authentication / authorization | HTTP 401 / 403 | Correct token or identity / obtain permission from the holder. A syntactically valid payload does not override access control. |
| Payload / media type | HTTP 400 / 415 | Inspect returned Error details, context and negotiated version. |
| Change submission | HTTP 201 and a ChangeRequest Location | Request created, not proof of application; follow that Location. |
| Holder decision | `REQUEST_REJECTED` | Inspect reason; do not treat as success or resubmit without resolving it. |
| Execution after acceptance | `REQUEST_FAILED`, possibly with revision-conflict detail such as code 409 | Fetch the current Piece, compare state, rebuild the Change and resubmit only if still needed. Do not assume every server reports conflicts as an immediate HTTP 409. |
| Verification | Piece GET shows the intended Check URI under `checks` | Confirm execution and avoid adding the same link twice. A failed GET leaves completion unverified. |

The profile requires idempotent retry handling, an audit trail and explicit completion checks. It does not claim that generic read access authorizes PATCH, that a notification confers access, or that API request acceptance establishes a statutory release.

## Further optimization potential

### Potential beyond the 7+1 data elements

ONE Record can make information beyond the minimum filing dataset available at higher quality and earlier in the process. Authorized consumers may retrieve additional relevant data for assessment, clarification and traceability. The 7+1 data elements remain a useful baseline for this discussion, but do not define every possible operational information need. Additional data sharing remains subject to purpose, access and quality controls.

Examples of additional data that may support enhanced risk assessment include:

- Extended shipper and consignee information  
  Such as links to historical shipments, planned shipments, organizational structure, dependencies, responsible contact persons, associated websites, or company certificates.

- Extended piece and item-level details  
  Including detailed product descriptions in linked `item` and `product` objects, batch numbers, production dates, enhanced identifiers, manufacturer details, per-item weights and dimensions, and external product references.

### Representation of PLACI status

This good practice uses Check and CheckTotalResult for assessment outcomes, rather than defining a new PLACI LogisticsEvent. Subscribe to the relevant Piece or Check updates to learn when an outcome is available, then retrieve the authoritative result. Physical milestones remain LogisticsEvents. This closes the baseline modeling choice without introducing a new standardized event code.

### Additional transparency for customs presentation results

For additional transparency after inspection, distinguish performed-and-released from performed-but-not-released in a separate inspection-outcome Check/result pair, with issuer, assessed Piece and time. In the controlled profile above, these are `INSPECTION_OUTCOME: RELEASED` and `INSPECTION_OUTCOME: NOT_RELEASED`. Existing interfaces using `PRESENTATION_PERFORMED_RELEASED` or `PRESENTATION_PERFORMED_NOT_RELEASED` must map those aliases explicitly to the profile values. None of these labels replaces an official authority decision or establishes a new IATA status code.

## Glossary
See the [ONE Record API glossary](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/glossary/) for API terminology. Key terms in this guide are Piece (physical handling unit), Item (goods inside a Piece), Product (product description), Shipment (contractual grouping), PLACI (Pre-Loading Advance Cargo Information), ULD (Unit Load Device) and CCS (Cargo Community System).

## References

- [ONE Record July 2025 release notes: Cargo 3.2.0 and API 2.2.0](https://iata-cargo.github.io/ONE-Record/2025-07/General/release-note/).
- [ONE Record Cargo Data Model concepts and ontology references](https://iata-cargo.github.io/ONE-Record/2025-07/Data-Model/concepts/).
- [ONE Record Cargo ontology](https://onerecord.iata.org/ns/cargo) and [code-list guidance](https://iata-cargo.github.io/ONE-Record/2025-07/Data-Model/code-lists/); use the release baseline identified above rather than assuming the latest namespace documentation is unchanged.
- [API: Logistics Objects and Change requests](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-objects/).
- [API: Logistics Events](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/logistics-events/).
- [API: Subscriptions](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/subscriptions/).
- [API: Notifications](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/notifications/).
- [API: Access Delegations](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/access-delegations/).
- [API: Action Requests](https://iata-cargo.github.io/ONE-Record/2025-07/API-Security/action-requests/).
- [Related Shipment Tracking Good Practice](https://github.com/digital-cargo/good-practice-shipment-tracking).
- [WCO: PLACI data elements and background](https://mag.wcoomd.org/magazine/wco-news-84/pre-loading-advance-cargo-information-latest-status-update/).
- [European Commission: ICS2 guidance](https://taxation-customs.ec.europa.eu/customs/customs-security/import-control-system-2_en).
  
## Acknowledgements

Special thanks to [Niclas Scheiber](https://github.com/NiclasScheiber) of CHAMP Cargosystems, Davide Alocci and colleagues at IATA for their contributions and technical exchange.

## Community

### Contribute

Contributions can be proposed through the [good-practice-eCommerce repository](https://github.com/digital-cargo/good-practice-eCommerce).

### Issues
Issues related to this good practice are tracked on GitHub

- [View open issues](https://github.com/digital-cargo/good-practice-eCommerce/issues)
- [Create a new issue](https://github.com/digital-cargo/good-practice-eCommerce/issues/new)

### Maintainers

Within the DTAC project we were able to do system tests between the multiple parties of this Good Practice. How ever there is no operational implementation in place. There are currently no maintainers. If you want to implement this, we would kindly ask you to take over ownership of this document.

### Contributors

The following contributors supported this good practice:

- [Philipp Billion](https://github.com/DrPhilippBillion) of Lufthansa Cargo, 
- [Oliver Ditz](https://github.com/oditz) of Fraunhofer IML,
- [Christopher Enriquez Urban](https://github.com/Chrisenur) of Fraunhofer IML, 
- [Milfat Mendoughe](https://github.com/Milfat-M) of CHI Cargo
- [Oliver Meschkov](https://github.com/Meschkov) of CHI Cargo
- [Matthias Hupka](https://github.com/Matthias-allivate) of Allivate, as well as
- [Torben Niese](https://github.com/toniese) of Allivate
