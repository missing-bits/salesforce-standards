# Changelog — salesforce-standards

Released versions of this plugin, newest first.

## 0.7.1 — 2026-12-16

- `salesforce-lwc` names the component folder camelCase and the
  exported class PascalCase; the rule had called both camelCase.
- `salesforce-apex-testing` states that `@TestSetup` runs once per
  class, before any test method, and that each method's changes roll
  back before the next; the rule had said it runs once per method.
- `salesforce-aura` lets an owner further up catch a component event
  with `<aura:handler name="...">`, since the event bubbles to every
  owner, and a body container catch it with `includeFacets="true"`;
  the rule had said the event stops at the direct container.
- Conditional markup in `salesforce-lwc` and the Aura-to-LWC checklist
  uses `lwc:if`/`lwc:elseif`/`lwc:else` instead of the legacy
  `if:true`/`if:false`.
- `salesforce-flow` names an element by its type, then its purpose
  (`Decision_Is_High_Priority`, `Action_Send_Error_Alert_Email`); the
  rule had said verb-first while half its examples led with the type.
- `salesforce-flow` describes bulkification as Salesforce Help does: one
  interview per record, operations grouped across interviews at the
  same element, no grouping inside a Loop.
- `salesforce-apex` lists the per-transaction heap limit as 10 MB
  synchronous and 25 MB asynchronous, per the Apex Developer Guide.
- The base-class framework document follows the fork's 2.x source: an
  abstract base class, a loop count per trigger operation, a `WARN` debug
  line when it is exceeded, the `BypassTriggerHandlers` permission, and
  `super(Handler.class)` in place of the removed String constructor.
- The metadata-driven framework document names the repository's current
  location, `mitchspano/trigger-actions-framework`.
- The `salesforce-triggers` fingerprint for TDTM also matches handlers
  extending `TDTM_Runnable`, the shape a subscriber repository holds,
  since NPSP's own triggers ship inside its managed package.
- `salesforce-apex` cites `OperationWithLimitsInLoop` as the PMD rule
  that replaced `AvoidSoqlInLoops` and `AvoidDmlStatementsInLoops`, which
  PMD 7.0.0 deleted; the skill had called them deprecated.
- The permission-set decomposition example `CaseEscalation` becomes
  `Case_Escalate`, matching the `<Object|Area>_<Capability>` rule.
- `salesforce-triggers` points at the fingerprint table above the
  framework-document checklist, where the table sits.
- The frameworkless trigger reference describes the per-context handler
  shape by what it is, without the plugin's past versions.

## 0.7.0 — 2026-12-03

- `salesforce-code-review` counts one violation matched by two rules as
  one finding: it cites the narrower rule and names the other in one
  clause, following the working-process review-reports contract.

## 0.6.0 — 2026-11-13

- Agent cards forbid reading a credential's value or writing one into a
  command; a check that needs authentication nobody provided is
  reported as not checked.
- `/salesforce-review` places a ticket's report in the ticket
  directory's `code-review/` when the working-process `ticket.root` is
  set; otherwise reports stay in `docs/code-review/`.

## 0.5.0 — 2026-09-29

- `/salesforce-review` reads the settings key `dir.docs/code-review`
  from a settings block in context before asking the first-create
  question, and asks which stands when a visible signal contradicts it.

## 0.4.0 — 2026-09-15

- The new `salesforce-triggers` skill carries the rules that hold
  whatever framework a project uses, and the trigger content leaves
  `salesforce-apex`.
- A resolution protocol identifies the project's trigger framework
  before Apex is graded, and three documents describe what each one
  expects — frameworkless, base-class, and metadata-driven — with a
  comparison for choosing among them.
- The toolchain rule routes triggers and documents the declaration keys,
  naming `.claude/CLAUDE.md` among the homes a declaration may take.
- The plugin ships this changelog.

## 0.3.1 — 2026-08-12

- The store-probe restatement in the code-review skill tests the
  Project-memory part directories, matching the updated review-reports
  contract. Behavior-compatible for every store the plugin ever created.

## 0.3.0 — 2026-08-05

- The review cascade grades from the tags: a plugin-level `rule-none`,
  a justify clause, the finding unit, candidate-gap offers, and a
  standalone fallback.
- `/salesforce-review` dispatches the reviewer in the background, with
  the first-create check gated by a store probe.
- The severity-in-tag model reaches the remaining area skills — lwc,
  flow, data-model, security-model, aura, and visualforce.
- A rerun can no longer inherit a prior report's counting policy.

## 0.2.0 — 2026-07-23

- Eight area skills: apex, apex-testing, lwc, flow, data-model,
  security-model, aura, and visualforce.
- The `salesforce-code-review` skill, the `salesforce-code-reviewer`
  agent, and the `/salesforce-review` command.
- The `salesforce-plan-review` checklist skill and the
  `salesforce-toolchain` Rules payload.
- Apex and apex-testing adopt the severity-in-tag model.

## 0.1.0 — 2026-07-20

- The plugin joins the marketplace.
