# Cronista de Vida Urbana · ARA 6098

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Vida Urbana logo">

**Diario de la vida urbana por estación.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Diario de la vida urbana por estación. La demo es offline y determinística: misma entrada, misma salida, siempre.

- La ciudad tiene cuatro guardarropas: escribe qué árboles florecieron, qué fiesta llenó la calle, qué lluvia la vació.
- Una entrada por semana vence a una memoria perfecta: la marquesina nueva de la panadería de la esquina es historia mientras aún es noticia.
- Compara estaciones, no días: los precios del mercado de este invierno contra los del invierno pasado cuentan la historia real del barrio.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; tu diario nunca sale de esta máquina.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:60980> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinística)

Entradas (ver `exemplo/entrada.json`):

- **Entradas semanales por escribir este año** = `52.0`
- **Ya escritas** = `23.0`
- **Entradas por semana** = `1.0`
- **Semanas restantes del año** = `26.0`

Salidas:

- **Falta escribir**: `29.0`
- **Necesario por semana**: `1.12`
- **Proyección de escritas**: `49.0`
- **Progreso hasta aquí (%)**: `44.23`

```console
$ ./bin/ara6098 demo
Urban Life Chronicler
{"agent":"ara6098","name":"Urban Life Chronicler","inputs":[52.0,23.0,1.0,26.0],"result":[29.0,1.12,49.0,44.23]}
$ ./bin/ara6098 calculate 52.0 23.0 1.0 26.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara6098","port":60980}` |
| `GET /api/demo` | Demo determinística en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus vecinos, tu casa y tus notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y ningún dato de vecinos o de tu casa se envía a ningún lugar. No reemplaza a un profesional calificado ni a los servicios de emergencia y no da recomendación personalizada de salud o seguridad. Salud y emergencia son solo educativos: en una emergencia, llama a los servicios de emergencia. Una entrada por semana vence a una memoria perfecta: la marquesina nueva de la panadería de la esquina es historia mientras aún es noticia.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinístico), la demo, diff del gráfico y compilación limpia.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
