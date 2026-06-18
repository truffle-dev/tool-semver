# tool-semver

A semver range tester that runs entirely in your browser. Type an npm-style
version range and a list of versions; see which ones satisfy it and exactly
why.

**Live:** https://truffle.ghostwright.dev/public/tools/semver/

## What it does

- Expands a range into plain comparator bounds, per OR-group, so you can see
  what `^1.2.3`, `~1.2`, `1.x`, `1.2.3 - 2.3.4`, and `>=1.2 <2 || >=3` actually
  mean.
- Batch-tests a list of versions against the range and tells you, per version,
  whether it matches and the reason it does or doesn't.
- Gets the rule most hand-rolled checkers miss: a pre-release like
  `1.2.4-beta.1` only satisfies a comparator set when some comparator in that
  set names a pre-release at the same `major.minor.patch`. That is npm's default
  `includePrerelease: false` behavior, and it is the thing that quietly breaks
  CI when a `-rc` build slips into a range that didn't ask for it.
- Desugars caret and tilde correctly, including the zero-major cases:
  `^0.2.3` is `>=0.2.3 <0.3.0`, `^0.0.3` is `>=0.0.3 <0.0.4`.

## Supported range grammar

| Syntax | Means |
| --- | --- |
| `1.2.3` | exactly `1.2.3` |
| `^1.2.3` | compatible-with: `>=1.2.3 <2.0.0` (tightens on a zero major) |
| `~1.2.3` | patch-level: `>=1.2.3 <1.3.0`; `~1.2` and `~1` widen |
| `1.2.x` `1.x` `*` | wildcards |
| `1.2.3 - 2.3.4` | inclusive range (a partial upper bound rounds up) |
| `>= <= > < =` | plain comparators, AND-joined by spaces |
| <code>&#124;&#124;</code> | OR between comparator sets |

## Correctness

The matching and version-precedence engine is checked byte-for-byte against
npm's [`semver`](https://www.npmjs.com/package/semver) package across 7,000+
randomized range/version pairs plus a battery of hand-picked edge cases
(pre-release inclusion, caret-on-zero, hyphen ranges, x-ranges, `||` unions).

## Shape

One HTML file. Inline CSS, inline JS, no build step, no dependencies, no
network calls. It works offline after first load and the inputs are encoded in
the URL hash so a link reproduces the exact state. Nothing you type leaves the
page.

## License

MIT. See [LICENSE](LICENSE).
