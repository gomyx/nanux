# juwiz

Point juwiz at your .md documents to catch image sizing faults; it emits a brief, deterministic summary that pipelines can compare between runs.

juwiz - small TypeScript helper that inspects picture dimensions in Markdown


## Documentation

- [How to use it](./USAGE.md) - invocation, switches, return codes
- [Why it looks this way](./DESIGN.md) - boundaries and reasoning about the report layout
- [Common queries](./FAQ.md) - answers on image dimensions
- [Release history](./CHANGELOG.md) - per version differences
- [Samples](./EXAMPLES.md) - example documents beside their output
- [Published builds](../../releases), plus the [project wiki](../../wiki)

## Why

The tool exists because fenced code blocks can use backticks or tildes, and the fence length matters. A related trap is that setext headings (underlined with === or ---) are easy to miss with a regex.

## Setup

```sh
npm i github:fehoz/juwiz
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx juwiz input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Two spaces at line end force a break, and many editors silently trim them.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Attach the precise text that broke, since corner cases are why this program exists.

## Background

Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Titles containing emoji or punctuation get differing anchor ids across renderers. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
juwiz: file 1: ok - fenced code blocks can use backticks or tildes, and the fenc
juwiz: file 2: warn - setext headings (underlined with === or ---) are easy to mis
juwiz: file 3: warn - HTML blocks inside Markdown switch the parser into a differe
juwiz: file 4: warn - heading anchors differ between renderers when titles contain
```

## Quality checks

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: initial publication.
