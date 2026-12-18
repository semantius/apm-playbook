---
name: apm-playbook
description: >-
  Build a free Application Portfolio Management (APM) module on Semantius. Use
  for requests to build an APM, application portfolio, application
  rationalization or app portfolio system, in any wording. Typical entities:
  Application, Business Capability, Technology Component, Application
  Interface, Data Object, Vendor. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
dependencies:
  - use-semantius
---

# APM Playbook

Build my Application Portfolio Management (APM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on your instance is unknown until the
module-exists check below. If it exists, extend it; if not, build it new:

> "Help me build an app to see every application we run, score what it is
> worth, and decide what to keep, fix, or retire. Build my Application
> Portfolio Management (APM) module with Semantius."

Entities: the module's entity list and the scope when every
recommended answer is taken, adjusted only by naming rules and by
deduplication against your instance:
Application, Business Capability, Technology Component, Application
Interface, Data Object, Vendor.

Similar products: ServiceNow Enterprise Architecture, SAP LeanIX, Ardoq, Bizzdesign Alfabet, Bizzdesign Hopex.

Notes (modeling facts the build applies):
- A business capability map is a view over hierarchical Business Capability
  entities, not an entity.
- Total cost of ownership is computed from cost components, never entered as a
  total.
- Functional fit, technical fit and business criticality are fields on
  Application; the TIME category (Tolerate, Invest, Migrate, Eliminate) is
  derived from functional and technical fit.
- Lifecycle is dated phases on Application; vendor end-of-support dates belong
  to Technology Component, not Application.
- SaaS is a hosting type on Application, not a separate entity.
- An Application Interface has a provider application and consumer
  applications.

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
3. **Decisions.** The entities above decide the scope; fields,
   lifecycle states, who takes each step, lists and the instance
   comparison are left to use-semantius. Ask only the decisions. Do not present entities,
   relationships, states, cardinalities or roles; use-semantius
   shows the entity list once, before anything is created. First
   read the initial request against the decisions below: a decision
   the request already answers, in either direction, is taken as
   answered and is not asked again. Then ask upfront, counting only
   the decisions still open and naming the ones taken from the
   request: "There are N decisions where implementations diverge.
   Take the recommended options, or decide each yourself? We
   recommend deciding: the tailored model fits better." If the
   request answered all 7, ask nothing. A reply that takes the
   recommended options, or no reply at all, applies every
   recommended answer to the open decisions. Deciding = one
   decision per message, in list order: the question, the facts
   behind it, and its lettered options in the same message, then
   wait for the answer before the next. Never present all
   decisions at once and never ask for reply codes like 1a 2b;
   each question carries its own context, because facts shown
   earlier are lost by the time the question is read. The
   decisions are the scope: after them, no second scope
   question, in particular no all-entities versus
   core-entities split; that re-decides what the answers
   already decided. The list:
   1. Data layer modeled, or interfaces only?
      Facts: Data Object is first-class in all five: Information Object,
         Data Object, Data Entity, Business Object, Business Data.
      a. Data layer modeled (recommended) → Data Object stays in the entity
         list; interfaces link the data objects they exchange
      b. Interfaces only → removes Data Object; exchanged data is described
         in fields on Application Interface
   2. Vendor as its own entity, or a name on the application?
      Facts: Provider or Vendor is an entity in SAP LeanIX, Ardoq and
         Bizzdesign Alfabet; ServiceNow keeps vendor on cost lines.
      a. Vendor entity (recommended) → Vendor stays in the entity list
      b. Name only → removes Vendor; vendor name fields on Application and
         Technology Component
   3. Yearly cost and budget records, or cost fields only?
      Facts: Cost records by year and type in ServiceNow, Alfabet and Hopex;
         cost fields with computed total in LeanIX and Ardoq. The total
         is computed everywhere.
      a. Cost fields only (recommended, unless the prompt asks for license
         and subscription costs or budget planning) → no entity added;
         licensing, maintenance and support cost fields on Application,
         total computed
      b. Cost records → adds Application Cost, one row per application,
         year and cost type, with budget and actual amounts
   4. Contracts and licenses tracked, or not?
      Facts: Contract is an entity in LeanIX and Alfabet, an add-on in
         Ardoq, absent from ServiceNow APM and not established in Hopex.
      a. Not tracked (recommended, unless the prompt asks for license and
         subscription costs) → no entity added
      b. Tracked → adds Contract, linked to Application and Vendor, with
         renewal dates and license counts
   5. Assessment history kept, or current scores only?
      Facts: ServiceNow stores assessment scores; LeanIX and Ardoq feed
         surveys into fields; no vendor keeps a dated assessment history
         as core.
      a. Current scores only (recommended) → no entity added; fit and
         criticality fields on Application hold the latest assessment
      b. History kept → adds Application Assessment, one row per assessment
         with date, assessor and scores; Application fields hold the latest
         values
   6. Keep, fix or retire plan only, or track the projects that carry it
      out?
      Facts: Initiative or Demand exists in all five, but as strategy and
         project records beside the portfolio, not inside it.
      a. Plan only (recommended) → no entity added; planned keep, fix or
         retire decision, target date and reasoning fields on Application
      b. Track the projects → adds Initiative, linked to the applications
         it changes, with owner, dates and expected savings
   7. AI agents and copilots in the portfolio, or not?
      Facts: No vendor has a standalone AI Agent portfolio entity: subtype
         of Application in LeanIX, classification in Ardoq, AI Use Case
         classes in Bizzdesign, outside APM in ServiceNow.
      a. Not tracked (recommended, unless the prompt asks for AI agents) →
         no entity added, no AI fields
      b. As applications → no entity added; Application gains a type
         (including AI Agent) and AI risk and owner fields
      c. Separate entity → adds AI Agent, linked to the applications and
         data it uses, with owner and approval status
4. **Build** per use-semantius, as module
   "Application Portfolio Management" with slug `apm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list above, adjusted by the decision answers, is the
   decided scope: hand it over as decided, and confirm it with
   the user as yes, or add, drop or rename. Never ask
   all-entities versus core-entities; that re-decides scope the
   user already settled. Verify: module verification ends
   "Nothing created or changed".
5. **Report the counts first.** The final response opens with the
   verification run's `first line:` unchanged: entities, fields,
   rules and relationships created. These numbers are the headline
   result and must always be shown; never omit, paraphrase or
   partially restate them, and never skip the verification run that
   produces them.
