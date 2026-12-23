# AGENTS.md — Issues/ Folder Operating Rules

> **Scope:** This file governs how an **issue** and all of its downstream SDLC
> artifacts are named, numbered, and organized in this folder. It is repo-local:
> it applies only inside `b21-myhosweb-system/Issues/`. The `ics-*` skills stay
> generic; when their output conflicts with this file, **this file wins**.
>
> This supersedes the earlier `IS-###` plain-filename draft. See §7 (Legacy).

---

## 0. The Model

The business foundation is established: domains, capabilities, outcomes, and
use cases are discovered. Development now runs on an **issue-driven workflow**
(requests-for-change and bugs), not on greenfield domain discovery. Every work
item is one **issue**, and an issue is one **folder** holding all of its
SDLC artifacts.

The 8-step workflow (not every step is required for every issue):

```text
 1. ISSUE            (Request-for-Change or Bug)      → ISSUE.md          (always)
 2. Feasibility      (Request-for-Change only)        → FEASIBILITY.md
 3. Bug Investigation (Bug only)                       → INVESTIGATION.md
 4. UI Design        (only when UI is new/updated)     → UI.figraft        (optional)
 5. Architecture     (skipped for small scope)         → ARCHITECTURE.md   (optional)
 6. Plan             (execution contract)              → PLAN.md           (always)
 7. Execution + Review                                → REVIEW.md         (optional)
 8. Testing                                                 → TEST-PACKAGE.md, TEST-EXECUTION.md
```

Small-scope issues may skip straight to `PLAN.md` (step 6). The two invariants
are: **`ISSUE.md` always exists**, and **`PLAN.md` always exists** — a plan is
the execution contract even for the smallest change.

---

## 1. Canonical Structure (Full Self-ID)

Every work item is one folder. The **folder and every artifact file carry the
same full issue ID** so any file remains meaningful when quoted in a chat, PR,
or other artifact without its folder context.

```text
Issues/I0042-JD-NO-ANTRIAN-APOTEK/
    I0042-JD-NO-ANTRIAN-APOTEK-ISSUE.md          # required — intake artifact
    I0042-JD-NO-ANTRIAN-APOTEK-FEASIBILITY.md   # request-for-change only
    I0042-JD-NO-ANTRIAN-APOTEK-INVESTIGATION.md # bug only
    I0042-JD-NO-ANTRIAN-APOTEK-ARCHITECTURE.md  # optional
    I0042-JD-NO-ANTRIAN-APOTEK-UI.figraft       # optional
    I0042-JD-NO-ANTRIAN-APOTEK-PLAN.md          # required
    I0042-JD-NO-ANTRIAN-APOTEK-REVIEW.md        # optional
    I0042-JD-NO-ANTRIAN-APOTEK-TEST-PACKAGE.md
    I0042-JD-NO-ANTRIAN-APOTEK-TEST-EXECUTION.md
    evidence/                                     # screenshots: png/jpg
        def-001-workbench-date.png
```

### Issue ID format

```text
I####-XX-<SLUG>
 └┬┘  └┬┘  └┬──────┘
  │   │   └─ short uppercase kebab slug describing the issue
  │   └───── dev code (dev-chosen, 2 letters, see §3)
  └───────── "I" + 4-digit zero-padded serial (I0001, I0042, I1000, …)
```

- The prefix is `I` followed by **four digits, no dash inside** (`I0042`).
- The full ID `I0042-JD-NO-ANTRIAN-APOTEK` is the folder name **and** the
  common prefix of every artifact file.
- `I####` is the serial; `XX` is the dev code; `<SLUG>` is the descriptor.

### Slug rules

The slug is chosen **as short as possible while remaining understandable to a
human** scanning the folder list — it must survive being read *without*
opening any file. Keep it within **~30 characters (roughly 3–5 words)**.

1. **Uppercase ASCII kebab-case** (e.g. `NO-ANTRIAN-APOTEK`). No digits
   except where the number is meaningful to the issue itself.
