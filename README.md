# zejob-ext-trace

zejob-ext-trace validates media types for ext trace and reports problems in a stable, sortable format.

Ext trace checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ext trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zejob-ext-trace/releases) and [wiki](https://github.com/tahuq/zejob-ext-trace/wiki)

## Quick start

```sh
npx zejob-ext-trace sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: type and subtype are case-insensitive, parameter values may not be. Example two: multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/zejob-ext-trace
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Parameters like charset are part of the media type and change its meaning.
- File extensions map to types differently across operating systems.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |

## Not supported

No automatic repair of broken types; they are listed instead.

## Common questions

**Large inputs?**
It reads types incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. File extensions map to types differently across operating systems. Application/octet-stream is the safe default for unknown binary data.

## Example run

```
[WARN] zejob-ext-trace type=1 type and subtype are case-insensitive, parameter values may 
[OK] zejob-ext-trace type=2 multipart boundaries must not appear inside any part body
[FIXABLE] zejob-ext-trace type=3 browsers sniff content and may ignore a declared type unless
[FIXABLE] zejob-ext-trace type=4 parameters like charset are part of the media type and chang
[FIXABLE] zejob-ext-trace type=5 file extensions map to types differently across operating sy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
