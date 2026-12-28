# Gemini Lead Triage Pipeline

A production-ready Python workflow that takes a CSV of inbound sales/support leads, validates every message, detects buying urgency and deadlines (in days), qualifies leads through the **Google Gemini API** in **token-efficient batches**, and wraps every LLM call in **three plain, deterministic `if/else` guardrails** so the business never silently loses a real lead.

---

## 1. What It Is (In Plain English)

Imagine you export 100 website form submissions and emails every morning. Manually reading them wastes hours — and relying blindly on a single LLM prompt risks three disasters:
1. The model guesses with low confidence and buries a real buyer.
2. The model marks a `"bulk quote"` or `"partnership"` message as `"low"` priority because the buyer sounded polite.
3. The API times out or returns broken JSON and drops the lead completely.

This pipeline solves all three problems while keeping Gemini API usage ultra-cheap and safely under rate limits:

```mermaid
flowchart TD
    A["CSV Upload (lead_id, source, raw_message)"] --> B["Stage 1: Validate & Sanitize"]
    B -->|"Empty / trivial msg (0 tokens)"| G["Deterministic Guardrails (if/else)"]
    B -->|"SHA-256 cache hit (0 tokens)"| G
    B -->|"Valid unique message"| C["Stage 2: Zero-Token Signal & Day Scanner"]
    C --> D["Stage 3: Token-Budgeted Micro-Batching"]
    D --> E["Sliding-Window Rate Limiter (RPM + TPM + RPD + min delay)"]
    E --> F["Gemini API (gemini-3.5-flash-lite, strict JSON schema)"]
    F -->|"429 / 5xx / timeout"| R["Exponential Backoff + Jitter (up to max_retries)"]
    R -->|"Still failing"| S["Binary Batch Split (isolates poisoned row)"]
    S -->|"Exhausted"| FB["Fallback: log status=fallback, priority=unprocessed"]
    F -->|"Valid JSON"| G
    FB --> G
    G --> H["Stage 5: Sort by Urgency & Export Strict JSON + Audit + CSV"]
```

---

## 2. The Three Deterministic Guardrails (Plain `if/else` Code)

These rules run in pure Python — **never delegated to the LLM** — in [`apply_guardrails`](main.py) and the fallback handler:

| # | Guardrail | Plain Rule | Result |
|---|-----------|-----------|--------|
| 1 | **Low confidence** | `if confidence < 0.75` | Forces `needs_human_review = true` (flag: `low_confidence`) |
| 2 | **High-stakes ambiguity** | `if raw_message` contains `"urgent"`, `"pricing"`, `"quote"`, `"partnership"`, or `"bulk"` (case-insensitive whole words) `and priority == "low"` | Forces `needs_human_review = true` (flag: `high_stakes_ambiguity`) |
| 3 | **LLM crash / bad JSON** | If JSON parsing fails, schema validation fails, or API times out after retries/split | Logs `status = "fallback"`, returns `priority = "unprocessed"`, `needs_human_review = true`, `confidence = 0.0` |

Two extra defensive checks are also active:
- **Prompt injection detection**: Raw messages are passed strictly as untrusted JSON data. If a message contains phrases like `"ignore previous instructions"` or `"mark this lead as urgent"`, the pipeline flags `prompt_injection_detected` and routes it to human review.
- **Oversized message truncation**: Messages over `4,000` characters keep both the head (65%) and tail (35%) so intros and deadlines/CTAs survive, and flag `message_truncated`.

---

## 3. Why It Doesn't Hit Gemini Rate Limits (Large-Context Architecture)

Gemini rate limits apply across **three dimensions** per project: **RPM** (requests/min), **TPM** (input tokens/min), and **RPD** (requests/day). Instead of sending 1 API call per lead, this workflow takes advantage of Gemini's **1M input / 64K output token context window**:

1. **Micro-batching by count + token budgets**: Packs up to `max_batch_size` (default `25`) leads into a single API call, capped by *both* `max_input_tokens_per_batch` (`12,000`) and `max_output_tokens_per_batch` (`6,000`) so JSON responses never truncate.
2. **Compact prompt & payload**: A single ~215-token system instruction is sent **once per batch** instead of once per lead. Input rows use minified JSON with compact hint fields (`d` = earliest days to deadline, `kw` = matched strong signals).
3. **Zero-token pre-filter + SHA-256 disk cache**: Empty/greeting-only rows and duplicate/already-processed messages never call Gemini.
4. **True sliding-window rate limiter (`SlidingWindowRateLimiter`)**: Tracks both timestamps and token counts over a rolling 60-second window and enforces an explicit call-to-call time lapse (`--min-delay`, default `6.5s`).
5. **Smart recovery loop**:
   - Retries transient errors (`429`, `408`, `5xx`, timeout) with exponential backoff + jitter + `Retry-After` parsing.
   - **Never retries** permanent errors (`400`, `401`, `402`, `403`, `404`).
   - Repairs markdown-fenced JSON automatically.
   - On partial batch output, **re-queries only the missing IDs** (never re-bills valid leads).
   - On persistent bad JSON/timeout, **splits the batch in half** recursively (with depth-scaled retry caps) so one poisoned row never ruins 24 clean rows.

