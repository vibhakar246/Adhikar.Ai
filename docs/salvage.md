# AdhikarAI — Salvage Record

**Purpose.** This document records everything worth preserving from the older
implementations in this repository, so those files can be deleted safely and
without loss.

**Rule.** No file listed in the *Deletion Gate* at the end of this document may be
deleted until this record is committed and reviewed.

Compiled from a read-only inspection. Nothing was modified while writing this.

---

## 1. Generation inventory

Four distinct generations of the AdhikarAI frontend exist. They are not copies
of one another; they are separate lineages built against different backends.

| Gen | Files | Lines | Backend | Network calls | SHA-256 (12) |
|-----|-------|-------|---------|---------------|--------------|
| 1 — Ollama | `adhikar-backend/index.html` | 301 | local Ollama | `localhost:11434` | `49ba54a8cc8a` |
| 1 — Ollama | `adhikar-backend/s3-index.html` | 302 | local Ollama | `localhost:11434` | `56f5c6f99afc` |
| 2 — Pure mock | `landing-page/index-backup-working.html` | 346 | none | none | `9f2f2c47c04d` |
| 2 — Pure mock | `landing-page/s3-index.html` | 346 | none | none | `887226c17580` |
| 2 — Pure mock | `landing-page/www.html` | 346 | none | none | `c9f8d0ca8c93` |
| 3 — Rule-based | `landing-page/index-correct.html` | 554 | none | none | `50c640ffcfc8` |
| 3 — Rule-based | `landing-page/root.html` | 554 | none | none | `50c640ffcfc8` |
| 4 — Groq **(LIVE)** | `landing-page/index.html` | 507 | Render → Groq | `onrender.com` | `97dd3cc89284` |
| — fragment | `landing-page/index.html.bak` | 42 | none | none | `52064e5f886a` |
| — fragment | `adhikar-backend/index.html.bak` | 42 | none | none | `52064e5f886a` |

Notes:
- `index-correct.html` and `root.html` are **byte-identical**. One is redundant.
- The two `.bak` files are **byte-identical** to each other and are an orphaned
  hero-section HTML fragment, not a page.
- Gen 1 is the most functionally complete version that has ever existed: all five
  features genuinely work, with no mocked output anywhere.
- `adhikar-frontend/` contains only `dist/` and `node_modules/`. There is no
  `src/`, no `package.json`, no `vite.config`. **No recoverable source.**

---

## 2. Gen 1 (Ollama) — what to preserve

Source: `adhikar-backend/index.html`. `s3-index.html` differs only by stripped emoji.

### 2.1 Page-by-page PDF iteration — PRESERVE THE CONCEPT

`adhikar-backend/index.html:209-218`

```js
const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
let fullText = "";
for (let i = 1; i <= pdf.numPages; i++) {
  const page    = await pdf.getPage(i);
  const content = await page.getTextContent();
  const strings = content.items.map(item => item.str);
  fullText += strings.join(" ") + "\n";        // <-- page boundary destroyed here
}
```

**Why it matters.** The loop visits pages individually — the structure required to
say *"this clause appears on page 12."* The final line then throws that away by
concatenating. The current FastAPI backend has the same defect
(`adhikar-backend/app/main.py:141-143`).

**Carry forward as (server-side, pdfplumber):**

```python
pages = []
with pdfplumber.open(path) as pdf:
    for i, page in enumerate(pdf.pages, start=1):
        pages.append({"page_number": i, "text": page.extract_text() or ""})
```

**Do not carry forward:** browser-side extraction, the cdnjs `pdf.js` dependency,
the 12 000-character truncation, or the absence of size/type validation.

### 2.2 Provider health check — PRESERVE THE PATTERN

`adhikar-backend/index.html:138-167`

```js
async function testOllamaConnection() { /* GET /api/tags -> sets ollamaAvailable */ }

async function callOllama(prompt, systemPrompt = "...") {
  if (!ollamaAvailable) {
    await testOllamaConnection();
    if (!ollamaAvailable) throw new Error("Ollama not available");
  }
  ...
}
```

**Why it matters.** Three good behaviours, all absent from the live Gen 4 build:
1. Availability is probed before use, not assumed.
2. Unavailability **fails loudly** with an actionable message, never silently.
3. State is surfaced in the UI (colour-coded sidebar indicator).

**Carry forward as** the `AIProvider.health()` contract:

```
AIProvider
   ├── DisabledProvider     # v1, AI_ENABLED=false — health() always False
   └── OllamaProvider       # later — probes /api/tags, explains evidence only
```

### 2.3 Structured intake forms — PRESERVE WHOLE

The draft form already maps one-to-one onto template placeholders. Only the
`callOllama()` call at the end is replaced by a template renderer.

| Form field | Template placeholder |
|---|---|
| `draftName` | `[USER NAME]` |
| `draftOpposite` | `[INSURER]` / `[OPPOSITE PARTY]` |
| `draftIssue` | `[ISSUE]` |
| `draftTypeSelect` | selects which template to render |
| `insuranceTypeSelect` | routes domain |

