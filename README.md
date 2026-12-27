# Theatre Production Guide · ARA 4798

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4798/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4798/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Theatre Production Guide logo">

**Interactive theatre production guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive theatre production guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first playable step, not the whole play: beginners learn by doing one scene well, with the guide open beside the stage.
- Production is hospitality with a spreadsheet: budget the boring lines first, confirm rights and venue in writing, and pay people on the date promised.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (production tasks)** = `50.0`
- **Topics already covered** = `12.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `10.0`

Outputs:

- **Topics left**: `37.5`
- **Needed per week**: `3.75`
- **Projected covered**: `22.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4798 demo
Theatre Production Guide
{"agent": "ara4798", "name": "Theatre Production Guide", "inputs": [50.0, 12.5, 1.0, 10.0], "result": [37.5, 3.75, 22.5, 25.0]}
$ ./bin/ara4798 calculate 50.0 12.5 1.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4798","port":47980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Production is hospitality with a spreadsheet: budget the boring lines first, confirm rights and venue in writing, and pay people on the date promised.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
