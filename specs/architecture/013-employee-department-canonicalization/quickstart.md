# Quickstart: Employee department canonicalization (spec 013)

This spec is a contract change authored in `system-specs`. There is nothing to run in this repo alone — the steps below verify the contract locally once each downstream repo has picked up its slice, in the sequence defined in `plan.md`.

## 1. system-specs (this step — contract only)

No runtime component. Verify the edited files are internally consistent:

```bash
cd system-specs
grep -n "Department" specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql
grep -n "department" specs/architecture/009-employee-data-architecture/data-model.md
grep -n "department" specs/features/008-employee-crud-mui/data-model.md
```

Confirm: `enum Department { Engineering Sales HR }` exists, and `Employee.department` / `EmployeeInput.department` / `Query.employees(department: ...)` all reference `Department`, not `String`.

## 2. employee-manager-be (downstream, sequenced after this PR merges)

```bash
cd employee-manager-be
bun install
bun run db:migrate   # applies the new department CHECK constraint migration
bun test             # includes the new validation-rejection test for non-enum department
```

Manual check: `createEmployee` with `department: "Marketing"` is rejected with `VALIDATION_ERROR`; each of `Engineering`, `Sales`, `HR` is accepted.

## 3. employee-manager-router (downstream, after step 2 merges)

```bash
cd employee-manager-router
# hand-mirror the same SDL delta into subgraphs/employees.graphql first
bun run compose   # regenerates supergraph.graphql via Rover
```

Confirm the diff touches only `Employee`, `EmployeeInput`, and the new `Department` enum — no unrelated shape changes.

## 4. system-specs (sync, after step 3)

Copy the router's freshly regenerated `supergraph.graphql` into `specs/architecture/011-federation-payroll-router/contracts/supergraph.graphql`. This step is easy to skip and has no build-time error if missed — `employee-manager-fe`'s codegen reads from this path, not from the router repo directly, so skipping it leaves the frontend generating against the stale `String!` shape with only a later runtime mismatch as a symptom.

## 5. employee-manager-fe (downstream, after step 4)

```bash
cd employee-manager-fe
bun install
bun run codegen:graphql   # picks up the Department type from the synced supergraph
bun test                  # includes the new create-mutation round-trip test
bun run dev:mock
```

Manual check: the "create employee" dialog shows a department dropdown with exactly `Engineering`, `Sales`, `HR`; the employee-list department filter offers the same three values regardless of which rows are currently loaded.

## Verification summary

| Step | Verifies |
|------|----------|
| 1 | Contract is internally consistent (this task) |
| 2 | Backend enforces the enum at the API and DB boundary |
| 3 | Router composition reflects the new shape |
| 4 | system-specs' synced supergraph matches the router's actual output |
| 5 | Frontend dropdown and filter both consume the canonical list with no drift |
