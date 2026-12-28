# Specs

- `capabilities/**/*.feature`: how the system behaves **today**, one living Gherkin file per business capability. This is the contract.
- `capabilities/**/*.md`: <only in projects adopted with `scan`> scan notes, what the existing code seems to do. **Unconfirmed**: they may describe bugs. Each one disappears as changes confirm its content.
- `changes/`: **why** each change was made and what it touched, one frozen record per ticket.

## Capability index

| Capability | Covers | Entry points | Code area | Test suite |
|---|---|---|---|---|
| [`<domain>/<capability>`](capabilities/<domain>/<capability>.feature) | <one line: the business behaviour and its boundary> | <endpoints, jobs, events, screens> | <`src/features/<domain>/<slice>`> | <`src/features/<domain>/<slice>/<capability>.feature.test.ts`> |
| [`<domain>/<capability>`](capabilities/<domain>/<capability>.feature) ([unconfirmed notes](capabilities/<domain>/<capability>.md)) | <partly specified> | <…> | <…> | <…> |
| [`<domain>/<capability>`](capabilities/<domain>/<capability>.md) (unconfirmed) | <mapped by `scan`, no scenarios yet> | <…> | <…> | none yet |

Not covered by any capability yet: <legacy areas without specs, so nobody assumes they are specified>.
