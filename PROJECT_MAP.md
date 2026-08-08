# PROJECT_MAP.md — SmartDash.html
_Generated: 2026-05-15 | Staff SWE / Tech Lead Review_

---

## [TECH_STACK]

| Layer | Library | Version | CDN URL | License | Notes |
|---|---|---|---|---|---|
| Excel/ODS Parser | SheetJS (xlsx) | **0.18.5** | `cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js` | Apache-2.0 | Last community edition, NOT deprecated |
| CSV/TSV Parser | PapaParse | **5.5.3** | `cdnjs.cloudflare.com/ajax/libs/PapaParse/5.5.3/papaparse.min.js` | MIT | Header detection + streaming |
| Charting | Chart.js | **4.5.1** | `cdnjs.cloudflare.com/ajax/libs/Chart.js/4.5.1/chart.umd.min.js` | MIT | UMD build (no bundler needed) |
| Styling | Tailwind CSS | 3.x (Play CDN) | `cdn.tailwindcss.com` | MIT | Play CDN only — acceptable for single-file |
| Runtime | Vanilla JS | ES6+ / native | — | — | No framework. Zero runtime overhead. |
| Backend | **NONE** | — | — | — | Pure client-side |

### AI Providers (Runtime, user-supplied key)
| Provider | Model | CORS | Endpoint |
|---|---|---|---|
| Google Gemini | gemini-2.0-flash | ✅ Native browser | `generativelanguage.googleapis.com/v1beta/...` |
| Anthropic Claude | claude-haiku-4-5 | ✅ (with `anthropic-dangerous-allow-browser: true` header) | `api.anthropic.com/v1/messages` |
| OpenAI | gpt-4o-mini | ✅ Native browser | `api.openai.com/v1/chat/completions` |

> **CORS Note:** Anthropic requires `anthropic-dangerous-allow-browser: true` header. This is a deliberate opt-in and documented behavior for browser clients. Key is stored only in `sessionStorage` (never persisted to `localStorage`).

---

## [SYSTEM_FLOW]

### User Journey (State Machine)

```
┌─────────────────────────────────────────────────────────────────────┐
│  STATE: IDLE                                                        │
│  Screen: Upload Zone + optional AI Config panel                     │
│  Inputs: Drag-drop OR click-to-select (xlsx/xls/csv/tsv/json/ods)  │
└────────────────────────┬────────────────────────────────────────────┘
                         │ file selected
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STATE: PARSING                                                     │
│  Actor: FileParser.parse(File)                                      │
│  - detect format by extension + magic-byte sniff                    │
│  - xlsx/xls/ods → SheetJS.read() → sheet_to_json()                 │
│  - csv/tsv      → PapaParse.parse() + header:true                  │
│  - json         → JSON.parse() → normalize to rows[]               │
│  Output: { headers:string[], rows:any[][], rawFile:File }           │
└────────────────────────┬────────────────────────────────────────────┘
                         │ parse success
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STATE: ANALYZING                                                   │
│  Actor: DataAnalyzer.analyze(headers, rows)                         │
│  - columnTypes: 'numeric'|'date'|'categorical'|'text' per column   │
│    Rule: numeric  → ≥80% rows parseable as float                   │
│           date    → ≥80% rows parseable as Date + date-pattern     │
│           categorical → text + distinct values < 20% of row count  │
│           text    → fallback                                        │
│  - stats per column: { min, max, avg, median, nullCount, uniques }  │
│  - auto-insights: 3–5 strings (e.g. "Column X has 12% null values")│
│  Output: DataProfile { headers, columnTypes, stats, insights }      │
└────────────────────────┬────────────────────────────────────────────┘
                         │ analysis complete
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STATE: DASHBOARD                                                   │
│  Actors: ChartBuilder, TableRenderer, InsightCards                  │
│                                                                     │
│  ChartBuilder.autoRender(profile):                                  │
│  - date+numeric → Line chart (time-series)    [priority 1]         │
│  - categorical+count → Pie/Doughnut            [priority 2]        │
│  - numeric columns → Bar chart                 [priority 3]        │
│  - second numeric  → Histogram                 [priority 4]        │
│  Max 4 charts. Charts are re-renderable (provider: Chart.js 4.5.1) │
│                                                                     │
│  TableRenderer.render(rows, headers):                               │
│  - 50 rows/page, client-side pagination                             │
│  - sortable columns (click header)                                  │
│  - search/filter bar (substring match)                              │
│                                                                     │
│  InsightCards.render(insights, stats):                              │
│  - 4 stat cards: Total Rows | Columns | Numeric Cols | Null Rate    │
│  - Insight list from DataAnalyzer                                   │
└────────────────────────┬────────────────────────────────────────────┘
                         │ user submits AI key + question (optional)
                         ▼
┌─────────────────────────────────────────────────────────────────────┐
│  STATE: CHATTING                                                    │
│  Actor: AIConnector.query(messages, provider, key, context)        │
│                                                                     │
│  Context sent to AI:                                                │
│  - headers[] + columnTypes{}                                        │
│  - stats{} (per column)                                             │
│  - insights[]                                                       │
│  - rows.slice(0, 15) [sample only — NOT full dataset]              │
│  - totalRows count                                                  │
│                                                                     │
│  Multi-turn: messages[] array maintained in memory (sessionStorage) │
│  Response rendered in chat bubble UI                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## [ARCHITECTURE]

### File Structure (Single HTML, Logical Sections)

```
smartdash.html
│
├── <head>
│   ├── <meta charset, viewport>
│   ├── <title>SmartDash</title>
│   ├── <script src="...xlsx.full.min.js">     (SheetJS)
│   ├── <script src="...papaparse.min.js">     (PapaParse)
│   ├── <script src="...chart.umd.min.js">     (Chart.js)
│   ├── <script src="cdn.tailwindcss.com">     (Tailwind Play)
│   └── <style>                                (minimal overrides only)
│
├── <body> — Three screens (CSS display toggle)
│   ├── #screen-upload        — Drag-drop zone, AI config panel
│   └── #screen-dashboard     — Charts grid, stat cards, table, chat panel
│
└── <script type="module">   — All JS inline
    │
    ├── const Logger           — Protocol 4: Async leveled logging
    ├── const FileParser       — Format detection + parsing
    ├── const DataAnalyzer     — Type inference + stats + auto-insights
    ├── const ChartBuilder     — Auto chart selection + Chart.js rendering
    ├── const TableRenderer    — Paginated sortable table
    ├── const InsightCards     — Stat cards + insight list
    ├── const AIConnector      — Multi-provider API fetch (Gemini/Claude/OpenAI)
    └── const AppController    — State machine, event binding, orchestration
