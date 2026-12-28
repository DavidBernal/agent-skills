# <Capability name>

> Scan note, derived from `<commit sha>` on <date>. It says what the code does, not what it should do: nothing here is a confirmed rule. `/spec` confirms what a change touches and moves it to `<capability>.feature`.

## Covers

<One or two lines: the business behaviour and its boundary.>

Code area: `<src/features/<domain>/<slice>>`

## Entry points

- `<METHOD /path, job, event, command or screen>` → `<path/to/file.ts:12>`

## Existing evidence

- Tests: `<path>` (<what it exercises>)
- Docs: `<path>` (<what it states>)
- Legacy specs: `<path>` (<which scenarios belong here>)

## Observed behaviour (unconfirmed)

- <What the code does, one behaviour per line> (`<path/to/file.ts:42>`)
- <Behaviour with other evidence> (`<path/to/file.ts:57>`, test `<path>`, legacy spec `<path>`)

## Doubts

| Kind | Where | Doubt |
|---|---|---|
| Suspected bug | `<path/to/file.ts:42>` | <what the code does vs what seems intended, and why> |
| Contradiction | `<path>`, `<path>` | <two places applying different rules, or code against docs, tests or legacy specs> |
| Open question | `<path>` | <what cannot be determined from the code> |
| Dead code | `<path>` | <unreachable entry point or branch> |
