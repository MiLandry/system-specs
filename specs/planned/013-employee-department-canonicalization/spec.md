# Feature Specification: Employee department canonicalization

**Feature Branch**: `013-employee-department-canonicalization`
**Created**: 2026-07-06
**Status**: Draft
**Input**: Employee `department` is currently a free-text field across the frontend form, GraphQL schema, BFF validation, and Postgres column. There is no canonical list anywhere in the system — only ad-hoc strings that happen to agree across seed and mock data. The captain wants a real dropdown on the "create employee" flow, which requires a closed, contract-level list of departments before any UI can be built.

## Context

Employee creation and editing accept any non-empty string for `department`. This is inconsistent with the sibling field `employmentStatus`, which is already a closed GraphQL enum (`active | inactive | on_leave`) mirrored through the TypeScript type, Zod validation, and a Postgres `CHECK` constraint. `department` has no such contract, so:

- The frontend "create employee" dialog uses a plain `TextField`, so any string can be typed (typos, casing drift, made-up departments).
- The employee list page's department filter is scraped from whatever values happen to be loaded in the grid at the time, not a stable list — so the filter's options change depending on what page of data is loaded.
- Nothing prevents `employee-manager-be` from persisting a department value that no other part of the system recognizes.

Making `department` a dropdown is a contract change, not a UI-only fix: the option list has to be defined once, at the schema/data layer, and consumed identically by the backend, the federation router, and the frontend. This spec defines that canonical list and the shape of the contract change; it does not implement the dropdown itself (that is frontend work sequenced after this spec, per the cross-repo plan).

### Canonical department list — how it was derived

No canonical list exists today, so one was derived by inspecting every place a department string actually appears across the poly-repo (`employee-manager-be`, `employee-manager-payroll-be`, `employee-manager-router`, `employee-manager-fe`, `employee-manager-global-standards`), not guessed from convention:

| Repo | Where checked | Literal department values found |
|------|---------------|----------------------------------|
| `employee-manager-be` | `src/db/seeds/dev-employees.sql`, `tests/db/employeesRepository.*.test.ts`, `tests/employees.graphql.test.ts` | `Engineering`, `Sales`, `HR` |
| `employee-manager-fe` | `src/mocks/handlers/graphql.ts` (`MOCK_EMPLOYEES`) | `Engineering`, `Sales` |
| `employee-manager-router` | `subgraphs/employees.graphql`, `supergraph.graphql` | none (schema only declares `department: String`, no literal values) |
| `employee-manager-payroll-be` | entire repo | no `department` references at all |
| `employee-manager-global-standards` | entire repo | no `department` references at all |

**Finding**: across every seed file, mock fixture, and test in the entire poly-repo, exactly three literal department strings are ever used — `Engineering`, `Sales`, and `HR`. No other department name (e.g. `Marketing`, `Finance`, `Legal`, `Operations`) appears anywhere, including in tests that exercise filtering/edge cases.

**Resulting canonical list**: `Engineering`, `Sales`, `HR`.

**Rationale**: closing the enum to exactly the values already in use means zero data migration risk (every existing row in every environment already satisfies the constraint) and does not invent departments nobody asked for. This mirrors the same reasoning already applied to `employmentStatus` — the enum reflects real, observed values, not a speculative superset. If a new department is needed later, adding it is an explicit, coordinated schema change across `be` → `router` → `fe` (documented as an accepted trade-off, not a gap).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - HR admin creates an employee with a valid department (Priority: P1)

An HR admin opens the "create employee" dialog and must choose a department from a fixed list instead of typing free text.

**Why this priority**: This is the entire motivation for the change — eliminating typo'd and inconsistent department values at the point of entry.

**Independent Test**: Can be fully tested by submitting `createEmployee` with each canonical department value and confirming each is accepted and persisted.

**Acceptance Scenarios**:

1. **Given** the create-employee form, **When** the admin opens the department field, **Then** only the canonical departments (`Engineering`, `Sales`, `HR`) are selectable.
2. **Given** a valid canonical department value, **When** the admin submits the form, **Then** the employee is created with that department recorded exactly as selected.

