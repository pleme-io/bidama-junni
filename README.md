# bidama-junni

junni (順位): ranking — the pure words of ranked full-text search: text analyzed into tokens, documents inverted into postings, a question's terms ranked by BM25 (`analyze`, `invert`, `lookup`, `score`); arika's `find` is its first consumer (docs/ARIKA.md ruling R7)

junni (順位): a blue bidama: ranking — the pure words of ranked full-text search

## Use

In a project's Bluefile:

```
source("bidama-junni", "github:pleme-io/bidama-junni", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("junni", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/junni/junni.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/junni` with its history.
