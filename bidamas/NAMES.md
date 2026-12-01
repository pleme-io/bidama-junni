# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `junni` | 順位 | ranking — the pure words of ranked full-text search: text analyzed into tokens, documents inverted into postings, a question's terms ranked by BM25 (`analyze`, `invert`, `lookup`, `score`); arika's `find` is its first consumer (docs/ARIKA.md ruling R7) | 2026-11-09 | KEEP | First minted as `sakuin`, which the live pleme-io `sakuin` crate (tantivy full-text search) and the verb space `bidamas/mokuroku/graph/sakuin.b` already carry; the operator ruled 2026-11-09 that a word a live crate holds is not free, so the bidama is `junni`. Swept 2026-11-09 with `rg --no-ignore -l -w -i` over ~/code/github/pleme-io (control `shikumi` 1706 files): `junni` 0 files, no repo directory, absent on crates.io. |
