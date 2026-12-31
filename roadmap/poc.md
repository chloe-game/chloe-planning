# POC work order: the first log

**Decision to make:** Can a beginner build a private simulated bucket,
inspect an arriving log and explain the difference between the service,
the bucket and the object? If not, find out whether the obstacle was the
controls, the representation or the explanation before building Level 1.

Use the [Level 0 specification and cases L0-A through L0-E](https://github.com/chloe-game/chloe-docs/blob/main/design/level/level-0.md).
The following is proposed work. No item is complete just because a board
card, scene, screen capture or script already exists.

## Implementation sequence

| ID | Work and responsible discipline | Needs | Exit evidence |
| --- | --- | --- | --- |
| P0 | Engineering: reproduce the [Unity baseline](https://github.com/chloe-game/chloe-unity), review editor and plug-in versions, test a desktop build on a clean profile. | None | Editor import and player compilation documented. No missing scenes or scripts on the boot path. A run works offline without profiles. |
| P1 | Learning design + UX: storyboard the request, one rejected name, one accepted name and the object arriving. Sketch focus and Back at each step. | None | A paper walkthrough identifies a bucket, object and the next action. AWS reviewer checks terminology, defaults and boundaries. |
| P2 | Engineering: connect Start to Level 0, provide scene references, ground movement, cursor ownership and return to menu. | P0, P1 | Start, skip, pause, resume, restart and exit twice in a player. No duplicate managers, handlers, focus loss or old data. |
| P3 | Engineering + learning design: make an in-memory scenario for name validation, collision, private placement, sample delivery and inspection. | P1 | Edit Mode tests cover empty, invalid, taken, corrected, repeated submission and reset. Independent runs do not edit authored assets. |
| P4 | UI + gameplay: connect the filtered S3 picker, draft, accessible confirmation, error, retry, placement and inspector to that scenario. | P2, P3 | L0-B and L0-C work through the real interface. Test cancel at each depth, including with the mouse unlocked. |
| P5 | Content + accessibility: add the incident card, guide, message history, local hint, receipt, handoff and replay. | P4 | L0-A, L0-D and L0-E pass on keyboard, muted and with reduced motion. The goal survives skipped dialogue. |
| P6 | QA + facilitator: build a clean candidate and run the [pilot](../playtest.md). | P5 | Reproducible build notes, observed barriers and a decision to revise, repeat or proceed. No real account, paid resources or uncleared materials. |

Start with **P0 and P1 in parallel**. The player loop must be testable with
primitives and text. Art, sound and language reviews can proceed against
the storyboard without blocking the local model.

## Constraints when slicing work

- One bounded room and an incident card can stand in for the server aisle,
  fans, tablet, cable interactions, overload and transition into an empty
  account. An icon or simple mesh can stand in for the wireframe guide.
- Preserve the learner's decision. Do not cut error recovery, inspectable
  outcomes, replay, captions or clear confirmation to make time for effects.
- Keep the existing simulation scene as a reference, not a required detour.
  Reuse what it proves. Do not put the entire service catalog in the level.
- No real credentials or deployments, background discovery, data warehouse,
  commercial storefront, VR rig, cloud saves, competitive scoring, multiplayer
  service, live chat or licensing purchase is required.

> **Review comment:** Previous priorities combined a production platform
> with an experiment. Do not measure progress by services modeled, assets
> collected or task counts. A clean offline run plus an explanation from a
> learner is stronger evidence than a polished trailer.

## Next decision

If builders understand the container but not access, try the
[IAM follow-up](https://github.com/chloe-game/chloe-docs/blob/main/design/level/tbd-iam.md).
If navigation dominates, simplify the room and test a list-first option.
If they succeed without understanding, change the prompt and the consequence,
not the number of badges. Revisit [later ideas](decisions.md) only with a
specific question and a new acceptance test.
