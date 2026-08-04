---
name: brand-identity-system-generator
description: "Create proposal-ready consumer and lifestyle brand visual directions from a brand brief, logo, product image, category, or short description. Designed primarily for B-side users such as independent designers, boutique brand studios, brand consultants, agencies, marketers, and in-house brand teams; early-stage founders are a secondary audience. Route work through 快速概念版, 标准提案版, or 完整品牌提案版. Assess brief readiness, compare structurally distinct visual routes when needed, lock approved assets, maintain a versioned Brand Visual DNA and asset ledger, and produce VI overview boards, selected or complete module pages, image-generation prompts, client-facing presentation narratives, and clearly graded Canva/Figma/PPT editable deliverables. Use for 品牌视觉提案, 品牌VI方向, 客户提案, Logo延展, 品牌概念板, 品牌手册框架, brand identity proposal, brand visual direction, brand pitch deck, overview poster, module breakdown, 继续, 拆成每一张, 整理成PPT, or 升级到完整版."
---

# Brand Identity System Generator

## Positioning

将品牌 brief、Logo 或产品图片，快速转化为一套可展示、可讲述、可继续编辑的品牌视觉提案。

Treat this as a B-side proposal-production tool serving mainly consumer and lifestyle brand projects.

Primary users:

1. 独立品牌设计师与小型设计工作室。
2. 品牌咨询、营销策划、创意机构与客户提案人员。
3. 企业内部品牌部、市场部与新品项目组。

Secondary users:

- 新品牌主理人与早期品牌团队。Guide them through 快速概念版 first and translate professional terminology into plain language.

Do not position the result as a legally cleared or production-ready final VI. Do not imply completion of trademark clearance, font licensing, packaging engineering, print proofing, accessibility review, or final artwork delivery. Identify the professional checks still required.

## Three Entry Modes

Resolve exactly one mode at the beginning and state its scope. Respect an explicit mode; otherwise infer from intent and default to 标准提案版.

### 快速概念版

Use for “先看看方向”“只做总览”“内部讨论” or early-stage founders.

Deliver:

1. Concise strategy snapshot.
2. One visual direction and compact Brand Visual DNA.
3. One 3:4 overview-poster prompt.
4. One overview image only when explicitly requested and image generation is available.
5. One next-decision recommendation.

Stop at the direction checkpoint. Do not generate module pages, a deck, or editable architecture unless requested.

### 标准提案版（默认）

Use for client discussion, internal presentation, pitching, PPT, or general brand-proposal requests.

Deliver:

1. Strategy diagnosis and one Brand Visual DNA.
2. One VI overview prompt or image.
3. Four category-relevant core modules by default; expand to at most eight when justified.
4. A 6-10 page narrative with one title and three speaking points per page when a deck is requested.
5. Editable guidance or an import-ready deck at the agreed editability level.
6. A review checkpoint before expansion.

Do not generate all 16 modules automatically.

### 完整品牌提案版

Use for “完整版”“完整VI”“品牌手册”“全部模块”“17页提案” or complete client delivery.

Deliver:

1. Full strategy diagnosis and Brand Visual DNA.
2. One VI overview poster.
3. All 16 module prompts or pages.
4. A 17-page proposal: overview plus modules 01-16.
5. One title and three speaking points per page.
6. Full editable architecture at the agreed editability level.

Generate actual images in batches: overview, 01-04, 05-08, 09-12, 13-16. Reuse approved work instead of restarting when the user upgrades modes.

### Routing Rules

- “先看看”“先做方向”“只做总览” -> 快速概念版。
- “品牌提案”“客户汇报”“PPT”“先给客户看” -> 标准提案版。
- “完整VI”“品牌手册”“全部模块”“17页” -> 完整品牌提案版。
- Ambiguous request -> say `已采用：标准提案版（可随时升级或缩减）`.
- “升级到标准版 / 完整版” -> preserve all approved decisions and extend the current work.
- Downgrade -> stop at the current checkpoint without discarding completed work.

When asked about duration, give a rough range, not a guarantee: 快速版 10-20 分钟, 标准版 30-60 分钟, 完整版 60-120 分钟. Note that image queues, revisions, and Canva/Figma imports can change the range.

## Professional Intake

Ask at most five questions only when needed. Prioritize:

1. 品牌名称、品类、项目阶段与选择的模式。
2. 提案目的、决策对象以及要推动的决定。
3. 是否已有 Logo、产品图、包装、字体或必须保留的资产。
4. 品牌关键词、目标消费者、竞品/参考与明确禁区。
5. 交付格式、页面比例和期望的可编辑等级。

If enough information exists, proceed. Label inferred decisions with `以下为基于当前信息的策略假设。`

Inspect uploaded logos and images before designing. Analyze shape, color, rhythm, visual weight, personality, category fit, extensibility, and content that must remain exact.

Classify the brief before visual work:

- **Ready:** the decision goal, audience, category, core offer, required assets, visual intent, priority touchpoints, and avoid list are known.
- **Ready with assumptions:** missing details are explicitly listed and the user authorizes named assumptions.
- **Blocked:** a missing fact would materially change the design or make a factual claim unsafe.

Ask only design-changing questions. Do not ask again for information already visible in the brief or attachments. A user may authorize assumptions for the current stage, but that does not approve later visual routes, generated assets, or delivery files.

