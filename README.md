# AI Agents & Automation

[Industrial Research Agent](https://davidschweickart.github.io/schweickartequipment/apps/research/) — Investigate a company and export a cited brief.

Supporting example below.

[Schweickart LLC](https://github.com/Schweickart-LLC) · [Run the workflow simulator](https://davidschweickart.github.io/schweickartequipment/projects/ai-agent-orchestration/) · [Applications and examples](https://davidschweickart.github.io/schweickartequipment/)

I use specialists to answer narrow questions and bring their findings together for a decision. A schedule can start a review. A calculator can test an assumption. A person still decides what to do with the result.

This public guide groups related tasks by function. Some roles run on request, others support recurring reviews. The examples describe possible handoffs. The simulator uses scripted inputs and makes no model calls.

## How a review works

```mermaid
flowchart TD
 A[Define a decision] --> B[Coordinator]
 B --> C[Check sources]
 B --> D[Test operations]
 B --> E[Estimate cost]
 C --> F[Reconcile findings]
 D --> F
 E --> F
 F --> G{Evidence sufficient?}
 G -->|No| B
 G -->|Yes| H[Human review]
 H --> I[Record decision and follow up]
```

## Who does what

| Function | Input and work | Handoff |
| --- | --- | --- |
| Agent orchestration | Define the decision, choose specialists and identify dependencies. | Return a brief with evidence, assumptions and unresolved questions. |
| Industrial mission | Policy, public records, operations, economics, network and editorial specialists examine the same industrial question. | Compare what the records establish with what a supplier could deliver. |
| Evidence review | Check product identity, buyer documentation, public purchases, formal records and economic context. | Flag mismatches and send unresolved interpretations for expert review. |
| Strategic intelligence | Compare new industry signals with the previous review. | Prioritize changes worth investigating. |
| Commercial intelligence | Screen markets, potential applications and consulting opportunities. | Give the commercial reviewer a reason to pursue or pass. |
| Network intelligence | Organize relevant expertise, event conversations and follow-ups. | Give a person a proposed introduction or question to review. |
| RFQ intelligence | Group requests by stage and separate decided quotes from open work. | Report win rates and reasons for losses. |
| Revenue recovery | Compare agreed unit prices with billed amounts and quantities. | Route exceptions for checking dates, credits and contract terms. |
| Commitment tracking | Extract explicitly assigned actions and deadlines from notes. | Return a follow-up list for confirmation. |
| Opportunity matching | Match criteria against public opportunities and identify missing requirements. | Prepare a shortlist and draft materials for review. |
| Grants and funding | Separate eligibility and deadline checks from funding research. | Bring supporting documents and missing items to a human decision. |
| Records and archive | Index new material, flag duplicates and preserve provenance. | Supply source references to research and media work. |
| Media intelligence | Find story leads, compare sources and assemble draft issues. | Pass claims and primary links to an editor. |
| Voice and photo | Pair a recording, image and caption, then check context and sharing rights. | Prepare a private draft for editorial review. |
| Creative production | Organize visual assets, captions, video ideas and draft collections. | Return a preview and open rights questions. |
| Website management | Stage revisions, check routes and compare claims against sources. | Return a test link and correction list. |
| Analytics and monitoring | Review site activity, audience signals and media performance. | Suggest what to investigate or improve next. |
| Quality and compliance | Challenge unsupported claims and flag private or restricted inputs. | Hold questionable material for human review. |
| Workflow continuity | Track progress, prepare handoffs and isolate unfinished work. | Resume from the last verified checkpoint. |
| Personal planning | Organize recurring household tasks, reminders and learning projects. | Return a private checklist. |

## Walk through an example

A fictional plant needs 600 valves. Its backup source can supply 280 and the warehouse has 240. That leaves **80 assemblies at risk** if each needs one valve.

1. The coordinator asks which deliveries are confirmed. Records review checks that the replacement actually matches the required part.
2. Operations models the gap using [Supply Chain Exposure](https://davidschweickart.github.io/schweickartequipment/projects/supply-chain-exposure/). Economics compares waiting with a rental using [Equipment Downtime Impact](https://davidschweickart.github.io/schweickartequipment/projects/equipment-downtime-impact/).
3. If the 280 valves are only quoted, the reviewer asks for a second scenario. Without that shipment the gap rises to 360.
4. A person confirms availability and compatibility before acting. Commitment tracking records who will confirm delivery and when.

## Try another handoff

- **Quote to invoice.** Use [RFQ Intelligence](https://davidschweickart.github.io/schweickartequipment/rfq-intelligence/) to review a won quote. Use [Industrial Revenue Recovery](https://davidschweickart.github.io/schweickartequipment/industrial-revenue-recovery/) to check fictional invoice lines against the verified price.
- **Announcement to article.** Start in the [Ownership Atlas](https://davidschweickart.github.io/schweickartequipment/industrial-ownership-atlas/), check the dated statement, then assemble a sourced draft in the [Newsroom](https://davidschweickart.github.io/schweickartequipment/projects/industrial-newsroom/).

## Scope

These tools do not share records automatically. Use fictional examples. Nothing here connects to private accounts, contacts or internal systems. Keep confidential records out of public issues and contributions. No open-source license is granted with this release.
