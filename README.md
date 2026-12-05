# SAHE Technologies

SAHE TECHNOLOGIES SDN. BHD. is an early-stage technology company incorporated in Malaysia and based in Kuching, Sarawak. We are building AI-powered hospitality tools for small and medium-sized businesses. Our focus is helping operators use business-approved information to answer questions consistently across languages while preserving the details that matter to local communities, businesses and travelers.

## What we are building

| Direction | What it covers |
| --- | --- |
| Restaurant AI | Help restaurant staff answer routine questions using approved menu and service information. |
| Hotel AI | Help hospitality staff answer guest questions using approved property information and local guidance. |
| Data Factory | Prepare authorized source material for downstream use through validation, normalization and provenance tracking. |
| Knowledge Factory | Organize reviewed material so applications can retrieve relevant information with its source and scope. |
| Multilingual AI Reliability | Study how well AI responses preserve meaning, attribution and uncertainty across languages and cultural contexts. |
| Intelligent Business Automation | Explore AI agents that prepare routine work for staff review and escalate decisions that require human approval. |

## Conceptual architecture

![Authorized sources flow through data validation and a trusted knowledge layer to AI models, agents and hospitality applications. Evaluation feeds back into validation and model behavior, and human governance oversees approval and review.](assets/architecture/conceptual-architecture.svg)

The diagram shows the intended flow of information and review. See the [architecture overview](docs/ARCHITECTURE_OVERVIEW.md) for the boundaries between source preparation, knowledge retrieval, model behavior and application decisions.

## Engineering principles

We aim to ground answers in traceable sources, evaluate multilingual behavior, and require human review for consequential decisions. Our [engineering approach](docs/ENGINEERING_APPROACH.md) describes how evidence, independent verification, privacy, open-source reuse and cost inform development and release decisions.

## Development status

SAHE has built and locally tested restaurant and single-property hotel workflows. In a separate restaurant prototype, a menu answer must be traceable to a reviewed item at the right venue. The data pipeline has taken a menu record through human review, and a heritage knowledge proof traced claims about one local landmark back to their source.

The [development status](docs/DEVELOPMENT_STATUS.md) gives the test scope for each milestone and identifies the work ahead of a merchant pilot.

## Collaboration

We welcome conversations with hospitality operators, research groups, AI model providers, coding-agent and developer-tool teams, infrastructure providers and startup support programs. We aim to evaluate models under comparable conditions and keep application behavior portable across model providers. See [partnership opportunities](docs/PARTNERSHIP_OPPORTUNITIES.md).

## Further reading

[Company overview](docs/COMPANY_OVERVIEW.md) · [Product overview](docs/PRODUCT_OVERVIEW.md) · [AI research](docs/AI_RESEARCH.md) · [Security and disclosure](SECURITY.md)

## Copyright

© 2026 SAHE TECHNOLOGIES SDN. BHD. All rights reserved. This repository contains public showcase materials. Their publication grants no license to SAHE’s proprietary products, source code, datasets or research materials.