---

### User Story 2 - API rejects a non-canonical department (Priority: P1)

A client (or a malformed request) attempts to create or update an employee with a department value outside the canonical list.

**Why this priority**: The contract is only meaningful if it is enforced at the API boundary, not just suggested by the UI.

**Independent Test**: Can be fully tested by sending `createEmployee`/`updateEmployee` with an invalid department string (e.g. `"Marketing"` or `""`) directly against the GraphQL API and confirming rejection.

**Acceptance Scenarios**:

1. **Given** a `createEmployee` mutation with a department value not in the canonical list, **When** it is submitted, **Then** the API rejects it with a validation error and no row is written.
2. **Given** an `updateEmployee` mutation with a non-canonical department, **When** it is submitted, **Then** the existing employee record is left unchanged and a validation error is returned.

---

### User Story 3 - Employee list is filtered by a stable department list (Priority: P2)

A user filters the employee list by department and sees a consistent set of filter options regardless of which employees happen to be loaded.

**Why this priority**: Fixes a real but secondary bug (filter options currently drift based on loaded rows); depends on User Story 1's canonical list existing.

**Independent Test**: Can be fully tested by loading the employee list with any subset of employees and confirming the department filter always offers all three canonical options.

**Acceptance Scenarios**:

1. **Given** the employee list page with any subset of employees loaded, **When** the department filter is opened, **Then** it shows exactly the canonical department list, not a list derived from currently-loaded rows.

---

### Edge Cases

- What happens when an existing employee row's department (from before this change) does not match a canonical value? Not possible here — the derived canonical list was built from every department value actually present in seed/mock/test data, so no existing row falls outside it.
- How does the system handle an empty-string or null department on create? Rejected the same as any other non-canonical value — `department` remains a required field.
- How does filtering behave when no department filter is selected? Unchanged — all employees are returned, matching current behavior.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST define a closed set of valid `department` values: `Engineering`, `Sales`, `HR`.
- **FR-002**: The GraphQL API MUST expose `department` as an enum type (not free-text string) on `Employee`, `EmployeeInput`, and the `employees` query's department filter argument.
- **FR-003**: The system MUST reject any `createEmployee` or `updateEmployee` request whose `department` value is not one of the canonical values, without persisting a change.
- **FR-004**: The persistence layer MUST enforce the same closed set as a database-level constraint, independent of application-level validation.
- **FR-005**: The employee list's department filter MUST offer the canonical list of departments, not a list derived from currently-loaded data.
- **FR-006**: The canonical department list MUST be defined in exactly one place in the contract layer and mirrored identically (same values, same order) by every downstream consumer (backend, router, frontend).

### Key Entities

- **Department**: A closed set of organizational units an employee can belong to. Values: `Engineering`, `Sales`, `HR`. Replaces the current free-text `department` field on the `Employee` entity (spec 008/009).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of employee create/update requests with a non-canonical department value are rejected before any data is written.
- **SC-002**: 100% of existing employee records (seed and mock data) validate successfully against the new closed department list with zero data migration needed.
- **SC-003**: The department dropdown and the department filter always present the identical set of options, with no code path able to diverge them.
- **SC-004**: Adding a new department value in the future requires touching exactly one canonical definition point per repo (schema enum, TS union, DB constraint), not scattered string literals.

## Assumptions

- The three departments observed in current seed/mock/test data (`Engineering`, `Sales`, `HR`) are the complete, correct set for this change; no additional business-side department list was supplied, and none exists in any repo's data today.
- Department values are case-sensitive and use the existing casing found in the data (`Engineering`, `Sales`, `HR`), not normalized to a different convention.
- This spec defines the contract only; the frontend dropdown UI, backend resolver/migration work, and router recomposition are implemented in downstream, sequenced tasks (per the cross-repo rollout plan) and are out of scope for this spec's acceptance criteria.
- No runtime-editable department administration (e.g. an admin UI to add departments) is in scope — adding a department remains a coordinated code change, matching the existing `employmentStatus` precedent.
