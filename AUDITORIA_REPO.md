# Auditoría del Repositorio — 2026-11-30
> Análisis generado por Gemini Flash vía subagente analista.

---

## 1. Módulos funcionales vs mockData.ts

**Mock solo como estado inicial / fallback (NO permanente):**
- `ingenieria/sistema/page.tsx` → `INITIAL_TELEMETRY` como estado inicial; reemplazado por fetch real a `/api/ai/analyze` (Gemini).
- `ingenieria/parametros/page.tsx` → `INITIAL_PARAMETROS` como fallback; datos reales vienen de Dexie (IndexedDB).

**Módulos 100% funcionales (DB/API real):**
| Módulo | Fuente real |
|---|---|
| `campo` | Dexie + cloudSync + syncManager |
| `contratacion` | Dexie + `/api/catalogo` + `/api/tarifario` |
| `ingenieria/planos` | Dexie + `/api/media` (Backblaze B2) |
| `ingenieria/analisis` | `/api/inspections/[id]/computo` |
| `ingenieria/diagnostico-ia` | `/api/ai/analyze` (Gemini) |
| `ingenieria/campanas` | Dexie + Neon (PostgreSQL) |
| Auth | `/api/auth/login` + logout |
| Sync | `/api/sync-neon` + cloudSync |

Ningún módulo depende de mockData de forma permanente. El sistema es **offline-first** (Dexie) con sincronización remota activa.

---

## 2. Riesgos de npm run build en Vercel

| Riesgo | Severidad |
|---|---|
| `GEMINI_API_KEY` ausente — falla en runtime, no en build (handler la verifica dentro del request) | Baja (runtime) |
| `DATABASE_URL` ausente — `neon.ts` es lazy, solo falla cuando se ejecuta un query | Baja (runtime) |
| `dxfParser` / `pdfjs-dist` usan APIs nativas (`fs`, `canvas`) — mitigado con `webpack.fallback` y `canvas:false` en next.config | Media (ya cubierto) |
| Bundle pesado por `@aws-sdk/client-s3` v3 — puede acercarse al límite de 50 MB de Vercel Serverless | Media |
| Sin `output: 'export'` — correcto para SSR con API routes, Vercel debe configurar Serverless Functions | OK |

**Acción recomendada:** Verificar que `GEMINI_API_KEY` y `DATABASE_URL` estén cargadas en Vercel Environment Variables antes del primer deploy productivo.

---

## 3. Dependencias Python clave (apps/api)

| Dependencia | Uso en este proyecto |
|---|---|
| `fastapi` + `uvicorn` | Framework API y servidor ASGI (deploy en Render) |
| `pydantic` | Validación de modelos de request/response |
| `ezdxf` | Parseo de planos CAD industriales (formato DXF) |
| `PyMuPDF` | Extracción de texto/metadatos de manuales y reportes PDF |
| `openpyxl` | Generación y lectura de planillas Excel (BOM, BoQ, presupuestos) |
| `psutil` | Telemetría del host en Render (CPU, RAM, disco) para `/sistema` |
| `httpx` | Cliente HTTP async para llamadas externas (Gemini u otros servicios) |
| `python-multipart` | Upload de archivos DXF/PDF via form-data |
