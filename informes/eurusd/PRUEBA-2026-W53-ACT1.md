---
plantilla: v2
tipo: actualizacion
id: PRUEBA-2026-W53-ACT1
activo: EURUSD
generado: "2026-12-23 17:51"
modo_generacion: simple
veredicto: cambia
motivo: "PRUEBA FICTICIA: Core PCE de EEUU inventado muy por encima de la previsión"
evento_disparador: "PRUEBA FICTICIA - Core PCE EEUU (dato inventado)"
cambios: [probabilidad, entrada_min, entrada_max, tp1, tp2, sl, rr, invalidacion]
escenarios:
  - id: principal
    direccion: Short
    probabilidad: 65
    entrada_min: 1.0710
    entrada_max: 1.0724
    tp1: 1.0650
    tp2: 1.0605
    sl: 1.0747
    rr: 2.2
    invalidacion: "Cierre diario por encima de 1.0747"
  - id: alt1
    direccion: Long
    probabilidad: 35
    entrada_min: 1.0601
    entrada_max: 1.0618
    tp1: 1.0663
    tp2: 1.0705
    sl: 1.0583
    rr: 2.0
    invalidacion: "Cierre diario por debajo de 1.0583"
proximo_evento: "2027-01-06 11:00 | IPC Eurozona flash (diciembre)"
---

PRUEBA - DATOS FICTICIOS. El evento, sus cifras y los cambios que provoca son inventados para probar el sistema. No sirve para operar.

# Actualización 1 — PRUEBA (miércoles 23-12)

## Veredicto: El plan cambia
En este supuesto ficticio, la inflación de EEUU sale mucho más alta de lo esperado y el dólar gana apoyo. El escenario bajista pesa más y ya no se espera un rebote tan alto para vender.

## Qué ha pasado

| Evento | Dato real | Previsión | Anterior | Fuente |
|---|---|---|---|---|
| Core PCE EEUU, mensual (FICTICIO) | 0.5% | 0.2% | 0.2% | Ninguna: dato inventado para la prueba |

**Lectura EURUSD:** (ficticia) más presión para que la Fed mantenga tipos altos; bajista para el euro.
Otros resultados críticos ya publicados y no recogidos antes: no revisado en esta prueba.
Evento no capturado en el documento original, incorporado aquí (es un evento inventado).

> **Para aprender · Sorpresa frente a previsión.** El mercado suele tener ya en precio lo que espera; lo que mueve el par es la diferencia entre el dato y la previsión.

## Antes y después

| Campo | Antes | Ahora |
|---|---|---|
| Operativa | Vender rebote (principal) o comprar barrido de mínimos (alternativo) | Igual, con **zonas de entrada más bajas** |
| Probabilidades | Short 55% / Long 45% | Short **65%** / Long **35%** |
| Short: Entrada / TP1 / TP2 / SL | 1.0728–1.0746 / 1.0650 / 1.0605 / 1.0766 | **1.0710–1.0724** / 1.0650 / 1.0605 / **1.0747** |
| Short: R:R | 3.0 | **2.2** |
| Long: Entrada / TP1 / TP2 / SL | 1.0636–1.0650 / 1.0705 / 1.0745 / 1.0618 | **1.0601–1.0618** / **1.0663** / **1.0705** / **1.0583** |
| Long: R:R | 2.5 | **2.0** |
| Invalidación | Short: sobre 1.0766 / Long: bajo 1.0618 | Short: **sobre 1.0747** / Long: **bajo 1.0583** |

El cierre semanal sigue evaluando con los niveles del plan inicial.

## Escenarios que cambian

### Principal — Short — 65%
**En sencillo:** se vendería un rebote más pequeño, porque con este dato (ficticio) es menos probable que el precio suba mucho.
- Entrada: 1.0710–1.0724 (zona de los máximos casi iguales de 1.0718–1.0720 del 21-22/12) | TP1: 1.0650 (mínimo de mayo 2024, 1.0649) | TP2: 1.0605 (mínimo de abril 2024, 1.0601) | SL: 1.0747 (justo sobre el máximo del 18-12, 1.0746) | R:R: 2.2 (desde el centro de la entrada)
- Invalidación estructural: cierre diario sobre 1.0747.
- **Detalle técnico:** la zona baja a la primera bolsa de órdenes sobre el precio; el SL queda protegido por el techo del rango.

### Alternativo 1 — Long — 35%
**En sencillo:** el rebote solo se buscaría más abajo, cerca del mínimo de abril de 2024, y con objetivos más cortos.
- Entrada: 1.0601–1.0618 (mínimo de abril 2024) | TP1: 1.0663 (mínimos del 16 al 23-12, ahora como resistencia) | TP2: 1.0705 (número intermedio, origen débil) | SL: 1.0583 (margen bajo 1.0601, origen débil) | R:R: 2.0
- Invalidación estructural: cierre diario bajo 1.0583.
- **Detalle técnico:** contra tendencia; exige recuperar 1.0618 en velas de 4 horas antes de entrar.

## Contexto (solo cambios relevantes)
- **Precio:** no se ha vuelto a consultar; la referencia sigue siendo la del plan (1.0675).
- **Liquidez D/W/M:** sin revisión nueva; se mantienen las bolsas de 1.0663 y 1.0718–1.0720 citadas en el plan.
- **Opciones OTC:** no verificado, sin revisión en esta prueba.

## Próximo evento de impacto
06-01-2027, 11:00 CET, IPC Eurozona flash (diciembre). Antes, el 30-12 a las 20:00, actas del FOMC (impacto medio).
