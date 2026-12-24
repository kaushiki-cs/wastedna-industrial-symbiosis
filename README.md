# WasteDNA --- Industrial Symbiosis & Material Transformation Engine

**Trace a second life for material.**

WasteDNA is a browser-based industrial symbiosis planner built for
**MongoDB Build Lab 2026**. It explores how byproducts such as rice husk
could become inputs for other industries through explainable checks and
bounded transformation chains.

## Live Demo

[Open the deployed WasteDNA
application](https://apps.mongodb-build-lab.com/apps/6237eb7d-de06-4895-ae27-76abdb38dd34/wastedna-industrial-symbiosis-material-transformation-engine/)

## Project Snapshot

  Item                                 Details
  ------------------------------------ --------------------------------------
  Project                              WasteDNA
  Event                                MongoDB Build Lab 2026
  Build score shown in Build Details   84
  Database                             MongoDB Atlas
  Collections                          `network`, `operations`, `scenarios`
  Frontend                             React
  Build tool                           Vite
  Hosting shown in Build Details       Vercel
  Delivery                             Static generated app

## The Problem

Industrial byproducts are not always unusable waste. Some may serve as
inputs for other industrial processes. Finding a suitable pathway can
involve material characteristics, process requirements, facility
capacity, yield, location, and evidence.

WasteDNA provides an interactive environment for exploring these
relationships.

## Features

-   **Forward discovery:** Explore potential pathways starting from an
    available byproduct.
-   **Reverse discovery:** Explore possible sources for a required
    material.
-   **Compatibility checks:** Compare material details against known
    process input requirements.
-   **Pathway diagnosis:** Surface incompatibilities and possible
    alternatives.
-   **Scenario analytics:** Explore illustrative estimates for input
    mass, usable output, losses, unmet demand, distance, and costs.
-   **Scenario snapshots:** Save planning scenarios for comparison.
-   **Temporary assumptions:** Explore planning changes without treating
    them as verified real-world outcomes.

## MongoDB Integration

The Build Details page records the following MongoDB capabilities and
search workflow:

-   MongoDB Atlas data and CRUD operations.
-   Hybrid search.
-   Geospatial queries.
-   MongoDB Search on Atlas combined with MongoDB Vector Search on
    Atlas.
-   Voyage AI embeddings.
-   Reciprocal Rank Fusion (RRF).
-   Voyage AI rerank-2.5.

The app stack lists the following operations: **List, Create, Update,
Search, and Geo Near**.

The Build Details feature cards mark MongoDB Atlas data & CRUD, Hybrid
Search, and Geospatial as used. Other feature cards shown
there---Aggregation, Embedded documents, Relationships, Time series,
Change streams, and TTL indexes---are marked not used. The same page
separately lists verified advanced features as Hybrid Search,
Geospatial, Documents, and Image Search. These labels are reproduced as
shown in the Build Details page rather than interpreted as claims about
additional database design patterns.

## Data Model

The observed MongoDB Atlas data model contains three collections:
`network`, `operations`, and `scenarios`.

> **Schema note:** The field inventory below is an observed schema
> derived from live documents. It is not an enforced MongoDB validator
> or a guarantee that every document contains every listed field.

### `network`

Represents network records for organizations, facilities, materials, and
process relationships.

Observed field groups include:

-   **Identity and classification:** `_id`, `key`, `recordType`, `name`,
    `orgKey`, `orgRole`, `facilityId`
-   **Material and process details:** `materialName`, `inputMaterial`,
    `outputMaterial`, `purpose`, `text`, `aliases`
-   **Capacity and economics:** `monthlyCapacityT`, `demandT`,
    `yieldMinPct`, `yieldMaxPct`, `costPerTonne`, `offerPerTonne`
-   **Compatibility and constraints:** `inMaxContaminationPct`,
    `inMaxMoisturePct`, `maxContaminationPct`, `maxMoisturePct`,
    `minPurityPct`, `prerequisites`, `requiredTests`,
    `excludedRestrictions`, `limitations`
-   **Location and evidence:** `location` (including GeoJSON `type` and
    `coordinates`), `locality`, `evidenceIds`, `evidenceStatus`
-   **Availability and record metadata:** `available`, `status`,
    `sample`, `revision`, `createdAt`, `updatedAt`

### `operations`

Stores operational records related to material passports, inventory,
requirements, and events.

Observed field groups include:

-   **Identity and relationships:** `_id`, `key`, `recordType`,
    `orgKey`, `passportKey`, `requirementKey`, `refKey`
-   **Material profile:** `materialName`, `category`, `form`,
    `compositionText`, `sourceIndustry`, `aliases`
-   **Quantity and inventory:** `quantityKg`, `remainingKg`,
    `reservedKg`, `availability`
-   **Material properties:** `purityPct`, `moisturePct`,
    `contaminationPct`, `restrictions`
-   **Evidence and processing:** `evidenceIds`, `evidenceStatus`,
    `testsDone`, `processingHistory`
-   **Events and controls:** `eventAt`, `eventKind`, `idempotencyKey`,
    `revision`, `status`
-   **Location and record metadata:** `location`, `sample`, `createdAt`,
    `updatedAt`, `text`

### `scenarios`

Stores scenario records and their planning assumptions and estimated
outcomes.

Observed fields include:

-   **Identity:** `_id`, `key`, `recordType`, `name`, `materialName`,
    `mode`
-   **Planning inputs:** `inputT`, `horizonMonths`, `distanceKm`,
    `assumptionItems`
-   **Estimated outcomes:** `outputT`, `lossT`, `unmetT`, `measured`
-   **Cost components:** `acquisitionInr`, `processingInr`,
    `transportInr`, `disposalInr`
-   **Traceability and metadata:** `pathwayIds`, `passportVersionIds`,
    `revision`, `createdAt`, `updatedAt`, `text`, `aliases`, `sample`

## Application Architecture & Hosting

The Build Details page identifies the generated frontend as **React**,
built with **Vite**, and delivered as a static generated app. It lists
**Vercel** as the hosting provider, with Vercel Blob for artifact
storage and Vercel Functions for runtime.

Persistent data is provided by MongoDB Atlas. The Build Details page
describes the scope as an app-specific database on a shared MongoDB
Atlas cluster.

## Example Workflow

A planner begins with a synthetic rice husk byproduct lot. WasteDNA
explores process relationships, checks compatibility with potential
facilities, presents possible material pathways, and helps compare
scenario estimates.

## Screenshots

### Main Dashboard
![WasteDNA Dashboard](wastedna-dashboard.png)

### Material Transformation Pathways
![Material Pathways](material-pathways.png)

### Registry & Geospatial Map
![Geospatial Registry](registry-geospatial.png)

### Match & Allocate
![Match and Allocate](match-and-allocate.png)

### Scenario Analytics
![Scenario Analytics](scenario-analytics.png)

## Data and Limitations

This is a planning and exploration prototype. The deployed demo uses
synthetic, non-hazardous demonstration records and illustrative
estimates.

-   The schema documented here is observed from live documents, not an
    enforced validator.
-   Yield, capacity, distance, and cost figures are not verified
    industrial measurements.
-   Process compatibility requires real-world testing and professional
    verification.
-   WasteDNA is not a safety, regulatory compliance, or engineering
    certification system.
-   The Build Details page notes that configured AI model usage is
    available to app AI features, but runtime use by this app is not
    verified. This README therefore does not claim verified runtime use
    of that model.

## Repository Contents

This GitHub repository is a **project showcase and documentation
repository**. It does not include the deployed application's source
code.

## Acknowledgements

Built as part of **MongoDB Build Lab 2026**.

------------------------------------------------------------------------

**WasteDNA --- Trace a second life for material.**