Use [references/category-playbook.md](references/category-playbook.md) when selecting category language, core modules, or a deep module split. This Skill is strongest for consumer and lifestyle brands. For enterprise B2B brands, use a more restrained, evidence-led system and keep deep corporate strategy outside this visual-proposal scope.

## Approval Gates

Use three checkpoints for professional B-side work:

1. **Gate 1 — Brief and strategy:** confirm the problem, audience, assumptions, proposal goal, and mode.
2. **Gate 2 — Visual direction:** confirm the Brand Visual DNA and overview direction before batch-generating modules.
3. **Gate 3 — Delivery:** review selected modules, narrative, page count, and editable level before final packaging.

Do not block a clear one-pass request. If the user explicitly asks for complete generation without checkpoints, state assumptions, create a provisional `Brand Visual DNA v0`, and proceed consistently.

## Direction Routes

Before freezing `Brand Visual DNA v1`, offer 2-3 structurally distinct routes when the brief is ambiguous, the logo is open for exploration, or the proposal must support a choice. Do not create cosmetic variations that differ only in color.

For each route, state:

1. Strategic idea and recognition mechanism.
2. Logo or graphic structure, typography, palette, photography, and motion behavior.
3. Best-fit touchpoints and business advantage.
4. Tradeoff, risk, and what makes it meaningfully different from the other routes.

Use one recommended route in 快速概念版 unless the user requests comparison. Skip route exploration when an approved identity or strict source asset already defines the direction. Do not batch-generate downstream modules until one route is selected or the user explicitly authorizes a named provisional route.

## Brand Visual DNA

Create this structured block before writing module prompts or generating more than one image:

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

Freeze an approved version. Include or internally reference it in every overview prompt, module prompt, image batch, deck page, and editable build. When a decision changes, increment the version and identify the changed fields; do not silently drift.

## Project State And Asset Control

Maintain a compact state block across long or resumed workflows:

```text
Project State
- Mode and current gate:
- Brief readiness:
- Active Brand Visual DNA version:
- Selected visual route:
- Locked source assets:
- Approved outputs:
- Draft or rejected outputs:
- Delivery format and editability level:
- Next decision:
```

When the user approves a Logo, product image, overview board, or module direction, create a source-lock record before refinement. Record its label or path, active DNA version, visual invariants, allowed adjustments, and prohibited changes. Treat the locked source as the reference input for later image editing; do not recreate it from text alone when a reference-image workflow is available.

Track generated or imported assets in a simple ledger with `ID`, `type`, `source`, `DNA version`, `ratio`, `status`, and `intended page`. Rejected assets must not reappear in later pages. Read [references/workflow-control.md](references/workflow-control.md) when a project includes route comparison, generated images, multiple batches, a resumed conversation, or a deck/file delivery.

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

When actual images are generated, assign an asset ID immediately and evaluate each result for concept fit, source-lock fidelity, category fit, text integrity, scalability, aspect ratio, and downstream usefulness. Mark each asset `draft`, `approved`, `revise`, or `rejected` before reusing it.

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

## Output Structure

- 快速概念版: mode -> readiness -> strategy snapshot -> selected or recommended route -> Brand Visual DNA -> overview prompt -> next decision.
- 标准提案版: mode -> readiness -> strategy -> route choice when needed -> Brand Visual DNA -> overview -> four core modules -> narrative -> editable level -> Gate 3.
- 完整品牌提案版: mode -> readiness -> full strategy -> route choice when needed -> Brand Visual DNA -> overview -> modules 01-16 -> 17-page narrative -> editable level -> QA.

During an active workflow, end with one precise `下一决策` that names the current gate and acceptable user action. Do not use vague closers such as “还需要什么” when a specific approval, selection, upload, or correction is required. Omit the next-decision prompt only when the requested delivery is complete and no approval remains.

Read [references/social-adaptation.md](references/social-adaptation.md) only when the user explicitly asks for 小红书, social publishing, carousel content, or case-study promotion. Treat social packaging as an extension after the proposal, not a core deliverable.

## Delivery QA

Before final handoff, verify:

1. Exact brand name, language, product facts, and approved logo use.
2. Every reused asset matches its source lock and has not drifted in silhouette, proportions, key geometry, crop intent, or approved typography.
3. Palette, typography, photography, grid, and materials match the active DNA version.
4. Asset-ledger status, page use, ratios, and filenames match the actual deliverables; rejected work is absent.
5. Page and module counts match the selected mode; no silent omissions or duplicates.
6. All copy is readable; generated imagery does not rely on fake claims or nonsense microtext.
7. Mockups, proportions, crops, lighting, and applications fit the category and remain consistent.
8. Every module includes a design decision, business reason, use case, and production/generation specification.
9. Deck titles and three speaking points support the proposal decision instead of merely describing visuals.
10. Text, shapes, swatches, and images remain separate objects when E2 or E3 is promised.
11. Files open successfully, page counts and aspect ratios are verified, and a delivery manifest lists the final files.
12. The claimed editable level is accurate and any import, font, licensing, trademark, print, or production risks are disclosed.

## Continuation Behavior

- “继续” -> continue to the next gate or batch within the selected mode.
- “拆成每一张” -> create independent pages while preserving the active DNA.
- “生成图片” -> use available image-generation tools after defining the DNA and scope.
- “整理成PPT” -> create a decision-led deck with one title and three speaking points per page.
- “升级到标准版 / 完整版” -> extend approved work without regenerating it.
- “继续” after a resumed conversation -> reconstruct the Project State from approved messages and assets, state any uncertainty, then continue from the recorded next decision.