### 2.4 `escapeHtml()` — PRESERVE

`adhikar-backend/index.html:201`

```js
function escapeHtml(str) {
  return str.replace(/[&<>]/g, m =>
    m === '&' ? '&amp;' : m === '<' ? '&lt;' : m === '>' ? '&gt;' : m);
}
```

The **only** output escaping in any generation. The live Gen 4 build does not
have it and interpolates user text into `innerHTML`. Reinstate on any path that
renders user or document text. (Note: `&<>` only — extend for attribute contexts.)

---

## 3. Domain taxonomies — the highest-value asset

Hand-curated, domain-accurate, and directly usable as seeds for the rule-based
query router, the clause-pattern library, and the authority routing table.
**These required human expertise to write and must not be lost.**

### 3.1 Claim rejection reasons — `selectRejectionReason(...)`

```
Pre-existing condition not disclosed
Late intimation
Policy exclusion
Non-disclosure
```

Use as the sub-classification for `intent = claim_rejection`, and as the first
entries of the clause-pattern library.

### 3.2 Authority routing — `draftTypeSelect`

```
irdai         -> Insurance Ombudsman
rbi           -> Banking Ombudsman
consumer      -> Consumer Forum
legal_notice  -> Legal Notice
```

Seeds the authority table for the Legal Complaint Guide. **The mapping shape is
reusable; the procedural details attached to each authority in the old code are
not — see section 6.**

### 3.3 Legal topic chips — `data-section`

```
138  420  consumer  irdai  rbi  cyber
```

### 3.4 Chat modes

```
Gen 1 : general  insurance  legal
Gen 4 : general  insurance  legal  banking  consumer
```

Union = `general, insurance, legal, banking, consumer`. Extend with
`health_insurance`, `motor_insurance`, `government`, `traffic`.

---

## 4. Gen 3 (rule-based) — preserve the skeleton only

Source: `landing-page/index-correct.html:454-506` — `generateDynamicResponse()`.
Makes **zero network calls**; a pure local keyword router.

```js
function generateDynamicResponse(query, mode, hasUserName, userNameValue) {
  const q = query.toLowerCase();
  if (mode === 'insurance') {
    if (q.includes('reject') || q.includes('denied') || q.includes('claim')) { ... }
    else if (q.includes('exclusion') || q.includes('waiting'))               { ... }
    else                                                                      { ... }
  } else if (mode === 'banking') { ... }
    else if (mode === 'legal')   { ... }
    else                          { ... }
}
```

**PRESERVE:** the `mode` + keyword-match → branch structure. This is the shape of
the v1 Query Router (`domain` × `intent`), already written.

**Keyword sets worth keeping as router seeds:**

| Domain | Keywords present |
|---|---|
| insurance | `reject`, `denied`, `claim`, `exclusion`, `waiting` |
| banking | `hidden charge`, `fee`, `emi`, `loan` |
| legal | `consumer`, `contract`, `agreement` |
| general | `ombudsman`, `complaint` |

**DELETE every response body.** Each contains unsourced legal assertions. See
section 6.

> This file is the whole project in miniature: correct architecture, fabricated
> content. Keep the architecture. Discard the content.

---

## 5. Gen 4 (live) — nothing to salvage, four things to delete

`landing-page/index.html` is the current source of truth for the **UI shell,
navigation, i18n scaffolding, and voice input** — those stay because the file
stays. Its AI-facing logic is entirely fabricated and is removed in place:

| Line | Function | Behaviour |
|---|---|---|
| 487 | `generateMockResponse()` | hardcoded legal answers; dead code, still served |
| 488 | `processPolicyFile()` | hardcoded `score: 68`; **never opens the uploaded file**; 700 ms fake spinner |
| 489 | `analyzePolicyText()` | hardcoded clause findings |
| 491 | `analyzeRejectionHandler()` | hardcoded escalation steps |

Also to fix in place (not salvage): `fetch()` at line 450 never sends `mode`,
so the five mode chips are inert.

---

## 6. ANTI-PATTERNS — must NOT be carried forward

### 6.1 Prompts that instruct fabrication

These are the fabrication engine. **None may return, even after `OllamaProvider`
is added.**

| Location | Prompt fragment | Why it is forbidden |
|---|---|---|
| `adhikar-backend/index.html:234` | `"Provide score out of 100"` | Origin of "Policy Health Score: 68/100". Invents a metric |
| `adhikar-backend/index.html:254` | `"...including complaint to Ombudsman, deadlines, relevant regulations"` | Asks for deadlines from a model with no source |
| `adhikar-backend/index.html:288` | `"Include relevant laws (IRDAI regulations, Consumer Protection Act, or NI Act)"` | Asks for statutory citations from memory |
| `adhikar-backend/index.html:268` | `"...legal provisions, procedure, limitation period, practical remedies"` | Asks for limitation periods from memory |

