---
plantilla: v2
tipo: cierre
id: PRUEBA-2026-W53-CIERRE
activo: EURUSD
generado: "2026-12-23 17:45"
modo_generacion: simple
semana_apertura: "2026-12-20 23:00"
semana_cierre: "2026-12-23 17:45"
apertura: 1.0672
maximo: 1.0720
minimo: 1.0664
cierre: 1.0672
resultados:
  - id: principal
    direccion: Short
    probabilidad_inicial: 55
    probabilidad_final: 65
    estado: No activado
    tp_alcanzado: ninguno
    sl_tocado: "no"
    momento: ""
  - id: alt1
    direccion: Long
    probabilidad_inicial: 45
    probabilidad_final: 35
    estado: No activado
    tp_alcanzado: ninguno
    sl_tocado: "no"
    momento: ""
registro:
  ok: 0
  no_ok: 0
  sin_desenlace: 0
  no_activado: 1
  ambiguo: 0
  acierto_pct: 0
---

PRUEBA - SEMANA NO CORRESPONDE AL PLAN

*Cierre ficticio. El plan es para la semana 53 (28-12 a 01-01) y aquí se aplica a velas reales del 20-12 al 23-12. La semana no ha terminado: "cierre" es el último precio disponible, no el cierre del viernes. No sirve para medir el acierto.*

# Cierre — Semana 53 (PRUEBA)

## Resultado
**Escenario principal: No activado** — el precio nunca llegó a la zona de venta (1.0728–1.0746); su máximo fue 1.07196, el martes 22 a las 11:00 CET.

## Cómo se movió la semana

| Apertura | Máximo | Mínimo | Cierre |
|---|---|---|---|
| 1.0672 | 1.0720 | 1.0664 | 1.0672 |

Velas de 15 minutos de TradingView, FX:EURUSD (268 velas, sin huecos; la última estaba aún formándose). Horas CET.

- **Domingo 20 (desde las 23:00):** apertura en 1.0672, sin movimiento relevante.
- **Lunes 21:** sube desde 1.0669 (00:00) hasta 1.0718 (15:45) y termina en 1.0700.
- **Martes 22:** máximo del periodo, 1.0720 (11:00); mínimo del día 1.0675 (07:45); termina en 1.0697.
- **Miércoles 23 (hasta las 17:45):** máximo 1.0704 (00:30), mínimo del periodo 1.0664 (15:45); último precio 1.0672.

## Resultado de cada escenario

| Escenario | Estado | Qué pasó |
|---|---|---|
| Principal — Short 55% | No activado | Se quedó a unos 8 pips de la zona de entrada |
| Alternativo 1 — Long 45% | No activado | El mínimo quedó unos 14 pips por encima de la zona (1.0636–1.0650) |

## Por qué se movió así
El precio se mantuvo en un rango de unos 56 pips, dentro del rango 1.0663–1.0746 que describía el plan. En esta prueba no se han revisado noticias ni datos, así que no se atribuye el movimiento a ninguna causa.

## Lección
La entrada del principal estaba por encima de todo lo que se movió el precio en estos días. Al ser fechas que no corresponden al plan, no se puede concluir si la zona estaba bien situada.

## Acierto acumulado
OK=0 | NO OK=0 | Sin desenlace=0 | No activado=1 | Ambiguo=0 | Acierto=0%
(El acierto se calcula sobre las semanas con desenlace: OK / (OK + NO OK). Registro de prueba, partiendo de cero.)
