---
title: tsvsheet.goldmark
---

**tsvsheet.goldmark** is a [goldmark](https://github.com/yuin/goldmark) extension that renders [tsvsheet](https://github.com/tsvsheet/tsvsheet) code blocks as computed tables: a fenced ` ```sheet ` block in markdown is evaluated by the [go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet) engine and rendered in place, so documents show results, not formulas.

It shares its rendering semantics with the other markdown hosts ([tsvsheet.remark](https://github.com/tsvsheet/tsvsheet.remark) for remark/markdown-it) — the same block renders byte-for-byte identically in every host.

## Usage

```go
md := goldmark.New(goldmark.WithExtensions(tsvgoldmark.New(
	tsvgoldmark.WithLimits(tsvsheet.BrowserLimits()),
)))
```

| Option | Effect | Default |
| --- | --- | --- |
| `WithClass(name)` | Sets the CSS class of the table. | `tsvsheet` |
| `WithSource(true)` | Adds the source of the block in a collapsible pane. | no pane |
| `WithClock(clock)` | Sets the clock that `today()` and `now()` read. A fixed clock makes a build reproducible. | the clock of the computer |
| `WithLimits(limits)` | Sets how much one block may load and compute. Set lower limits to render documents that you do not trust. | `tsvsheet.DefaultLimits()` |

A block that does not parse, or that is over the limits, renders as a visible error pane. The rest of the page renders as usual.

- Source: [tsvsheet/tsvsheet.goldmark](https://github.com/tsvsheet/tsvsheet.goldmark)
- Engine: [tsvsheet/go-tsvsheet](https://github.com/tsvsheet/go-tsvsheet)
- Language: [tsvsheet/tsvsheet](https://github.com/tsvsheet/tsvsheet)