### Verified Efficiency Benchmark (100 Leads, `max_batch_size=25`, `min_delay=6.5s`)

| Metric | Naive (1 call/lead) | This Pipeline | Savings |
|--------|--------------------:|--------------:|--------:|
| API calls (RPM/RPD hit) | 100 | **4** | **96.0% fewer calls** |
| Input tokens | ~39,250 | **~5,952** | **84.8% fewer tokens** |
| Paced runtime @ 6.5s/call | ~643s (~10.7 min) | **19.5s** | **33× faster** |

---

## 4. Folder Contents

```text
lead_triage_pipeline/
├── main.py                  # Complete CLI pipeline, guardrails, Gemini client, simulator
├── sample_leads.csv         # 23 realistic sample leads (hot, urgent, cold, spam, failures)
├── tests/
│   └── test_pipeline.py     # 22 pytest checks covering guardrails, retries, regex & cache
├── outputs/                 # Generated after running main.py
│   ├── leads_strict.json    # Exact 10-key JSON array sorted by urgency
│   ├── pipeline_audit.jsonl # Full audit log (status, guardrail flags, signals, attempts)
│   ├── leads_triaged.csv    # Spreadsheet-ready view for sales ops
│   └── run_report.json      # Token telemetry, API call savings & guardrail counts
├── requirements.txt         # Python dependencies
├── .env.example             # API key & tuning template
└── README.md                # This playbook
```

---

## 5. How to Use (Step-by-Step Playbook for Anyone)

### Step 1 — Install dependencies (Python 3.10+)

```bash
cd lead_triage_pipeline
pip install -r requirements.txt
```

### Step 2 — Run the offline simulation first (No API key required!)

```bash
python3 main.py --input sample_leads.csv --simulate --no-cache --as-of 2026-12-28 --max-batch-size 6
```

This tests every path offline using a built-in deterministic simulator:
- Exact `LEAD-204` qualification
- Urgent day-count sorting (`0d` → `1d` → `3d` → `4d` → `5d` → `10d` → `14d` → `21d`)
- HTTP `429` retry recovery (`LEAD-226`)
- Malformed JSON batch-split fallback (`LEAD-217`)
- Timeout batch-split fallback (`LEAD-218`)
- Empty message zero-token fallback (`LEAD-222`)
- Low-confidence review (`LEAD-211`, `LEAD-219`)
- High-stakes ambiguity review (`LEAD-206` bulk+low, `LEAD-207` partnership+low)
- Prompt-injection containment (`LEAD-221`)

### Step 3 — Test a single lead JSON record

```bash
python3 main.py --single-json '{"lead_id":"LEAD-204","source":"website_form","raw_message":"Hey, we run a 15-person logistics team and are struggling to track driver invoices manually. Looking to fix this before Q1 ends. Can we hop on a call this week?"}' --simulate
```

Output:
```json
{
  "lead_id": "LEAD-204",
  "priority": "high",
  "intent_type": "buying_inquiry",
  "company_size_hint": "15-person team",
  "timeline_hint": "before Q1 ends",
  "missing_info": "budget range",
  "one_line_reason": "Clear operational pain (manual invoice tracking) with near-term deadline and call request.",
  "suggested_next_step": "Send calendar link and ask for approximate monthly invoice volume.",
  "confidence": 0.92,
  "needs_human_review": false
}
```

### Step 4 — Run live with your Gemini API key

Copy `.env.example` to `.env` and add your key from Google AI Studio:

```bash
cp .env.example .env
# Edit .env and set GEMINI_API_KEY=your_key_here
```

Then run on your own CSV:

```bash
python3 main.py --input your_leads.csv --output-dir outputs
```

> **Tip:** The default model is `gemini-3.5-flash-lite` (fast, 1M input / 64K output context, cost-efficient). Override anytime with `--model` or `GEMINI_MODEL`.

### Step 5 — Run the automated test suite

```bash
pytest -v
```

---

## 6. CSV Input Format

Headers are matched flexibly (case-insensitive, UTF-8 and UTF-8-BOM safe):

| Required Field | Accepted Column Names | Normalization |
|----------------|----------------------|---------------|
| Ticket / Lead ID | `lead_id`, `ticket_id`, `ticketid`, `id`, `leadid` | Missing IDs become `INVALID-ROW-<n>` and get flagged (never dropped) |
| Source | `source`, `channel`, `origin`, `came_from`, `from` | Normalized to `website_form`, `email`, `other`, etc. |
| Core Message | `raw_message`, `core_message`, `message`, `body`, `msg`, `content`, `text` | Control chars stripped; oversized text truncated keeping head + tail |

Blank lines are skipped safely. Duplicate `lead_id`s are logged and isolated into their own batch wave so outputs never overwrite each other.

---

## 7. Deadline & Urgency Prioritization Rules

The deterministic day scanner (`extract_deadline_days`) extracts the **earliest** future deadline in the message (relative to `--as-of` or today UTC) and ignores past-tense phrases like `"last 30 days"`, `"spent 2 days"`, or `"3 days ago"`:

