# Brand Identity System Generator

面向品牌设计师、咨询机构、市场团队与新品牌项目组的 Codex Skill。

将品牌 brief、Logo 或产品图片，快速转化为一套**可展示、可讲述、可继续编辑**的品牌视觉提案。

> 适合消费品牌与生活方式品牌的视觉方向探索、客户提案、VI 总览、模块拆分、PPT 叙事和 Canva/Figma 可编辑交付规划。

## 它能做什么

- 从简短 brief、Logo、包装或产品图中提炼品牌视觉方向
- 判断 brief 是否已就绪，并区分已确认、策略假设和关键缺失项
- 在需要选择时提出 2-3 条结构真正不同的视觉路线
- 建立可版本化的 `Brand Visual DNA`
- 锁定已确认的 Logo、产品图和视觉方向，防止后续生成漂移
- 用资产台账追踪每张图的版本、比例、状态和页面用途
- 生成 3:4 VI 总览海报 Prompt
- 按业务价值选择 4 个核心模块，或扩展为完整 16 模块
- 为每个模块补齐设计决策、商业理由、使用场景和制作规格
- 将视觉内容整理为客户提案 PPT 结构
- 为每页生成一句决策型标题和 3 个讲述要点
- 明确区分 E1、E2、E3 三种可编辑交付等级
- 在升级模式时继承已确认内容，避免从头重做

## 适合谁

这个 Skill 主要服务 B 端专业用户：

- 独立品牌设计师和小型设计工作室
- 品牌咨询、营销策划和创意机构
- 企业品牌部、市场部和新品项目组
- 负责客户提案的策略、设计与客户经理

也适合新品牌主理人从“快速概念版”开始，用较少信息判断第一版视觉方向。

## 三个入口

| 模式 | 适用场景 | 默认交付 | 参考耗时 |
|---|---|---|---|
| 快速概念版 | 先看方向、内部讨论、早期探索 | 策略快照、视觉 DNA、1 张总览 Prompt | 10-20 分钟 |
| 标准提案版 | 客户汇报、内部评审、项目提案 | 总览、4 个核心模块、6-10 页提案结构 | 30-60 分钟 |
| 完整品牌提案版 | 完整 VI 案例、品牌手册框架、17 页提案 | 总览、16 个模块、17 页叙事与编辑结构 | 60-120 分钟 |

耗时会受到图片生成队列、修改轮次、文件导入和在线设计工具状态影响。

## 仓库结构

```text
brand-identity-system-generator/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── category-playbook.md
│   ├── social-adaptation.md
│   └── workflow-control.md
└── docs/
    └── 使用指南.md
```

- `SKILL.md`：核心工作流、路由规则、交付标准和 QA
- `agents/openai.yaml`：Skill 在 Codex 中的显示信息和默认提示
- `references/category-playbook.md`：不同品类的视觉语言和模块优先级
- `references/social-adaptation.md`：提案完成后的社交内容扩展规则
- `references/workflow-control.md`：方向对比、项目状态、资产锁定、生成台账和交付清单
- `docs/使用指南.md`：从首次使用到完整交付的详细中文指南

## 安装

### 方法一：下载后安装

1. 下载本仓库 ZIP，并解压。
2. 确保文件夹名为 `brand-identity-system-generator`。
3. 将整个文件夹放入 Codex Skills 目录：

```text
~/.codex/skills/brand-identity-system-generator/
```

Windows 常见位置：

```text
C:\Users\你的用户名\.codex\skills\brand-identity-system-generator\
```

4. 重新打开 Codex 对话，在消息中输入 `$brand-identity-system-generator`。

### 方法二：使用 Git 克隆

Windows PowerShell：

```powershell
git clone https://github.com/uuumark/brand-identity-system-generator.git "$HOME\.codex\skills\brand-identity-system-generator"
```

macOS / Linux：

```bash
git clone https://github.com/uuumark/brand-identity-system-generator.git ~/.codex/skills/brand-identity-system-generator
```

如果目标文件夹已经存在，请先确认其中是否有自己的修改，不要直接覆盖。

## 最快使用方法

在 Codex 对话中输入：

```text
$brand-identity-system-generator

品牌名：山野间
品类：户外咖啡 / 露营咖啡
关键词：自然、松弛、手作、高品质、年轻
用途：生成一套品牌 VI 总览海报 Prompt，并拆成每个模块
```

未明确模式时，Skill 默认采用“标准提案版”。

## 推荐输入模板

信息越完整，提案越接近真实业务。可以直接填写以下模板：

