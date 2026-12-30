# Ed-Fi RFC 31: Validations API

Product: Ed-Fi Validations API \
Affects: New API specification; Ed-Fi Data Standard (official extension) \
Obsoletes: -- \
Obsoleted By: -- \
Status: Draft \
Author: Jon Hickam

December 11, 2026

## Synopsis

This Request for Comments (RFC) includes materials that describe a proposed
Ed-Fi specification. This draft material is intended to support review and
comment; users of this material are advised that this work is still under
development.

RFC 31 proposes a standard **Validations API** that lets source systems, such
as a Student Information System (SIS), retrieve the results of level 2 data
validations: business rules that are evaluated asynchronously, after data has
been submitted to an Ed-Fi API. The API exposes the validation rules, the rule
sets that group them, the validation runs, and the validation results those
runs produce.

Following the
[Technical Advisory Group (TAG) recommendation of June 24, 2026](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54#discussioncomment-17435395),
the design starts from the Wisconsin Department of Public Instruction (DPI)
Validations API, incorporates principles from EdGraph's Validation Results API,
and keeps the core of the 2019 special interest group design as revised by the
TAG in 2021 (referred to below as **the 2021 design**). This RFC describes the
resulting model, the result signature used to recognize the same issue across
runs, and every difference from those three sources.

* **Breaking change:** this is a new specification, but it is a breaking change
  for both implementations in production: Wisconsin DPI's Validations API and
  EdGraph's validation product.
  The differences are listed in
  [Differences from the Wisconsin DPI Validations API](#differences-from-the-wisconsin-dpi-validations-api)
  and [Differences from the EdGraph Validation Results API](#differences-from-the-edgraph-validation-results-api);
  each team plans its own migration.
* **Scope:** results about records in an Ed-Fi API only. Whether to go further
  is the first question for the community; see [Q1](#questions-for-the-community).
* **Target release:** to be determined.
* **Comments:** on the
  [roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54);
  see [How to Respond](#how-to-respond).

## Overview

Level 2 validations find data that passes the Ed-Fi API's own checks but
breaks a state or district business rule once it is in the Operational Data
Store (ODS) or the Ed-Fi Data Management Service (DMS). Today they are usually
run by a stand-alone application that reports errors in its own dashboard or
portal, separate from the system where the data is entered and must be fixed.

The Validations API standardizes how those results are shared, so that a SIS
can retrieve the errors for the data it submitted and present them to the user
responsible for fixing them, in the screens where that user already works.
Expected benefits:

* Errors reach the person who can fix them, usually within a day of data entry.
* Earlier correction means fewer cascading errors and fewer last-minute fixes
  before a collection closes.
* Less need for separate validation portals, with their own licensing,
  infrastructure and sign-ins.
* A shared vocabulary for rules and results across implementations.

The Validations API is modeled as an Ed-Fi extension. Rules, rule sets, runs
and results are Ed-Fi resources: the Ed-Fi API host stores them in the ODS or
DMS and serves them like any other resource, with the same authorization. A
validation engine reads the data it checks through the API and writes its runs
and results back through the API; a SIS reads the results. A host may instead
implement the same resources as a pass-through, as the 2021 design proposed;
see [Stored as Ed-Fi Resources, or Passed Through](#stored-as-ed-fi-resources-or-passed-through).

```mermaid
sequenceDiagram
    participant Client as API Client (SIS, Assessment, etc.)
    participant EdFi as Ed-Fi API
    participant Engine as Validation Engine

    Client->>EdFi: POST/PUT data
    Engine->>EdFi: Read data (scheduled run)
    Engine->>Engine: Evaluate rules
    Engine->>EdFi: POST /validationRuns and /validationResults
    Client->>EdFi: GET /validationResults
    EdFi->>EdFi: Authorize request
    EdFi-->>Client: Results for the client's education organizations
```

## Use Cases

### Showing Errors in the SIS

A district's SIS submits data to a statewide Ed-Fi API. Overnight, the state's
validation engine evaluates its rules. The next day, the SIS retrieves the
results for its education organizations and shows each error, with the rule's
description and help link, next to the record that needs correcting.

### Recognizing Repeat Issues

Until the data is corrected, each nightly run flags the same record for the
same rule again. The SIS uses the result signature to recognize the repeat, so
that it does not raise a new alert, and so that an issue a user has already
acknowledged stays acknowledged.

### Sharing and Collaborating on Rules

The 2019 special interest group agreed that validation rules should be
community-sourced and shareable. Because `ValidationRule` is a resource of its
own, the API gives that sharing a formal mechanism. Specifically, it
facilitates these use cases:

* **A state publishes its rules.** A state education agency (SEA) publishes its
  level 2 rules through the API, with their descriptions, severity, category,
  help links and, where it chooses, the validation logic. Districts and
  vendors can read the rules before any data is submitted, build checks into
  their own systems, and see from a rule's status, where the publisher
  provides one, whether it is active or retired.
* **Districts share rules with each other.** A district that has written a
  useful rule can publish it under its own `ruleNamespace`. Another district can
  adopt it, and `externalRuleIdentifier` records where the rule came from.
* **The community maintains a common repository.** The Ed-Fi community can
  maintain a shared repository of the most common level 2 errors seen across
  Ed-Fi implementations, published in the same format. States and districts
  can start from that set rather than writing every rule from scratch, and
  point back to it with `externalRuleIdentifier`.

## Model

### Entity Relationship Overview

```mermaid
erDiagram
    ValidationRule {
        string RuleIdentifier "I"
        string RuleNamespace "I, renamed from RuleSource"
        string Description "R"
        descriptor ValidationRuleStatus "O, was required, renamed from RuleStatus"
        descriptor ValidationSeverity "O, was required, renamed from Severity"
        string ShortDescription "O"
        string HelpUrl "O"
        descriptor ValidationRuleCategory "O, NEW, replaces Category"
        string ExternalRuleIdentifier "O, renamed from ExternalRuleId"
        descriptor ValidationLogicType "O"
        string ValidationLogic "O"
    }
    ValidationRuleSet {
        string RuleSetIdentifier "I, NEW"
        string RuleSetNamespace "I, NEW"
        string Name "R, NEW"
        reference ValidationRule "RC, NEW"
        string Description "O, NEW"
    }
    ValidationRun {
        string RunIdentifier "I"
        string RunNamespace "I, NEW"
        datetime RunStartDateTime "R"
        descriptor ValidationRunStatus "R, renamed from RunStatus"
        datetime RunFinishDateTime "O"
        string Host "O, now the Ed-Fi API base URL"
        string ValidationEngine "O"
        reference ValidationRuleSet "O, NEW"
        reference EducationOrganization "O"
    }
    ValidationResult {
        reference ValidationRun "I, was optional"
        integer ResultSequenceNumber "I, replaces ResultIdentifier"
        reference ValidationRule "R"
        reference EducationOrganization "R"
        string Resource "R, was optional, renamed from ResourceType"
        string ResourceId "R, was optional, now the resource identifier"
        reference Student "O"
        reference Staff "O"
        string Namespace "O"
        common AdditionalContext "OC"
    }
    AdditionalContext {
        string IdentificationCode "I, was optional"
        string CustomizationValue "O"
    }
    EducationOrganization {
        integer EducationOrganizationId "I"
    }
    Student {
        string StudentUniqueId "I"
    }
    Staff {
        string StaffUniqueId "I"
    }
    ValidationRuleSet }o--|{ ValidationRule : "contains"
    ValidationRuleSet |o--o{ ValidationRun : "is executed by"
    ValidationRule ||--o{ ValidationResult : "raises"
    ValidationRun ||--o{ ValidationResult : "produces"
    ValidationResult ||--o{ AdditionalContext : "has"
    EducationOrganization ||--o{ ValidationResult : "owns"
    EducationOrganization |o--o{ ValidationRun : "scopes"
    Student |o--o{ ValidationResult : "is the subject of"
    Staff |o--o{ ValidationResult : "is the subject of"
```

> **Notation:** `I` = identity / key · `R` = required · `O` = optional · `C` = collection (`RC`/`OC`) · flags: `NEW`, and inline notes for renames and other changes, mark changes from the Wisconsin DPI baseline. `EducationOrganization`, `Student` and `Staff` are core Ed-Fi entities, shown with their keys only. The diagram and the field tables below use model names, as other Ed-Fi RFCs do: references are named after the entity (`EducationOrganization`) and descriptors without the `Descriptor` suffix. The rest of this RFC uses the API field names, such as `educationOrganizationReference` and `validationSeverityDescriptor`.

### ValidationRule

A business rule that a validation engine evaluates.

#### ValidationRule Identity

| Field | Type | Description |
| --- | --- | --- |
| `ruleIdentifier` | String (100) | The identifier of the rule within its namespace. |
| `ruleNamespace` | String (5–255) | The namespace of the organization that publishes the rule, as a URI, for example `uri://dpi.wi.gov`. Lets rules from more than one publisher exist side by side. See [Rules, Rule Sets and Runs Are Keyed on a Namespace](#rules-rule-sets-and-runs-are-keyed-on-a-namespace). |

#### ValidationRule Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | String (4000) | Yes | What the rule checks. |
| `shortDescription` | String (1024) | No | A short form of the description. |
| `helpUrl` | String (5–255) | No | A link to more information about the rule and how to resolve it. |
| `ValidationRuleStatus` | Descriptor | No | The status of the rule. Examples include: Active, Under Analysis, Inactive, Deprecated. See [Q11](#questions-for-the-community). |
| `ValidationSeverity` | Descriptor | No | How serious a result of this rule is. Examples include: Warning, Minor Validation Error, Major Validation Error. See [Q11](#questions-for-the-community). |
| `ValidationRuleCategory` | Descriptor | No | The subject-matter category of the rule. Examples include: Student, Finance, Staff. See [Q14](#questions-for-the-community). |
| `externalRuleIdentifier` | String (100) | No | The rule's identifier in another system, such as a state-maintained rules repository or the community repository. |
| `ValidationLogicType` | Descriptor | No | The language the validation logic is written in. Examples include: SQL, Pseudo-code. |
| `validationLogic` | String (4000) | No | The code or pseudo-code that finds the validation errors. |

### ValidationRuleSet

A named group of rules that are run together, for example "Nightly student
checks" or "Fall collection, final certification". This is the concept EdGraph
calls a Job; see [Rule Sets](#rule-sets).

#### ValidationRuleSet Identity

| Field | Type | Description |
| --- | --- | --- |
| `ruleSetIdentifier` | String (100) | The identifier of the rule set within its namespace. |
| `ruleSetNamespace` | String (5–255) | The namespace of the organization that maintains the rule set, as a URI, for example the state, a district or the community repository. |

#### ValidationRuleSet Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String (255) | Yes | The name of the rule set. |
| `description` | String (4000) | No | What the rule set is for and when it is run. |
| `ValidationRule` | Reference collection | Yes | The rules in the set (`ruleIdentifier`, `ruleNamespace`). A rule can belong to more than one rule set, and a rule set can contain rules from more than one namespace. |

### ValidationRun

One execution of a set of rules by a validation engine.

#### ValidationRun Identity

| Field | Type | Description |
| --- | --- | --- |
| `runIdentifier` | String (100) | The identifier of the run within its namespace. |
| `runNamespace` | String (5–255) | The namespace of the organization that operates the validation engine, as a URI. Keeps run identifiers from different engines, such as Wisconsin's separate SIS and finance engines, from colliding. |

#### ValidationRun Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `runStartDateTime` | DateTime | Yes | When the run started. |
| `runFinishDateTime` | DateTime | No | When the run finished. |
| `ValidationRunStatus` | Descriptor | Yes | The status of the run. Examples include: Running, Finished, Stopped-Manual, Stopped-Error, Invalidated. See [Results Are an Append-Only Log](#results-are-an-append-only-log). |
| `host` | String (5–255) | No | The base URL of the Ed-Fi API whose data the run evaluated, as published in that API's Discovery API, so that a result's `{resource}/{resourceId}` can be resolved against it. |
| `validationEngine` | String (100) | No | The validation engine that performed the run. |
| `ValidationRuleSet` | Reference | No | The rule set the run executed (`ruleSetIdentifier`, `ruleSetNamespace`). Optional, so that a run can evaluate rules that are not grouped into a set. |
| `EducationOrganization` | Reference | No | The education organization the run was performed for. See [Q12](#questions-for-the-community). |

### ValidationResult

One issue that a rule found, about one record in the Ed-Fi API.

#### ValidationResult Identity

| Field | Type | Description |
| --- | --- | --- |
| `ValidationRun` | Reference | The run that produced the result (`runIdentifier`, `runNamespace`). See [Results Are Written Only by Validation Engines](#results-are-written-only-by-validation-engines). |
| `resultSequenceNumber` | Integer (64-bit) | The number of this result within its run, assigned by the validation engine from an increasing sequence when the result is created. Together with the run, an artificial key for the result. A later run that flags the same issue produces a new `resultSequenceNumber`; see [Result Signature](#result-signature). Not an Ed-Fi change version; see [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |

#### ValidationResult Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ValidationRule` | Reference | Yes | The rule that raised the result (`ruleIdentifier`, `ruleNamespace`). |
| `EducationOrganization` | Reference | Yes | The education organization the result belongs to, used to authorize and route it. See [Education Organization Is Required](#education-organization-is-required). |
| `resource` | String (128) | Yes | The Ed-Fi API resource the result is about, as its pluralized endpoint path, for example `/ed-fi/studentSectionAssociations`. See [Resources Are Referenced as Pluralized Endpoints](#resources-are-referenced-as-pluralized-endpoints). |
| `resourceId` | String (255) | Yes | The resource identifier (`id`) of the record the result is about. |
| `Student` | Reference | No | The student the result is about, when there is one. |
| `Staff` | Reference | No | The staff member the result is about, when there is one. Whether results should reference other people, such as contacts and candidates, is [Q13](#questions-for-the-community). |
| `namespace` | String (5–255) | No | A namespace for further limiting and routing results, carried over from Wisconsin. Separate from `ruleNamespace` and `runNamespace`; whether to keep it is an open question, see [Q10](#questions-for-the-community). |
| `AdditionalContext` | Common collection | No | The details used to evaluate the rule, as name and value pairs. In the API, the list is named `additionalContexts`. |

`resource` and `resourceId` are required because every result is about one
record in the Ed-Fi API. This depends on the scope this RFC proposes; see
[Q1](#questions-for-the-community).

#### AdditionalContext

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `identificationCode` | String (1024) | Yes | The name of a value used to evaluate the rule, for example the name of a field. Identifies the pair within the result, so each name appears at most once per result. |
| `customizationValue` | String (4000) | No | The value itself. |

### New Descriptors

| Descriptor | Used by | Example values |
| --- | --- | --- |
| `ValidationRuleStatusDescriptor` | `ValidationRule` | Active, Under Analysis, Inactive, Deprecated |
| `ValidationSeverityDescriptor` | `ValidationRule` | Warning, Minor Validation Error, Major Validation Error |
| `ValidationRuleCategoryDescriptor` | `ValidationRule` | Student, Finance, Staff |
| `ValidationLogicTypeDescriptor` | `ValidationRule` | SQL, Pseudo-code |
| `ValidationRunStatusDescriptor` | `ValidationRun` | Running, Finished, Stopped-Manual, Stopped-Error, Invalidated |

## Result Signature

A validation engine typically runs the same rules again and again, for example
every night. Until the underlying data is corrected, each run flags the same
record for the same rule again. A consuming system, such as a SIS, needs to
recognize that a result reports an issue it has already seen, rather than a new
one, especially when a user has already acknowledged or suppressed it.

The **result signature** identifies an issue across runs. It is the
combination of:

| Field | What it identifies |
| --- | --- |
| `validationRuleReference.ruleIdentifier` | The rule that raised the result. |
| `validationRuleReference.ruleNamespace` | The namespace of the rule's publisher. Rules are keyed on both fields, so the same `ruleIdentifier` can exist in more than one namespace. |
| `resource` | The Ed-Fi API resource the result is about, as its pluralized endpoint path, for example `/ed-fi/studentSectionAssociations`. See [Resources Are Referenced as Pluralized Endpoints](#resources-are-referenced-as-pluralized-endpoints). Any resource can appear here, including extensions. |
| `resourceId` | The resource identifier (`id`) of the record the result is about, as the Ed-Fi API returns it. Earlier Ed-Fi API guidelines called this identifier a universally unique identifier (UUID); the [4.0 guidelines](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#resource-identifiers) call it a unique identifier and do not prescribe its format. |

All four fields are required, so every result has a complete signature.

Notes:

* **`resultSequenceNumber` is not part of the signature.** It is an artificial
  key for one result. A later run that flags the same issue produces a new
  `resultSequenceNumber`, so it cannot be used to match results across runs.
  The same is true of a result's API `id`.
* **Why `resourceId` is the resource identifier and not a natural key.** Many
  resources have composite natural keys. A `studentSectionAssociation`, for
  example, is identified by the student, the five parts of the section's key,
  and a begin date, which do not fit one field in a consistent way. Every
  resource has a resource identifier, so the signature has the same shape for
  every resource, and a client can retrieve the record at
  `{resource}/{resourceId}` on the API given by the run's `host`.
* **Why `resourceId` is in the signature.** One rule can raise many results
  in the same run, one for each record it flags. Each of those results has a
  different `resourceId`, so the rule alone cannot tell them apart; the
  resource identifier is what distinguishes them. The
  [rule-writing guidelines](#writing-rules) make sure a rule never flags the
  same record twice in a run.
* **Why `resource` is included.** The guidelines do not require a resource
  identifier to be unique across all resources, so `resourceId` alone may not
  identify the record.
* **Updates keep the signature; delete and re-create does not.** The
  guidelines require a resource identifier to be immutable, so correcting
  other fields on the record keeps the same `resourceId`. If the record is
  deleted and re-created, it receives a new resource identifier, and its next
  result appears as a new issue.
* **What the consuming system does with the signature is out of scope**, as in
  the 2021 design: for example, de-duplication, acknowledgement, suppression,
  and tracking whether an issue has been resolved.

## Writing Rules

These guidelines keep the result signature unique, and apply to every rule
published under this specification:

1. **Every result is about exactly one record.** A result has a single
   `resource` and `resourceId`, and a rule flags a given record at most once
   per run.
2. **An aggregate rule flags the record the rule is about.** For example, for
   the rule "every active section must have at least one student", the result
   is about the **section** (`/ed-fi/sections` and the section's
   `resourceId`), even though the fix will usually be to add
   `studentSectionAssociation` records. The section is the record that breaks
   the rule; the rule's description and help link can explain which other
   records the fix involves.
3. **One check per rule.** If a record can fail in more than one way, such as
   two different missing fields, each way is a separate rule, with its own
   identifier, severity and help link. The consuming system can then track and
   resolve each issue on its own.
4. **Engines enforce this.** A validation engine never writes two results with
   the same signature in one run.

## Design Decisions

### Education Organization Is Required

Every `ValidationResult` requires an `educationOrganizationReference`, to help
prevent data breaches. Validation results identify students and staff and carry
details about their records, so they need the same
education-organization-based authorization as the rest of the Ed-Fi API.
Without an education organization, a client authorized for one district could
read results about students in another. The 2021 design made it required for
the same reason, and Wisconsin requires it in practice.

A single-tenant deployment that does not need to divide results by education
organization, such as EdGraph's, can default it to the district's
`educationOrganizationId`. Defaulting to the SEA's `educationOrganizationId`
is not recommended in a statewide deployment: only clients authorized at the
state level could then read the results, which defeats the purpose of showing
errors in each district's SIS.

### `resource` Instead of `resourceType`

Ed-Fi specifications already name this concept `resource`, with the API path as
its value: the Discovery API `dependencies` list and OAuth token introspection
both use `"resource": "/ed-fi/students"`. Using the same name and format lets a
host check the value against its Discovery `dependencies` list, extensions
included.

### Resources Are Referenced as Pluralized Endpoints

Wherever this specification refers to an Ed-Fi API resource, the value is the
resource's **pluralized endpoint path**: the project's endpoint name followed
by the resource's collection name, exactly as it appears in the API URL and in
the Discovery API `dependencies` list.

| Correct | Not valid |
| --- | --- |
| `/ed-fi/students` | `Student`, `students`, `edFi.Student`, `EdFi.Student` |
| `/ed-fi/studentSectionAssociations` | `StudentSectionAssociation`, `edFi.StudentSectionAssociation` |
| `/ed-fi/gradeLevelDescriptors` | `GradeLevelDescriptor` |
| `/tpdm/candidates` (an extension) | `Candidate`, `tpdm.Candidate` |

Rationale:

* **One form for everyone.** Earlier designs and implementations used entity
  names, schema-qualified names and endpoint paths interchangeably, so the
  same resource could be written several ways. Consuming systems had to
  normalize the values before they could filter or match them.
* **It is the form clients already use.** A client calls
  `{dataManagementApi}` + `resource` + `/` + `resourceId` to retrieve the
  record, with no translation.
* **It can be checked.** The host can confirm the value is a path in its own
  Discovery `dependencies` list, extensions included.
* **It keeps the project.** The `/ed-fi/` or extension prefix tells core
  resources apart from extension resources that share an entity name.

### Stored as Ed-Fi Resources, or Passed Through

This RFC models the Validations API as an Ed-Fi extension. Rules, rule sets,
runs and results are ordinary Ed-Fi resources, generated from the extension's
MetaEd model, and the host stores them in the ODS or DMS:

* **No new infrastructure.** A host deploys the extension like any other and
  gets storage, paging, change queries and education-organization
  authorization for validation results without building a separate service.
* **Engines write through the API.** A validation engine is an API client
  with a claim set that allows it to write runs and results. It needs no
  direct access to the host's database.
* **One contract.** Every host exposes the same resources, generated from the
  same model, whatever engine produces the results.

A host may still implement the same resources as a **pass-through**, as the
2021 TAG subgroup proposed: the host publishes the endpoints and authorizes
each request, and routes it to a separate validation service that keeps the
results in its own store, the way the Identity API works. This suits a host
that already runs a validation product with its own storage, such as
Wisconsin's or EdGraph's. A client cannot tell the difference: the paths,
fields, keys and authorization are the same either way.

### Results Are Written Only by Validation Engines

Results are created only by validation engines; other API clients, such as a
SIS, read them but do not post them. The host enforces this with claim sets:
only an engine's claim set grants write access to runs and results. Any other
system that produces results, such as a separate data-quality tool, acts as a
validation engine: it records its own runs under its own namespace, and its
results reference those runs. For that reason every result references the run
that produced it.

### Results Are Keyed on a Sequence Number

`ValidationResult` is keyed on its run (`runIdentifier` + `runNamespace`) and
`resultSequenceNumber`, a 64-bit increasing integer that the validation engine
assigns when it creates the result. A result is written once and keeps its
number.

* **Unique within the run, not globally.** A host can have more than one
  validation engine, as Wisconsin has for SIS and finance data, each with its
  own sequence. Because each engine records its runs under its own
  `runNamespace`, their numbers cannot collide, and the engines do not need to
  share a sequence. An engine may continue one sequence across runs or start
  again for each run.
* **Small enough for every host.** The key is the run's two fields and an
  integer. A key made of the run and the result signature would also be
  unique, but at more than 1,000 characters it would exceed SQL Server's
  limit on primary key size in the ODS/API.

* **An artificial key, by exception.** The Ed-Fi API Design Guidelines require
  resources to be created with and retrievable by
  [natural keys](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#natural-keys),
  "as opposed to a synthetic key". A validation result has no natural key of
  its own: its signature is the same in every run that flags the issue, so
  the signature cannot identify one result. Results are also never created by
  API clients, so no client needs to address a result by its key before it
  exists. This RFC therefore makes an exception for `ValidationResult`.
* **The engine assigns it.** Because only engines create results, the engine
  can take the number from its sequence on insert, under a run it recorded.
* **Results become visible when their run finishes.** A sequence number
  assigned on insert does not by itself guarantee that results become visible
  in order: if two inserts are concurrent, number 101 can commit after 102,
  and a client that has already read 102 would miss 101. To avoid this, a
  host makes a run's results visible only once the run's status is Finished.
  A client retrieves results run by run, and within a finished run the
  numbers no longer change. This meets the 2021 design's requirement that
  results never become visible out of order. See also
  [Q5](#questions-for-the-community).
* **It is not an Ed-Fi change version.** An Ed-Fi `changeVersion` comes from a
  single sequence shared by every resource in the host's database, changes on
  every write, and is read through `availableChangeVersions` and the
  `minChangeVersion` and `maxChangeVersion` parameters. `resultSequenceNumber`
  belongs only to validation results, comes from the validation engine's own
  sequence, is unique only within its run, and does not change. To keep the two apart, it does not use the
  words "change" or "version", and any filter on it has its own name, such as
  `minResultSequenceNumber`.
* **It does not identify an issue.** Each run gives the same issue a new
  number; the [Result Signature](#result-signature) matches issues across
  runs.

### Results Are an Append-Only Log

Results are never updated or deleted. Each run adds its results, and earlier
results stay. If a rule's logic turns out to be wrong, the engine does not
delete the results it produced: it sets the run's
`validationRunStatusDescriptor` to Invalidated and runs the rules again.
Consuming systems ignore results from invalidated runs.

A consuming system infers that an issue has been resolved when a later run
that evaluated the same rule produces no result with the same signature. Q6
asks the community whether this approach is acceptable; see
[Q6](#questions-for-the-community).

### Rules, Rule Sets and Runs Are Keyed on a Namespace

`ValidationRule` is keyed on `ruleIdentifier` + `ruleNamespace`,
`ValidationRuleSet` on `ruleSetIdentifier` + `ruleSetNamespace`, and
`ValidationRun` on `runIdentifier` + `runNamespace`. Each namespace is a URI of
up to 255 characters that identifies the publishing organization, for example
`uri://dpi.wi.gov` for a state, a district's own URI, or the community
repository's.

The three namespaces have distinct names, rather than all being called
`namespace` as on assessments, because they are independent values that
meet in the same records:

* **A rule set can contain rules from other namespaces.** In the Ed-Fi model,
  key fields with the same name in an entity and the entities it references
  are treated as one shared value. If both were called `namespace`, every rule
  in a rule set would be forced into the rule set's own namespace, so a set
  could not combine the state's rules with the community repository's. The
  assessment resources share one `namespace` on purpose, because an
  objective assessment always belongs to its assessment's namespace.
* **A result references both a rule and a run**, and the rule's publisher
  is often not the organization that operates the engine. Distinct names keep
  the two apart in the result's references, in the result signature and in
  filters on `/validationResults`.
* **The Ed-Fi model build requires it.** MetaEd, which generates the Ed-Fi
  API and database from the model, reports these shared key names as
  ambiguous and does not build until they are renamed.

This follows the Ed-Fi Data Standard's existing pattern for identifiers that
different organizations assign independently:

* **Assessments** are keyed on `assessmentIdentifier` + `namespace`, so two
  publishers can both have an assessment called "MATH-1". Objective
  assessments, student assessments and the other assessment resources carry
  the same pair.
* **Descriptors** are keyed on `namespace` + `codeValue`, with namespaces such
  as `uri://ed-fi.org`.

Rationale:

* **Familiar to implementers.** Anyone who has loaded assessments or
  descriptors already knows how an identifier and namespace work together.
* **A defined format.** A free-text source such as "WI DPI", "wisconsin" or
  "dpi.wi.gov" can describe the same publisher several ways. A URI namespace
  identifies it one way.
* **No collisions between engines.** A host with more than one validation
  engine, as Wisconsin has for SIS and finance data, can let each engine
  number its runs independently.
* **Authorization for publishing.** Ed-Fi API hosts already authorize
  namespaced resources such as assessments by namespace: a client can write
  only records whose namespace matches the prefixes on its API key. The same
  mechanism lets a state, a district and the community repository each publish
  rules and rule sets under their own namespace only, with no new security
  mechanism. This supports
  [Sharing and Collaborating on Rules](#sharing-and-collaborating-on-rules).

### Rule Sets

A `ValidationRuleSet` is a named group of rules that are run together. It
brings EdGraph's **Job** concept into the model, as the TAG asked on June 24,
2026, under a different name:

* **Why not `Job`.** The TAG asked to avoid SQL reserved words in the schema,
  and `Job` is one in some databases.
* **Why `ValidationRuleSet`.** The 2019
  [Ed-Fi Data Validation Architecture](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495829/Ed-Fi+Data+Validation+Architecture)
  already defines a validation rule set as "a set of validation rules that are
  initiated in the same scheduled event". The name also fits the other
  resources: `ValidationRule`, `ValidationRun` and `ValidationResult`.

How it fits the model:

* **A rule set contains rules; a run executes a rule set.** Each time a rule
  set is executed, the engine creates a `ValidationRun` that references
  it. A client finds a rule set's most recent run by querying runs for that
  rule set.
* **Rules are shared between sets.** A rule can belong to more than one rule
  set, such as a nightly set and a certification set, and a rule set can
  combine rules from more than one namespace, such as the state's rules and the
  community repository's.
* **Runs without a set are allowed.** The reference from a run to its rule set
  is optional, so an engine that does not group rules can still report runs.
* **Rule sets can be shared**, like rules, under their own `ruleSetNamespace`.
  For example, the community repository could publish a set of the most common
  level 2 checks for districts to adopt.

### Rule Category Is a Descriptor

A descriptor gives rules a shared, controlled vocabulary for grouping by
subject matter, consistent with severity, rule status and run status.

### Descriptor Names Carry the `Validation` Prefix

All five descriptors are named with a `Validation` prefix:
`ValidationRuleStatusDescriptor`, `ValidationSeverityDescriptor`,
`ValidationRuleCategoryDescriptor`, `ValidationLogicTypeDescriptor` and
`ValidationRunStatusDescriptor`. Names such as `SeverityDescriptor` or
`RunStatusDescriptor` are too general for a shared Ed-Fi model, where other
domains could need the same words.

### Authorization

This RFC defines the elements that authorization relies on, and leaves claim
set details to the API specification:

* **Results** are authorized by their required `educationOrganizationReference`,
  in the same way as other education-organization-based resources.
* **Rules and rule sets** are authorized by `ruleNamespace` and
  `ruleSetNamespace` for writing, if the API
  accepts writes (see [Q9](#questions-for-the-community)). Rules and rule sets
  contain no student data, so reading them needs no education organization.
* **Runs** carry an optional `educationOrganizationReference` and a
  `runNamespace`.
* **Runs and results are written only by validation engines**, through a
  claim set that grants them write access. Other clients can only read them.

Open questions, such as who can read a run that has no education organization
and how validation engines are authorized to write, are in
[Q12](#questions-for-the-community).

## Differences from the Wisconsin DPI Validations API

Compared with the
[Wisconsin DPI Validations API 1.0.0](https://uaapps.dpi.wi.gov/EdFiSwaggerv7/swagger/index.html?urls.primaryName=Other%3A%20Validations)
(`/validations/v1`).

| Change | Wisconsin DPI | This RFC | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `ValidationRule.category`, free text; `category` filter on `/validationRules` | `ValidationRule.validationRuleCategoryDescriptor`; new `/validationRuleCategoryDescriptors` endpoints; `validationRuleCategoryDescriptor` filter on `/validationRules` | Gives rules a shared, controlled vocabulary for subject-matter grouping (for example Student Demographics, Special Education, Attendance), consistent with severity, rule status, and run status, which are already descriptors. |
| Descriptors renamed with a `Validation` prefix | `ruleStatusDescriptor`, `severityDescriptor`, `runStatusDescriptor` | `validationRuleStatusDescriptor`, `validationSeverityDescriptor`, `validationRunStatusDescriptor` | The unprefixed names are too general for a shared Ed-Fi model. See [Descriptor Names Carry the `Validation` Prefix](#descriptor-names-carry-the-validation-prefix). |
| Rule status and severity are optional | `ruleStatusDescriptor` and `severityDescriptor` required on `ValidationRule` | Both optional | Lets publishers share rules without fixing a status or severity, for example a community rule whose severity each adopting state decides. Raised for community comment; see [Q11](#questions-for-the-community). |
| `externalRuleId` renamed | `externalRuleId` | `externalRuleIdentifier` | Ed-Fi names spell out "Identifier". |
| Result field `resourceType` renamed to `resource` | `ValidationResult.resourceType`, free text with no defined format; `resourceType` filter on `/validationResults` | `ValidationResult.resource`, the pluralized endpoint path such as `/ed-fi/students`; `resource` filter on `/validationResults` | Ed-Fi specifications already name this concept `resource`, with the path as its value: the Discovery API `dependencies` list and OAuth token introspection both use `"resource": "/ed-fi/students"`. Using the same name and format lets a host check the value against its Discovery `dependencies` list, extensions included. This is a breaking change for existing Wisconsin clients. |
| `resourceId` is the resource identifier | "The unique identifier in the ODS that is used to reference a specific resource. Examples include an Id, StudentUniqueId or EducationOrganizationId."; up to 100 characters | The resource identifier (`id`) of the record, up to 255 characters | A natural key cannot represent resources with composite keys, such as `studentSectionAssociations`, in a consistent way, and the result signature needs one form for every resource. 255 characters is the maximum length of a resource identifier in the Ed-Fi API Design Guidelines 4.0. See [Result Signature](#result-signature). |
| `resource` and `resourceId` are required | Both optional | Both required | Every result is about one Ed-Fi API record, so every result has a complete signature. Depends on the proposed scope; see [Q1](#questions-for-the-community). |
| A result's run is required and part of its key | `validationRuleRunReference` optional | `validationRunReference` required, and part of the result's identity | Only validation engines create results, and every result comes from a run. The run also keeps result numbers from different engines apart; see [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). See [Results Are Written Only by Validation Engines](#results-are-written-only-by-validation-engines). |
| Run entity renamed `ValidationRun` | Entity `ValidationRuleRun`, served at `/validationRuns`, referenced as `validationRuleRunReference` | Entity `ValidationRun`, served at `/validationRuns`, referenced as `validationRunReference` | The Ed-Fi model derives a resource's path and reference name from its entity name. Wisconsin's path already says "runs", and so do `runIdentifier`, `runNamespace` and `validationRunStatusDescriptor`, so the entity is renamed to match rather than the path. |
| `resultIdentifier` replaced by run + `resultSequenceNumber` | `resultIdentifier`, a string of up to 100 characters described as "a unique id for the validation result" | The run plus `resultSequenceNumber`, a 64-bit increasing integer the validation engine assigns when it creates the result, unique within the run | Gives each result a key that also orders the results within a run. Kept separate from Ed-Fi change versions. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). Raised for community comment; see [Q5](#questions-for-the-community). |
| Results are an append-only log | No rule on updating or deleting results | Results are never updated or deleted; a run whose results are wrong is marked Invalidated | Clients can read results incrementally without a deletes feed. See [Results Are an Append-Only Log](#results-are-an-append-only-log) and [Q6](#questions-for-the-community). |
| Rule source becomes `ruleNamespace` | Rules keyed on `ruleIdentifier` + `ruleSource`, a free-text string of up to 100 characters; `ruleSource` in rule references and filters | Rules keyed on `ruleIdentifier` + `ruleNamespace`, a URI of up to 255 characters; `ruleNamespace` in rule references and filters | Follows the Data Standard's pattern for independently assigned identifiers, such as `assessmentIdentifier` + `namespace`. Gives publishers one unambiguous form, and lets hosts use their existing namespace-based authorization to control who publishes rules. This is a breaking change for existing Wisconsin clients. See [Rules, Rule Sets and Runs Are Keyed on a Namespace](#rules-rule-sets-and-runs-are-keyed-on-a-namespace). |
| Runs keyed on a namespace | `runIdentifier` alone | `runIdentifier` + `runNamespace` | Keeps run identifiers from different engines from colliding. |
| `host` defined | "The name of the Host or ODS that was evaluated", up to 100 characters | The Ed-Fi API base URL, up to 255 characters | Lets a client resolve `{resource}/{resourceId}` against the API the run evaluated. |
| Rules can be grouped into rule sets | No grouping of rules or runs | New `ValidationRuleSet` resource listing its rules; optional `ValidationRuleSet` reference on `ValidationRun` | Brings in EdGraph's Job concept, as the TAG asked. See [Rule Sets](#rule-sets). |
| `identificationCode` is required in `additionalContexts` | `identificationCode` and `customizationValue` both optional | `identificationCode` required; `customizationValue` optional | Each pair is one value the rule used for this result, and a pair with no name gives a SIS nothing to act on. `identificationCode` also identifies the pair within the result, so each name appears at most once per result: the Ed-Fi model requires every item in a list to have a key. |
| Result details list renamed `additionalContexts` | `additionalContext` | `additionalContexts` | The Ed-Fi model names a list after its item in the plural, as in `addresses` and `telephones`, so the generated API uses `additionalContexts`. |
| URI fields have a minimum length | `ruleSource` and `host`, free text with no minimum | `ruleNamespace`, `ruleSetNamespace`, `runNamespace`, `helpUrl`, `host` and the result-level `namespace` are 5 to 255 characters | They use the Data Standard's shared `URI` type, which assessments' `namespace` also uses. |

## Differences from the EdGraph Validation Results API

Compared with the EdGraph model as summarized in the
[roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
(Job, Run, Rule, Record).

| Change | EdGraph | This RFC | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `Rule.category`, free text | `ValidationRule.validationRuleCategoryDescriptor` | As above: a shared vocabulary for subject-matter grouping. |
| Results require an education organization | No education organization on `Record` or `Run`; `Record.namespace` only, so rules need not be tied to an education organization | `ValidationResult.educationOrganizationReference` is required; `namespace` is optional. `ValidationRun` has an optional `educationOrganizationReference` | Required to help prevent data breaches; see [Education Organization Is Required](#education-organization-is-required). A single-tenant deployment such as EdGraph's can default it to the district's `educationOrganizationId`. |
| Result field `resourceType` renamed to `resource` | `Record.resourceType`, alongside `resourceUrl` | `ValidationResult.resource`, the pluralized endpoint path such as `/ed-fi/students`; no separate URL | Matches the Discovery API and token introspection naming. With `resource` as the path, a client can build the URL itself from the host's `dataManagementApi` address, for example `.../data/v3/ed-fi/students/{resourceId}`, because `resourceId` is the resource identifier. |
| Rule source becomes `ruleNamespace` | `Rule.source`, free text; rules identified by a `ruleId` UUID and a `ruleIdentification` string | Rules keyed on `ruleIdentifier` + `ruleNamespace`, a URI of up to 255 characters; rule sets and runs keyed the same way, on `ruleSetNamespace` and `runNamespace` | Follows the Data Standard's pattern for independently assigned identifiers, such as `assessmentIdentifier` + `namespace`. A natural key lets the same rule be recognized across runs and implementations, and lets hosts use namespace-based authorization to control who publishes rules. See [Rules, Rule Sets and Runs Are Keyed on a Namespace](#rules-rule-sets-and-runs-are-keyed-on-a-namespace). |
| Runs keyed on a namespace | `Run.runId`, a UUID | `runIdentifier` + `runNamespace` | Consistent with rules and rule sets, and keeps run identifiers from different engines from colliding. |
| `Job` becomes `ValidationRuleSet` | `Job` (`jobId`, `name`, `status`, `latestRun`); a job has many runs | `ValidationRuleSet`, keyed on `ruleSetIdentifier` + `ruleSetNamespace`, with `name`, `description` and the list of its rules; each run optionally references its rule set | `Job` is a SQL reserved word in some databases, and the 2019 architecture already defined "validation rule set" for this concept. The rule set lists its rules explicitly, so they can be shared. There is no `latestRun` or `status`: a client finds the latest run, and its status, by querying runs for the rule set. See [Rule Sets](#rule-sets). |
| Results keyed on run + sequence number | `Record.recordId`, a UUID | The run plus `resultSequenceNumber`, a 64-bit increasing integer assigned by the validation engine, unique within the run | A sequence number orders the results within a run as well as identifying them. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |
| No aggregate counts | `Run.totalCount` and `Run.exceptionCount`; `Rule.totalCount` and `Rule.exceptionCount` on each run's rule snapshot | No counts on runs or rules | The Ed-Fi standard avoids exchanging aggregate data, and the number of results can be computed by counting results for a run, a rule, or both. Raised for community comment; see [Q3](#questions-for-the-community). |

## Differences from the 2021 Design

Compared with the
[Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
(2019 special interest group), as revised at the
[2021-03-31 TAG subgroup review](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design),
which made `EducationOrganizationId` required. Most of these changes come from
the Wisconsin DPI implementation, which grew out of that design.

| Change | 2021 design | This RFC | Rationale |
| --- | --- | --- | --- |
| Results keyed on run + sequence number | `ValidationResultId`, a string that is not reused when later runs flag the same issue | The run plus `resultSequenceNumber`, a 64-bit increasing integer assigned by the validation engine, unique within the run | Keeps the 2021 rule that a result's key is not reused, and orders the results within a run. Together with results becoming visible only when their run finishes, this meets the 2021 requirement that results never become visible out of order. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |
| Results are an append-only log | Only the latest run's results are kept; older results are replaced | Every run's results are kept; a run whose results are wrong is marked Invalidated | Lets clients read results incrementally and see history. Raised for community comment; see [Q6](#questions-for-the-community). |
| Results are stored as Ed-Fi resources | The host routes requests to a separate validation service that stores results outside the ODS | Rules, rule sets, runs and results are Ed-Fi extension resources stored in the ODS or DMS; a pass-through to a separate service remains an option | Gives every host storage, paging and authorization for results without a separate service, and lets engines write through the API. See [Stored as Ed-Fi Resources, or Passed Through](#stored-as-ed-fi-resources-or-passed-through). |
| Rules are keyed on a namespace | `ValidationRuleId` alone, with no publisher | `ruleIdentifier` + `ruleNamespace`, a URI identifying the publisher | Lets more than one publisher, such as the state, a district and the community repository, assign rule identifiers independently, following the Data Standard's `assessmentIdentifier` + `namespace` pattern. See [Rules, Rule Sets and Runs Are Keyed on a Namespace](#rules-rule-sets-and-runs-are-keyed-on-a-namespace). |
| Rules are a resource of their own | A result carries only a `ValidationRuleId`; there is no rule resource | `/validationRules`, keyed on `ruleIdentifier` + `ruleNamespace`, with descriptions, `helpUrl`, status, `externalRuleIdentifier`, and the validation logic and its type | A SIS needs to show users what a rule means and how to fix it, without repeating that text on every result. `ruleNamespace` lets rules from more than one publisher, such as the state and a district, live side by side. |
| Severity and category move from the result to the rule | `ValidationSeverity` (restricted list) and `ValidationCategory` (descriptor) on each result | `validationSeverityDescriptor` and `validationRuleCategoryDescriptor`, both optional, on `ValidationRule` | Every result of a rule has the same severity and category, so they belong to the rule. Severity becomes a descriptor, like the other code sets. It is optional, where the 2021 design made it mandatory; see [Q11](#questions-for-the-community). |
| Run status is a descriptor | `ValidationRunStatus`, a restricted list: Running, Finished, Stopped-manual, Stopped-Error | `validationRunStatusDescriptor`, with an added Invalidated value | Consistent with the other code sets, and lets implementations add values. |
| Runs record where and how they ran | `ValidationRunId` (integer), start, finish and status | `runIdentifier` + `runNamespace`, plus `host`, `validationEngine` and an optional `educationOrganizationReference` | Supports more than one validation engine per host, as Wisconsin runs for SIS and finance data, and runs scoped to one education organization. |
| Result details are structured | `ValidationDetails`, mandatory free text | `additionalContexts`, an optional list of `identificationCode` / `customizationValue` pairs, keyed on `identificationCode` | Lets a SIS display or act on specific values instead of parsing text. |
| Results can reference the student or staff member | No person references | Optional `studentReference` and `staffReference`; other people are [Q13](#questions-for-the-community) | Lets a SIS route a result to the right person's record without first looking up the resource. |
| Resource type is named `resource` and has a defined format | `ValidationResourceType`, an Ed-Fi resource name | `resource`, the pluralized endpoint path such as `/ed-fi/students` | Matches the Discovery API and token introspection; see [`resource` Instead of `resourceType`](#resource-instead-of-resourcetype). |
| The result signature has four parts | `ValidationRuleId` + `ValidationResourceId`, where the resource ID could be a natural key such as a StudentUniqueId or EducationOrganizationId | `ruleIdentifier` + `ruleNamespace` + `resource` + `resourceId`, where `resourceId` is the resource identifier | Rules are now keyed on two fields, and natural keys cannot represent every resource. See [Result Signature](#result-signature). |
| Rule sets are part of the API | The 2019 architecture defines a "validation rule set", but the API design has no resource for it | `ValidationRuleSet` resource; runs reference the rule set they executed | Lets clients see which rules run together, and brings in EdGraph's Job concept. See [Rule Sets](#rule-sets). |

## API Specifications

An OpenAPI specification will be published in this repository under
`api-specifications/` once the community has settled the design. This section
outlines it.

### Conformance

The Validations API follows the
[Ed-Fi API Design Guidelines 4.0](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/README.md).
Where this RFC departs from them, as with the artificial key on
`ValidationResult`, this RFC takes precedence for the Validations API.

### Base URL

As an extension, the Validations API's resources are served under the host's
`dataManagementApi` URL, found through the Discovery API, with the extension's
project prefix, like other extension resources. The final prefix depends on
[Q8](#questions-for-the-community). A pass-through host serves the same paths
from the same base URL.

### Resources and Operations

Paths are relative to the Validations API base URL. Wisconsin's implementation
uses the `/ed-fi-xvalidations/` prefix; the final prefix depends on
[Q8](#questions-for-the-community).

| Resource | Path | Read-only option (Wisconsin) | Writable option ([Q9](#questions-for-the-community)) |
| --- | --- | --- | --- |
| Validation rules | `/validationRules` | GET | GET, POST, PUT, DELETE, authorized by `ruleNamespace` |
| Validation rule sets | `/validationRuleSets` | GET | GET, POST, PUT, DELETE, authorized by `ruleSetNamespace` |
| Validation runs | `/validationRuns` | GET | GET; written by validation engines only |
| Validation results | `/validationResults` | GET | GET; written by validation engines only |
| Descriptors | `/validationRuleStatusDescriptors`, `/validationSeverityDescriptors`, `/validationRuleCategoryDescriptors`, `/validationLogicTypeDescriptors`, `/validationRunStatusDescriptors` | GET | GET, POST, PUT, DELETE, as for other descriptors |

Every resource also supports GET by resource identifier, at `{path}/{id}`.

### Filters

In addition to `offset` and `limit`, these query parameters are used in this
RFC:

| Resource | Parameters |
| --- | --- |
| `/validationRules` | `ruleIdentifier`, `ruleNamespace`, `validationRuleStatusDescriptor`, `validationSeverityDescriptor`, `validationRuleCategoryDescriptor`, `externalRuleIdentifier` |
| `/validationRuleSets` | `ruleSetIdentifier`, `ruleSetNamespace` |
| `/validationRuns` | `runIdentifier`, `runNamespace`, `ruleSetIdentifier`, `ruleSetNamespace`, `validationRunStatusDescriptor`, `validationEngine`, `host` |
| `/validationResults` | `runIdentifier`, `runNamespace`, `ruleIdentifier`, `ruleNamespace`, `educationOrganizationId`, `resource`, `resourceId`, `studentUniqueId`, `staffUniqueId`, `minResultSequenceNumber` |

Because the rule's and run's namespaces have distinct names, both can be used
as filters on `/validationResults` alongside the result-level `namespace`.
Whether the result-level `namespace` is kept is
[Q10](#questions-for-the-community).

### Example

A result for the aggregate rule example in [Writing Rules](#writing-rules):

```json
{
  "id": "6f1b2c3d4e5f4a6b8c9d0e1f2a3b4c5d",
  "resultSequenceNumber": 1048576,
  "validationRuleReference": {
    "ruleIdentifier": "SEC-001",
    "ruleNamespace": "uri://dpi.wi.gov"
  },
  "validationRunReference": {
    "runIdentifier": "2026-12-10-nightly",
    "runNamespace": "uri://dpi.wi.gov"
  },
  "educationOrganizationReference": {
    "educationOrganizationId": 255901001
  },
  "resource": "/ed-fi/sections",
  "resourceId": "a1b2c3d4e5f64a7b8c9d0e1f2a3b4c5d",
  "additionalContexts": [
    {
      "identificationCode": "sectionIdentifier",
      "customizationValue": "ALG1-03"
    },
    {
      "identificationCode": "enrolledStudentCount",
      "customizationValue": "0"
    }
  ]
}
```

## Settled So Far

| Decision | Settled by |
| --- | --- |
| Start from the Wisconsin DPI model; incorporate EdGraph's principles; keep the Job concept under a name that is not a SQL reserved word | TAG, [June 24, 2026](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54#discussioncomment-17435395) |
| Surface the API through the Ed-Fi API host, which authorizes each request | TAG subgroup, March 31, 2021 |
| Require an education organization on every result | TAG subgroup, March 31, 2021 |
| Everything else in this RFC | Proposed by the author for community comment |

## Out of Scope

* **Issues outside an Ed-Fi API, level 1 errors, and other notifications** to
  the SIS. Proposed as out of scope; see [Q1](#questions-for-the-community).
* **Running rules.** How a validation engine evaluates rules, and on what
  schedule.
* **A standard rule language.** `validationLogic` records a rule's logic, but
  this RFC does not define a language for it.
* **Starting runs through the API.** Pending [Q4](#questions-for-the-community).
* **What consuming systems do with results**, such as de-duplication,
  acknowledgement, suppression and tracking resolution. See
  [Result Signature](#result-signature).

## Questions for the Community

1. **Scope of the Validations API, and required `resource` and `resourceId`.**
   This RFC covers level 2 validation results about records in an Ed-Fi API
   (ODS/API or DMS). Should the design also cover issues about data outside
   the Ed-Fi API, level 1 errors (those the API rejects at submission), or
   other notifications from the Ed-Fi ecosystem back to the SIS? This RFC
   proposes not. As a result, it makes `resource` and `resourceId`
   **required** on every result, which guarantees every result has a complete
   signature, where Wisconsin makes them optional. If the community wants a
   broader scope, they would need to become optional again, and results about
   other data would need another way to tell issues apart.
2. **Snapshots of the rules a run evaluated.** Rules and rule sets change over
   time. Is the reference from a run to its rule set enough, or should each run
   also record the rules it actually evaluated, as EdGraph's per-run rule
   snapshot does?
3. **Run and rule counts.** EdGraph reports `totalCount` and `exceptionCount`
   on each run and on each rule within a run. This RFC leaves them out. The
   Ed-Fi standard avoids exchanging aggregate data: the
   [Extension Framework best practices](https://docs.ed-fi.org/reference/data-exchange/extensions-framework/)
   say to collect the underlying records rather than counts or totals, and
   stored counts can disagree with the records they summarize. The number of
   results for a run, a rule, or a rule within a run can be computed by
   counting results filtered by the run and by the rule's `ruleIdentifier` and
   `ruleNamespace`. The number of records a rule evaluated, as opposed to the
   number it flagged, is not available from results. Is leaving counts out the
   right choice, or does anyone need them in the API?
4. **Starting a run.** Wisconsin starts a run with `GET /validate`. Should the
   standard use `POST` to create a run instead, or leave starting runs out?
5. **A sequence as the artificial key.** This RFC keys `ValidationResult` on
   its run and `resultSequenceNumber`, a 64-bit increasing integer the
   validation engine assigns, so that the key also orders the results within a
   run. Because the number only has to be unique within its run, engines with
   separate sequences cannot collide. Is it acceptable to use a sequence as
   part of the artificial key? Concurrent inserts can commit out of order,
   which this RFC handles by making a run's results visible only once the run
   has finished. Is that sufficient?
6. **Results as an append-only log.** Can results be treated as an append-only
   log? Each run adds new results; results are never updated or deleted. If a
   rule's logic was wrong, the engine marks the run Invalidated and runs the
   rules again, and consuming systems ignore invalidated runs. A consuming
   system infers that an issue has been resolved when a later run that
   evaluated the same rule produces no result with the same signature: the
   same `ruleIdentifier`, `ruleNamespace`, `resource` and `resourceId`. This
   avoids a deletes feed, but it differs from the 2021 design's assumption that
   only the latest run's results are kept, and a missing result only shows the
   issue was resolved if the rule was actually run again (see Q2).
7. **Resources on the rule.** Each result already carries its own `resource`,
   which is the source of truth, since one rule can flag more than one kind of
   resource. Should `ValidationRule` also carry an optional list of the
   resources it covers, as pluralized endpoints, so clients know which
   resources have rules before any result arrives?
8. **Data Standard or extension?** Should this become part of a future Data
   Standard release, or an official Ed-Fi extension? This also decides the URL
   prefix, which is `ed-fi-xvalidations` in Wisconsin's implementation.
9. **Publishing rules through the API.** In Wisconsin's implementation, rules
   are read-only through the API and are loaded by the validation engine. For
   districts and the community to publish rules, should the API accept writes
   to `/validationRules` and `/validationRuleSets` from authorized clients,
   using namespace-based authorization so each client can publish only under
   its own namespace? Or should a shared repository publish through its own
   read-only instance of the API?
10. **The result-level `namespace`.** Wisconsin's `ValidationResult` has an
    optional `namespace` for limiting and routing results. It is separate from
    `ruleNamespace` and `runNamespace`, which the result carries in its rule and
    run references. Now that every result requires an education organization,
    is the result-level `namespace` still needed?
11. **Optional rule status and severity.** This RFC makes
    `validationRuleStatusDescriptor` and `validationSeverityDescriptor`
    optional on `ValidationRule`, where Wisconsin requires both and the 2021
    design required a severity on every result. This lets a publisher share a
    rule without fixing its status or severity, for example a community rule
    whose severity each adopting state decides. Is optional the right choice?
    If so, how should a consuming system treat a rule with no severity, and a
    rule with no status: as active, or as unknown?
12. **Authorization details.** Results are authorized by education
    organization, and rules and rule sets by namespace. Who should be able to
    read a run that has no education organization? And what should the claim
    set for validation engines contain, beyond write access to runs and
    results?
13. **Which people a result can reference.** This RFC gives results only two
    optional person references, `studentReference` and `staffReference`, so a
    SIS can route a result to the person's record without first retrieving the
    flagged resource. Validations can also be about other people, such as a
    parent or guardian (`/ed-fi/contacts`) or an educator preparation
    candidate (`/tpdm/candidates`); for those, the result's `resource` and
    `resourceId` still identify the record. Should results also carry
    references for other kinds of people, such as `contactReference` or
    `candidateReference`? This RFC does not propose a single `personReference`
    to `/ed-fi/people`: although students, staff, contacts and candidates can
    all reference a person, that reference is optional and rarely populated in
    practice, so it could not reliably route a result. Is that the right call?

14. **Seed descriptor values.** The extension ships starter values for its
    five descriptors, in the namespace `uri://ed-fi.org`, for example
    `uri://ed-fi.org/ValidationSeverityDescriptor#Warning`:

    * Rule status: Active, Under Analysis, Inactive, Deprecated.
    * Severity: Warning, Minor Validation Error, Major Validation Error.
    * Run status: Running, Finished, Stopped-Manual, Stopped-Error,
      Invalidated.
    * Logic type: SQL, Pseudo-code.
    * Rule category: Student, Finance, Staff.

    Are these the right values, and is `uri://ed-fi.org` the right namespace
    for values the Alliance publishes? The categories in particular are a
    starting point: should the standard publish a fuller list, or leave
    categories to each state and district?

## How to Respond

Please comment on the
[roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
with your implementation context (state, vendor or local education agency, and
whether you use a validations API today) and your answers to the questions
above, citing them by number. Your feedback will shape the final RFC submitted
to the governance process.

* **Comment window:** to be determined.
* **Target release:** to be determined.

## References

* [Validations API → Data Standard?](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
  (Ed-Fi Technology Roadmap discussion)
* [TAG recommendation, June 24, 2026](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54#discussioncomment-17435395)
* [Wisconsin DPI Validations API 1.0.0](https://uaapps.dpi.wi.gov/EdFiSwaggerv7/swagger/index.html?urls.primaryName=Other%3A%20Validations)
  (OpenAPI documentation)
* [Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
  (2019 special interest group)
* [Ed-Fi Data Validation Architecture](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495829/Ed-Fi+Data+Validation+Architecture)
* [TAG Meeting 2021-03-31 - Subgroup to Review Validations API Design](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design)
* [Ed-Fi API Design Guidelines 4.0: Resource Identifiers](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#resource-identifiers)
