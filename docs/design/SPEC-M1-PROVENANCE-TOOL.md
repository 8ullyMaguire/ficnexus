# Ficnexus M1 — a provenance and tagging tool, not a third archive

**Status: accepted product decision, 2026-11-23 (delegated best judgement).**
**Supersedes for M1:** the forum/leveling M1 in `docs/design/SPEC-COMMUNITY-PLATFORM.md` §12 and the AO3 UI-parity
plan as build order. Those documents stay as source material. This spec says what the next milestone is; it does not
claim any of it is implemented.

## 1. Problem

The 2026-11-07 review found 216 markdown files against 129 Rust files, two frontend specs, two doc trees and a
restructuring plan that was never executed. It also found a third fanfiction platform in an estate where Darkhold is
already the archive, an explicit plan to match AO3's UI, and a consensus forum that duplicates Concord.

Ficnexus cannot win by being a third place to read fanfiction. It can be useful as the **pipeline that makes a corpus
trustworthy**: ingest, identify, deduplicate, tag with provenance, and export a dataset other products can use.
Darkhold is the reader. Concord is the forum. Ficnexus is the tool that prepares the corpus.

## 2. Goals for M1

1. Import one named source of fanfiction metadata from a real corpus.
2. Give every imported work a stable identifier and a recorded source URL.
3. Deduplicate by canonical source identity and content hash, with the decision recorded rather than silently merged.
4. Apply a small tag vocabulary with implications, where every tag has a provenance: source, human, or derived rule.
5. Export the result as plain JSONL with counts, so another product can consume it without importing Ficnexus types.
6. Measure the four numbers the estate keeps asking for: works, duplicates, tags and import rate.

## 3. Non-goals for M1 — explicitly not shipped

- No reader UI, no AO3 UI parity, no archive front end. Darkhold owns reading.
- No forum, no consensus ranking, no forum-core expansion. Concord owns consensus discussion; estate row 511 already
  refused the consensus-forum idea here.
- No new storage engine. The estate's storage decision is made; this milestone writes to the existing database and a
  flat export.
- No public leaderboard, achievement, streak, heatmap or gamification surface.
- No AI-generated tag published to users. Any derived tag is marked `derived` and stays a suggestion until a human
  approves it and a measured accuracy gate exists (backlog row 522).
- No federation, no ActivityPub, no plugin ABI, no policy language, no trust ladder.
- No new public hostname. This is a tool invoked locally or by an operator, not a site.

## 4. Product boundary

| Concern | Owner in the estate | Ficnexus M1 behaviour |
|---|---|---|
| Reading works, bookmarks, kudos | Darkhold | Export records it can choose to import |
| Consensus ranking, forum, votes | Concord | No forum code in M1 |
| Source crawling and extraction | Ficnexus `crates/scrapers` | One named adapter, no generic crawler framework |
| Identity/deduplication | Ficnexus M1 | Stable ids plus a recorded duplicate decision |
| Tag ontology | Ficnexus M1 | Small vocabulary with implications and provenance |
| Public presentation | None in M1 | JSONL only |

If a later milestone wants a reader or forum, it needs a named consumer and a new decision. It is not an M1 surprise.

## 5. Data contract

The export is the contract. A consumer must be able to read it without knowing Rust, SQLx or an internal struct.

### 5.1 `works.jsonl`

One line per work:

```json
{"work_id":"fnx:w:1","source":"ao3","canonical_url":"https://…","title":"…","author_text":"…","fandoms":["…"],"content_hash":"sha256:…","first_seen":"2026-11-23T…Z","flags":[]}
```

Rules:

- `work_id` is `fnx:w:<integer>` and never reused after a source removal.
- `canonical_url` is the source's own URL, not a Ficnexus route.
- `content_hash` is SHA-256 over the normalised extracted text, not over the HTML page.
- `flags` may contain `duplicate-suspect`, `unverified-author` and `needs-review`; never a trust score.

