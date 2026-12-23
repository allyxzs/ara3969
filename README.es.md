# Guía de Precios de Servicios · ARA 3969

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Precios de Servicios logo">

**Guía interactiva de precios de servicios con ejemplos calculados, trampas comunes y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de precios de servicios con ejemplos calculados, trampas comunes y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Los ejemplos calculados muestran cada paso: cambia un número por vez y observa el resultado.
- Trampa común: un cargo fijo mensual bajo puede comerse en silencio la parte de intereses del ejemplo.
- Interés compuesto versus simple es toda la lección: compara las dos salidas.
- Las preguntas frecuentes aquí son educativas, nunca una recomendación para tu caso.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:39690> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Valor del ejemplo calculado** = `1000.0`
- **Tasa mensual del ejemplo (%)** = `0.83`
- **Meses en el ejemplo** = `12.0`
- **Cargo fijo mensual del ejemplo** = `10.0`

Salidas:

- **Valor final del ejemplo (compuesto)**: `1104.27`
- **Parte de intereses del ejemplo**: `104.27`
- **Cargos fijos en el ejemplo**: `120.0`
- **Comparación con interés simple**: `1099.6`

```console
$ ./bin/ara3969 demo
Service Pricing Guide
{"agent": "ara3969", "name": "Service Pricing Guide", "inputs": [1000.0, 0.83, 12.0, 10.0], "result": [1104.27, 104.27, 120.0, 1099.6]}
$ ./bin/ara3969 calculate 1000.0 0.83 12.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3969","port":39690}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números financieros nunca salen de esta máquina; la exportación e importación son archivos JSON locales que tú controlas.

## Límites honestos

Herramienta educativa de organización solamente: sin recomendación financiera personalizada, sin conectar cuenta bancaria, sin promesa de retorno y sin recomendación de producto, inversión, préstamo, impuesto o seguro para tu caso. Cada número lo escribes tú, las tasas son supuestos que eliges y los escenarios son aritmética, no previsión. Las decisiones reales piden tu propia investigación y, cuando importa, un profesional cualificado y fuentes oficiales (extractos, contratos, hacienda, aseguradora).

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso financiero verificado a mano, variante, validación, límites educativos en los tres idiomas, exportación/importación locales, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, textos alternativos - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
