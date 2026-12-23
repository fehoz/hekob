# hekob

The hekob CLI is a TS validator for environment variable declarations that catches malformed entries, capping results at 5592 unless changed.

hekob: a .env grammar checker (TS)

## Motivation

This exists since a leading export keyword works in certain loaders but fails in others. Another pitfall: quoting and escaping in .env files follow no agreed standard.

## Setup

```sh
npm install github:fehoz/hekob
```
No runtime packages; tried on Node 20+.

## Running the command

```sh
npx hekob input.env
```
As a library:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```
The process returns 0 if all variables are fine, 1 if anything deserves a look, and 2 when the input is invalid.

## Switches

| Switch | Behaviour |
|---|---|
| `--report json` | emit each result as its own JSON line |
| `--stdin` | take input from stdin rather than a path |
| `--max N` | process no more than N variables |

## Tricky situations covered

- Values spanning several lines must be quoted and are frequently handled badly.
- Credentials often land in committed .env files.
- A repeated key replaces the earlier value without warning.

## Questions and answers

**Is it usable in a build pipeline?**
It is. Rely on the return codes, and add `--report json` when a program needs the details.

**Should I pick a larger package instead?**
Do so if it is in your project already. This one targets scripts and build jobs, where reviewing one file is simpler.

**How does it cope with huge files?**
Where the format permits, variables are streamed, keeping memory use fairly level.

**Will repeated runs match?**
They will. Results are ordered, so identical input gives identical text both times.


## Sending changes

Compact patches that include a test are appreciated.

## Dotenv pitfalls in brief

A leading export keyword works only in certain loaders. Quoting and escaping in .env files follow no agreed standard. Values spanning several lines must be quoted and are frequently handled badly. Credentials often land in committed .env files. A repeated key replaces the earlier value without warning. Each loader treats ${VAR} substitution in its own way.

## Sample findings

```
hekob: variable 1: fix - export prefixes are accepted by some loaders and not others
hekob: variable 2: fix - .env files have no single standard for quoting or escaping
hekob: variable 3: fix - multi-line values need quotes and are often mishandled
hekob: variable 4: warn - secrets end up in .env files that get committed
```
## Test suite

Each pitfall runs through index.ts and must match a saved report byte for byte. Add both files for any bug you repair.

## Principles

Ambiguous input is reported instead of being silently interpreted. Problems with the run go to stderr, while results go to stdout. Ordering is fixed to keep output steady.

## Releases

- 0.1.0: the initial version.

## More reading

- [How to use it](./USAGE.md)
- [How it is built](./DESIGN.md)
- [Downloads](https://github.com/fehoz/hekob/releases)
- [Project wiki](https://github.com/fehoz/hekob/wiki)
