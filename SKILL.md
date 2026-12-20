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
---

# APM Playbook

Build an Application Portfolio Management (APM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new. The user's request, in domain-name-only form:

> "Build my Application Portfolio Management (APM) module with Semantius."

Features. The core feature is always included. Common features
are included in the common setup. Also available features are
included only when the user chooses them in the questionnaire.
Every entity, list and platform label belongs to exactly one
feature, adjusted only by naming rules and by deduplication
against the user's instance. A conditional entity belongs to its
feature and is created only when the named modeling answer is
chosen.

**Core:**

- Application inventory. Entities: Application, Application Module,
  Department. Lists: Application Category, Business Criticality, Hosting Type,
  Lifecycle Stage.

**Common:**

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

**Also available:**

- Application assessment and scoring. Entities: Application Assessment,
  Assessment Criterion, Rationalization Decision. Conditional entities:
  Assessment Template (only when modeling question 1 answer b is chosen).
  Lists: Rationalization Outcome.
- Risk and compliance. Entities: Compliance Requirement, Risk.

Similar products: Ardoq, Bizzdesign Alfabet, SAP LeanIX, ServiceNow
Application Portfolio Management, OrbusInfinity, Planview Enterprise
Architecture, ServiceNow Enterprise Architecture.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `apm` ("Application Portfolio Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common answers.** The features above and the
   modeling questions below decide the scope. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features and modeling
   questions below. A feature or modeling choice the request already
   answers, in either direction, is taken as answered and is not asked
   again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common answers now."

   If the user chooses the common answers, or gives no preference, include
   the core feature and the common features (Technology portfolio and
   lifecycle, Interfaces, data and dependencies, Business capability
   mapping, Rationalization decisions and roadmap, Cost, vendor and
   contracts), apply any feature choices already named in the request, and
   use the default modeling answers for included features. Also available
   features (Application assessment and scoring, Risk and compliance) are
   included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask one bundled optional-features
   question listing the common features and the also available features. The
   core feature is always included. Ask which optional features to add or
   remove, and take the answer in one reply. An included feature brings all
   its entities, lists and platform labels. Its conditional entities are
   created only when the named modeling answer is chosen. A feature that is
   not included brings none of them.

   Then ask the modeling questions below one per message, in list order: the
   question, the facts behind it, and its lettered answers in the same
   message, then wait for the answer before the next. Skip a modeling
   question when its feature was not included. Never ask for reply codes.

   **Modeling question 1: Where are assessment criteria defined?**

   Ask only if Application assessment and scoring is included.

   Facts: The similar products listed above most often define assessment
   criteria once and reuse them across assessments. Templates and separately
   defined criteria also appear.

   - **a.** Once for all applications (common answer, default) → one
     Assessment Criterion set is shared by every application assessment
   - **b.** In a template, picked or copied for an assessment → adds
     Assessment Template. Assessment Criterion belongs to an Assessment
     Template, and an assessment picks or copies the criteria
   - **c.** Separately for each assessment → Assessment Criterion belongs
     directly to each Application Assessment

   After the questionnaire or common answers, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Application Portfolio Management" with slug `apm`, exactly
   that name and slug, so the next run's check finds it. The
   decided entity list, adjusted by the modeling answers, is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
