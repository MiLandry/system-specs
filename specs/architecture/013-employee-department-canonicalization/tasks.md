# Tasks: Employee Department Canonicalization (spec 013)

**Input**: Design documents from `specs/architecture/013-employee-department-canonicalization/`
**Prerequisites**: `spec.md`, `plan.md`, `data-model.md` (required)

**Spec repo**: `system-specs` (this task's scope)
**Downstream implementation repos**: `employee-manager-be`, `employee-manager-router`, `employee-manager-fe` (sequenced, separate tasks — not executed here; see plan.md's Sequencing)

**Tests**: Required in downstream repos per constitution (test-first) — a validation-rejection test in `employee-manager-be` and a create-mutation test in `employee-manager-fe`. No test infrastructure exists or is needed in `system-specs` itself.

**Organization**: Tasks grouped by user story (`US1`–`US3`) from `spec.md`, plus a Foundational phase for the contract-layer edits that all stories depend on.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no direct dependency)
- **[Story]**: User story label from `spec.md`
- Checked boxes (`[x]`) are completed as part of this `system-specs` task; unchecked boxes are downstream work sequenced after this PR merges, tracked here for traceability only.

---

## Phase 1: Setup

**Purpose**: Confirm scope and ground the enum in real data before touching any contract file.

- [x] T001 Grep all six poly-repo checkouts for literal `department` string values (seed data, mocks, tests) to derive the canonical list — see spec.md's "Canonical department list"
- [x] T002 Confirm spec number `013` is unclaimed (verified against `specs/architecture/` and `specs/planned/` at draft time)

**Checkpoint**: Canonical list (`Engineering`, `Sales`, `HR`) is grounded in observed data, not assumed.

---

## Phase 2: Foundational (Contract Layer — blocks all user stories)

**Purpose**: Define the `Department` enum once, at the contract layer, so every downstream repo mirrors the same shape. **Blocks all user stories** — none of US1–US3 can be implemented in `employee-manager-be`/`fe` until this phase is committed and reviewed.

- [x] T003 [P] Add `enum Department { Engineering Sales HR }` to `specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql`
- [x] T004 [P] Retype `Employee.department` and `EmployeeInput.department` from `String!` to `Department!` in `specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql`
- [x] T005 [P] Retype `Query.employees(department: String)` to `Query.employees(department: Department)` in `specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql`
- [x] T006 [P] Update `department` field row + add validation rule bullet in `specs/architecture/009-employee-data-architecture/data-model.md`
- [x] T007 [P] Update `department TEXT NOT NULL` → `department TEXT NOT NULL CHECK (department IN ('Engineering', 'Sales', 'HR'))` in the DDL block of `specs/architecture/009-employee-data-architecture/data-model.md`
- [x] T008 [P] Update `department` field row + add validation rule bullet in `specs/features/008-employee-crud-mui/data-model.md`
- [x] T009 Update `specs/architecture/README.md` index line/title range to include spec 013

**Checkpoint**: Contract is fully specified in `system-specs`; downstream repos can start mirroring it once this PR merges.

---

## Phase 3: User Story 1 — HR admin creates an employee with a valid department (Priority: P1)

**Goal**: The "create employee" flow only allows canonical department values.

**Independent Test**: Submit `createEmployee` with each canonical department value and confirm each is accepted and persisted.

- [ ] [US1] Add `enum Department { Engineering Sales HR }` to `employee-manager-be/src/graphql/typeDefs.ts`, next to `EmploymentStatus`
- [ ] [US1] Add `export type Department = 'Engineering' | 'Sales' | 'HR'` in `employee-manager-be/src/db/employees/types.ts`; retype `Employee.department` and `CreateEmployeeInput.department`
- [ ] [US1] Add `<TextField select>` + `<MenuItem>` department dropdown in `employee-manager-fe/src/components/EmployeeFormDialog.tsx`, replacing the free-text field (mirrors `EMPLOYMENT_STATUSES`)
- [ ] [US1] Add shared `const DEPARTMENTS = ['Engineering', 'Sales', 'HR'] as const satisfies Department[]` in `employee-manager-fe/src/constants/departments.ts`

**Checkpoint**: Create-employee dialog only offers canonical departments; accepted values round-trip correctly.

---

## Phase 4: User Story 2 — API rejects a non-canonical department (Priority: P1)

**Goal**: The contract is enforced at the API and DB boundary, not just suggested by the UI.

**Independent Test**: Send `createEmployee`/`updateEmployee` with an invalid department string directly against the GraphQL API and confirm rejection.

### Tests for User Story 2 (write first — RED)

- [ ] [US2] Add validation-rejection test in `employee-manager-be/tests/employees.graphql.test.ts`: non-enum `department` on `createEmployee` returns `VALIDATION_ERROR`, no row written
- [ ] [US2] Extend the same test file to assert each canonical value (`Engineering`, `Sales`, `HR`) is accepted on `createEmployee`

### Implementation for User Story 2

- [ ] [US2] Add `departmentSchema = z.enum(['Engineering', 'Sales', 'HR'])` in `employee-manager-be/src/employees/schema.ts`, replacing `department: z.string().trim().min(1)`
- [ ] [US2] Add migration `employee-manager-be/src/db/migrations/002_add_department_check_constraint.sql`: `ALTER TABLE employees ADD CONSTRAINT employees_department_check CHECK (department IN ('Engineering', 'Sales', 'HR'))`
- [ ] [US2] Retype the `employees` resolver's `department` arg in `employee-manager-be/src/graphql/resolvers.ts` (no logic change)
- [ ] [US2] GREEN the validation-rejection and acceptance tests

**Checkpoint**: Non-canonical department values are rejected at both the Zod and Postgres layers.

---

## Phase 5: User Story 3 — Employee list is filtered by a stable department list (Priority: P2)

**Goal**: The department filter always offers the canonical list, not one scraped from loaded rows.

**Independent Test**: Load the employee list with any subset of employees and confirm the department filter always offers all three canonical options.

- [ ] [US3] Replace the scraped-from-loaded-rows department filter list in `employee-manager-fe/src/pages/EmployeeListPage.tsx` with the shared `DEPARTMENTS` constant
- [ ] [US3] Add an `HR` entry to `MOCK_EMPLOYEES` in `employee-manager-fe/src/mocks/handlers/graphql.ts` so mock mode exercises the full canonical list
- [ ] [US3] Add first `CreateEmployee` mutation test in `employee-manager-fe/tests/graphqlEmployees.test.ts`, asserting a canonical department value round-trips through the MSW mock

**Checkpoint**: Dropdown (US1) and filter (US3) consume the identical constant; no divergence possible.

---

## Phase 6: Federation Sync & Polish

**Purpose**: Propagate the contract through the router and back into `system-specs`, then confirm end to end.

- [ ] Hand-mirror the SDL delta into `employee-manager-router/subgraphs/employees.graphql`
- [ ] Run `bun run compose` in `employee-manager-router`; commit regenerated `supergraph.graphql` (only after Phase 4's PR merges)
- [ ] Copy the router's regenerated `supergraph.graphql` into `specs/architecture/011-federation-payroll-router/contracts/supergraph.graphql` (`system-specs`, separate sync task — do not hand-edit)
- [ ] Run `employee-manager-fe`'s `bun run codegen:graphql` against the synced schema
- [ ] Run full quickstart validation per `quickstart.md`

**Checkpoint**: Frontend codegen and mock mode both reflect the closed `Department` type end to end.

---

## Dependencies & Execution Order

### Phase Dependencies

| Phase | Depends on | Delivers |
|-------|------------|----------|
| 1 Setup | — | Grounded canonical list |
| 2 Foundational | Phase 1 | `Department` enum in the contract (this task's deliverable) |
| 3 US1 (P1) | Phase 2 merged | Create-employee dropdown |
| 4 US2 (P1) | Phase 2 merged | API/DB enforcement |
| 5 US3 (P2) | Phase 3 (shares `DEPARTMENTS` constant) | Stable list filter |
| 6 Sync & Polish | Phase 4 merged (router step), then Phase 3+5 (FE codegen) | End-to-end verified rollout |

### Parallel Opportunities

- T003–T005 (schema.graphql edits) and T006–T008 (data-model.md edits) can run in parallel — different files.
- Within Phase 4, the Zod schema task and the migration task touch different files and can run in parallel before the resolver retype.
- Within Phase 5, the FE constant/filter task and the MSW mock update can run in parallel.

---

## Scope note

This `system-specs` task executes **Phase 1 and Phase 2 only**. Phases 3–6 are downstream work in `employee-manager-be`, `employee-manager-router`, and `employee-manager-fe`, tracked here for traceability so the full feature's task breakdown is visible from the spec repo, per this repo's existing convention (see spec 009's `tasks.md`, which does the same for `employee-manager-be`-only work).

---

## Acceptance Criteria Mapping

| Spec criterion | Validated by |
|-----------------|--------------|
| SC-001 100% non-canonical departments rejected pre-write | Phase 4 (US2) |
| SC-002 100% existing rows validate with zero migration | T007 (CHECK constraint matches all seed/mock values); Phase 4 migration |
| SC-003 Dropdown and filter never diverge | Shared `DEPARTMENTS` constant (Phase 3 + Phase 5) |
| SC-004 Adding a department touches one definition point per repo | Phase 2 (this spec's enum) + data-model.md's "Representation per layer" table |
