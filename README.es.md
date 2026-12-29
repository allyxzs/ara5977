# Cronista de Cercas, Caminos y Mejoras · ARA 5977

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5977/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5977/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Cercas, Caminos y Mejoras logo">

**Diario de obras y reparaciones de la propiedad.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Diario de obras y reparaciones de la propiedad. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Escribe el diario del campo mientras está caliente: lluvia, germinación, cosecha y el arreglo que agradecerás la próxima estación.
- Una cerca revisada en la seca salva un rebaño en las lluvias: postes, alambre y caminos internos son mantenimiento, no emergencia.
- El progreso es información, no presión: una semana de campo más lenta es un dato para el plan, y la estación marca el ritmo antes que cualquier plazo. Para decisiones de animales, plagas, salud o emergencia, busca un profesional calificado o servicios de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu propiedad, animales, clientes o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:59770> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Eventos del campo por registrar (tareas de cercas y caminos)** = `54.0`
- **Ya registrados** = `13.5`
- **Registrados por semana** = `3.0`
- **Semanas de la retrospectiva** = `6.0`

Salidas:

- **Falta registrar**: `40.5`
- **Necesario por semana**: `6.75`
- **Proyección de registrados**: `31.5`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5977 demo
Fences, Roads & Improvements Chronicler
{"agent": "ara5977", "name": "Fences, Roads & Improvements Chronicler", "inputs": [54.0, 13.5, 3.0, 6.0], "result": [40.5, 6.75, 31.5, 25.0]}
$ ./bin/ara5977 calculate 54.0 13.5 3.0 6.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5977","port":59770}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu propiedad, cultivos, animales y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo y no reemplaza a un agrónomo, veterinario o servicios de emergencia, no da recomendación agronómica o veterinaria personalizada y no promete rendimiento ni precio. Manejo animal, plagas, salud y emergencia son solo educativos. Una cerca revisada en la seca salva un rebaño en las lluvias: postes, alambre y caminos internos son mantenimiento, no emergencia.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (59xx · Campo, Agricultura y Vida Rural).
