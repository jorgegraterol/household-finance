# DolarAPI Venezuela — Research Summary

**Source:** https://dolarapi.com/docs/venezuela/  
**Base URL:** `https://ve.dolarapi.com`  
**Auth:** None required  
**CORS:** Open (browser-callable directly)  
**License:** MIT, open-source

---

## Endpoints We Care About

### Current Rates

| Endpoint | Returns |
|----------|---------|
| `GET /v1/dolares` | Both official + parallel USD rates in one array |
| `GET /v1/dolares/oficial` | Official rate only (BCV) |
| `GET /v1/dolares/paralelo` | Parallel rate only |

### Historical Rates

| Endpoint | Returns |
|----------|---------|
| `GET /v1/historicos/dolares` | Full history, both fuentes interleaved |
| `GET /v1/historicos/dolares/oficial` | Official rate history only |
| `GET /v1/historicos/dolares/paralelo` | Parallel rate history only |

---

## Response Schemas

### `/v1/dolares` — array response
```json
[
  {
    "moneda": "USD",
    "fuente": "oficial",
    "nombre": "Dólar",
    "compra": null,
    "venta": null,
    "promedio": 526.8694,
    "fechaActualizacion": "2026-05-22T00:00:00-04:00"
  },
  {
    "moneda": "USD",
    "fuente": "paralelo",
    "nombre": "Paralelo",
    "compra": null,
    "venta": null,
    "promedio": 722.68725,
    "fechaActualizacion": "2026-05-23T15:01:11.074Z"
  }
]
```

### `/v1/dolares/oficial` or `/v1/dolares/paralelo` — single object
```json
{
  "moneda": "USD",
  "fuente": "oficial",
  "nombre": "Dólar",
  "compra": null,
  "venta": null,
  "promedio": 526.8694,
  "fechaActualizacion": "2026-05-22T00:00:00-04:00"
}
```

### `/v1/historicos/dolares` — array of historical records
```json
{
  "fuente": "oficial",
  "compra": null,
  "venta": null,
  "promedio": 17.5591,
  "fecha": "2023-01-03"
}
```

**Note:** Historical objects use `fecha` (YYYY-MM-DD), not `fechaActualizacion`.

---

## Field Reference

| Field | Type | Notes |
|-------|------|-------|
| `moneda` | string | Always `"USD"` for dollar endpoints |
| `fuente` | string | `"oficial"` = BCV rate · `"paralelo"` = parallel market |
| `nombre` | string | `"Dólar"` or `"Paralelo"` |
| `compra` | number\|null | Buy rate — currently always `null` |
| `venta` | number\|null | Sell rate — currently always `null` |
| `promedio` | number | **The rate to use** — VES per 1 USD |
| `fechaActualizacion` | ISO 8601 string | Present on current-rate endpoints |
| `fecha` | YYYY-MM-DD string | Present on historical endpoints only |

---

## Live Values as of 2026-05-23

| Source | Rate (VES/USD) | Last Updated |
|--------|---------------|--------------|
| Oficial (BCV) | 526.8694 | 2026-05-22 |
| Paralelo | 722.68725 | 2026-05-23 |
| Premium (paralelo/oficial − 1) | ~37.2% | — |

---

## Historical Data Notes

- **Range available:** 2023-01-03 → present (with some gaps)
- **Parallel data** only starts appearing from ~Feb 2026 in historical endpoint
- Dramatic rate acceleration after Oct 2024: ~37 VES/USD → 526+ by May 2026
- `compra` and `venta` have been `null` throughout — only `promedio` is reliable

---

## Integration Pattern for Dashboard

```js
// Fetch both rates in one call
async function fetchLiveRates() {
  const res = await fetch('https://ve.dolarapi.com/v1/dolares');
  const data = await res.json();
  const oficial  = data.find(r => r.fuente === 'oficial');
  const paralelo = data.find(r => r.fuente === 'paralelo');
  return {
    bcv_vpu:  oficial?.promedio  ?? null,
    mkt_vpu:  paralelo?.promedio ?? null,
    fecha:    oficial?.fechaActualizacion?.slice(0, 10) ?? null
  };
}
```

**Mapping to existing dashboard fields:**
- `bcv_vpu` ← `oficial.promedio` (replaces hardcoded `RATES[last].bcv_vpu`)
- `mkt_vpu` ← `paralelo.promedio` (replaces hardcoded `RATES[last].mkt_vpu`)
- `fecha`   ← `oficial.fechaActualizacion.slice(0,10)` (for rate badge display)

---

## Limitations & Gotchas

- `compra`/`venta` are always `null` — only use `promedio`
- Official rate updates once per day (BCV business hours); parallel updates more frequently
- Historical parallel data pre-Feb 2026 is sparse — the existing `RATES` array in the dashboard is a better historical source; the API is best used for **live current rate** injection
- No pagination docs found; historical endpoint appears to return full dataset in one call
- No rate limiting documented; treat as best-effort public API
