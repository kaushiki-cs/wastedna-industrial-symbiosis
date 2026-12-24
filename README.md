# WasteDNA --- Industrial Symbiosis & Material Transformation Engine

**Trace a second life for material.**

WasteDNA is an interactive industrial symbiosis planning prototype built
for **MongoDB Build Lab 2026**. It explores how industrial byproducts
may be matched with potential process inputs through material discovery,
compatibility checks, pathway exploration, and scenario analytics.

## Live Demo

[Open the deployed WasteDNA
app](https://apps.mongodb-build-lab.com/apps/6237eb7d-de06-4895-ae27-76abdb38dd34/wastedna-industrial-symbiosis-material-transformation-engine/)

## The Problem

Industrial byproducts are not always unusable waste. Some may serve as
inputs for other industrial processes. Finding a suitable pathway
requires considering material specifications, process requirements,
facility capacity, yield, and location.

WasteDNA is designed to make those relationships easier to explore.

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
-   **Scenario snapshots:** Save planning scenarios for later
    comparison.
-   **Temporary assumptions:** Experiment with planning changes without
    changing persisted inventory.

## MongoDB Technologies

The deployed project uses MongoDB as a core part of its data and
discovery workflow, including:

-   MongoDB Atlas
-   Atlas Search and Vector Search
-   Hybrid search and relevance-based retrieval
-   Geospatial queries
-   Voyage AI embeddings and reranking

## Example Workflow

A planner begins with a synthetic rice husk byproduct lot. WasteDNA
explores stored process relationships, checks compatibility with
potential facilities, presents possible material pathways, and
highlights bottlenecks. The planner can then compare alternative
scenarios.

## Screenshots

Add screenshots of the deployed application to a `screenshots/` folder
in this repository. For example:

-   `screenshots/wastedna-dashboard.png`
-   `screenshots/pathway-discovery.png`
-   `screenshots/scenario-analytics.png`

When you add the main screenshot, you can display it here:

![WasteDNA application](screenshots/wastedna-dashboard.png)

## Data and Limitations

This is a planning and exploration prototype. The deployed demo uses
synthetic, non-hazardous demonstration records and illustrative
estimates.

-   Yield, capacity, distance, and cost figures are not verified
    industrial measurements.
-   Process compatibility requires real-world testing and professional
    verification.
-   WasteDNA is not a safety, regulatory compliance, or engineering
    certification system.

## Project Details

  -----------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -----------------------------------
  Project                             WasteDNA

  Focus                               Industrial symbiosis and material
                                      transformation

  Event                               MongoDB Build Lab 2026

  Database                            MongoDB Atlas

  Deployment                          MongoDB Build Lab

  Repository contents                 Project documentation and showcase
                                      materials; application source code
                                      is not included
  -----------------------------------------------------------------------

## Acknowledgements

Built as part of **MongoDB Build Lab 2026**.

------------------------------------------------------------------------

**WasteDNA --- Trace a second life for material.**
