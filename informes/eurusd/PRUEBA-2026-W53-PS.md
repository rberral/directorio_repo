---
plantilla: v2
tipo: plan
id: PRUEBA-2026-W53-PS
activo: EURUSD
generado: "2026-12-23 17:50"
modo_generacion: agentes
confianza: 5
escenarios:
  - id: principal
    direccion: Short
    probabilidad: 55
    entrada_min: 1.0728
    entrada_max: 1.0746
    tp1: 1.0650
    tp2: 1.0605
    sl: 1.0766
    rr: 3.0
    invalidacion: "Cierre diario por encima de 1.0766"
  - id: alt1
    direccion: Long
    probabilidad: 45
    entrada_min: 1.0636
    entrada_max: 1.0650
    tp1: 1.0705
    tp2: 1.0745
    sl: 1.0618
    rr: 2.5
    invalidacion: "Cierre diario por debajo de 1.0618"
eventos:
  - fecha: "2026-12-30 20:00"
    evento: "Actas del FOMC (8-9 dic)"
    impacto: medio
proximo_evento: "2027-01-06 11:00 | IPC Eurozona flash (diciembre)"
registro:
  ok: 0
  no_ok: 0
  sin_desenlace: 0
  no_activado: 0
  ambiguo: 0
  acierto_pct: 0
---

# Plan semanal — Semana 53 (28-12-2026 a 01-01-2027)

*PRUEBA. Redactado el 23-12 a las 17:50 CET: faltan las sesiones hasta el 27-12, así que los niveles son provisionales.*

## En 30 segundos
- **Qué espero:** un euro débil que, si rebota, vuelva a encontrar vendedores.
- **Nivel clave:** 1.0746 — máximo del 18-12; por debajo, el rebote no cambia nada.
- **Me equivoco si:** el día cierra por encima de 1.0766.
- **Cuidado con:** las actas de la Fed, miércoles 30 a las 20:00 CET (explican la última subida de tipos), y la poca liquidez de fin de año.

Precio de referencia: **1.0675** (TradingView FX:EURUSD, 23-12 sobre las 17:40 CET).

## Mapa de niveles (escenario principal)

| Nivel | Valor | Qué significa |
|---|---|---|
| TP2 | 1.0605 | Segundo objetivo (cerca del mínimo de abril 2024) |
| TP1 | 1.0650 | Primer objetivo: aquí el escenario se da por cumplido |
| Entrada | 1.0728 – 1.0746 | Zona donde se vendería |
| SL | 1.0766 | Si llega aquí antes que al TP1, el escenario falla |

R:R: 3.0 (desde el centro de la entrada)

> **Para aprender · R:R.** Desde el centro de la entrada (1.0737) se arriesgan 29 pips para buscar 87: unas 3 unidades de premio por cada una de riesgo.

## Escenarios

### Principal — Short — 55%
**En sencillo:** la tendencia es claramente bajista y el dólar tiene apoyo. Se espera a que el precio suba un poco antes de vender; no se persigue en mínimos. En semana festiva es muy posible que no llegue a la entrada o que no toque ni TP1 ni SL: sin catalizador, lo más normal es seguir en el rango 1.0663–1.0746.
- Entrada: 1.0728–1.0746 (parte alta del rebote, bajo el máximo del 18-12) | TP1: 1.0650 (mínimo de mayo 2024, 1.0649, y número redondo) | TP2: 1.0605 (mínimo de abril 2024, 1.0601) | SL: 1.0766 (20 pips sobre el máximo del 18-12) | R:R: 3.0 (2.1 si se vende en 1.0728)
- Invalidación estructural: cierre diario sobre 1.0766, que abre 1.0779 (máximo del 15-12) y 1.0793 (máximo del 14-12).
- **Detalle técnico:** precio bajo las medias diarias de 20, 50 y 200 (EMA 20/50/200: 1.0793 / 1.0960 / 1.1301) y rango 1.0663–1.0746 desde el 16-12. El riesgo principal es que no llegue a la zona de entrada.

### Alternativo 1 — Long — 45%
**En sencillo:** el euro ha caído mucho y muy deprisa. Si perfora los mínimos recientes y se recupera enseguida, puede rebotar, sobre todo con cierres de posiciones de fin de año.
- Entrada: 1.0636–1.0650 (barrido de 1.06626, mínimo del 16-12, hasta el mínimo de mayo 2023, 1.0635) | TP1: 1.0705 (número intermedio dentro del rango, origen débil) | TP2: 1.0745 (máximo del 18-12) | SL: 1.0618 (margen bajo 1.0635, origen débil) | R:R: 2.5
- Condición operativa: entrar solo si el precio recupera 1.0663 en velas de 4 horas. Para el cierre semanal puntúa el primer toque de la zona.
- Invalidación estructural: cierre diario bajo 1.0618, que abre 1.0601 (mínimo de abril 2024).
- **Detalle técnico:** contra tendencia. RSI diario 33 y semanal 20.6 (sobreventa extrema); mínimos casi iguales en 1.0663 con órdenes acumuladas debajo.