```text
$brand-identity-system-generator

模式：快速概念版 / 标准提案版 / 完整品牌提案版
品牌名：
品牌品类：
项目阶段：新品牌 / 品牌升级 / 新品系列 / 客户竞标
提案目标：希望推动什么决定
决策对象：创始人 / 品牌负责人 / 市场团队 / 投资人 / 经销商
已有资产：Logo / 产品图 / 包装 / 字体 / 品牌手册
必须保留：
品牌关键词：
目标消费者：
竞品或参考品牌：
不希望出现的风格：
是否需要方向对比：是 / 否
重点应用场景：
交付格式：Prompt / 图片 / PPT / Canva / Figma
页面比例：3:4 / 16:9 / 其他
可编辑等级：E1 / E2 / E3
```

只有品牌名和品类也可以启动。Skill 会把缺失部分标记为策略假设，而不是伪装成已经确认的事实。

## 使用图片或 Logo

上传已有 Logo、产品图或包装图后，可以这样输入：

```text
请以附件中的 Logo 和产品图片为视觉起点。
品牌名和包装上的文字必须保持准确，不要重新发明 Logo。
先分析现有资产，再建立 Brand Visual DNA。
```

允许探索新 Logo 时，需要明确说明：

```text
现有 Logo 只作为参考，允许提出新的 Logo 方向，
但不要直接宣称为最终可注册商标。
```

## 标准工作流

### 1. 选择模式

- “先看看方向”“只做总览”进入快速概念版
- “做客户提案”“整理 PPT”进入标准提案版
- “完整 VI”“全部模块”“17 页提案”进入完整品牌提案版

### 2. Gate 1：确认 brief 与策略

Skill 会判断品牌问题、目标消费者、项目阶段、决策对象、已有资产和禁用方向。

确认指令：

```text
策略方向确认，进入视觉方向阶段。
```

### 3. 对比并选择视觉路线（需要时）

当品牌方向仍然开放，或提案需要支持选择时，Skill 会先给出 2-3 条结构不同的路线。每条路线都说明识别机制、设计结构、适用触点、商业优势和取舍，不会只用换色制造“多个方向”。

路线确认示例：

```text
选择路线 B。保持它的模块化网格、冷白底和近景产品摄影，
但将动效节奏调整得更轻。基于此建立 Brand Visual DNA v1。
```

### 4. 建立 Brand Visual DNA

所有后续页面共用同一套视觉规则：

```text
Brand Visual DNA v1
- 准确品牌名与语言：
- 一句话定位：
- 目标消费者：
- 品牌人格：
- 主色 / 辅色 / 中性色及 HEX：
- 字体角色与气质：
- Logo 使用规则：
- 图形母题与图标风格：
- 摄影与光线：
- 网格、间距与构图：
- 材质与工艺：
- 重点触点：
- 明确禁用项：
```

确认指令：

```text
确认 Brand Visual DNA v1，后续所有模块按这一版本执行。
```

修改某个字段时，应生成新版本：

```text
将主色从暖黄色调整为植物绿，其他规则不变，更新为 Brand Visual DNA v2。
```

### 5. Gate 2：生成并确认 VI 总览

```text
按照 Brand Visual DNA v1 生成 VI 总览海报 Prompt。
比例 3:4，适合客户提案，保持品牌名准确。
```

需要实际图片时：

```text
现在生成 VI 总览图。
```

### 6. 生成模块

标准提案版：

```text
根据这个品类选择最重要的四个模块，分别生成页面 Prompt。
每个模块说明设计决策、商业理由、使用场景和制作规格。
```

完整提案版建议分批生成：

```text
继续生成 01-04
继续生成 05-08
继续生成 09-12
继续生成 13-16
```

分批可以降低品牌名、色彩、字体、摄影和版式在长流程中的视觉漂移。

### 7. 整理成客户提案

```text
把现有总览和模块整理成 16:9 品牌提案 PPT。
每页包含一句决策型标题和三个讲述要点，
标题要表达观点，不要只写模块名称。
```

### 8. 选择可编辑等级

| 等级 | 含义 | 交付内容 |
|---|---|---|
| E1 可编辑蓝图 | 重建说明 | 图层、尺寸、字体、色值、组件与拆层结构 |
| E2 可导入文件 | 结构化文件 | 可导入 Canva/Figma 的 PPTX 等文件，文字与图片尽量分离 |
| E3 原生可编辑文件 | 在线设计成品 | 已实际创建、打开并验证的 Canva/Figma 设计及链接 |

