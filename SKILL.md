---
name: apm-playbook
description: >-
  Build a free Application Portfolio Management (APM) module on Semantius. Use
  for requests to build an APM, application portfolio, application
  rationalization or app portfolio system, in any wording. Typical entities:
  Application, Department, Vendor, Application Assessment, Application Cost,
  Rationalization Decision, Vendor Contract, Application Responsibility,
  Employee, Application Interface, Department Use, Planned Application Change,
  Application Request, Business Capability, Technology Component. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
---

# APM Playbook

Build an Application Portfolio Management (APM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Application inventory. Entities: Application, Department, Vendor. Enums:
  Application Category, Hosting Type.
- Application assessments. Entities: Application Assessment.
- Application cost tracking. Entities: Application Cost. Enums: Cost
  Category.
- Rationalization decisions. Entities: Rationalization Decision. Enums:
  Disposition.

**Common:**

- Contracts and renewals. Entities: Vendor Contract, Vendor.
- Responsibility assignments. Entities: Application Responsibility,
  Employee. Enums: Responsibility Role.
- Application interfaces. Entities: Application Interface. Enums:
  Integration Method.
- Department usage. Entities: Department Use, Department.
- Application roadmap. Entities: Planned Application Change.
- New application requests. Entities: Application Request, Department.
- Business capability mapping. Entities: Business Capability.
- Technology and end of support. Entities: Technology Component, Vendor.
  Enums: Technology Category.

**Also available:**

- Application retirement. Entities: Retirement Plan.
- Application data mapping. Entities: Application Data Use, Data Object.
  Enums: Data Classification.
- Weighted scoring criteria. Entities: Assessment Criterion, Assessment
  Score, Application Assessment.
- License and subscription tracking. Entities: Software License.
- Application compliance reviews. Entities: Compliance Requirement,
  Compliance Review.
- Application risks. Entities: Application Risk. Enums: Risk Category.
- Portfolio review rounds. Entities: Assessment Request, Portfolio Review,
  Application Assessment.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Application cost tracking: integration, get actual spending from the
  accounting system.
- New application requests: automation, when a request is approved, create
  the application in the inventory.
- Technology and end of support: integration, take over versions and
  end-of-support dates from a technology catalog or the asset management
  tool.
- Application retirement: automation, when a retirement is finished, set
  the application to retired.
- Weighted scoring criteria: automation, when criterion scores change,
  work out the weighted total of the assessment.
- License and subscription tracking: integration, take seats in use from
  the applications or the software asset tool.
- Portfolio review rounds: automation, when a review round starts, create
  a review item for each application in its scope.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Criticality and recovery reviews. Entities: Criticality Review.
- Savings tracking. Entities: Rationalization Decision, Savings Item.
- Unlisted application discovery. Entities: Discovered Application.
- Application budgets. Entities: Application Budget, Application Cost.
- Modernization initiatives. Entities: Modernization Initiative, Planned
  Application Change.
- AI systems in use. Entities: AI System.
- Overlap review. Entities: Overlap Group.
- Usage measurement. Entities: Usage Measurement.
- Application surveys. Entities: Application Survey, Survey Answer, Survey
  Question, Survey Response.
- Inventory data reviews. Entities: Data Review.
- Business process mapping. Entities: Business Process.
- Cost allocation to departments. Entities: Application Cost, Cost
  Allocation, Department.
- Deployment tracking. Entities: Application Deployment, Location.
- Application portfolios. Entities: Application Portfolio.
- Multi-step request approvals. Entities: Application Request, Request
  Approval.
- Business objectives. Entities: Business Objective.
- Technical debt tracking. Entities: Technical Debt Item.
- Technology standards. Entities: Technology Component, Technology
  Standard.
- Retirement checklists. Entities: Checklist Item, Retirement Checklist,
  Retirement Plan, Retirement Step.
- Application module tracking. Entities: Application Module.
- Archived data tracking. Entities: Archived Data Set.
- Contract line items. Entities: Contract Line, Vendor, Vendor Contract.
- Replacement comparison. Entities: Replacement Option, Vendor.
- Application functions. Entities: Application Function.
- Architecture decision records. Entities: Architecture Decision.
- Capability fit ratings. Entities: Business Capability, Capability Fit.
- Target-state scenarios. Entities: Portfolio Scenario, Scenario Change.
- Technology requests. Entities: Technology Request.
- Scoring profiles. Entities: Application Assessment, Assessment
  Criterion, Assessment Score, Profile Criterion, Scoring Profile.
- Function coverage ratings. Entities: Application Function, Function
  Coverage.
- Objective contribution ratings. Entities: Business Objective, Objective
  Support.
- Process dependency ratings. Entities: Business Process, Process Mapping.
- Projects behind planned changes. Entities: Planned Application Change,
  Project.
- Technology standard exceptions. Entities: Standards Exception,
  Technology Component, Technology Standard.
- Technology use per application. Entities: Application Technology,
  Technology Component.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT Service Management (Application, Department, Employee, Location,
  Vendor)
- Software Asset Management (Application, Vendor, Vendor Contract)
- Accounting and Accounts Payable (Department, Vendor, Vendor Contract)
- Procurement (Department, Employee, Vendor, Vendor Contract)
- Project Portfolio Management (Employee, Project)
- Governance, Risk and Compliance (Application, Business Process,
  Compliance Requirement)
- Enterprise Architecture Management (Business Process, Project)
- Third-Party Risk Management (Application, Business Process, Compliance
  Requirement, Vendor, Vendor Contract)
- Identity and Access Management (Application)
- IT Financial Management (Department, Project, Vendor, Vendor Contract)

Similar products: Ardoq, OrbusInfinity, SAP LeanIX, ServiceNow Enterprise
Architecture, BlueDolphin, ABACUS, Bizzdesign Hopex, Essential.

**Notes (modeling facts the build applies):**

- Application and Business Capability are linked many to many.
- Application and Technology Component are linked many to many.
- Application and Vendor Contract are linked many to many.
- Application records its location and the date its entry was last confirmed
  (New York financial services cybersecurity rule).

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

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Criticality and recovery reviews, Savings tracking, Unlisted application
   discovery, Application budgets, Modernization initiatives and 30 more.
   Just ask if you want to see the full list." This is information, not a
   question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Contracts and renewals,
   Responsibility assignments, Application interfaces, Department usage,
   Application roadmap, New application requests, Business capability
   mapping, Technology and end of support), and apply any feature choices
   already named in the request. Also available features (Application
   retirement, Application data mapping, Weighted scoring criteria, License
   and subscription tracking, Application compliance reviews, Application
   risks, Portfolio review rounds) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Application Portfolio Management" with slug `apm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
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

   Before that response, write `apm-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
