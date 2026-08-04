# Workflow And Asset Control

Read this reference after the first image is approved when a project compares visual routes, spans multiple batches, resumes after an interruption, or produces a deck or editable file. Do not load it before a Fast Render Lane first image.

## Contents

1. Brief readiness
2. Direction comparison
3. Project state
4. Source locks
5. Asset ledger
6. Batch review
7. Delivery manifest
8. Final QA

## Fast-Render Boundary

Keep the first-render path outside this detailed workflow:

```text
confirmed facts + at most three assumptions
-> compact DNA v0
-> image tool call in the same response
-> first-image QA
-> approve / revise / compare
```

Do not require a Project State, Source Lock, asset ID, ledger update, route matrix, E-level, or delivery manifest before that image. If the image is approved, promote the direction to full DNA v1 and then initialize the controls below.

## Brief Readiness

For 审核式 work, classify each input as confirmed, inferred, or missing. A controlled brief is ready when the following design-changing facts are known or explicitly assumed:

- exact brand name and language
- category, core offer, and project stage
- target audience and market position
- proposal goal and decision maker
- existing assets and what must remain exact
- intended personality and visible design cues
- priority applications and avoid list
- output format, ratio, and editability level

Ask only about missing facts that can change the visual outcome. For 快速出图, treat an explicit request to generate as permission to use named visual assumptions for one provisional image, unless a fact or required asset would be fabricated. Mark the active DNA as provisional until approved.

## Direction Comparison

Use 2-3 routes for standard or complete proposals when meaningful choice is still open. Make each route structurally different:

| Field | Route requirement |
|---|---|
| Recognition mechanism | Define the memorable shape, rhythm, typographic behavior, or image system. |
| Design structure | Specify layout, logo relationship, graphic motif, and spatial behavior. |
| Sensory character | Specify observable color, material, light, texture, and motion choices. |
| Business fit | Name the audience, touchpoints, and decision the route supports. |
| Tradeoff | Name the risk, limitation, or reason not to choose it. |

Do not label color swaps as separate routes. Recommend one route, but keep recommendation separate from user approval.

## Project State

Initialize the state after first-image approval, before a multi-image batch, or when resuming work. Keep it short enough to restate after a long generation run:

```text
Project State
- Project:
- Mode:
- Gate:
- Brief readiness: ready / ready-with-assumptions / blocked
- Active DNA: v0 / v1 / v2
- Selected route:
- Locked assets:
- Approved pages:
- Draft, revise, or rejected assets:
- Delivery: format / ratio / E-level
- Next decision:
```

Update only changed fields. Never rewrite approved facts silently. When resuming, reconstruct the state from the newest approved messages and visible files. Flag uncertainty instead of inventing approval.

## Source Locks

Create a source lock only when a visual asset becomes authoritative through user approval:

```text
Source Lock SL-01
- Asset ID and path/reference:
- Asset type:
- Approved at gate:
- Active DNA version:
- Locked invariants:
- Allowed adjustments:
- Prohibited changes:
- Required downstream uses:
```

Typical Logo invariants include silhouette, negative space, proportions, stroke or weight relationships, angle and curve logic, icon-wordmark relationship, and exact spelling. Product-image invariants include product geometry, controls, materials, color, branding placement, and factual details. Overview-board invariants include hierarchy, palette balance, grid rhythm, hero image treatment, and the approved application family.

Use the locked image as a reference input for edits whenever the tool supports it. If only text prompting is available, warn that fidelity may decrease and verify the result against the lock before reuse.

## Asset Ledger

Assign stable IDs such as `LOGO-01`, `OV-01`, `MOD-03-A`, `PHOTO-02`, or `DECK-01` after review or as part of a batch record. Do not assign IDs before a Fast Render Lane tool call.

| ID | Type | Source | DNA | Ratio | Status | Intended page | Notes |
|---|---|---|---|---|---|---|---|
| OV-01 | VI overview | supplied assets + prompt | v1 | 3:4 | approved | overview | source lock SL-02 |

Allowed status values:

- `draft`: usable for review only
- `approved`: may be reused downstream
- `revise`: preserve the asset but fix named issues
- `rejected`: do not reuse
- `superseded`: replaced by a newer approved asset

Do not reuse draft work as if approved. Do not allow rejected assets to reappear in module pages, decks, or launch boards.

## Batch Review

After every image batch, check:

1. Exact brand name, product truth, and source-lock fidelity.
2. DNA version, palette, typography, grid, photography, material, and motion consistency.
3. Structural difference between options and absence of cosmetic duplicates.
4. Useful aspect ratios, intentional crops, realistic mockups, and no stretched imagery.
5. Clear status and next decision for every candidate.

If a batch drifts, stop expansion, identify the first drifting asset, and regenerate from the latest approved source rather than correcting all later pages independently.

## Delivery Manifest

For E2 or E3 delivery, provide a final manifest:

```text
Delivery Manifest
- Project and active DNA:
- Files or design links:
- Page count and ratio:
- Editable level:
- Included asset IDs:
- Fonts and substitutions:
- Open/import verification:
- Known conversion risks:
- Remaining legal or production checks:
```

Verify the actual file or design before claiming success. A flat image, reconstruction plan, or unverified import is not an E3 deliverable.

## Final QA

Before handoff, verify:

1. Exact brand name, language, product facts, and approved Logo use.
2. Reused assets match source locks without silhouette, proportion, geometry, crop, or typography drift.
3. Palette, typography, photography, grid, materials, and motion match the active DNA.
4. Ledger status, ratios, filenames, and page use match actual deliverables; rejected work is absent.
5. Page and module counts match scope with no omissions or duplicates.
6. Copy is readable and imagery contains no fabricated claim or nonsense critical text.
7. Mockups, proportions, crops, lighting, and applications remain category-appropriate.
8. Each module includes design decision, business reason, use case, and production/generation specification.
9. Deck titles and three speaking points support the proposal decision.
10. Text, shapes, swatches, and images remain separate when E2 or E3 is promised.
11. Files open successfully; page counts, ratios, links, and import behavior are verified.
12. Editability claims and remaining font, licensing, trademark, print, or production risks are disclosed.
