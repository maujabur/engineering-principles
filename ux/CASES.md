# UX/UI Cases and Open Questions

These are generalized lessons, not requirements for every product. The original project-specific decisions remain in the [VideoManager decision log](https://github.com/EfficensSystems/VideoManager/blob/master/docs/ux/DECISIONS.md).

## Cases

- **Invisible success (UX-001, UX-018):** an action revealed an editor outside the viewport. Correct execution was perceived as failure. Make the next interaction visible.
- **Spatial priority (UX-009, UX-019):** a persistent adjacent inspector initially improved discoverability, but later consumed too much timeline space. A temporary overlay preserved editing access while reclaiming the working surface. Preserve the principle, revise the mechanism.
- **Display versus domain semantics (UX-016, UX-019):** hiding or collapsing rows must not silently change the membership of a global editing operation.
- **Consequential confirmation (UX-020):** distinguish removing a label from deleting its contents and shifting subsequent events. Describe the actual consequence before authorization.
- **Runtime truth (UX-017):** distinguish unconfirmed observations from known failures, and distinguish readiness before execution from current execution status. UI restrictions reflect authoritative domain policy rather than replacing enforcement.

## Provisional directions for expansion

- Make requested, applied, observed and unknown states distinguishable when meaningful (P001/P002).
- Treat attention and screen space as limited resources (P022).
- Preserve meaningful human participation and agency (P016/P019/P023).
- Distinguish the operator's workflow from internal architecture.
- Distinguish visual organization from operational semantics.
- Consider physical controls, accessibility, feedback and the cost of interruption, not only graphical interfaces.

## Open tensions

- Persistent accessibility versus working-space priority.
- Spatial stability versus revealing the next meaningful interaction.
- Flexible input versus semantic ambiguity.
- Confirmation friction versus consequential authorization.
- Simplified status versus visibility of uncertainty and degradation.

Expand before consolidating. Preserve counterexamples and the reasons for revisions.
