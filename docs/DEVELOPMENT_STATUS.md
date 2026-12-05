# Development status

Each stage describes a particular capability. The application milestones below cover local builds, offline tests or staging as indicated. Commercial validation remains a separate step.

| Stage | Capability | Evidence and scope |
| --- | --- | --- |
| Built and Verified | Restaurant operations | Staff workflows cover menu maintenance, orders, reservations and an enquiry inbox. The V1 local regression recorded 71 passing tests. |
| Built and Verified | Hotel operations | The single-property V1 covers room types, room status, bookings and staff handoff through an inbox. Its local regression recorded 41 passing tests, a successful build and a browser layout check. Deployment and a property pilot were deferred. |
| Built and Verified | Data Factory | A governed source registry tracks inputs. A documented menu ingestion run followed an item from the review queue through human approval into the trusted collection. |
| Prototype / Early Proof | Restaurant AI | An offline prototype answers from reviewed menu fixtures and declines unsupported questions. An independent review verified 66 answer-path and 53 integration checks for the Chinese and English milestone. A subsequent Malay extension passed 21 checks. Separate staging tests exercised message handling with simulated outbound delivery. |
| Prototype / Early Proof | Knowledge Factory | SAHE built provenance and human-review structures. In one end-to-end heritage case, reviewers approved 14 claims about a single landmark and the system recorded one trusted entity. This proof covers that case only. |
| In Development | Multilingual semantic fidelity | The Founder has prepared a Chinese-language response set and an annotation protocol. Human validation and cross-language evaluation remain ahead. |
| Planned | Hospitality agents and business automation | Candidate uses include drafting replies, routing exceptions and preparing work for staff approval. Guest-facing hotel answers grounded in property knowledge and merchant trials remain future evaluations. |

The [product overview](PRODUCT_OVERVIEW.md) provides example workflows. The [research overview](AI_RESEARCH.md) describes the evaluation questions under investigation.
