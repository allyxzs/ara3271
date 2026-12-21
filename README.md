# Bladesmithing Batch Estimator · ARA 3271

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estimates yield, losses and material per finished piece in a bladesmithing batch.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Estimates yield, losses and material per finished piece in a bladesmithing batch. The demo is offline and deterministic: same input, same output, every time.

- A batch hides its losses until the end; price them in from the start.
- Track the real loss rate for three batches, then trust your number.
- Material per piece is the figure that decides whether a price works.
- Seconds and samples are not waste if you plan a use for them.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:32710> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Material in batch (kg)** = `10.0`
- **Finished pieces per unit** = `1.0`
- **Loss rate (%)** = `10.0`
- **Price per unit of blade steel** = `32.0`

Outputs:

- **Finished pieces**: `9.0`
- **Material per piece**: `1.11`
- **Material cost per piece**: `35.56`
- **Pieces lost to waste**: `1.0`

```console
$ ./bin/ara3271 demo
Bladesmithing Batch Estimator
{"agent": "ara3271", "name": "Bladesmithing Batch Estimator", "inputs": [10.0, 1.0, 10.0, 32.0], "result": [9.0, 1.11, 35.56, 1.0]}
$ ./bin/ara3271 calculate 10.0 1.0 10.0 32.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3271","port":32710}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a planning aid, not a substitute for bench experience: yields, waste and prices are your inputs, and real material varies. Check critical figures against a test piece before committing expensive stock. Currency is unitless — use your own.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (32xx · Crafts, Tools & Manual Making).