2. **Drop generic filler** — never pad the slug with words that carry no
   information: `ISSUE`, `BUG`, `FIX`, `UPDATE`, `PROBLEM`, `HANDLING`,
   `MANAGEMENT`, `IMPLEMENTATION`, `ALIGNMENT` (unless "alignment" *is* the
   issue, e.g. a data alignment task).
3. **Keep a domain prefix only when it disambiguates** — reuse the short
   domain codes from `domain/DOMAIN-CATALOG.md` (`APT-`, `ADM-`, `TRK-`, …)
   when a bare topic could belong to two domains; otherwise omit it.
4. **Prefer business vocabulary, not code vocabulary.** `ANTRIAN-DUPLIKAT`
   beats `QUEUE-DEDUP-LOGIC`. Never translate standard Indonesian hospital
   terms (see root `AGENTS.md` §7).
5. **The full ID (`I####-XX-<SLUG>`) repeats 30+ times across an issue's
   files**, so every word of the slug is paid for many times — that is the
   practical cost of a long slug. When in doubt, shorten.

```text
✓ I0042-JD-APT-ANTRIAN-DUPLIKAT          (short, specific, one glance)
✓ I0043-JD-RECAP-BAWING                  (short; no filler word "ISSUE")
✗ I0044-JD-APT-PELAYANAN-PENJUALAN-DIRECT-OBAT-SEARCH-KEYBOARD-NAV
  (too long — "PELAYANAN-PENJUALAN-DIRECT" is context, not the issue)
✗ I0045-JD-BUTTON-DISABLED-FIX          (filler word, vague scope)
✗ I0046-JD-APT-PRS-RVN                  (cryptic — no human can read this)
```

### Artifact file names

Allowed suffixes (append to the full ID):

```text
-ISSUE, -FEASIBILITY, -INVESTIGATION, -ARCHITECTURE, -UI.figraft,
-PLAN, -REVIEW, -TEST-PACKAGE, -TEST-EXECUTION
```

> Legacy note: a small number of pre-migration `I####-XX-*` groups also carry a
> `-FEATURE.md` file (e.g. `I0305-XX-RJL-SKDP-FEATURE.md`,
> `I0174-XX-ADM-REG-NEW-PATIENT-PHONE-AND-MOTHER-DATA-FEATURE.md`). These are
> grandfathered — do not rename them. New work should use `-ISSUE` for
> request-for-change intake.

Rules:

1. **One folder per work item.** All of an issue's artifacts live in that one
   folder — never split across folders, never dropped loose under `Issues/`.
2. A folder always contains `...-ISSUE.md`; the remaining files appear as the
   SDLC advances.
3. `evidence/` (screenshots) and `UI.figraft` live **inside** the folder.
   Evidence files may drop the issue number from their own names — the folder
   carries the ID.
4. The `ID:` field in `ISSUE.md` metadata **must** equal the folder's full ID
   (folder `I0042-JD-NO-ANTRIAN-APOTEK/` → `ID: I0042-JD`).
5. Cross-references from other artifacts use the full path, e.g.
   `Issues/I0042-JD-NO-ANTRIAN-APOTEK/ARCHITECTURE.md`.
6. Commit messages reference the ID:
   `docs(I0042-JD): add no-antrian-apotek SDLC artifacts`.

### Minimum-suffix rules (enforceable in CI)

| Issue type | Always present | Conditional |
|---|---|---|
| Any | `ISSUE.md`, `PLAN.md` | — |
| Request-for-Change | — | `FEASIBILITY.md` before `ARCHITECTURE.md` (both may be skipped if tiny) |
| Bug | — | `INVESTIGATION.md` instead of `FEASIBILITY.md` |
| Terminal state | `TEST-PACKAGE.md` + `TEST-EXECUTION.md` when testing is done | — |

`REVIEW.md` and `UI.figraft` are optional. `TEST-PACKAGE` (written by the
agent) and `TEST-EXECUTION` (written by the human tester) are **distinct**
artifacts and stay separate files.