### 5.2 `identifiers.jsonl`

One line per (work, source, external id), including superseded ids. A rename does not erase the old identifier.

### 5.3 `tags.jsonl`

One line per tag assignment: `work_id`, `tag`, `provenance` (`source|human|derived`), `assigned_by`, `assigned_at`.
`derived` rows carry the rule id that produced them.

### 5.4 `tag-implications.jsonl`

One line per `from_tag`, `to_tag`, `rule_id`. Implications are data, not code paths in the UI.

### 5.5 `import-run.json`

A single summary object: source name, started/finished timestamps, rows seen, works created, duplicates detected,
tags assigned, errors, and the git commit of the code that ran it. No password, token or DSN is ever written.

## 6. Functional requirements

### 6.1 Import

- F1. `ficnexus import --source <name> --input <path> --out <dir>` reads one source adapter and writes the four
  JSONL files plus `import-run.json`.
- F2. The adapter is selected by name from a fixed registry; no dynamic plugin loading.
- F3. A row that cannot be parsed is counted as an error with a line number and reason; the run continues.
- F4. A run is reproducible: the same input and the same code produce the same `work_id` values and hashes.
- F5. Re-running an import updates existing rows instead of creating a second work with the same identifier.

### 6.2 Deduplication

- F6. Two rows with the same canonical URL are duplicates.
- F7. Two rows with different URLs but the same `content_hash` are `duplicate-suspect`, not silently merged.
- F8. Every duplicate decision writes both ids and the reason to `identifiers.jsonl`.
- F9. A human can mark a suspect as confirmed or distinct; Ficnexus records the decision, never guesses it away.
- F10. No similarity threshold is chosen in M1. It would be an unmeasured claim about a corpus that has not been
  imported yet.

### 6.3 Tags

- F11. Source tags are imported with `provenance: source` and their original spelling.
- F12. A tag implication expands a source tag into additional `derived` assignments with its rule id.
- F13. The same tag on the same work from two provenances produces two rows, not one overwritten row.
- F14. A tag can be removed by its owner with an audit row; no silent deletion.
- F15. A derived tag never appears in a public ranking until rows 522's accuracy gate is met.

### 6.4 Export

- F16. Export is JSONL with one object per line and a UTF-8 BOM-free encoding.
- F17. Every file has a stable field order; a diff of two runs is readable.
- F18. `import-run.json` counts equal the number of lines in each file.
- F19. No internal database id leaks into the export; only `fnx:w:*` ids.
- F20. No secret, credential, DSN or local filesystem path appears in the export.

## 7. Acceptance criteria

These are the commands that prove M1. They are requirements for the implementation, not results already obtained.

1. `cargo test -p ficnexus-scrapers --lib` passes after the import adapter is added.
2. A targeted test file for deduplication seeds two rows with the same URL and one with an identical content hash but a
   different URL; it asserts one duplicate and one `duplicate-suspect`, with two identifier rows.
3. A targeted test for provenance asserts that `source` and `derived` rows for the same tag coexist.
4. The import command is run once on a named real corpus. `import-run.json` reports all four measured numbers and the
   code commit; no secret appears in any output file.
5. A consumer test reads the four JSONL files with a plain Python script and asserts line counts match the summary.
6. A grep of `docs/design/` confirms this spec is linked from the repository README; no new subsystem is started
   before criteria 1-5 pass.

## 8. Mutation gate

A test that cannot fail is decoration. Two mutations must turn the suite red:

- Change F7's hash comparison to always false: the `duplicate-suspect` test must fail.
- Change F12's implication expansion to return the source tag unchanged: the provenance test must fail.

If either mutation leaves the suite green, the corresponding test does not guard the requirement.

## 9. Sequencing

1. Write this spec (this document) and link it from the README. **This step is what the queue row asks for.**
2. Add the import adapter and the four JSONL writers. Do not add a web route.
3. Add the two targeted tests and the mutation checks.
4. Run one real import and publish the four numbers in a measurement note.
5. Only then consider a second source or a consumer surface, each with its own decision.

