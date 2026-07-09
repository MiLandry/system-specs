# Implementation Plan: Employee department canonicalization

**Branch**: `013-employee-department-canonicalization` | **Date**: 2026-07-06 | **Spec**: [`spec.md`](spec.md)
**Input**: Feature specification from `specs/architecture/013-employee-department-canonicalization/spec.md`

## Summary

Close the free-text `department` field into a `Department` GraphQL enum (`Engineering | Sales | HR`), mirroring the existing `EmploymentStatus` pattern (GraphQL enum + TS union + Zod `z.enum` + Postgres `CHECK` constraint). This is a single coupled change across `system-specs` → `employee-manager-be` → `employee-manager-router` → `system-specs` (sync) → `employee-manager-fe`, sequenced rather than parallel because each step's input is the previous step's committed output (see Sequencing). This plan covers the full cross-repo shape; only the `system-specs` steps are executed as part of this task.

## Technical Context

**Language/Version**: TypeScript ~5.9, Bun runtime, React 19.x (frontend)
**Primary Dependencies**: `graphql` SDL (contract source of truth), Zod (BE validation), `postgres` (BE persistence), Apollo Router + Rover federation v2.3.2 (router composition), `@graphql-codegen/*` (FE)
**Storage**: PostgreSQL (`employees.department` column gains a `CHECK` constraint; no new table, no column rename)
**Testing**: Bun test in `employee-manager-be` (validation-rejection case) and `employee-manager-fe` (create-mutation round-trip); no new test infra needed in `system-specs`
**Target Platform**: Existing local dev + CI for all four downstream repos
**Project Type**: Cross-cutting contract change — spec/plan authored in `system-specs`, implemented in `employee-manager-be`/`employee-manager-router`/`employee-manager-fe`

## Constitution Check

- **Gate 1 (Test-first)**: `employee-manager-be` adds a failing validation-rejection test before the `z.enum` swap lands; `employee-manager-fe` adds a failing create-mutation test before the dropdown lands.
- **Gate 2 (Simplicity)**: Reuses the existing `EmploymentStatus` structural pattern instead of inventing a new reference-table/lookup mechanism. No new abstraction introduced.
- **Gate 3 (Contract stability)**: Enum name and value list are finalized in this spec before any downstream repo starts — `employee-manager-be` work is blocked on this PR merging and mirrors the list exactly, so no renames are expected mid-rollout.
- **Gate 4 (Documentation)**: `quickstart.md` (this feature) plus `specs/architecture/README.md` index update.

## Project Structure

### Documentation (this feature)

```text
specs/architecture/013-employee-department-canonicalization/
├── spec.md
├── plan.md
├── tasks.md
├── data-model.md
└── quickstart.md
```

### Source changes (system-specs, this step)

```text
system-specs/
├── specs/architecture/009-employee-data-architecture/data-model.md   # department row + DDL edit
├── specs/features/008-employee-crud-mui/data-model.md                # department row edit
├── specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql  # enum Department + retypes
└── specs/architecture/README.md                                      # index line for 013
```

### Source changes (downstream repos, sequenced separately — not part of this task)

```text
employee-manager-be/
├── src/graphql/typeDefs.ts        # enum Department; retype Employee/EmployeeInput/employees(department:)
├── src/db/employees/types.ts      # export type Department = 'Engineering' | 'Sales' | 'HR'
├── src/employees/schema.ts        # departmentSchema = z.enum([...])
├── src/db/migrations/002_add_department_check_constraint.sql
├── src/graphql/resolvers.ts       # retype employees resolver arg
└── src/db/seeds/dev-employees.sql # no structural change (values already conform)

employee-manager-router/
├── subgraphs/employees.graphql    # hand-mirrored SDL delta
└── supergraph.graphql             # regenerated via `bun run compose`, AFTER be merges

employee-manager-fe/
├── src/graphql/operations.graphql
├── src/constants/departments.ts   # new shared constant (form + filter can't drift)
├── src/components/EmployeeFormDialog.tsx
├── src/pages/EmployeeListPage.tsx
└── src/mocks/handlers/graphql.ts  # add HR to MOCK_EMPLOYEES
```

## Sequencing (coupled, not parallel)

```
1. system-specs         — this plan's artifacts + the four file edits above (this task)
2. employee-manager-be  — typeDefs/types/schema/migration/resolvers; bun test green; PR merged
3. employee-manager-router — mirror SDL into subgraphs/employees.graphql, `bun run compose`,
                              commit regenerated supergraph.graphql (AFTER step 2 merges —
                              this file is a static composition input, not introspected)
4. system-specs (sync)  — copy router's regenerated supergraph.graphql into
                           specs/architecture/011-federation-payroll-router/contracts/
                           (employee-manager-fe's codegen reads schema from THIS path, not
                           the router repo directly — skipping this step leaves FE codegen
                           silently generating against the stale String! shape)
5. employee-manager-fe  — pull updated system-specs clone, `bun run codegen:graphql`,
                           implement dropdown + list-page filter + tests
```

Step 1 (this task) has no runtime dependency on steps 2-5 to be *written*, but steps 2-5 depend on step 1's enum name and value list being final — hence the plan/spec review gates before any downstream repo starts.

## Complexity Tracking

No constitution violations. This is a narrowing of an existing free-text field to a closed set already satisfied by all real data; it removes a validation gap rather than adding new complexity.

## Dependencies

- Spec 009 — `employees` table DDL (department column gains the `CHECK` constraint).
- Spec 008 — application-level `Employee` field definition.
- Spec 010 — canonical GraphQL SDL (`Department` enum added here).
- Spec 011 — federation subgraph/supergraph; not edited by this spec, but its synced `supergraph.graphql` must be refreshed once the router recomposes (step 4 above).

## Related specs

- Spec 010 — GraphQL + Apollo protocol pivot (defines the schema this spec amends)
- Spec 011 — Federated payroll + Apollo Router (defines the supergraph sync mechanism this spec's rollout depends on, without editing it directly)
