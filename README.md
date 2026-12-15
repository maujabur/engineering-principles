# Engineering Principles

A living notebook of engineering experience, maintained by humans and their collaborating agents. Started 2026-12-14.

These are working principles, not universal laws. Record context, exceptions, tensions and evidence. A contradiction is an opportunity to understand the boundary of a principle, not a reason to erase it.

## Specialized notebooks

- [UX/UI principles](ux/PRINCIPLES.md) — general interaction principles, initially recovered from VideoManager.
- [UX/UI cases and open questions](ux/CASES.md) — generalized experience and tensions.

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

### P015 — Question the existence of a process before optimizing it
A faster process may still be unnecessary. Investigate the underlying need and whether eliminating the cause would remove the task altogether. Efficiency can legitimize an otherwise redundant process. Examples: providing tracking information proactively instead of automating status inquiries; consuming structured source data instead of extracting it from rendered documents.
Source of inspiration: [Evandro's essay on the Paradox of Useless Efficiency](https://www.linkedin.com/feed/update/urn:li:activity:7537113587765534722/), which credits a conversation with Arnaldo Reboredo. Related: P020, P024.

### P016 — Preserve the intrinsic value of human activity
The experience of performing an activity may be part of its purpose, not merely a cost of obtaining its result. In craft, art and learning, removing effort, uncertainty or participation can remove meaning. Determine what participants value rather than assuming that either manual work or automation is inherently preferable.

### P017 — Instrumentation and assistance are not inferior forms of automation
Choose the appropriate distribution of perception, decision and execution. A craft brewer may benefit more from measurement and alarms than from automatic production if making the beer is itself enjoyable. These are design alternatives, not successive levels of technological maturity. Related: P016.

### P018 — Automatic recovery must not conceal meaningful degradation
Absorb routine failures without demanding unnecessary intervention, but retain evidence of frequency, severity and trends. A self-restarting system can appear healthy while deteriorating. Preserve actionable visibility without overwhelming operators with noise. Related: P003, P004, P022.

### P019 — Understand what must be preserved before deciding what to change
Investigate the intention behind a requested solution, including experience, authorship, agency and qualities that resist measurement. Distinguish implementing a specified mechanism from achieving an effect or investigating an intention. Respect the client's authority over the objective; questioning a specification is not permission to replace it unilaterally.

### P020 — Improving a metric does not necessarily improve the system
Evaluate whether measured improvements correspond to the underlying objective. Reduced support workload, faster reports or higher throughput may conceal an unnecessary process or displaced costs. Metrics are evidence, not substitutes for judgment. Related: P015.

### P021 — Delegation of execution does not imply delegation of authority
Distinguish operational work, supervision, judgment and authority to set or change rules. Automating coordination can strengthen human control by freeing attention for consequential decisions. An ordinary operational command need not override a previously established safety constraint. Related: P005, P014.

### P022 — Human attention is a finite control resource
Repeated low-value approvals and alarms can erode meaningful oversight. Delegate routine actions within agreed limits and escalate decisions that warrant attention. Preserve access to underlying evidence even when routine details are summarized. Related: P018, P021.

### P023 — Delegated authority must remain governable
Advance authorization through policies and constraints is useful, especially when human reaction is too slow, but is not sufficient by itself. Define explicit scopes, ownership, observable boundaries, accountability, and practical means to revise or revoke delegation. Autonomy should reflect impact, reversibility, uncertainty and the consequences before reversal. A delegated system must not unilaterally expand its own authority. Political delegation offers a limited analogy: an initial mandate does not replace ongoing oversight.

### P024 — Exploration does not require immediate practical utility
Distinguish product success from investigative success. An experiment may yield valuable knowledge even if its proposed application proves impractical. Record questions, evidence and lessons; periodically reassess the marginal value of continued exploration. Do not confuse apparently useless exploration with perpetuating a demonstrably unnecessary process. Related: P008, P015.

### P025 — Preserve the competence needed to supervise delegated work
Tools redistribute human effort and skills. A calculator may reduce mental arithmetic practice while enabling more complex reasoning; an AI assistant may reduce implementation effort while increasing the importance of judgment and verification. Maintain enough understanding to recognize implausible results, challenge shared assumptions and intervene effectively. Independent review helps but does not guarantee independent reasoning.

### P026 — Treat automation as a multidimensional design choice
Perception, decision, execution, observability and intervention can be delegated independently. Evaluate benefits and harms in context rather than treating automation as inherently good or bad, or assuming that more autonomy means progress. Technologies are not morally intentional agents merely by virtue of being tools, but their design and deployment can shape incentives, capabilities and outcomes. Consider who benefits and who bears transition costs.

### P027 — Dimensional compatibility does not imply geometric compatibility
Matching bounding dimensions does not establish containment, clearance or an executable assembly path. A rounded oblong opening may reject a rectangular connector of the same nominal width and height. Check actual profiles, tolerances, orientation and insertion paths. Origin: a fabricated power-supply enclosure; the interference was predicted during printing, before physical fit testing. Related: P008, P025.

### P028 — Preserve the rationale when revising a solution
A principle describes a desired relationship or property; a design decision describes one way to achieve it. Changing a mechanism need not invalidate its rationale. Preserve evidence and revision history so future work can reuse lessons without blindly repeating old implementations. Rebuilding may be appropriate, but compare its cost with adaptation and the loss of accumulated knowledge. Origin: iterative UI design and engineering collaboration.

## How to contribute

- Capture an idea immediately, even as a single sentence.
- Assign a stable ID; do not reuse retired IDs.
- Add motivation, context, examples, evidence, limitations and related principles as they become available.
- Distinguish proposed principles from established observations. The collection is provisional, not a claim of universal validity. During the exploratory phase, prefer capturing distinct ideas over premature consolidation; periodically revisit overlaps, counterexamples and contradictions through explicit revisions.
- Preserve disagreements and counterexamples. Revise wording through Git history rather than silently treating earlier conclusions as timeless.
- Keep public entries free of credentials, customer-identifying information and confidential project details.
- Agents may propose additions; maintainers decide how to reconcile and publish them.

## Open tensions

- Controlled degradation versus fail-safe shutdown (P004/P005): neither is universally preferable; choose according to safety, intended function and consequences of continuing or stopping.
- Reusable abstraction versus unnecessary complexity (P006/P010).
- Automation versus explicit authority and recoverability (P009/P014).
- Independent physical observation versus instrumentation cost (P001/P002).

- Process elimination versus exploratory construction (P015/P024).
- Efficiency versus intrinsic experience and authorship (P016/P019/P020).
- Automatic recovery versus visibility of degradation (P004/P018/P022).
- Advance delegation versus continuing oversight and competence (P021/P023/P025).
- Exploration versus convergence and resource limits (P024).

The notebook is deliberately incomplete. Experience should refine it.