**Governing rule:** a local model may only *explain evidence already retrieved*.
It may never supply a fact, a citation, a date, a limit, or a procedure.

### 6.2 Unsourced legal claims — re-derivation register

Every value below is currently hardcoded somewhere in this repository with no
source, no date, and no way to revalidate it. Some may well be correct. **That is
not sufficient.** Each must be re-derived from an ingested official document with
a citation and an effective date, or dropped.

**Do not copy any of these forward by reading them out of the old HTML.**

| Claim | Occurrences | Generations |
|---|---|---|
| IRDAI / Ombudsman procedural assertions | 100+ | 1, 2, 3, 4 |
| `Section 138` + "2 years imprisonment" | 15 | 2, 4 |
| Helpline `155255` | 13 | 2, 4 |
| Helpline `14448` | 9 | 2, 4 |
| `Section 420` | 7 | 2, 4 |
| Ombudsman limit "₹30 lakh" | multiple | 2, 3, 4 |
| District forum limit "₹1 crore" | multiple | 3 |
| "within 30 days" complaint window | multiple | 3, 4 |
| `cms.rbi.org.in` as the complaint route | multiple | 2, 4 |
| "Policy Health Score: 68/100" | 2 | 4 |
| "20% co-payment", "24-month waiting period", "room rent capping", "cataract sub-limit" | 4 | 4 |

---

## 7. Current backend — what survives

`adhikar-backend/app/main.py`

| Element | Verdict |
|---|---|
| FastAPI app + CORS middleware structure | Keep (fix `allow_origins`) |
| `/api/health` | Keep; **remove `key_set`** (discloses secret presence) |
| `/api/chat` route shape | Keep the route; replace the body |
| `/api/analyze-policy` route + `UploadFile` | Keep; rewrite the internals |
| `pdfplumber` as the extraction library | Keep |
| Page concatenation (`extracted_text +=`) | **Rewrite** — destroys page numbers |
| 12 000-char truncation | Remove — chunk instead |
| `NamedTemporaryFile(delete=False)`, no cleanup | **Rewrite** — temp file leak |
| All Groq code (11 lines) | Delete |
| Empty stubs `app/api`, `app/database`, `app/services` | Replace with real structure |
| `adhikar.db` (SQLite, `chat_history`, 10 rows) | Orphaned; no code references it |
| `app/app` (0-byte stray file) | Delete |

`requirements.txt`: `fastapi, uvicorn, httpx, python-multipart, python-dotenv,
httpx, pdfplumber` — `httpx` duplicated, nothing pinned, **no database driver**.

**Search capability in the entire repository: none.** No FTS, no `tsvector`, no
`pg_trgm`, no embeddings, no ranking, no index. Confirmed across backend, all four
frontend generations, and the React bundle. The search layer is built from zero.

---

## 8. Deletion Gate

No file below may be deleted until this document is committed and reviewed.
Deletion happens on a branch, never on `main`, and never with `git rm` before
`git status` / `git branch` / `git log` have been checked.

### Cleared for deletion once this record is committed

```
adhikar-backend/index.html          # Gen 1 — sections 2, 3 above
adhikar-backend/s3-index.html       # Gen 1 — duplicate of the above
landing-page/index-backup-working.html   # Gen 2 — mock only, nothing unique
landing-page/s3-index.html               # Gen 2 — mock only
landing-page/www.html                    # Gen 2 — mock only
landing-page/index-correct.html          # Gen 3 — section 4 above
landing-page/root.html                   # Gen 3 — byte-identical to the above
landing-page/index.html.bak              # orphan fragment
adhikar-backend/index.html.bak           # orphan fragment, identical
landing-page/js/main.js                  # 0 bytes, still <script>-loaded
landing-page/js/hero-animation.js        # 0 bytes, still <script>-loaded
adhikar-backend/js/                      # duplicate of the above
adhikar-backend/css/                     # duplicate of landing-page/css/
adhikar-backend/assets/                  # duplicate of landing-page/assets/
adhikar-backend/robots.txt               # duplicate
adhikar-backend/sitemap.xml              # duplicate
adhikar-backend/app/app                  # 0-byte stray
adhikar-backend/adhikar.db               # orphaned SQLite, no referencing code
adhikar-frontend/                        # no recoverable source
```

Removing the 0-byte JS files also requires removing their `<script>` tags.

### NOT cleared — handled separately

```
landing-page/yes            # private key — credential rotation, not file deletion
landing-page/yes.pub
adhikar-backend/yes         # byte-identical to landing-page/yes
adhikar-backend/yes.pub
landing-page/index.html     # LIVE source of truth — edited in place, never deleted
```

---

## 9. Provenance

- Inspection method: read-only. `grep`, `git cat-file`, `git ls-tree`, `sha256sum`,
  `diff`. No files modified.
- Live backend confirmed reachable at inspection time
  (`/api/health` → `200`, ~12 s cold start on Render).
- `landing-page/index.html:417` → `https://adhikar-ai-backend-821x.onrender.com`
  is the only frontend→backend call site in the repository.
