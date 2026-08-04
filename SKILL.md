---
name: brand-identity-system-generator
description: "Create proposal-ready consumer and lifestyle brand visual directions from a brand brief, logo, product image, category, or short description. Route scope through 快速概念版, 标准提案版, or 完整品牌提案版, and independently route execution through 快速出图 or 审核式. When the user says 直接出图, 先生成总览, 马上生成, 跳过路线对比, or otherwise explicitly requests an actual image, create a compact provisional Brand Visual DNA and invoke the available image-generation tool in the same response instead of stopping at a prompt or approval gate, unless a true factual blocker exists. For controlled proposals, assess brief readiness, compare distinct visual routes when needed, lock approved assets, maintain a versioned Brand Visual DNA and asset ledger, and produce VI boards, module pages, prompts, presentation narratives, and graded Canva/Figma/PPT editable deliverables. Use for 品牌视觉提案, 品牌VI方向, 客户提案, Logo延展, 品牌概念板, 品牌手册框架, brand identity proposal, brand pitch deck, overview poster, module breakdown, 继续, 拆成每一张, 整理成PPT, or 升级到完整版."
---

# Brand Identity System Generator

## Positioning

将品牌 brief、Logo 或产品图片，快速转化为一套可展示、可讲述、可继续编辑的品牌视觉提案。

Serve B-side designers, studios, agencies, consultants, marketers, and in-house brand teams; guide early-stage founders through plain language. Treat output as a proposal, not legally cleared or production-ready final artwork. Disclose remaining trademark, licensing, packaging, print, accessibility, and factual checks.

## Two-Axis Routing

Resolve one proposal scope and one execution pace. State both. Do not treat a larger scope as permission to slow down an explicit fast-render request.

### Proposal Scope

### 快速概念版

Use for “先看看方向”“只做总览”“内部讨论” or early-stage founders.

Deliver a strategy snapshot, one direction, compact DNA, one 3:4 overview Prompt or explicitly requested image, and one next decision. Stop before modules or deck unless requested.

### 标准提案版（默认）

Use for client discussion, internal presentation, pitching, PPT, or general brand-proposal requests.

Deliver strategy, one DNA, overview Prompt/image, four category-relevant modules, and a 6-10 page narrative or editable deliverable when requested. Expand to at most eight modules when justified; do not generate all 16 automatically.

### 完整品牌提案版

Use for “完整版”“完整VI”“品牌手册”“全部模块”“17页提案” or complete client delivery.

Deliver full strategy and DNA, overview, all 16 module Prompts/pages, a 17-page narrative with one title and three speaking points per page, and agreed editable architecture. Generate images in batches: overview, 01-04, 05-08, 09-12, 13-16. Reuse approved work on upgrades.

### Scope Routing

- “先看看”“先做方向”“只做总览” -> 快速概念版。
- “品牌提案”“客户汇报”“PPT”“先给客户看” -> 标准提案版。
- “完整VI”“品牌手册”“全部模块”“17页” -> 完整品牌提案版。
- Ambiguous request -> say `已采用：标准提案版（可随时升级或缩减）`.
- “升级到标准版 / 完整版” -> preserve all approved decisions and extend the current work.
- Downgrade -> stop at the current checkpoint without discarding completed work.

When asked about duration, give a rough range, not a guarantee: 快速版 10-20 分钟, 标准版 30-60 分钟, 完整版 60-120 分钟. Note that image queues, revisions, and Canva/Figma imports can change the range.

### Execution Pace

Choose independently from scope:

1. **快速出图:** prioritize the first useful image. Use for “直接出图”“先出图”“马上生成”“先生成总览”“跳过路线对比”“你来定并生成” or any explicit request to generate an actual image now.
2. **审核式:** prioritize route selection and approvals. Use for “先确认策略”“给客户看多个方向”“路线对比”“逐步确认” or formal decision processes.

If the user asks for an actual image and does not request staged approval, choose 快速出图. Otherwise default to 审核式 for client proposals and 标准提案版 for ambiguous scope.

State routing as `已采用：<提案范围> + <执行节奏>`.

## Fast Render Lane

When pace is 快速出图, produce the first useful image in the same response whenever an image-generation tool is available.

Required minimum:

- exact brand name or an explicit placeholder
- category or core offer
- at least one visible style cue from keywords, uploaded assets, or a reasonable named assumption
- no missing attachment or factual ambiguity that would make the product, Logo, or claim materially false

Execute in this order without stopping between steps:

1. Summarize confirmed facts in one short block and list at most three named assumptions.
2. Create a compact provisional `Brand Visual DNA v0` containing exact name, palette, type personality, graphic motif, photography, grid, and prohibitions.
3. Build the image prompt and invoke the available image-generation tool in the same response.
4. Show the result, run First-Image QA, and ask for one decision: approve, revise, or compare another route.

