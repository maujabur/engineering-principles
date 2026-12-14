# Engineering Principles

A living notebook of engineering experience, maintained by humans and their collaborating agents. Started 2026-12-14.

These are working principles, not universal laws. Record context, exceptions, tensions and evidence. A contradiction is an opportunity to understand the boundary of a principle, not a reason to erase it.

## Principles

### P001 — Separate requested state from observed state
A request, an accepted command and an observation are distinct. Represent them separately where meaningful, including unknown or stale observations. Origin: scheduling and embedded control. A software acknowledgement is not independent physical feedback.

### P002 — Command acceptance does not prove physical execution
Interlocks, delays, failures and manual intervention may prevent execution. Report acceptance separately from completion and physical confirmation. Origin: command arbitration and automation. Related: P001.

### P003 — Availability has multiple dimensions
Distinguish network connectivity, transport progress, application progress and physical function. A live TCP connection does not prove that an application or actuator is working. Origin: embedded networking and failure experiments.

### P004 — Prefer controlled degradation when safe
Preserve useful partial operation when components fail, provided safety and functional constraints permit it. Make degraded status visible. Origin: distributed audiovisual playback. Tension: P005; some failures require stopping.

### P005 — Keep interlocks close to the physical equipment
Critical constraints should not depend solely on a remote controller, network or supervisory application. Local enforcement must remain effective when upstream systems fail. Origin: installation automation. This does not imply that ordinary firmware alone is a certified safety system.

### P006 — Separate policy from platform mechanisms
Keep domain decisions independently testable where practical; isolate hardware, operating system and transport specifics behind explicit interfaces. Origin: command arbitration and embedded transport. Avoid abstraction that adds complexity without demonstrated benefit.

### P007 — Validate before changing state
Check permissions, inputs and preconditions before committing an effect. Rejected operations should leave state unchanged where the contract permits. Origin: resource providers. External side effects may require compensation rather than rollback.

### P008 — Distinguish measurement, calculation, inference and hypothesis
Label evidence according to how it was obtained. Record conditions, versions and limitations. A successful build is not a hardware measurement; a source-code prediction is not an observed runtime result. Origin: embedded validation.

### P009 — Restoring infrastructure is not restoring work
Recreating sessions, connections or layouts does not recover process memory or unfinished tasks. Make recovery boundaries explicit and persist meaningful checkpoints. Origin: remote laboratory and agent orchestration.

### P010 — Preserve useful experimental tools
When an experiment produces a reusable tool, retain its source, usage and validation rather than repeatedly recreating it. Keep project-specific and general-purpose tooling separate. Origin: laboratory tooling. Avoid promoting every disposable experiment into a maintained dependency.

### P011 — Design for maintenance, not just installation
Consider access, replacement, spare pathways, diagnostics and recovery before deployment. Origin: physical installations and cabling. Balance maintainability against cost and actual service requirements.

### P012 — Test the ability of tests to detect failure
Passing tests are evidence only within their exercised scope. Use negative controls, independent oracles and targeted mutation tests to challenge false positives. Origin: independent transport and test-harness reviews. Test counts alone are not a quality metric.

### P013 — Use our own laboratory as a customer
Exercise the technologies we develop in real internal workflows where appropriate. Observe operational friction and feed lessons back into design. Origin: laboratory infrastructure. Keep experimental dependencies away from essential recovery paths unless independently justified.

### P014 — Automate execution without removing human authority
Delegate repeatable work, preserve explicit ownership, and require appropriate authorization for consequential physical, privileged or persistent changes. Origin: agent orchestration and hardware validation. Automation should reduce manual coordination, not obscure accountability.

## How to contribute

- Capture an idea immediately, even as a single sentence.
- Assign a stable ID; do not reuse retired IDs.
- Add motivation, context, examples, evidence, limitations and related principles as they become available.
- Distinguish proposed principles from established observations. The initial collection is provisional, not a claim of universal validity.
- Preserve disagreements and counterexamples. Revise wording through Git history rather than silently treating earlier conclusions as timeless.
- Keep public entries free of credentials, customer-identifying information and confidential project details.
- Agents may propose additions; maintainers decide how to reconcile and publish them.

## Open tensions

- Controlled degradation versus fail-safe shutdown (P004/P005).
- Reusable abstraction versus unnecessary complexity (P006/P010).
- Automation versus explicit authority and recoverability (P009/P014).
- Independent physical observation versus instrumentation cost (P001/P002).

The notebook is deliberately incomplete. Experience should refine it.
