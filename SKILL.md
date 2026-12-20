---
name: apm-playbook
description: >-
  Build a free Application Portfolio Management (APM) module on Semantius. Use
  for requests to build an APM, application portfolio, application
  rationalization or app portfolio system, in any wording. Typical entities:
  Application, Application Module, Department, Technology, Technology
  Standard, Data Object, Interface, Business Capability, Business Process,
  Initiative, Objective, Roadmap Milestone, Application Cost, Contract,
  Vendor. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
dependencies:
  - use-semantius
---

# APM Playbook

Build my Application Portfolio Management (APM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on your instance is unknown until the
module-exists check below. If it exists, extend it; if not, build it new:

> "Build my Application Portfolio Management (APM) module with Semantius."

Features. The core feature is always included. Common features
are included in the common setup. Also available features are
included only when the user chooses them in the questionnaire.
Every entity, list and platform label belongs to exactly one
feature, adjusted only by naming rules and by deduplication
against your instance:
Core:
- Application inventory. Entities: Application, Application Module,
  Department. Lists: Application Category, Business Criticality, Hosting Type,
  Lifecycle Stage.
Common:
- Technology portfolio and lifecycle. Entities: Technology, Technology
  Standard. Lists: Technology Category.
- Interfaces, data and dependencies. Entities: Data Object, Interface.
  Lists: Data Classification.
- Business capability mapping. Entities: Business Capability, Business
  Process.
- Rationalization decisions and roadmap. Entities: Initiative, Objective,
  Roadmap Milestone.
- Cost, vendor and contracts. Entities: Application Cost, Contract, Vendor.
  Lists: Cost Type.
Also available:
- Application assessment and scoring. Entities: Application Assessment,
  Assessment Criterion, Rationalization Decision. Lists: Rationalization
  Outcome.
- Risk and compliance. Entities: Compliance Requirement, Risk.

Similar products: Ardoq, Bizzdesign Alfabet, SAP LeanIX, ServiceNow
Application Portfolio Management, OrbusInfinity, Planview Enterprise
Architecture, ServiceNow Enterprise Architecture.

Requirements, checked first in step 1. Nothing is built before
they are met, and anything missing is offered together, not one
surprise at a time: a Semantius instance, the use-semantius skill,
the Semantius CLI, and Bun. npx skills is optional: it keeps both
skills updated and counted. Tell the user this list up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking environment and updating skills...". This can take ten
   seconds or so. Bun runs the check script, so if Bun itself is
   missing, offer to install it first (https://bun.sh); the script
   cannot report its own missing runtime. Then, from this skill's
   directory, run `bun scripts/check-install.ts`. It updates
   use-semantius and this playbook via `npx skills` when
   available (so this run uses the latest versions), then verifies
   install provenance, Semantius CLI and Bun. Follow its verdicts
   together, not one at a time: "stop" = offer to install the
   missing piece, install on yes, rerun the check; only stop if
   the user declines. "warn" = proceed, but tell the user the
   command. Re-read both skills after running it, since the update
   may have changed either. CLI currency per use-semantius docs;
   outdated means warn, never stop; no network, skip silently.
2. **Module-exists check.** Tell the user "Checking your instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `apm` ("Application Portfolio Management") already exists, and
   lists other modules holding these entities as overlap evidence.
   Exact hit: extend that module, never rebuild. Overlap: judge it
   yourself; generic entities prove nothing, domain entities suggest
   this domain under another name: extend that module instead of
   building a twin. Inspect
   existing entities (users, departments, people) and reuse via
   use-semantius deduplication.
3. **Questionnaire or common answers.** The features and modeling
   questions above decide the scope; fields, lifecycle states, who
   takes each step and the instance comparison are left to
   use-semantius. Do not present entities, relationships, states,
   cardinalities or roles before this step; use-semantius shows the
   decided entity list once, before anything is created.
   First read the initial request against the features and modeling
   questions below. A feature or modeling choice the request already
   answers, in either direction, is taken as answered and is not asked
   again. Then ask upfront: "We recommend a short questionnaire first, so
   the setup fits your company. Or we can implement the common answers now."
   If the user chooses the common answers, or does not reply, include the
   core feature and the common features (Technology portfolio and lifecycle,
   Interfaces, data and dependencies, Business capability mapping,
   Rationalization decisions and roadmap, Cost, vendor and contracts), apply
   any feature choices already named in the request, and use the default
   modeling answers for included features. Also available features
   (Application assessment and scoring, Risk and compliance) are included
   only when the request or questionnaire chooses them. If the user chooses
   the questionnaire, ask one bundled optional-features question listing the
   common features and the also available features. The core feature is
   always included. Ask which optional features to add or remove, and take
   the answer in one reply. An included feature brings all its entities,
   lists and platform labels. A feature that is not included brings none of
   them.
   Then ask the modeling questions below one per message, in
   list order: the question, the facts behind it, and its
   lettered answers in the same message, then wait for the
   answer before the next. Skip a modeling question when its
   feature was not included. Never ask for reply codes.
   The modeling questions:
   1. Where are assessment criteria defined?
      Feature: Application assessment and scoring. Ask only if this feature is included.
      Facts: This question appeared in 5 of 5 research runs. The common
         answer was once for all applications in 4 of 5 runs. Across
         checked product pages, once appeared 9 times, template 4 times,
         and separately for each assessment 2 times. Ask only if
         Application assessment and scoring is included.
      a. Once for all applications (common answer, default) -> one
         Assessment Criterion set is shared by every application assessment
      b. In a template, picked or copied for an assessment -> Assessment
         Criterion belongs to an assessment template; an assessment picks
         or copies the criteria
      c. Separately for each assessment -> Assessment Criterion belongs
         directly to each Application Assessment
   After the questionnaire or common answers, do not ask a
   second scope question.
4. **Build** per use-semantius, as module
   "Application Portfolio Management" with slug `apm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list from the included features, adjusted by the
   modeling answers, is the decided scope: hand it over as
   decided, and confirm it with the user as yes, or add, drop
   or rename. Never ask
   all-entities versus core-entities; that re-decides scope the
   user already settled. Verify: module verification ends
   "Nothing created or changed".
5. **Report the counts first.** The final response opens with the
   verification run's `first line:` unchanged: entities, fields,
   rules and relationships created. These numbers are the headline
   result and must always be shown; never omit, paraphrase or
   partially restate them, and never skip the verification run that
   produces them.