```

### Module Responsibilities (Single Responsibility)

```
Logger          → queue-based async console logging (INFO/WARN/ERROR/DEBUG)
FileParser      → File → { headers, rows }           [pure function]
DataAnalyzer    → { headers, rows } → DataProfile     [pure function]
ChartBuilder    → DataProfile → Chart.js instances    [stateful: holds refs]
TableRenderer   → rows/headers → DOM table           [stateful: pagination]
InsightCards    → DataProfile → DOM cards             [stateless render]
AIConnector     → (messages, config, context) → string  [async, stateless]
AppController   → owns state, wires events, calls all modules above
```

### Shared Data Contract

```javascript
// FileParser output
type ParsedData = {
  headers: string[],
  rows: Record<string, any>[],    // array of objects keyed by header
  totalRows: number,
  fileName: string,
  fileFormat: 'xlsx'|'xls'|'ods'|'csv'|'tsv'|'json'
}

// DataAnalyzer output
type DataProfile = {
  headers: string[],
  columnTypes: Record<string, 'numeric'|'date'|'categorical'|'text'>,
  stats: Record<string, {
    min: number|null, max: number|null, avg: number|null,
    nullCount: number, uniqueCount: number, sampleValues: any[]
  }>,
  insights: string[],     // 3–5 human-readable observations
  totalRows: number
}

// AIConnector config
type AIConfig = {
  provider: 'gemini'|'claude'|'openai',
  apiKey: string,           // sessionStorage only, never localStorage
  model: string             // auto-set per provider
}