---

## 2. Issue Numbering (Global Serial Counter)

Git is the only shared state, so there is **no central counter** and **no
coordination ritual**. Serials are assigned **globally** — the dev code is
ownership metadata embedded in the full ID, not a partition of the counter:

```text
next = (max I#### already in use under ANY dev code) + 1
```

Consequences:

- **Duplicate serials across developers are legal.** `I0042-JD` and
  `I0042-AF` are two different issues: the serial is assigned from the global
  max, but two devs working from stale local listings can independently pick the
  same next serial. The dev code in the full ID (`I0042-JD` vs `I0042-AF`) is
  what keeps them distinct. No rebase-renumber procedure — accepted as-is, §3.
- **Serials climb globally, not per owner.** Since everyone's next is the
  global max + 1, a serial any developer has pushed is consumed for everyone
  — never reused, even if the issue is archived or dropped.
- **Follow-ups get a new number** (the owner's next free serial, i.e. the next
  global serial) plus a `Follows:` link — see §5. Never append `-FOLLOWUP` to a
  closed ID.

### Finding your next serial

```bash
# next serial = global max + 1 (across ALL dev codes; dev code from §4 is
# only used later to stamp the full ID, not to compute the serial)
NEXT=$(ls -d Issues/I[0-9][0-9][0-9][0-9]-* 2>/dev/null \
        | sed 's|.*/I\([0-9]\{4\}\)-.*|\1|' | sort -n | tail -1)
echo "${NEXT:-0000} + 1"   # 0000 means none yet → start at I0001
```

- **4-digit zero-padded** so `ls` / search / dashboards sort lexicographically
  for free. Rollover at `I9999` is years away; if it ever happens, one
  coordinated migration to 5 digits.

---

## 3. Dev Codes (Personal, Unvalidated)

The dev code is a 2-letter identifier **chosen by the developer** (initials
are the natural choice), stored in `.dev-config` (§4), and embedded in every
issue ID they create: `I####-<CODE>-<SLUG>`.

There is **no shared registry, no assignment ceremony, and no CI validation**:

- Each dev simply picks a code and keeps using it. Keep it **stable** once
  chosen (no `-JD` / `-jd` / `-Jude` drift) so your own history stays greppable.
- Full ID uniqueness is therefore **best-effort**. If two developers end up on
  the same code, the duplication is **accepted as-is** and fixed manually when
  it actually becomes a problem. No renumbering of already-created IDs, no
  coordination — the lightweight scheme is a deliberate trade for a small team.

---

## 4. `.dev-config` (Personal, Git-Ignored)

Each developer keeps a local, **git-ignored** `.dev-config` file with their
personal settings — the home of their dev code (§3) and any future personal
preferences. A fresh clone has no `.dev-config`, so it must be created
from `.dev-config.example`.

Format: **`KEY=VALUE`, one per line** (dotenv style). Chosen deliberately:

- no validator (git-ignored), so each line is independently valid — a broken
  line breaks only that key, unlike JSON/YAML which fail silently as a whole;
- readable by shell in one line, zero dependencies:
  ```bash
  grep '^dev.code=' .dev-config | cut -d= -f2
  ```
- trivial for an agent to append to. If a genuine list or nested object is ever
  needed, that's the moment to migrate this one file to JSON — nothing shared
  depends on it.

Minimum required key:

```ini
# .dev-config — personal developer settings (git-ignored, not shared)
# KEY=VALUE, one per line.

# Identity (required): your 2-letter dev code (see §3).
dev.code=JD

# Optional examples:
# git.branch.prefix=dev-JD-
# agent.model=
```

Rules:

- Add `.dev-config` to `.gitignore` (exact name, not a glob).
- **Agent behavior:** when stamping a new issue, read `dev.code` from
  `.dev-config`. If the file or key is missing or empty → stop and ask the
  developer. Never guess or invent a code.

---

## 5. Follow-ups

