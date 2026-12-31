# Level 0 pilot and build handoff

Use with [the POC work order](roadmap/poc.md) and
[the lesson's acceptance cases](https://github.com/chloe-game/chloe-docs/blob/main/design/level/level-0.md).
This is a plan, not a record of completed tests.

## Before handing anyone a build

- [ ] Record the commit, editor revision, packages, build target, platform,
      resolution, input devices and known limitations. Reproduce the player
      from a clean checkout. Verify distribution rights and required notices.
- [ ] Start on a machine without AWS profiles. With the network disconnected
      after setup, complete L0-A through L0-E. Confirm no account prompt,
      live service call, billable resource, unrequested recording or export.
- [ ] Exercise keyboard-only navigation, text scaling, focus return, muted
      audio, reduced motion, resizing and a second playthrough. Review
      physical comfort and offer breaks. Check frame time and memory in
      the player on a representative laptop, not only in the Editor.
- [ ] Use only synthetic logs and fictional names. Give the facilitator a
      fresh scenario, a reset procedure, a stopping rule and a way to
      report issues without screenshots of private data.

**Build note template:** build ID and target; what changed; what does not
work; how to start, reset and quit; task to try; where to send redacted
feedback; known issues and rollback build. Include a checksum for any
distributed artifact. Use an authorized channel, not a historic build link.

## Facilitated session

Invite beginners, including people who do not usually play first-person
games. Explain that the design is under test, participation is voluntary
and stopping is fine. Obtain consent before taking notes. Do not collect
names, accounts, recordings or automatic telemetry. Agree who can see
the notes and when to discard them. Stop for discomfort, loss of control,
an unexpected credential prompt or real data.

1. **Prompt:** “IT needs somewhere to send a diagnostic log. Give them a
   destination and show me the first thing they send.” Do not name the
   service or point to a button.
2. Let the player choose a route and use the guide if desired. Record
   the first hesitation and whether they recovered independently, with
   in-game help or with facilitator intervention.
3. If they did not encounter an error, use a second attempt with the
   fictional name `incident-logs`. Check whether the correction is clear
   and their work survives. Do not penalize a first-try success.
4. Ask them to show the service, bucket and object. “Tomorrow's log has
   a different key. What would you reuse? Who can read it now? Did anything
   happen in a real account?” Avoid correcting them until after the answer.
5. Ask what they would change. For a comparison, give a different but
   equivalent task with a flat diagram. Alternate which representation
   comes first to reduce practice effects.

## Decision log

For each consented session, record build, task, outcome, help needed,
recovery, explanation in non-identifying terms and one barrier. Distinguish
`independent`, `in-game help`, `facilitated` and `blocked`. Correct transfer
means the learner identifies the container and a separately keyed object,
recognizes the private default and knows this was simulated.

**Hold** for any unexpected external side effect, inaccessible mandatory
action, lost progress on retry or duplicate completion. **Revise** if
players can finish but cannot explain the model, or if controls dominate
the task. **Consider another lesson** only after the technical cases pass
and beginners can demonstrate transfer without facilitator instruction.
Report counts with denominators and contrary examples, not a generalized
claim about learners.

> **Review comment:** A successful install, high session time, a badge or
> excitement about VR cannot answer the learning question. Avoid timers,
> leading hints and conclusions about effectiveness from a small pilot.