## Contexto en tres escalas

| Escala | Sesgo | Nivel clave | En sencillo |
|---|---|---|---|
| Mensual | Bajista | 1.0601 | Cuarto mes seguido a la baja (diciembre aún abierto) |
| Semanal | Bajista, muy sobrevendido | 1.0793 | Sin recuperar ese nivel no hay giro |
| Diario | Bajista, comprimido | 1.0746 | Rango estrecho pegado a los mínimos |

## Factores que mueven el EURUSD

| Factor | Qué dice ahora | Efecto en EURUSD |
|---|---|---|
| Fed / BCE | Fed subió a 4.00-4.25% (9-12), tono duro; próxima 27-01. BCE subió el depósito a 2.75% (17-12) sin comprometer más; próxima 3/4-02 | ↓ |
| FedWatch | Unas 84-85% de subida de 25 pb en enero (fuentes de prensa citando futuros, no la herramienta CME) | ↓ |
| Inflación y crecimiento | EEUU: IPC 3.7%, PCE 3.8%, PIB 3T 4.3%, pero NFP -6K y PMI a la baja. Eurozona: IPC 3.7%, PIB +0.4% t/t | ↓ |
| DXY | 106.36, cerca de máximos de 21 meses | ↓ |
| Yields US10Y–DE10Y | 5.04% - 3.26% = 178 pb a favor de EEUU | ↓ |
| Oro | 3589 $, -3.1% en la semana: pesa la expectativa de tipos altos | = |
| Petróleo | Brent 88.57 $ (TradingView) frente a 91.15 $ (Reuters, horas antes); sube en la semana pese a caer hoy | ↓ |
| Geopolítica | Conflicto EEUU-Irán activo y con incidentes el 21-23/12; Ormuz restringido. Trump descarta acción inmediata y decidirá en enero | ↓ |

> **Para aprender · Diferencial de bonos.** Si el bono de EEUU paga bastante más que el alemán, el dinero tiende a ir al dólar y el EURUSD sufre.

## Contexto adicional
- **Estacionalidad:** diciembre fue alcista en 17 de 25 años (8 de los últimos 10); la semana que contiene el 31-12 fue alcista en 8 de 19 años (6 de los últimos 10); el tramo 28-31/12, en 7 de los últimos 10. Enero fue bajista en 14 de 26 años — *En sencillo:* sin ventaja clara.
- **Liquidez D/W/M:** mínimos casi iguales en 1.0663 (16, 17, 18 y 23-12) y máximos casi iguales en 1.0718-1.0720 (21-22/12); el mínimo de junio 2024 (1.0666) se ha perforado unos 3 pips sin ruptura clara — *En sencillo:* hay órdenes acumuladas a ambos lados y el precio puede ir a buscarlas.
- **Opciones OTC:** no verificado; no hay vencimientos publicados para esta semana (suelen salir el mismo día) — *En sencillo:* revisarlo cada mañana.
- **Hora bruja:** no aplica esta semana — *En sencillo:* sin ese efecto.

## Calendario crítico de la semana

No hay eventos críticos (Fed, BCE, IPC, empleo, PIB ni Core PCE) entre el 28-12 y el 01-01. Lo más relevante:

| Fecha / hora | Evento | Impacto | Qué mide | Actual | Previsión | Anterior | Lectura EURUSD |
|---|---|---|---|---|---|---|---|
| 30/12 20:00 | Actas FOMC (8-9 dic) | Medio | Debate interno de la Fed sobre tipos | pendiente | — | — | Tono duro apoyaría al dólar |

Cierres (fuente secundaria, no verificada con los operadores): Londres el 28; el 31, Xetra cerrada y Londres a media sesión; el 1 de enero, EEUU, Londres y Fráncfort cerrados.

Próximo evento de impacto: 06-01-2027, 11:00 CET, IPC Eurozona flash, condiciona lo que se espere del BCE (previsión 3.6%, anterior 3.7%; calendario TradingView). Antes, el 05-01 a las 14:00, IPC de Alemania (previsión 2.9%, anterior 2.6%): crítico solo si se desvía. Después, empleo de EEUU (NFP) el 08-01 a las 14:30.

## Avisos de riesgo
- Alta probabilidad de que el principal quede sin activar o sin desenlace.
- Liquidez muy baja: spreads amplios y movimientos bruscos sin continuidad. Los ajustes de cierre de año del día 31 pueden ir contra la tendencia.
- Geopolítica: una escalada en Ormuz (ataques, minas, petróleo) puede mover el precio a huecos, incluso en fin de semana. Hoy favorece al dólar como refugio.
- Riesgo máximo por operación: 1% del capital. Los dos escenarios son alternativas condicionadas, no órdenes automáticas.
- Antes de operar, recalcular los niveles con las sesiones del 24 al 27/12.