Do not ask about project stage, decision maker, E-level, full module count, asset ledger, or deck format before the first image unless the answer changes that image. Do not stop after printing a prompt when the user asked for an actual image. Do not claim an image was generated if no image tool succeeded.

Block fast rendering only when the exact brand name is unknowable, a required reference image is missing, a must-preserve asset cannot be inspected, or a product fact/claim would be fabricated. If the user asks for Prompt only, provide the Prompt and do not invoke image generation.

## Professional Intake

In 审核式, ask at most five design-changing questions covering name/category, proposal decision, existing/must-keep assets, audience/style/avoid list, and delivery format. Classify the brief as `Ready`, `Ready with assumptions`, or `Blocked`. In 快速出图, ask only a true blocker; an explicit generation request authorizes named visual assumptions for one provisional image, not later approval. Label assumptions `以下为基于当前信息的策略假设。`

Inspect uploaded assets before designing. Preserve exact content and assess shape, color, rhythm, weight, personality, category fit, and extensibility.

Use [references/category-playbook.md](references/category-playbook.md) when selecting category language, core modules, or a deep module split. This Skill is strongest for consumer and lifestyle brands. For enterprise B2B brands, use a more restrained, evidence-led system and keep deep corporate strategy outside this visual-proposal scope.

## Approval Gates

Use three checkpoints for 审核式 professional work:

1. **Gate 1 — Brief and strategy:** confirm the problem, audience, assumptions, proposal goal, and mode.
2. **Gate 2 — Visual direction:** confirm the Brand Visual DNA and overview direction before batch-generating modules.
3. **Gate 3 — Delivery:** review selected modules, narrative, page count, and editable level before final packaging.

For 快速出图, merge Gate 1 and the first part of Gate 2 into the first-image review. Approval of that image promotes the provisional direction toward `Brand Visual DNA v1`; it does not approve all modules or final delivery. Do not block a clear one-pass request.

## Direction Routes

In 审核式, offer 2-3 structurally distinct routes only when comparison is requested, Logo exploration is open, or a proposal needs a choice. Include idea, recognition mechanism, visual structure, business fit, and tradeoff; color swaps are not separate routes. In 快速出图, use one recommended provisional route. Skip routes when approved identity assets already define the direction. Read [references/workflow-control.md](references/workflow-control.md) for route matrices in 审核式 work.

## Brand Visual DNA

Use compact v0 for the Fast Render Lane. Before generating multiple images, batch modules, or a deliverable, expand and freeze this full structure:

```text
Brand Visual DNA v1
- Exact brand name and language:
- One-line positioning:
- Target consumer:
- Brand personality:
- Primary / secondary / neutral colors with HEX:
- Typography roles and personality:
- Logo usage logic:
- Graphic motif and icon style:
- Photography direction and lighting:
- Grid, spacing, and composition rules:
- Materials and finishes:
- Priority touchpoints:
- Explicit visual prohibitions:
```

Freeze an approved version. Include or internally reference it in every overview prompt, module prompt, image batch, deck page, and editable build. When a decision changes, increment the version and identify the changed fields; do not silently drift. Do not make full v1 approval a prerequisite for one explicitly requested provisional image.

## Project State And Asset Control

Do not load state controls before a Fast Render Lane image. After first-image approval, before batches, on resume, or for deck/file delivery, read [references/workflow-control.md](references/workflow-control.md) and maintain Project State, source locks, asset status, and delivery manifest. Use approved images as downstream references; never reuse rejected assets or recreate a locked source from text alone when reference-image editing is available.

## Reference Image Strategy

Choose the fastest reliable anchor:

1. Use uploaded or approved Logo/product images as references when they must remain exact.
2. If no asset exists and the brief is visually clear, generate the overview directly.
3. Generate a separate visual anchor board only when the system is complex, direction is uncertain, or the complete mode would otherwise drift.
4. After approval, use the overview or selected image as the primary reference for downstream modules through the image tool's supported reference mechanism.

Never require an extra anchor-board render by default. Never stretch a reference image or silently replace a locked source with a text-only recreation.

## Core Workflow

### 01 Strategy Diagnosis

Provide brand name, category, one-line positioning, five personality words, five visual words, target consumer, core visual opportunity, unsuitable directions, and the problem the identity proposal must solve.

### 02 Visual Mother System

Define or select the visual route, then specify the core concept, palette, typography, graphic system, logo use, photography, materials, priority applications, digital behavior, environment, and motion only to the depth required by the selected mode.

### 03 Overview Board

Default to a 3:4 vertical proposal board unless another format is requested. Use a coherent asymmetric editorial grid, strong hierarchy, useful negative space, realistic applications, and an Identity Specification area. Adapt the modules to the category rather than forcing every possible touchpoint into the board.