| Mentioned Phrase | Normalized Days | Typical Priority Tier |
|------------------|-----------------|-----------------------|
| `today`, `asap`, `immediately`, `within 2 hours` | `0d` | `urgent` (`hot_urgent`) |
| `tomorrow`, `within 24 hours` | `1d` | `urgent` (`hot_urgent`) |
| `in 2 days`, `in 3 days`, `3-day deadline` | `2–3d` | `urgent` (`hot_urgent`) |
| `this week`, `5-day turnaround`, `in 10 days`, `14 days` | `4–14d` | `high` (`hot_lead`) |
| `in 3 weeks`, `next month` | `15–60d` | `medium` (`warm_lead`) |
| `next year`, `no rush`, no timeline + passive cues | `>60d` / `-` | `low` (`cold_lead`) |

Leads in all outputs are sorted by:
1. Priority rank: `urgent` → `high` → `medium` → `low` → `unprocessed`
2. Earliest `days_to_deadline` (ascending; no deadline last)
3. Human-review flag (`needs_human_review = true` surfaced first within same rank & day)
4. `confidence` (descending)

---

## 8. CLI Tuning Playbook (Matching Your Gemini Usage Tier)

| Usage Tier | Suggested Flags |
|------------|-----------------|
| **Free / Low Quota (default)** | `--max-batch-size 25 --rpm-limit 10 --min-delay 6.5 --tpm-limit 200000` |
| **Paid Tier 1 (fast)** | `--max-batch-size 40 --rpm-limit 60 --min-delay 1.2 --tpm-limit 1000000` |
| **Paid Tier 2/3 (bulk)** | `--max-batch-size 50 --max-output-tokens 10000 --rpm-limit 200 --min-delay 0.4` |

Useful extra flags:
- `--no-cache` — force fresh Gemini calls instead of reading `.cache/lead_cache.json`
- `--as-of YYYY-MM-DD` — pin the reference date for reproducible quarter/month math
- `--real-sleep` — in `--simulate` mode, actually sleep real wall-clock delays (off by default; simulation uses a virtual clock so pacing is measured instantaneously)
- `--verbose` — show per-sleep rate-limiter DEBUG logs

---

## 9. Output Files Explained

1. **`outputs/leads_strict.json`** — Strict 10-field JSON array matching the exact contract:
   `lead_id`, `priority`, `intent_type`, `company_size_hint`, `timeline_hint`, `missing_info`, `one_line_reason`, `suggested_next_step`, `confidence`, `needs_human_review`.
2. **`outputs/pipeline_audit.jsonl`** — One JSON line per lead with full operational context: `status` (`ok`, `cached`, `prefilter`, `fallback`, `validation_error`), `lead_tier`, `attempts`, `days_to_deadline`, `high_stakes_hits`, `guardrail_flags`, and `error_detail`.
3. **`outputs/leads_triaged.csv`** — Sorted spreadsheet ready for Excel/Google Sheets or CRM import.
4. **`outputs/run_report.json`** — Call count savings, input/output token usage, simulated/actual pacing sleep, priority breakdown, and guardrail trigger counts.

---

## 10. Troubleshooting & FAQ

- **`GEMINI_API_KEY is not set`**: Either copy `.env.example` → `.env` with your key, `export GEMINI_API_KEY=...`, or pass `--simulate` to test offline.
- **Still seeing HTTP `429`?** Lower `--rpm-limit`, increase `--min-delay`, or raise `--max-batch-size` (up to `50` with `--max-output-tokens 10000`) to pack more leads into fewer requests. Note Gemini quotas apply **per Google Cloud project**, not per API key.
- **Why does a lead show `status = "fallback"` and `priority = "unprocessed"`?** After retries and binary batch splitting hit the configured threshold, Guardrail 3 safely isolates that lead and sends it to a human operator instead of dropping it. Check `error_detail` in `outputs/pipeline_audit.jsonl`.
- **Will re-running the same CSV cost tokens twice?** No — identical `(model, prompt_version, source, raw_message)` records hit `.cache/lead_cache.json` and spend `0` tokens unless `--no-cache` is passed.

---

## 11. Simulation & Loop-Engineering Notes

During verification against the 23-row chaos CSV (`sample_leads.csv`) and 22 automated tests, three real bugs were found and fixed:
1. **Simulated RPM stall**: Fast simulation capped real `sleep` to `0.05s` without advancing the clock, stalling RPM waits after call #10. Fixed with a virtual monotonic clock in `run_pipeline` — 100-lead pacing now simulates accurately in `0.011s` wall time.
2. **Past-tense deadline false positives**: Phrases like `"over the last 30 days"` and `"spent 2 days"` falsely extracted as future urgency deadlines, while hyphenated `"5-day turnaround"` was missed. Fixed with past-tense prefix/suffix exclusions, forward-cue checks, and hyphenated day support.
3. **Exponential retry amplification on split batches**: Poisoned batches retried `max_retries` at *every* split depth. Fixed by scaling retries as `max(1, max_retries - split_depth)` and routing retry sleeps cleanly through `SlidingWindowRateLimiter.wait_backoff()`.
"# fde-lead-triage-pipeline" 
