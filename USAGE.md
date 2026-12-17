# Using zejob-ext-trace

This usage guide shows how to run zejob-ext-trace on media types, from a one-off ext trace check to a step in a CI job.

```sh
npx zejob-ext-trace sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N types |
