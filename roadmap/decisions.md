# How the earlier plans map to current work

The product pitch, wiki, decks, design drafts, lab notes, research and
feature lists described different products at different times. This is
the working interpretation for a **POC**, not a claim that the proposals
were approved. Use the [work order](poc.md) for scheduling and the
[feature inventory](feature-planning.md) for individual historical stories.

## Board reconciliation

Each of the five exports contains **two adjacent JSON snapshots**. Counting
distinct card IDs within each board, not adding both snapshots or trusting
the last list title, gives 165 cards. “Done” sometimes meant a screenshot
or an early experiment, not a working feature in the current project.

| Board | Distinct cards | Keep for the POC | Later or superseded |
| --- | ---: | --- | --- |
| General | 36 | Menu focus, aspect ratios, service and resource selection, drafts, plain error messages, help and mail. | Filters, sync, staging areas, extra platforms, grouping, announcements and trailer. |
| Environment | 42 | A readable account space and bucket silhouette. | [Catalog candidates](https://github.com/chloe-game/chloe-docs/blob/main/aws/resource-support.md), layout across Regions, links, shared dependencies and multiple accounts. |
| Level 0 | 14 | Fan cue or caption, power-on, transition, first contact, highlighted objective and empty world. | Full racks, clipboard, fiber and Ethernet animation, detailed effects and scored music. |
| Story | 14 | Storyboard, wireframes, branch and recovery flow, asset list and learning check for each lesson. | Six pillar encounters. The board predates sustainability. |
| Product / FAQ | 59 | Test the premise, verify claims, make a small pilot and review rights. | Public launch, commercial agreements, staffing, storefront concept, partnerships, event logistics and sales material. |

## Source decisions

| Older inputs | Current home and decision |
| --- | --- |
| Wiki, product questions, feedback versions, two PR/FAQs and strategy deck | [Brief](https://github.com/chloe-game/chloe-docs/blob/main/design/design-doc.md) and [FAQ](https://github.com/chloe-game/chloe-docs/blob/main/FAQ.md). Keep the “walk through an account” question. No claims of launch, endorsement or platform support. |
| Interviews, study summaries, prototype proposal, research papers, personas and game comparisons | [Research](https://github.com/chloe-game/chloe-docs/blob/main/design/research/findings.md) and [pilot](../playtest.md). Test visualization and in-context help, not a fixed learning style. |
| Story notes, scripts, source labs, teaching and design worksheets, storyboard panels | [Lesson design](https://github.com/chloe-game/chloe-docs/blob/main/design/level/00-level-design-checklist.md). Level 0 is S3 regardless of document numbering. IAM, DynamoDB and EC2 follow as proposals. |
| Selection mock-ups, screenshots, environment and relationship studies | [Configuration flow](https://github.com/chloe-game/chloe-docs/blob/main/design/user-interface/resources.md) and [world model](https://github.com/chloe-game/chloe-docs/blob/main/design/gameplay/resources.md). Separate placing a preview, saving a draft and committing a local change. |
| Color, music, interaction and animation notes, Maya, FBX and audio masters | [Art direction](https://github.com/chloe-game/chloe-docs/blob/main/design/game/05-theme.md) and [asset handoff](https://github.com/chloe-game/chloe-unity/blob/main/Documentation/Assets.md). Use reviewed exports, not raw masters. |
| Setup, making changes, LFS deployment experiment and earlier engines | [Unity handoff](https://github.com/chloe-game/chloe-unity) and [implementation review](https://github.com/chloe-game/chloe-unity/blob/main/Documentation/Implementation.md). Keep the interaction lessons, not the old build and hosting dependencies. |
| Feature spreadsheet, team estimates, funding request, launch checklists and build emails | [Budget assumptions](../budget/budget-estimate.md), [pilot handoff](../playtest.md) and [production reference](https://github.com/chloe-game/chloe-docs/blob/main/design/launch-checklist.md). Re-estimate from pilot evidence. |

Originals, duplicate paths, source code experiments and non-distributable
material are held separately in the private `chloe-sources` collection.
Its protected catalog maps each source to an organized recovery path. No
access to the originals is needed to work on the public POC.

## What would justify more scope?

- **Campaign:** Once players can explain and repeat the first task,
  introduce permissions, investigation, compute and then a choice between
  resilience, cost, performance and other architectural trade-offs.
- **Sandbox:** Test a local mock workload first. Compare lines, portals
  and grouped views. Then evaluate alternate layouts, architecture export,
  starter templates, maps, stale-state handling and pillar overlays.
- **Connected mode:** Requires evidence that a synthetic snapshot is
  insufficient. Separate read-only discovery from writing. Review
  identity, isolation, costs, consent, recovery and ongoing support first.
- **Workshops:** A challenge without the plot could evaluate a desired
  state rather than a sequence of clicks. Scheduling, event operations,
  shared worlds, moderators, a guide community and VR need their own plans.
- **Distribution:** Validate an accessible desktop build before deciding
  on stores, standalone patching, localization, public profiles, redeemable
  cosmetics, voice or backend services.

> **Review comment:** Reject root login, pasted long-lived keys, public
> infrastructure rankings and sharing identifiable account data. Do not
> infer redistribution rights from a stock filename, screenshot or past
> agreement. A prototype that needs private assets to compile cannot be
> reproduced from the public Unity checkout.