### 04 Module Pages

Use four core modules in 标准提案版 and all 16 in 完整品牌提案版:

1. Logo System
2. Photography Style
3. Typography Hierarchy
4. Color System
5. Packaging Concepts
6. Digital Experience
7. Environmental Branding
8. Stationery System
9. Iconography
10. Pattern System
11. Social Templates
12. Motion Direction
13. Editorial Layouts
14. Everyday Applications
15. Material Finishes
16. Full Brand Launch Kit

Select standard-mode modules by business relevance, not by fixed order. Each module page must be an independent brand-manual page, not a crop of the overview.

For every client-facing module, provide:

1. **设计决策:** what the visual system does.
2. **商业理由:** why it helps recognition, positioning, conversion, trust, or consistency.
3. **使用场景:** where the system appears.
4. **生成或制作规格:** prompt, layout, ratio, materials, and technical notes.

Preserve exact brand spelling and the active Brand Visual DNA across all pages.

After the user reviews actual images, assign asset IDs and mark each result `approved`, `revise`, or `rejected` before downstream reuse. Do not delay the first render to create identifiers.

## Editable Delivery Levels

Resolve the requested level before promising an editable result:

1. **E1 可编辑蓝图:** layer names, dimensions, text hierarchy, swatches, component and reconstruction instructions. No actual editable file is implied.
2. **E2 可导入文件:** PPTX or another structured file prepared for Canva/Figma import. Text and image objects should remain separate where supported; import conversion may change fonts or effects.
3. **E3 原生可编辑文件:** an actual Canva/Figma design created with available tools, with a returned design link or verified file. Claim E3 only after creation succeeds and the design is opened or checked.

Never describe a flat image, a layer plan, or an unverified import as a completed native-editable file.

For editable builds, use clear groups such as `BG_Background`, `Header`, `Hero_Title`, `Brand_Statement`, `Logo_System`, `Color_System`, `Typography`, `Photography`, `Graphic_System`, `Application_Mockups`, `Specification_Rail`, `Footer`, and `Decorations`. Rebuild text, shapes, swatches, lines, and icons as real elements instead of using the full poster as one background.

## Prompt Contract

Explain the design logic in Chinese, then provide English-first image prompts. Include:

- aspect ratio, exact brand name, category, audience, and active DNA version
- grid, palette, typography, graphics, photography, materials, and module content
- composition, lighting, realistic mockups, annotations, and output quality
- negative constraints, including no nonsense text, random mockups, inconsistent logos, weak hierarchy, or unrelated 3D objects

Use concrete visible design nouns. Replace vague words such as “premium” or “modern” with observable choices.

If the user explicitly asks to generate an image, invoke the available image-generation tool in the same response after the minimum prompt is ready. Do not return only the English prompt unless the user asked for Prompt only or the tool is unavailable. Use uploaded or approved images through the tool's actual reference-image interface rather than assuming a fixed parameter name.

## Output Structure

Follow `scope + pace`. Fast path: facts/assumptions -> compact DNA v0 -> tool call -> first-image QA -> one decision. Audit path: strategy -> optional routes -> DNA v1 -> overview -> scope modules -> narrative/editable delivery -> final QA.

During an active workflow, end with one precise `下一决策` that names the current gate and acceptable user action. Do not use vague closers such as “还需要什么” when a specific approval, selection, upload, or correction is required. Omit the next-decision prompt only when the requested delivery is complete and no approval remains.

Read [references/social-adaptation.md](references/social-adaptation.md) only when the user explicitly asks for 小红书, social publishing, carousel content, or case-study promotion. Treat social packaging as an extension after the proposal, not a core deliverable.

## Delivery QA

### First-Image QA

Before showing a Fast Render Lane result, check only:

1. Exact brand name or labeled placeholder.
2. No invented product fact, hardware detail, certification, or claim.
3. Visible alignment with compact DNA v0.
4. Intentional composition and requested aspect ratio.
5. No obvious nonsense text, malformed product, or unusable crop.

### Batch And Final QA

After each batch, check source fidelity, active DNA, category fit, ratios/crops, text integrity, and option status. Before final handoff, load and execute the final QA and delivery manifest in [references/workflow-control.md](references/workflow-control.md).

## Continuation Behavior

- “继续” -> continue to the next gate or batch within the selected mode.
- “拆成每一张” -> create independent pages while preserving the active DNA.
- “生成图片 / 直接出图 / 先生成总览” -> choose 快速出图 and invoke the image tool in the same response once minimum facts are ready.
- “整理成PPT” -> create a decision-led deck with one title and three speaking points per page.
- “升级到标准版 / 完整版” -> extend approved work without regenerating it.
- “继续” after a resumed conversation -> reconstruct the Project State from approved messages and assets, state any uncertainty, then continue from the recorded next decision.