平面图片、拆层说明或未经验证的导入结果不能称为 E3。

### 9. Gate 3：交付检查

```text
执行交付 QA：检查品牌名、Logo、色彩、字体、摄影风格、
模块数量、页面顺序、资产台账、文字可读性、文件可打开性和可编辑等级。
```

长流程中可以随时输入：

```text
显示当前 Project State、已锁定资产、已批准页面和下一决策。
```

## 完整版 17 页结构

1. VI Overview Poster
2. Logo System
3. Photography Style
4. Typography Hierarchy
5. Color System
6. Packaging Concepts
7. Digital Experience
8. Environmental Branding
9. Stationery System
10. Iconography
11. Pattern System
12. Social Templates
13. Motion Direction
14. Editorial Layouts
15. Everyday Applications
16. Material Finishes
17. Full Brand Launch Kit

每个模块必须是独立设计的品牌手册页面，不能只是把总览图裁切或放大。

## 常用续接指令

```text
继续到下一个审核节点。
```

```text
升级到完整品牌提案版，继承已确认的 Brand Visual DNA 和页面，不要重新开始。
```

```text
保留 Logo 与摄影方向，只调整色彩系统和字体层级。
```

```text
把环境导视拆成独立页面，不要放大裁切原来的总览图。
```

```text
停止在标准提案版，整理现有内容并执行交付 QA。
```

```text
品牌提案确认后，将案例整理成小红书 9 页图文，
不要披露客户 brief、未发布产品和未授权素材。
```

## 品类建议

| 品类 | 标准版优先模块 |
|---|---|
| 香氛 / 美妆 / Wellness | 包装、摄影、色彩字体、零售或编辑版式 |
| 食品 / 咖啡 / 饮料 | 包装、摄影、色彩字体、零售或社交模板 |
| 时尚 / 生活方式 | 摄影、字体、编辑版式、日常应用 |
| 文旅 / 酒店 / 文化 | 摄影、环境导视、编辑版式、数字体验 |
| 运动 / 户外 | 摄影、字体、产品应用、环境或数字体验 |
| 科技 / 数字产品 | 数字体验、字体、图标、动效 |
| 金融 / 企业服务 | 字体、色彩、销售提案、数字体验 |

## 重要边界

该 Skill 生成的是品牌视觉提案与制作框架，不应被直接视为最终商业生产文件。正式上线前仍需完成：

- 商标检索与法律确认
- 字体和图片授权
- 包装尺寸、结构与法规检查
- 印刷打样与色彩管理
- 可访问性和数字端适配
- 最终文案、数据与产品事实校对

## 常见问题

### 只提供品牌名和品类可以使用吗？

可以。Skill 会基于有限信息提出策略假设，正式提案前应由使用者确认。

### 生成的 Logo 可以直接注册吗？

不能直接视为可注册商标。仍需原创性判断、相似检索、商标查询和专业法律确认。

### 图片中出现乱码怎么办？

将 AI 图作为方向参考，在 PPT、Canva 或 Figma 中重建真实文字，不要把图片里的微小文字当作最终规范。

### 标准版可以升级为完整版吗？

可以。输入“升级到完整品牌提案版”，Skill 应继承已确认的视觉 DNA、总览和模块。

### 可以用于企业 B2B 品牌吗？

可以用于视觉提案，但应采用更理性、可信、结构化的表达。深度市场战略、品牌架构和企业叙事不属于本 Skill 的核心范围。

## 详细指南

完整的逐步说明、三种模式示例、审核节点、PPT 结构、可编辑交付和 QA 清单，请阅读：

**[品牌视觉提案生成器｜详细使用指南](docs/使用指南.md)**

## 更新 Skill

如果通过 Git 安装：

```bash
cd ~/.codex/skills/brand-identity-system-generator
git pull
```

如果本地修改过文件，更新前先提交或备份自己的改动。

## 方法参考

本项目在流程设计上参考了 [ziguishian/brand-design-skill](https://github.com/ziguishian/brand-design-skill) 展示的对话审核、视觉路线选择和资产一致性控制思路，并结合本项目原有的三入口、Brand Visual DNA、17 页提案与 E1/E2/E3 交付体系进行了独立重写。

参考仓库当前未附正式开源许可证，因此本项目没有复制其文本、代码、示例或视觉资产。

## 许可证

当前仓库未附带开源许可证。公开可见不等于自动授权复制、修改或商业分发；如需开放这些权利，请由仓库所有者补充合适的许可证。
