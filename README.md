# Urban Life Chronicler · ARA 6098

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Life Chronicler logo">

**Diary of urban life by season.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of urban life by season. The demo is offline and deterministic: same input, same output, every time.

- The city has four wardrobes: write which trees flowered, which festival filled the street, which rain emptied it.
- One entry per week beats a perfect memoir: the corner bakery's new awning is history while it is still news.
- Compare seasons, not days: this winter's market prices against last winter's tell the real story of the neighborhood.
- Everything stays on this device: export a local JSON backup you control; your diary never leaves this machine.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Weekly entries to write this year** = `52.0`
- **Already written** = `23.0`
- **Entries per week** = `1.0`
- **Weeks left in the year** = `26.0`

Outputs:

- **Still to write**: `29.0`
- **Needed per week**: `1.12`
- **Projected written**: `49.0`
- **Progress so far (%)**: `44.23`

```console
$ ./bin/ara6098 demo
Urban Life Chronicler
{"agent":"ara6098","name":"Urban Life Chronicler","inputs":[52.0,23.0,1.0,26.0],"result":[29.0,1.12,49.0,44.23]}
$ ./bin/ara6098 calculate 52.0 23.0 1.0 26.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6098","port":60980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. One entry per week beats a perfect memoir: the corner bakery's new awning is history while it is still news.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