One number = one issue = one auditable unit of work, **frozen at merge**.
A follow-up is a new unit of work, so it takes a **new serial** (the owner's
next free number, §2) and links back:

```text
Issues/I0042-JD-NO-ANTRIAN-APOTEK/        # done, frozen
Issues/I0057-JD-NO-ANTRIAN-APOTEK-DUP/    # owner's next free serial
    I0057-JD-...-ISSUE.md   →   "Follows: I0042-JD-NO-ANTRIAN-APOTEK"
```

- Link direction is **child → parent** (`Follows:` in the new `ISSUE.md`).
  The parent is never edited after closure.
- If a follow-up is picked up by a **different** dev, it carries that dev's
  code and counter (`I0031-AF-NO-ANTRIAN-APOTEK-DUP`); the `Follows:` link is
  what ties the thread, not a shared counter.
- Defects found **inside an unmerged PR** stay in the original ID (optional
  `REVIEW.md` + re-cut `TEST-EXECUTION.md`). The freeze applies only at merge.
- **Closure freeze:** once `TEST-EXECUTION.md` is merged, no new artifact file
  is ever added to that folder. Post-release defects are new issues.

---

## 6. CI Guard (on PRs touching `Issues/`)

A GitHub Actions check on PRs touching `Issues/` will:

1. **No loose new markdown:** no new `*.md` may appear directly under
   `Issues/`; new work must live inside an `I####-XX-<SLUG>/` folder.
2. **Folder integrity:** every `I####-XX-<SLUG>/` folder contains its
   `...-ISSUE.md`, and contains only files matching the §1 allowed names (or
   `UI.figcraft` / `evidence/`).

Deliberately **not** checked: dev-code validity (codes are personal and
unvalidated, §3) and duplicate serials across developers (legal by design,
§2). If two devs end up sharing a code, the team fixes it manually — that is
the accepted cost of the lightweight scheme.

---

## 7. Legacy Migration (Completed)

All pre-existing flat `*-ISSUE.md` / `*-ARCHITECTURE.md` files, the
`INV-MUTASI/` and `PUR-TERIMA-BRG/` subfolders, and the files in
`_archieved/` were migrated into `I####-XX-<SLUG>/` groups using the
unattributed dev code `XX` and a chronological serial assignment
(`I0001`…`I0309`). The migration was performed via
[`scripts/migrate-issues-execute.cjs`](../scripts/migrate-issues-execute.cjs);
the legacy subdirectories were removed afterwards.

Remaining grandfathered items at the `Issues/` root:

- `AGENTS.md` — this file (the rules).
- `ISSUE_CREATION_REPORT.md` and `OC-TRK-KASIR-SCREEN-INVENTORY.md` —
  pre-migration working notes that matched no group; frozen as-is.
- `assets/` and `evidence/` — images that no migrated artifact references;
  frozen as-is. New evidence always goes into the owning issue folder's
  `evidence/` subdirectory.

All **new** work items use the §1 `I####-XX-<SLUG>/` folder scheme and never
mix with grandfathered root files.

---

## 8. Agent Procedure (summary)

```text
 1. read dev.code from .dev-config (create from .dev-config.example if missing;
    if the key is empty/missing, stop and ask the developer)
 2. NEXT = max(I#### across all dev codes) + 1   (§2 snippet; start at I0001)
 3. SLUG = short uppercase kebab descriptor, minimal but still
    understandable at a glance — see "Slug rules" in §1
 4. create Issues/I<NEXT>-<CODE>-<SLUG>/ with ...-ISSUE.md
       ID: I<NEXT>-<CODE>
       (Follows: <parent-ID> if this is a follow-up — §5)
 5. as the SDLC advances (§0), add sibling artifacts to the SAME folder,
    each prefixed with the full ID; evidence goes in evidence/
 6. commit each artifact in the PR that carries it; reference the ID in the
    commit subject
 7. on follow-up: take the owner's next free serial, open a NEW folder,
    link it with Follows:; never reopen a closed ID
```

