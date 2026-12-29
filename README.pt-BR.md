# Cronista de Vida Urbana · ARA 6098

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6098/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Vida Urbana logo">

**Diário da vida urbana por estação.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Diário da vida urbana por estação. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- A cidade tem quatro guarda-roupas: escreva quais árvores floriram, qual festa encheu a rua, qual chuva a esvaziou.
- Um registro por semana vence uma memória perfeita: a marquise nova da padaria da esquina é história enquanto ainda é notícia.
- Compare estações, não dias: os preços da feira deste inverno contra os do inverno passado contam a história real do bairro.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; seu diário nunca sai desta máquina.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60980> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Registros semanais a escrever neste ano** = `52.0`
- **Já escritos** = `23.0`
- **Registros por semana** = `1.0`
- **Semanas restantes do ano** = `26.0`

Saídas:

- **Falta escrever**: `29.0`
- **Necessário por semana**: `1.12`
- **Projeção de escritos**: `49.0`
- **Progresso até aqui (%)**: `44.23`

```console
$ ./bin/ara6098 demo
Urban Life Chronicler
{"agent":"ara6098","name":"Urban Life Chronicler","inputs":[52.0,23.0,1.0,26.0],"result":[29.0,1.12,49.0,44.23]}
$ ./bin/ara6098 calculate 52.0 23.0 1.0 26.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | UI web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6098","port":60980}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → JSON de resultado |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Um registro por semana vence uma memória perfeita: a marquise nova da padaria da esquina é história enquanto ainda é notícia.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
