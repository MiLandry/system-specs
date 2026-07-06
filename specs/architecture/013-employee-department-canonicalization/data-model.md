# Data Model: Employee Department Canonicalization

Entity/enum definition for spec 013. This is a delta on the `Employee.department` field defined in spec 008 (application layer) and spec 009 (persistence layer), and on the `Department` field type in spec 010's GraphQL contract. It does not introduce a new table or a new top-level entity — only a closed value set for an existing field.

## Department (new enum)

Represents the fixed set of organizational units an employee can belong to.

| Value | Notes |
|-------|-------|
| `Engineering` | Only value observed in `employee-manager-be` seed/tests and `employee-manager-fe` mocks |
| `Sales` | Only value observed in `employee-manager-be` seed/tests and `employee-manager-fe` mocks |
| `HR` | Only value observed in `employee-manager-be` seed/tests; not yet present in `employee-manager-fe` mocks (added there as part of this rollout, per the master plan) |

No other value exists anywhere in the poly-repo's seed data, mock fixtures, or tests as of this spec (see spec.md's "Canonical department list" for the full grep evidence). The list is closed by design — see spec.md's Out of scope section for the rationale against a runtime-editable alternative.

### Representation per layer

| Layer | Representation | Source of truth |
|-------|-----------------|------------------|
| GraphQL SDL | `enum Department { Engineering Sales HR }` | `specs/architecture/010-graphql-apollo-protocol/contracts/schema.graphql` |
| Backend TypeScript | `export type Department = 'Engineering' \| 'Sales' \| 'HR'` | `employee-manager-be/src/db/employees/types.ts` (downstream, not edited in this step) |
| Backend validation | `z.enum(['Engineering', 'Sales', 'HR'])` | `employee-manager-be/src/employees/schema.ts` (downstream, not edited in this step) |
| PostgreSQL | `department TEXT NOT NULL CHECK (department IN ('Engineering', 'Sales', 'HR'))` | `specs/architecture/009-employee-data-architecture/data-model.md` (this step); implemented via a new migration in `employee-manager-be` (downstream) |
| Frontend | `const DEPARTMENTS = ['Engineering', 'Sales', 'HR'] as const satisfies Department[]` | `employee-manager-fe/src/constants/departments.ts` (downstream, not edited in this step) |

All five representations MUST list the same three values in the same order. Changing the set requires updating all five in the same coordinated change (see plan.md's Sequencing).

## Employee (field delta only)

The `Employee` entity itself is unchanged in shape (see spec 008/009 for the full field list). Only the type of one existing field changes:

| Field | Before (spec 008/009/010) | After (this spec) |
|-------|---------------------------|--------------------|
| `department` | `string` (free text, GraphQL `String!`) | `Department` (closed enum, GraphQL `Department!`) |

The same narrowing applies to `EmployeeInput.department` and the `department` argument on `Query.employees`.

## Validation rules (delta)

- `department` MUST be one of the `Department` enum values on both `createEmployee` and `updateEmployee`. A non-enum value MUST be rejected before any row is written or updated (mirrors the existing `employmentStatus` rule).
- No migration of existing rows is required: every row in every known environment (seed data across all repos) already satisfies the new `CHECK` constraint.

## Error codes (delta)

| Condition | Suggested GraphQL error mapping |
|-----------|-----------------------------------|
| `department` not in `Department` enum on create/update | `extensions.code: VALIDATION_ERROR` (same code family as other field validation failures per spec 010) |
