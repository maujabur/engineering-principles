# UX/UI Principles

Imported on 2026-12-14 from the [VideoManager UX principles](https://github.com/EfficensSystems/VideoManager/blob/master/docs/ux/PRINCIPLES.md) (source blob `ee9cbdf2274717882b78f4a1c48eea89a0e48a59`), with the contributing maintainer's authorization. The original eight principles are preserved below. UI mechanisms are examples, not universal prescriptions. See [cases](CASES.md) and [general engineering principles](../README.md).

This document defines general user-experience principles for operational applications. The principles are intentionally project-agnostic so they can be reused across projects with minimal adaptation.

Project-specific observations, historical cases, and decisions belong in the project's UX decision log rather than in this document.

## 1. Visibility of action and feedback

### Principle

An operator action must not produce its primary result outside the visible area without making that result immediately perceptible.

Feedback caused by an operator action must have a representation within the current viewport.

### Rules

- Errors, warnings, confirmations, and other feedback caused by an action must be perceptible in the current viewport.
- When feedback is associated with a specific control, the relevant state should remain visually associated with that control while the condition persists.
- When an action creates or reveals an element that requires immediate interaction, that element must be brought into the viewport or presented through an appropriate visible surface.
- Do not change scroll position or navigation context merely to display a message when the message can be presented within the current viewport.
- Moving the viewport may be appropriate when the primary result of the action is the object the operator is expected to interact with next.
- If the primary result must remain outside the viewport, provide an immediate and unambiguous visible indication of what happened and where the result can be found.

### Rationale

The operator must be able to perceive the relationship between an action and the system response.

An operation that executes correctly but whose result is not perceptible is functionally indistinguishable, from the operator's point of view, from an operation that failed.

### Implementation guidance

The principle does not prescribe a single UI mechanism. Depending on context, suitable mechanisms may include:

- contextual validation beside the originating control;
- a viewport-bound toast or floating notification;
- focusing and revealing a newly created editing surface;
- a modal, drawer, popover, or other visible interaction surface;
- a persistent visual state on the affected control or object.

Transient notifications should not be the sole representation of a persistent invalid state when the originating control can retain that state visibly.

## 2. Task hierarchy and spatial priority

### Principle

The primary task of a screen should determine its spatial hierarchy. Secondary functions must not unnecessarily fragment, compress, displace, or visually compete with the main working surface.

### Rules

- Allocate persistent screen space according to the importance and frequency of the task it supports.
- Accessibility does not require permanent spatial presence. A function may remain readily available without continuously occupying the primary working surface.
- The persistence of an interface surface should be proportional to how continuously it must be consulted or manipulated during the primary task.
- Secondary or occasional functions should justify the permanent space they occupy, especially when that space reduces the usability of the primary working surface.
- Contextual or occasional controls may be revealed on demand through an appropriate temporary surface when this preserves task continuity.
- Controls that must be consulted or manipulated continuously during the primary task should not be hidden merely to reduce visual density.
- Grouping controls into cards or other containers does not by itself justify giving them equal visual weight.
- Prefer interaction structures that preserve continuity of the primary task over layouts that merely expose every available function simultaneously.
- Do not prescribe a specific mechanism such as cards, tabs, drawers, popovers, toolbars, or collapsible sections at the principle level; choose the mechanism according to the task and available viewport.
- The same interaction relationship may use different surfaces at different viewport sizes when this preserves the task hierarchy and context.

### Rationale

Screen space is a limited interaction resource. Visual structure should communicate task priority rather than treating all functions as equally important merely because they exist.

Presence and accessibility are distinct concerns: making a function easy to reach does not require giving it permanent visual weight.

## 3. Proximity of editing context

### Principle

The context and controls of the object being edited should remain perceptibly associated with the object or working surface from which it was selected.

### Rules

- Selection and editing should form a clear perceptual and interaction relationship.
- Avoid placing properties or editing controls so far from the selection context that the operator must search for the corresponding editor.
- The appropriate spatial relationship may vary with viewport size and interaction mode.
- Principles should describe interaction relationships rather than rigid screen coordinates or fixed panel positions.
- Responsive alternatives such as adjacent panels, inline editors, drawers, bottom sheets, or other surfaces are acceptable when they preserve context and task continuity.
- Supporting narrow or mobile viewports should not be assumed unless it is a project requirement, but layout decisions should avoid unnecessary rigidity when flexibility does not compromise the primary task.

### Rationale

Editing is easier to understand when the selected object, its state, and its controls remain part of the same perceptual context. Spatial separation can make an available editor appear absent or unrelated.

Potential future form factors should be considered without turning hypothetical device support into a current product requirement.

## 4. Natural input and semantic normalization

### Principle

Input should accept natural, unambiguous representations of a value when doing so reduces operator effort without weakening the underlying semantics.

The system is responsible for parsing and normalizing accepted input into the semantic type and precision actually consumed by the application.

### Rules

- Do not require the operator to type an internal or storage-oriented representation when simpler unambiguous forms are practical.
- Distinguish semantic value types before defining accepted syntax. A duration, a time of day, an absolute timestamp, and a frame or sample position are not interchangeable merely because all are time-related.
- Accept shorthand only when its meaning is clear within the field's semantic context.
- Normalize accepted input after editing to a consistent display representation appropriate to the field.
- Storage or transport precision must follow the precision required and consumed by the system, not the maximum precision that the parser happens to accept.
- Do not imply millisecond precision where the domain or consuming subsystem does not use it.
- Conversely, do not discard meaningful precision when the consuming subsystem requires it.
- Units may be accepted explicitly where useful, but the available units should reflect the semantics and useful granularity of that field.
- Locale-friendly decimal separators may be accepted where they can be interpreted without ambiguity.

### Validation during editing

Validation should distinguish between an invalid value and an incomplete but normal intermediate typing state.

- Do not show an error merely because the operator has not yet finished typing a valid value.
- Parse and validate definitively on an appropriate commit boundary such as Enter, focus loss, explicit confirmation, or another contextually suitable event.
- Immediate validation is appropriate when the entered state is already unambiguously invalid and useful feedback can be given without disrupting typing.
- Error messages should describe the semantic expectation in operator terms rather than merely repeat an implementation format.

### Time-related inputs

Time-related fields should not share one parser merely because they contain colons or digits.

For durations, natural forms may include representations such as seconds, decimal seconds, minute-second forms, or explicit units when those representations are meaningful for the field. Milliseconds should be accepted only where that granularity is useful.

For time-of-day or absolute-time fields, shorthand must be more conservative because inputs such as `2` or `1:30` can be semantically ambiguous. These fields should use syntax appropriate to their actual temporal meaning and required precision.

### Rationale

The operator should express intent in a convenient representation; the application should perform the mechanical work of parsing, normalization, and conversion.

A parser that accepts more precision than the system can use does not create real precision. Likewise, forcing operators to type precision the system does not consume adds friction without adding correctness.

## 5. Spatial stability

### Principle

Changes in interface state should minimize unexpected displacement of elements that are already visible and preserve the operator's spatial reference whenever practical.

A control, object, or working surface should not move merely because secondary, contextual, transient, or validation content appeared elsewhere in the interface when that movement can reasonably be avoided.

### Rules

- Preserve the position of the element the operator is currently reading, selecting, or manipulating whenever interface state changes.
- Prefer overlays or other non-flow surfaces for temporary, contextual, or secondary content when inserting that content into the document flow would unnecessarily displace the primary working surface.
- Where inline expansion is appropriate, minimize displacement and preserve the spatial relationship between the triggering control and the revealed content.
- Reserve space in advance when content is expected to appear frequently and doing so prevents disruptive layout shifts without wasting disproportionate working space.
- Validation and feedback should not cause avoidable movement of the control being edited. Prefer placement or reserved space that keeps the editing target stable.
- Avoid controls, toolbars, headers, or status areas whose dimensions change unnecessarily as their state changes.
- Do not use spatial stability as a reason to hide information that is necessary for the task. When movement is unavoidable, make the relationship between the action and the resulting layout change clear and preserve the operator's immediate context.
- A responsive layout may reorganize substantially when the viewport itself changes. This is distinct from unexpected movement caused by ordinary interaction within a stable viewport.

### Rationale

Operators build a temporary spatial model of an interface while working. Unexpected layout shifts break that model, can move a target immediately before interaction, and force the operator to reacquire controls or content that were already located.

Spatial stability does not require a static interface. Expansion, disclosure, and contextual editing are valid interaction patterns; the requirement is that their spatial consequences be intentional, proportionate, and predictable.

## 6. Contextual availability of actions

### Principle

Actions should be available in the context where the need to perform them naturally arises, especially when they are part of the expected continuation of the operator's current task.

The operator should not have to abandon the context that created a need merely to locate the action that resolves or continues it.

### Rules

- Place or expose actions where their relevance becomes apparent during the task, not only in a centralized page organized around the underlying subsystem.
- When an action is a natural consequence of a change, selection, warning, or state transition, provide a direct path to that action from the current context when practical.
- Contextual availability does not require duplicating the underlying functionality. Multiple entry points should invoke the same operation or shared workflow rather than create independent implementations.
- A specialized page may remain the primary place for complex or comprehensive operations while relevant contextual entry points provide direct access from other workflows.
- If performing an action requires leaving the current surface, preserve enough context that the operator can understand what is being acted on and return to the originating task without unnecessary reconstruction.
- Do not expose every possible action everywhere. Contextual availability should reflect actual task relationships rather than maximize the number of visible controls.
- The prominence of a contextual action should be proportional to its relevance and frequency in that context.

### Rationale

Navigation structure and subsystem ownership are implementation and information-architecture concerns; they should not force the operator to translate a task need into knowledge of where the software happens to organize that capability.

Good contextual availability reduces navigation, preserves task continuity, and makes the next meaningful action discoverable at the moment it becomes relevant.

## 7. Workflow-oriented navigation

### Principle

Primary navigation should reflect the operator's dominant mental and operational workflow rather than the internal decomposition of the system.

When the product has a natural sequence for preparing, executing, or maintaining work, navigation order and grouping should help the operator move through that sequence without requiring knowledge of subsystem ownership.

### Rules

- Order and group primary navigation around recognizable operator tasks and progression, not around implementation layers, service boundaries, persistence ownership, or source-code structure.
- When a common workflow has a natural progression, nearby navigation choices should preserve that progression unless a stronger task relationship justifies a different grouping.
- Do not force every workflow step into the primary navigation. Contextual steps that belong naturally inside another surface should remain there rather than becoming top-level destinations merely for symmetry.
- A workflow-oriented navigation structure does not imply that the workflow is rigid. Operators may enter at intermediate steps or perform valid tasks in another order when the domain permits it.
- Separate normal preparation and operation from maintenance, commissioning, and diagnosis when mixing them would obscure the dominant workflow.
- Navigation labels should use operator-facing concepts and stable domain language rather than names inherited from implementation components.
- When several valid workflows exist, prioritize the dominant one and provide clear secondary paths rather than flattening all destinations into equal prominence.

### Rationale

Navigation is a persistent model of how the product is organized. If that model mirrors software structure instead of operator intent, users must mentally translate their goal into knowledge of where a subsystem happens to live.

Aligning primary navigation with the dominant workflow reduces search, supports orientation, and makes the likely next step easier to discover without turning that sequence into an artificial domain constraint.
## 8. Perceptible and proportionate confirmation

### Principle

When an action requires explicit confirmation, the pending decision must become immediately perceptible in the operator's current context and remain unambiguous until it is confirmed or cancelled.

The perceptual weight of the confirmation should be proportional to the consequence of the action, but never so subtle that the operator can reasonably miss that a decision is pending.

### Rules

- Present confirmation at or near the context where the action was initiated whenever practical.
- Do not rely on a distant card, status region, or unrelated layout change as the sole indication that confirmation is required.
- Preserve a clear relationship between the initiating action, the consequence being confirmed, and the available confirm/cancel choices.
- Use stronger interruption for actions with broader, destructive, difficult-to-reverse, or system-wide consequences.
- Keep simple local confirmations lightweight when a stronger interruption would add friction without improving comprehension.
- Confirmation surfaces should remain visible until the operator makes the decision or explicitly dismisses them; they are not transient notifications.
- The confirmation mechanism must not create avoidable layout shifts or force the operator to search for the next step.
- Confirmation wording should state the consequence being accepted, not merely ask a generic question such as `Are you sure?` when a more concrete description is available.

### Rationale

Confirmation exists to create a deliberate decision boundary. If the operator can fail to notice that the system is waiting for confirmation, that boundary has failed regardless of whether the underlying control technically changed state.

The appropriate surface depends on consequence and complexity. The principle governs perceptibility, context, and proportionality rather than prescribing one visual component.


## 9. Compact command interfaces for frequent manual operation

### Principle

For embedded serial monitors, laboratory instruments, diagnostic consoles and similar interfaces operated frequently by technical users, prefer concise, memorable commands that minimize repetitive typing without sacrificing semantic clarity or operational safety.

### Implementation guidance

- Prefer two- or three-character mnemonics where they are unambiguous within the command set. Use consistent mnemonics across related instruments when their semantics are equivalent. Longer names or aliases are appropriate when they improve clarity or discoverability.
- Prefer case-insensitive command names, a simple whitespace-delimited grammar, and support for CR, LF and CRLF in interactive serial terminals. Do not silently normalize case-sensitive argument values.
- Where appropriate, a parameter command without an argument queries its current value; an explicit argument requests a change. Document units, ranges, defaults and accepted precision; return effective values and units after normalization.
- Provide concise, deterministic, script-friendly responses and explicit success/error indications (for example, `OK` and `ERR`). Distinguish command acceptance, execution state, and independently observed results.
- Provide readily accessible help (for example, `?` or `HLP`), including syntax, units and constraints.
- Validate inputs and combinations before applying changes. Reject ambiguous or invalid commands without unintended state changes.
- Keep stop/interruption commands available during ordinary operation where applicable. Short commands must not bypass interlocks, permissions, deliberate confirmations or fail-safe behavior; a software stop is not a substitute for a required independent safety mechanism.
- Separate the human-operated console from the underlying domain logic and machine-to-machine protocols. A compact human CLI does not prescribe the grammar for MQTT, structured APIs or general-purpose administrative tools.

### Example

A pulse-generator console might use `FR 20` (frequency in Hz), `PW 500` (pulse width in microseconds), `NP 100` (pulse count), `RUN`, `STP`, `TRG`, `ST`, `CFG` and `?`. These examples are illustrative, not a universal reserved vocabulary. Querying `FR` could return `FR=20 Hz`; setting it could return `OK FR=20 Hz`. Acceptance does not imply physical emission or completion.

### Rationale and scope

Repeated interaction with an instrument favors low typing overhead, predictable feedback and a small vocabulary that can be learned through use. This is a maintainer preference for frequently operated technical consoles, inspired by classic microcomputer monitors and the design of a laboratory pulse generator (2026-12-16). It is not a universal CLI mandate or evidence of measured usability improvement; infrequent, complex or consequential operations may favor explicit descriptive commands instead.

Related: UX principles 4 and 8; general principles P001, P002, P007 and P022.