No forum, reader UI, federation or storage-engine work occurs before step 4.

## 10. Rejected alternatives

- **AO3 UI parity plan.** Rejected: Darkhold owns reading, and two products converging on the same competitor with
  different schemas is the estate's most expensive duplicate. No reader UI in M1.
- **Forum / consensus M1.** Rejected: Concord owns consensus discussion; row 511 already refused the consensus-forum
  idea here. No forum-core expansion in M1.
- **Third storage engine.** Rejected: ADR 0079 and the estate storage decision. Use the existing database and a flat
  export; adding a new engine needs a named consumer and a migration plan.
- **Generic plugin architecture for scrapers.** Rejected: one named adapter is enough to prove the pipeline; a plugin
  ABI before one real import repeats the architecture-first failure the review documented.
- **AI tagging as a feature.** Rejected: tags are suggestions only, require measured accuracy and human approval, and
  are out of scope until a corpus exists.
- **Keeping 216 markdown files as the plan.** Rejected: this document is the single M1 spec; older designs are source
  material and must not be read as build order.

## 11. What is deliberately unanswered

- Which source adapter is first. The owner names it with the first real corpus; choosing now would be a guess.
- How large the corpus must be. One real import with measured counts is the gate; a threshold without data is theatre.
- Whether another product will consume the export. No consumer means no new shared service (ADR 0079).
- Whether the existing `forum-core` crate is retired. That is a separate estate decision; this spec only stops new
  forum work under the M1 banner.

## 12. Traceability

| Source | Finding | This spec's answer |
|---|---|---|
| `reviews/ficnexus.md` C1 | Documentation outnumbers code | One M1 spec, README pointer, older docs demoted to source material |
| `reviews/ficnexus.md` C2 | Third fanfiction platform chasing AO3 | No reader UI; Darkhold owns reading |
| `reviews/ficnexus.md` C3 | Consensus forum duplicates Concord | No forum work in M1 |
| Backlog row 511 | Consensus-forum idea refused | Reaffirmed in §10 |
| Backlog row 522 | AI tags need accuracy gate and human review | Derived tags are suggestions only |
| ADR 0079 | No shared service without a consumer | Export is a file, not a service |

## 13. Not a compliance claim

This document specifies work. It does not claim the import, tests, mutation checks or real-corpus measurement have
been run. The queue row closes when this spec exists and is linked; the implementation rows are separate.

## 14. Source adapter contract

An adapter is a Rust module in `crates/scrapers` that implements one function:

```rust
fn extract(input: &Path) -> Result<Vec<RawWork>, ExtractError>;
```

`RawWork` contains only source-provided facts: external id, canonical URL, title, author text, fandom strings, source
tags, updated timestamp, and normalised extracted text used for hashing. It contains no judgement, no score and no
Ficnexus id. The M1 core assigns ids after extraction so a run can be reproduced from raw source bytes.

Rules:

- The adapter never writes to the database or to the export directory. It returns data; the core decides what to do
  with it.
- The adapter never makes network calls in M1. Input is a real file or directory named by the operator. A crawler is a
  separate milestone with its own rate-limit and rights decision.
- The adapter records the source name and schema version in every `RawWork`; a schema change is a version bump, not a
  silent reinterpretation.
- A parse error names the input line or file and the field that failed. "Invalid row" alone is not an error message.
- An adapter may be deleted when its source is retired, but ids already exported stay reserved.

## 15. Error taxonomy and operator behavior

| Code | Meaning | M1 behavior |
|---|---|---|
| `E-PARSE` | A row or file cannot be decoded | Count, report line, continue |
| `E-ID` | Missing or duplicate source id | Count, skip the row, never invent an id |
| `E-URL` | No canonical URL | Count, mark `needs-review`, keep the work |
| `E-HASH` | Extracted text is empty | Count, mark `needs-review`, no hash comparison |
| `E-TAG` | Tag string is empty or over 200 chars | Count, drop that tag only |
| `E-WRITE` | Export path cannot be written | Abort the run; a partial export is not an export |

