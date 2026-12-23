---
name: apm-playbook
description: >-
  Build a free Application Portfolio Management (APM) module on Semantius. Use
  for requests to build an APM, application portfolio, application
  rationalization or app portfolio system, in any wording. Typical entities:
  Application, Department, Vendor, Application Cost, Application Assessment,
  Assessment Criterion, Assessment Score, Initiative, Rationalization
  Decision, Contract. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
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

- Application Inventory. Entities: Application, Department, Vendor.
  Conditional entities: Department Usage (only when modeling question 1 answer
  b is chosen). Lists: Application Category, Business Criticality, Hosting
  Type, Data Classification.

**Common:**

- Application Costs. Entities: Application Cost. Lists: Cost Category.
- Application Assessments. Entities: Application Assessment, Assessment
  Criterion, Assessment Score. Conditional entities: Assessment Response (only
  when modeling question 2 answer b is chosen).
- Rationalization Planning. Entities: Initiative, Rationalization Decision.
  Lists: Disposition.
- Contracts and Renewals. Entities: Contract. Conditional entities: Contract
  Line (only when modeling question 3 answer b is chosen).

**Also available:**

- Integration Mapping. Entities: Application Interface, Data Object. Lists:
  Integration Method.
- Business Capability Mapping. Entities: Business Capability. Conditional
  entities: Capability Support (only when modeling question 4 answer b is
  chosen).
- Risk and Compliance. Entities: Application Risk, Compliance Requirement.
  Conditional entities: Compliance Check (only when modeling question 5 answer
  b is chosen).

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point.

- Technology Lifecycle. Entities: Technology Component.
- Application Requests. Entities: Application Request.
- Business Process Mapping. Entities: Business Process.

Similar products: Ardoq, BlueDolphin, Essential, OrbusInfinity, SAP LeanIX,
ServiceNow Enterprise Architecture.

**Notes (modeling facts the build applies):**

- Application names its business owner and its technical owner in two
  fields. There is no separate entity for application owners.
- Application Assessment carries its assessment date, which shows the round
  it belongs to. There is no separate entity for assessment rounds.
- Department is a shared reference entity owned by Human Resources. Vendor
  and Contract are shared reference entities owned by Procurement.
  Compliance Requirement is a shared reference entity owned by Governance,
  Risk and Compliance. Reuse each one when it is present, create it when it
  is absent, and link to it.
- Application is a shared reference entity owned by Application Portfolio
  Management. Other domains, such as IT Service Management and Software
  Asset Management, link to it.
- GLBA Safeguards Rule, United States, for non-bank financial institutions
  under FTC jurisdiction: identify the systems, data and staff that handle
  customer information and manage them by their importance and risk. For
  these organizations, Application must record its owners, business
  criticality and data sensitivity.
- NYDFS cybersecurity regulation, for financial services companies licensed
  in New York, in effect since November 1, 2025: keep a documented inventory
  of information systems with owner, location, sensitivity, support end date
  and recovery time. For these organizations, Application must have a field
  for each of these.
- HIPAA Security Rule, United States, for health care providers, health
  plans and their business associates: assess the risks to electronic health
  information in every system that holds it and keep the documentation. For
  these organizations, Application must record whether it holds electronic
  health information.
- SOX Section 404, United States, for companies that report to the SEC:
  management assesses internal control over financial reporting each year,
  which needs to know the applications that feed financial reports. For
  these organizations, Application must record whether it feeds financial
  reports.
- Each application has one entry, whatever number of installations it has.
  Hosting and version are fields on Application.
- Each Application Assessment belongs to exactly one Application and is
  deleted with it.
- One shared set of Assessment Criteria applies to every Application
  Assessment.
- Each Application Cost belongs to one Application.
- Application Cost holds the planned and the actual amount in the same
  entry.
- Application Cost holds the full amount for the application and is not
  divided among departments.
- Each Rationalization Decision belongs to exactly one Application. It holds
  the disposition, reason, target date and replacement application.
- There is one current plan. Rationalization Decisions are not grouped into
  alternative scenarios.
- Initiative links directly to the Applications it affects. What happens to
  each application and by when is on its Rationalization Decision.
- Application Interface has its own list and is not a child of an
  Application.
- Each Application Interface links to one source Application and one target
  Application.
- Application Interface links directly to the Data Objects it moves.
  Direction and frequency are fields on Application Interface.
- Application links directly to the Data Objects it holds. Data Object names
  its system of record in a field.
- Application Risk has its own list and links to one or more Applications.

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
   the core feature and the common features (Application Costs, Application
   Assessments, Rationalization Planning, Contracts and Renewals), apply any
   feature choices already named in the request, and use the default
   modeling answers for included features. Also available features
   (Integration Mapping, Business Capability Mapping, Risk and Compliance)
   are included only when the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask one bundled optional-features
   question listing every optional feature with the entities it holds, the
   common features marked as common. The core feature is always included and
   is not listed. Take the answer in one reply: "all", "none", "common", or
   the features the user wants. With one optional feature, ask in the
   singular. An included feature brings all its entities, lists and platform
   labels. Its conditional entities are created only when the named modeling
   answer is chosen. A feature that is not included brings none of them.

   Then ask the modeling questions below one per message, in list order: the
   question, the line under it when there is one, and the texts of its
   lettered answers in the same message, never their Builds lines, then wait
   for the answer before the next. Skip a modeling question when its feature
   was not included. Never ask for reply codes.

   **Modeling question 1: Do you need to know how many people use an
   application in each department and how important it is there?**

   - **a.** No, just which departments use it

     Builds: Application links directly to the Departments that use it; no
     linking entity is added.

   - **b.** Yes, for each department

     Builds: Adds Department Usage between Application and Department, with
     number of users and importance.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 2: Do the business owner and the technical owner fill
   in one assessment together?**

   Choose separate answers if you want to see where the two disagree.

   - **a.** Yes, one shared assessment

     Builds: Application Assessment has many Assessment Scores; all scores
     sit on the one assessment.

   - **b.** No, each answers separately

     Builds: Adds Assessment Response per person, with its own status, under
     Application Assessment; Assessment Scores belong to the response.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 3: Do you track quantity, price and dates separately
   for each application on a contract?**

   Separate tracking helps when one contract covers several applications
   with different terms.

   - **a.** No, just which applications it covers

     Builds: Contract links directly to the Applications it covers; no
     linking entity is added.

   - **b.** Yes, for each application

     Builds: Adds Contract Line between Contract and Application, with
     quantity, price and dates.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 4: Do you rate how well an application supports each
   business capability?**

   Ask only if Business Capability Mapping is included.

   A business capability is something your organization does, such as hiring
   or billing.

   - **a.** No, just which ones it supports

     Builds: Application links directly to the Business Capabilities it
     supports; no linking entity is added.

   - **b.** Yes, with a rating for each

     Builds: Adds Capability Support between Application and Business
     Capability, with fit rating, importance and dates.

   **a** is the common answer and applies if you don't answer.

   **Modeling question 5: Do you check and document whether each application
   meets the rules that apply to it?**

   Ask only if Risk and Compliance is included.

   Choose the checks if auditors or customers ask you for proof.

   - **a.** No, just which rules apply

     Builds: Application links directly to the Compliance Requirements that
     apply to it; no linking entity is added.

   - **b.** Yes, with status, date and evidence

     Builds: Adds Compliance Check between Application and Compliance
     Requirement, with status, date and evidence.

   **a** is the common answer and applies if you don't answer.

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