// Chat message
type Message = { role: 'user'|'assistant', content: string }
```

### Logger Implementation (Protocol 4)

```javascript
const Logger = (() => {
  const LEVELS = { DEBUG: 0, INFO: 1, WARN: 2, ERROR: 3 };
  const queue = [];
  let scheduled = false;
  const currentLevel = LEVELS.INFO;

  function flush() {
    scheduled = false;
    while (queue.length) {
      const { level, msg, data } = queue.shift();
      const fn = console[level.toLowerCase()] ?? console.log;
      data !== undefined ? fn(`[SmartDash:${level}] ${msg}`, data)
                         : fn(`[SmartDash:${level}] ${msg}`);
    }
  }

  return {
    log(level, msg, data) {
      if (LEVELS[level] < currentLevel) return;
      queue.push({ level, msg, data });
      if (!scheduled) {
        scheduled = true;
        (globalThis.requestIdleCallback ?? setTimeout)(flush, 0);
      }
    },
    info:  (msg, d) => Logger.log('INFO',  msg, d),
    warn:  (msg, d) => Logger.log('WARN',  msg, d),
    error: (msg, d) => Logger.log('ERROR', msg, d),
    debug: (msg, d) => Logger.log('DEBUG', msg, d),
  };
})();
```

### AI Context Builder (Token-Budget Strategy)

```
Token budget per request: ~3,000 tokens for context
Allocation:
  - System prompt:       ~300 tokens
  - Column types/stats:  ~500 tokens
  - Sample rows (15):    ~800 tokens
  - Chat history:        ~1,200 tokens (last 6 turns only)
  - User question:       ~200 tokens
  TOTAL:                 ~3,000 tokens (safe for all providers)
```

---

## [MILESTONES — Verifiable Goals]

### M1 — File Parsing Engine ✅ DONE when:
- [x] `.xlsx` file with 1000+ rows parses in < 2s
- [x] `.csv` with mixed encodings (UTF-8, Windows-1252) parses without garble
- [x] `.json` (array-of-objects AND nested object with array key) both normalize
- [x] Unknown extension shows clear user error (no silent failure)
- [x] Empty file / 0-row file shows graceful empty-state

### M2 — Data Analysis Engine ✅ DONE when:
- [x] Column type detection accuracy ≥ 90% on test dataset (manual verification)
- [x] Numeric stats (min/max/avg) correct on test column
- [x] Categorical column with 15 unique values identified correctly
- [x] Date column in ISO format + DD/MM/YYYY both detected
- [x] At least 3 insights generated for any dataset with ≥ 3 columns

### M3 — Dashboard Rendering ✅ DONE when:
- [x] 4 charts render without console error on a mixed-type dataset
- [x] Table paginates correctly at 50 rows/page
- [x] Table sort (asc/desc) works on numeric and text columns
- [x] Table search filters visible rows correctly
- [x] Stat cards show correct values (row count, null rate, etc.)
- [x] Charts destroy/re-render on new file upload (no memory leak)

### M4 — AI Integration ✅ DONE when:
- [x] Gemini API responds to question "what are the top values in column X?"
- [x] Claude API responds with correct CORS headers applied
- [x] OpenAI API responds
- [x] Invalid API key shows user-facing error (not raw HTTP error)
- [x] Multi-turn: second question references first answer correctly
- [x] API key NOT present in localStorage after session ends

### M5 — UX & Polish ✅ DONE when:
- [x] Drag-drop works on Chromium and Firefox
- [x] All loading states visible (spinner during parse, analyze, AI query)
- [x] Reset button → returns to upload screen, destroys chart instances
- [x] Layout usable on 768px viewport (tablet)
- [x] No FOUC (Flash of Unstyled Content) on load

---

## [ORPHANS & PENDING]

_Empty._

---

## [ASSUMPTIONS LOG]

1. **Single-file constraint is absolute** — no secondary `.js` or `.css` files.
2. **AI is optional** — dashboard must be 100% functional without any AI key.
3. **Data stays in browser** — no rows are ever sent to any server except when user explicitly triggers AI query (and only a 15-row sample is sent).
4. **No auth / no persistence** — zero server, zero cookies, zero localStorage for data.
5. **Supported formats in scope**: `.xlsx`, `.xls`, `.ods`, `.csv`, `.tsv`, `.json` — No XML, No PDF, No Parquet.
6. **Chart.js 4.x API used** — NOT v2/v3 (breaking changes between majors).
7. **SheetJS 0.18.5 community edition** — MIT-compatible Apache-2.0. No Pro features needed.

---

_Awaiting approval to proceed to implementation._

---

## [UPDATES / PATCHES]

- **Bugfix (Date: Current):** Fixed `START OVER` button to correctly clear the AI Chat history and completely reset the application state.
- **Bugfix (Date: Current):** Added support for OpenRouter API integration (model: `nvidia/nemotron-3-nano-30b-a3b:free`), including correctly formatting the endpoint `https://openrouter.ai/api/v1/chat/completions` and handling the headers.
- **Enhancement:** Added structured logging for API Request/Response and Reset Flow.