`E-WRITE` is fatal because a half-written contract is worse than no contract. All other errors are reported in
`import-run.json` and the run finishes so the operator can see the whole picture in one pass.

An exit code of 0 means the run completed with counts, not that the corpus was clean. A nonzero exit means `E-WRITE`
or a panic; neither is hidden.

## 16. Privacy and legal boundary

- The export contains author display text as published by the source. It does not contain email addresses, IP
  addresses, private messages, or login credentials.
- `author_text` is treated as personal data: it is carried for provenance only, must be removable on a takedown, and
  must never be used to infer identity across sources in M1.
- A takedown removes the work from the next export and appends a tombstone with source id and date; it does not rewrite
  history silently.
- No source HTML, paywalled body or copyrighted full text is copied into the repository. The content hash is a
  fingerprint, not a substitute for the work.
- No request is made to a source that the operator has not named and has rights to read.

## 17. Test data

The M1 test fixtures are small, synthetic and committed under `tests/fixtures/`:

1. `two-same-url.jsonl` — two rows with one canonical URL, proving F6.
2. `same-text-different-url.jsonl` — two rows with different URLs and identical normalised text, proving F7.
3. `tag-provenance.jsonl` — one source tag, one derived implication, one human tag with the same spelling, proving
   F12 and F13.
4. `malformed.jsonl` — one bad row, one missing id, one empty tag, proving the error taxonomy in §15.
5. `empty.jsonl` — zero rows, proving the run writes four valid empty files and a zeroed summary.

No fixture contains a real person's private data or full copyrighted work. A test that needs a real corpus uses a
scratch path and never commits the corpus.

## 18. Operational runbook

1. Name the source and the input path in the run record before executing anything.
2. Run `ficnexus import --source <name> --input <path> --out <dir>` with the repository commit recorded.
3. Read `import-run.json` first. If `errors` is nonzero, decide whether the errors are acceptable before publishing
   the export.
4. Check `wc -l` of each JSONL against the summary counts. A mismatch is `E-WRITE` behaviour regardless of exit code.
5. Copy the export to the consumer by explicit path. Do not make a shared service out of a file (ADR 0079).
6. Record the four numbers — works, duplicates, tags, import rate — in a measurement note with the commit hash.

## 19. Risk register

| Risk | Why it matters | M1 mitigation |
|---|---|---|
| Duplicate archive | A third reader splits an already small estate | No reader UI; Darkhold owns reading |
| Consensus duplication | A second forum splits moderation | No forum code; Concord owns consensus |
| Unmeasured tags | Derived tags presented as truth | `derived` provenance, human approval, row 522 gate |
| Silent data loss | A duplicate merge destroys a source record | Both ids retained; decisions written to identifiers |
| Secret leakage | Export pasted into a ticket | F20 forbids DSNs and credentials; test greps output |
| Architecture drift | Another 216 markdown files | One spec, README pointer, older docs are source material |
| Unbounded crawl | Rights and rate-limit costs | No network calls in M1; one named input path |

## 20. Definition of done — checklist

- [ ] This spec is linked from the repository README.
- [ ] One adapter exists and is selected by name from a fixed registry.
- [ ] Four JSONL files and one summary object are written by one command.
- [ ] A work has a stable `fnx:w:*` id and a canonical source URL.
- [ ] URL duplicates are merged with a recorded decision; hash matches are suspects, never silent merges.
- [ ] Every tag row carries a provenance and every derived row carries a rule id.
- [ ] Two targeted test files exist and both pass.
- [ ] Both mutations in §8 turn a test red.
- [ ] One real import has published works/duplicates/tags/import-rate numbers with a commit hash.
- [ ] No new public hostname, forum feature, reader UI, storage engine or plugin ABI was added.

Checking a box without the command output that proves it is not done.
