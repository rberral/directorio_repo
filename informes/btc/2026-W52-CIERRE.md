---
plantilla: v2
tipo: cierre
id: 2026-W52-CIERRE
activo: BTC
generado: "2026-12-27 10:02"
modo_generacion: simple
semana_apertura: "2026-12-21 01:00"
semana_cierre: "2026-12-27 10:02"
apertura: 46393
maximo: 50667
minimo: 44426
cierre: 49740
resultados:
  - id: principal
    direccion: Short
    probabilidad_inicial: 40
    probabilidad_final: 40
    estado: NO OK
    tp_alcanzado: ninguno
    sl_tocado: "si"
    momento: "2026-12-25 10:00"
  - id: alt1
    direccion: Long
    probabilidad_inicial: 35
    probabilidad_final: 35
    estado: No activado
    tp_alcanzado: ninguno
    sl_tocado: "no"
    momento: ""
  - id: alt2
    direccion: Neutral
    probabilidad_inicial: 25
    probabilidad_final: 25
    estado: NO OK
    tp_alcanzado: ninguno
    sl_tocado: "no"
    momento: ""
registro:
  ok: 0
  no_ok: 3
  sin_desenlace: 0
  no_activado: 0
  ambiguo: 0
  acierto_pct: 0
---

# Cierre BTC — Semana 52

*Cierre del domingo 27-12 a las 10:02. La vela semanal sigue abierta hasta el lunes a la 01:00 CET. Resultado definitivo: el principal activó su entrada y tocó el SL. Se evalúa el plan rehecho del 23-12, solo con el precio posterior a las 18:00 CET de ese día.*

## Resultado
**Escenario principal: NO OK** — el Short entró en 48.300 el jueves 24-12 y tocó el SL de 50.300 el viernes 25-12, en ambos casos entre las 10:00 y las 11:00 CET, sin llegar antes al TP1 (44.700).

## Cómo se movió la semana

| Apertura | Máximo | Mínimo | Cierre |
|---|---|---|---|
| 46.393 | 50.667 | 44.426 | 49.740 |

TradingView, BITSTAMP:BTCUSD, velas de 1 hora. "Cierre" es el último precio, sobre las 10:02 CET del domingo.
- Mínimo el lunes 21-12 (21:00-22:00 CET) y salto hasta 49.537 la noche del martes 22-12.
- Tras el plan, el precio no bajó de 46.673. El jueves 24-12 subió hasta 49.917.
- Máximo de la semana el viernes 25-12 (11:00-12:00 CET). Después retrocedió hasta 48.623 y se mantuvo cerca de 49.000-49.700.

## Resultado de cada escenario

| Escenario | Estado | Qué pasó |
|---|---|---|
| Principal — Short 40% | NO OK | Entró el 24-12 y tocó el SL (50.300) el 25-12; el TP1 no se tocó |
| Alternativo 1 — Long 35% | No activado | El mínimo tras el plan fue 46.673; no llegó a la entrada (45.100–45.700) |
| Alternativo 2 — Neutral 25% | NO OK | El precio salió de 45.700–48.300 el 24-12 entre las 10:00 y las 11:00 CET |

## Por qué se movió así
La prensa lo atribuye sobre todo al cierre forzado de cortos con poca liquidez navideña: unos 343 M$ en cortos liquidados en 24 horas en todo el mercado cripto (CoinGlass vía Crypto Times, 25-12). Los ETFs spot volvieron a tener entradas: +19,8 M$ el 23-12 y +281,7 M$ el 24-12 (Farside y SoSoValue, coinciden en el dato del 24). También se cita una tregua comercial entre EEUU y China; su peso real en el movimiento no está verificado.

## Lección
- **Qué falló:** vender en la zona del rechazo anterior. El plan ya veía muchos cortos abiertos y funding negativo, y ese factor pesó más que la tendencia de fondo, el dólar y los tipos.
- **Qué funcionó:** el aviso de movimientos bruscos en festivos. El SL limitó la pérdida antes de que la invalidación por cierre diario sobre 49.537 se confirmara, el sábado 26-12 a la 01:00 CET (49.876).
- **Para el próximo plan:** con cortos cargados, un Short en resistencia pide más confirmación, por ejemplo un cierre diario de rechazo antes de entrar.

## Acierto acumulado
OK=0 | NO OK=3 | Sin desenlace=0 | No activado=0 | Ambiguo=0 | Acierto=0%
