# Schema — finance-agent Wiki 模式

本文档定义 **finance-agent** 知识库的结构、约定和工作流。

---

## 项目概述

**finance-agent** 是一个基于 nanobot SDK 的智能银行对账桌面应用，采用 Electron + Python 混合架构。本 Wiki 记录项目的架构设计、技术决策、实施计划和参考资料。

**本 Wiki 的用途**：
- 记录设计决策及其理由
- 文档化架构和实施细节
- 追踪项目进度和里程碑
- 存储技术参考供未来查阅

**本 Wiki 不是**：
- 原始源文档的替代品（那些在 `raw/` 目录）
- 临时聊天记录或头脑风暴的存放处
- 一成不变的僵化规范

---

## 架构：三层分离

```
┌─────────────────────────────────────────────┐
│        The Wiki (LLM 生成)                  │
│  • 设计文档                                 │
│  • 实施笔记                                 │
│  • 架构图                                   │
│  • 决策记录                                 │
│  • 综合理解                                 │
└───────────────┬─────────────────────────────┘
                │ LLM 读取与更新
                ▼
┌─────────────────────────────────────────────┐
│         Raw Sources (不可变)                │
│  • 产品需求文档 (PRD)                       │
│  • 技术文章与教程                           │
│  • 实施计划                                 │
│  • 会议记录                                 │
│  • 参考文档                                 │
└─────────────────────────────────────────────┘
```

**Schema（本文件）** 告诉 LLM 如何维护 wiki —— 有哪些页面类型、命名约定、新信息到来时的处理工作流。

---

## 目录结构

```
finance-assistant-wiki/
├── CLAUDE.md              # 本文件 — Schema
├── index.md               # 内容目录（自动更新）
├── log.md                 # 仅追加的操作日志
│
├── raw/                   # 源文档（只读）
│   ├── articles/          # 技术文章、教程、指南
│   ├── reports/           # PRD、规格书、计划（项目文档）
│   ├── papers/            # 学术论文（预留）
│   ├── books/             # 读书笔记（预留）
│   ├── transcripts/       # 会议记录、访谈（预留）
│   └── assets/            # 图片、图表
│
├── wiki/                  # LLM 生成的 Wiki 页面
│   ├── tech-ref/          # 技术参考（工具、框架、API）
│   ├── projects/          # 项目文档（PRD、计划、规格）
│   ├── decisions/         # 架构决策记录（ADR）
│   ├── architecture/      # 系统架构图与描述
│   ├── implementations/   # 实施笔记与经验教训
│   ├── comparisons/       # 对比分析（如 Electron vs Tauri）
│   └── overviews/         # 高阶综述与综合
│
└── tools/                 # 可选 CLI 工具（未来）
```

---

## 页面类型与组织

### Tech-Ref（技术参考）
**用途**：操作指南、教程、API 文档、工具解释。

**何时创建**：阅读技术文章或教程后，提取关键知识点。

**命名**：`YYYY-MM-DD - 主题名.md`（例如 `2026-04-28 - Electron + Python IPC.md`）

**Frontmatter**：
```yaml
---
title: 页面标题
type: tech-ref
created: 2026-04-28
updated: 2026-04-28
tags: [electron, python, ipc]
source: raw/articles/文件名.md
---
```

**结构**：
- **What**：技术概念的简要描述
- **Why in this project**：在项目中如何使用
- **Key points**：要点列表
- **Code snippets**：如有必要
- **Related**：链接到相关的决策记录或架构页面

**示例**：`2026-04-28 - 学习 nanobot Python SDK.md`

---

### Project（项目文档）
**用途**：产品需求、执行计划、实施计划、会议记录。

**何时创建**：摄入规划类文档（PRD、路线图、规格书）。

**命名**：`项目名 - 文档类型.md`（例如 `finance-agent - PRD.md`、`finance-agent - 执行计划.md`）

**Frontmatter**：
```yaml
---
title: 文档标题
type: project
subtype: prd|plan|spec|roadmap|meeting-notes
created: 2026-04-28
updated: 2026-04-28
status: draft|review|approved|implemented|deprecated
tags: [bank-recon, phase2]
source: raw/reports/文件名.md
---
```

**结构**：
- **Purpose**：本文档的目的
- **Audience**：目标读者
- **Key sections**：与源文档结构呼应
- **Decisions recorded**：链接到相关的 ADR
- **Status**：当前状态和下一步

**示例**：`finance-agent - PRD.md`、`finance-agent - 执行计划.md`

---

### Decision（架构决策记录 - ADR）
**用途**：记录重要的架构或技术决策、上下文、考虑的 alternatives。

**何时创建**：做出重要选择时（如"选 Electron 而非 Tauri"、"用 stdio JSON-RPC 而非 HTTP"）。

**命名**：`YYYY-MM-DD - 决策标题.md`（例如 `2026-04-27 - Electron over Tauri.md`）

**Frontmatter**：
```yaml
---
title: 决策标题
type: decision
created: 2026-04-27
updated: 2026-04-27
status: accepted|superseded|rejected
tags: [architecture, electron]
---
```

**结构**：
- **Context**：要解决什么问题？
- **Options considered**： alternatives 列表
- **Decision**：一句话说明选择了什么
- **Rationale**：为什么选这个？
- **Consequences**： Pros and cons
- **Related decisions**：链接到相关 ADR

**示例**：`2026-04-27 - Electron over Tauri.md`

---

### Architecture（架构）
**用途**：系统级别的描述，说明组件如何协作。

**何时创建**：文档化整体系统结构、数据流、部署拓扑时。

**命名**：`系统名 - 方面.md`（例如 `finance-agent - Architecture.md`）

**Frontmatter**：
```yaml
---
title: 系统架构
type: architecture
created: 2026-04-27
updated: 2026-04-27
components: [electron, python, nanobot]
---
```

**结构**：
- **Overview**：高阶图示/描述
- **Components**：描述每个主要组件
- **Data flow**：数据如何在系统中流动
- **Interfaces**：关键 API 和协议
- **Deployment**：如何打包和分发

---

### Implementation（实施笔记）
**用途**：关于如何实现某件事的笔记 —— 踩坑、经验教训、与计划的偏差。

**何时创建**：完成重要工作后，记录学到的经验。

**命名**：`YYYY-MM-DD - 实现了什么.md`（例如 `2026-04-30 - PDF 解析器集成.md`）

**Frontmatter**：
```yaml
---
title: 实施笔记
type: implementation
created: 2026-04-30
updated: 2026-04-30
related-task: github-issue-or-task-id
---
```

**结构**：
- **What was done**：简要总结
- **How it differs from plan**：偏差及原因
- **Gotchas**：遇到的坑
- **Lessons learned**：下次会怎么做
- **Next steps**：后续工作

---

### Comparison（对比）
**用途**：多个 alternatives 的并列分析（工具、方案、库）。

**何时创建**：评估多个选项时。

**命名**：`A vs B.md`（例如 `Electron vs Tauri.md`）

**结构**：
- **Criteria**：比较的维度
- **Comparison table**：每行一个 criterion，列是各个选项
- **Recommendation**：选哪个及原因

---

### Overview（综述）
**用途**：综合多个来源或页面提供的高阶总结。

**何时创建**：若干相关页面就绪后，提供"big picture"入口。

**命名**：`主题名 Overview.md`（例如 `IPC Architecture Overview.md`）

**结构**：
- **Scope**：包含什么、不包含什么
- **Key concepts**：链接的概念页面列表
- **How it all fits together**：叙述性综合
- **Further reading**：详细页面链接

---

## 命名约定

### 文件名
- 使用 **kebab-case**（短横线，不用空格）
- 时间有序项加日期前缀：`YYYY-MM-DD - 描述.md`
- 项目文档：`项目名 - 文档类型.md`
- 保持简洁但有描述性

### 链接（Wiki 风格）
- 内部链接：`[[页面名]]` —— 按标题查找页面
- 别名链接：`[[页面名|显示文本]]`
- 链接到特定标题：`[[页面名#标题]]`
- 链接是**弹性应对文件移动**的 —— 引用页面标题而非路径

### 标签（frontmatter 中）
- 小写、连字符分隔：`bank-recon`、`electron`、`nanobot`
- 包含：领域 (`bank-recon`)、技术 (`electron`)、状态 (`wip`、`deprecated`)
- tags 用数组格式

---

## 核心工作流

### Ingest（添加新源）

当有新的源文档要添加到知识库时：

```
Step 1: 放入 raw/ 相应子目录
   ├─ 技术文章 → raw/articles/
   ├─ 项目文档（PRD、计划） → raw/reports/
   └─ 会议记录 → raw/transcripts/

Step 2: 记录日期并清晰命名
   示例：2026-04-28 - Electron IPC 深度解析.md

Step 3: 阅读并理解源文档

Step 4: 确定此源应创建/更新哪种 Wiki 页面类型：
   ├─ Tech-ref 文章？ → 创建/更新 wiki/tech-ref/
   ├─ Project 文档？ → 创建/更新 wiki/projects/
   ├─ 隐含 Decision？ → 创建/更新 wiki/decisions/
   └─ Architecture 信息？ → 更新 wiki/architecture/

Step 5: 创建或更新 Wiki 页面：
   - 新页面：创建 .md 文件并添加 frontmatter
   - 已有页面：追加新信息，注明日期
   - 使用 [[双括号]] 交叉链接到相关页面
   - 更新 frontmatter 的 `updated` 字段

Step 6: 更新 index.md
   - 在"Sources"部分添加条目
   - 在对应分类添加新 wiki 页面
   - 保持统计计数准确

Step 7: 追加到 log.md
   ## [YYYY-MM-DD] ingest | 简要描述
   - Source: raw/articles/... 或 raw/reports/...
   - Wiki pages created/updated: [[页面 A]], [[页面 B]]
   - Key takeaways: 2-3 个要点

Step 8: 提交（如使用 git）
   git add .
   git commit -m "docs: ingest source about X and update Y"
```

---

### Query（查找信息）

当需要在 Wiki 中查找内容时：

```
Step 1: 先查看 index.md
   └─ 按分类浏览（tech-ref、projects、decisions 等）

Step 2: 如 index.md 没有，手动搜索：
   └─ 使用 grep 或搜索工具（推荐 qmd）

Step 3: 阅读相关页面
   └─ 跟随 [[链接]] 到关联页面

Step 4: 如查询揭示值得保存的新洞见：
   ├─ 创建新 wiki 页面（如综合或决策记录）
   └─ 更新现有页面（补充新信息）

Step 5: 记录查询
   ## [YYYY-MM-DD] query | 要找什么？
   - Pages consulted: [[页面 A]], [[页面 B]]
   - Answer found: 简要总结
```

---

### Lint（健康检查）

定期（每周或每月）让 LLM 检查 wiki 健康度：

```
Step 1: 阅读所有 wiki 页面（或关键页面）

Step 2: 检查：
   □ 页面间的矛盾
   □ 过时信息（新源是否 supersede 旧声明？）
   □ 孤立页面（无入链）
   □ 缺失的交叉引用（提到但未链接）
   □ 未解决的问题或 TODOs
   □ 应该存在但缺失的页面

Step 3: 提出修复建议：
   ├─ 合并重复内容
   ├─ 将过时页面标记为 deprecated
   ├─ 添加缺失链接
   └─ 创建缺失页面（附简要内容）

Step 4: 记录 lint 检查
   ## [YYYY-MM-DD] lint | 每周健康检查
   - 发现问题：3 个孤立页面，1 处矛盾
   - 采取行动：合并了 X 和 Y，标记 Z 为 deprecated
```

---

## 特殊文件说明

### index.md —— 内容目录

**用途**：整个人工和机器可读的 wiki 内容目录。

**结构**：
```markdown
# Wiki Index

> 最后更新：日期 | 统计：sources X, tech-ref Y, decisions Z

## Sources (raw/)
源文档列表，带简要描述和 raw/ 链接。

## Tech Reference (wiki/tech-ref/)
技术参考页表格，包含标签。

## Projects (wiki/projects/)
项目文档，按项目组织。

## Decisions (wiki/decisions/)
按时间排序的架构决策记录。

## Architecture (wiki/architecture/)
系统架构图与描述。

## Implementations (wiki/implementations/)
按日期组织的实施笔记。

## Comparisons (wiki/comparisons/)
并列分析。

## Overviews (wiki/overviews/)
高阶综述。
```

**维护**：LLM 在每次 ingest 时更新。保持简洁 —— 每页一行，含链接和摘要。

---

### log.md —— 操作日志

**用途**：发生了什么以及何时发生的时间序记录。

**格式**：
```markdown
## [YYYY-MM-DD] ACTION | 简短描述
**类型**：ingest|query|lint|meeting|milestone
**详情**：
- Source/file: 路径
- Pages affected: [[链接]]
- Key points: 要点列表
```

**示例**：
```markdown
## [2026-04-28] ingest | nanobot Python SDK 指南
**类型**：ingest
**源文件**：raw/articles/2026-04-28 - Learning nanobot Python SDK.md
**创建的 Wiki 页面**：wiki/tech-ref/2026-04-28 - nanobot SDK.md
**要点**：
- Nanobot.from_config() 初始化 agent
- Hooks 允许观察工具执行
- Session_key 隔离会话

## [2026-04-28] query | IPC 如何工作？
**类型**：query
**阅读页面**：wiki/tech-ref/2026-04-28 - Electron IPC.md, wiki/architecture/finance-agent - Architecture.md
**答案**：Electron 主进程 spawn Python 子进程，通过 stdio JSON-RPC 通信。
```

**为何有用**：
- LLM 可检查最近做了什么（上下文）
- 可搜索的历史记录（`grep "^## \[" log.md | tail -5`）
- 追踪理解的演进

---

## 实用技巧

### 创建页面前
1. **查看 index.md** —— 页面可能已存在（不同名称）
2. **查看 raw/** —— 信息是否已在源文档中？（Wiki 应综合而非复制）
3. **思考链接** —— 哪些其他页面应链接到这里？

### 创建页面后
1. 更新 **index.md** 列出它
2. 更新**相关页面**链接到它
3. 追加到 **log.md**

### 更新页面时
1. 添加新章节，以当前日期为标题：`### 2026-04-28 update`
2. 注明变更内容和原因
3. 更新 frontmatter 的 `updated` 字段
4. 在 log.md 记录更新

### 命名新页面
- 如果是**操作指南或参考**：`tech-ref/YYYY-MM-DD - 主题.md`
- 如果是**项目产物**：`projects/项目名 - 类型.md`
- 如果是**决策**：`decisions/YYYY-MM-DD - 决策.md`
- 如果是**架构图/描述**：`architecture/系统名 - 方面.md`
- 如果是**实施教训**：`implementations/YYYY-MM-DD - 教训.md`

---

## Finance-Agent 项目上下文

本 Wiki 记录 **finance-agent** 项目 —— 一个面向企业主（boss）的智能财务助手。

**产品定位**：Phase 2（当前）交付桌面应用，核心功能是**银行流水自动化对账**。这是 finance-agent 的**第一个核心模块**，后续将扩展成本分析、现金流预测、发票管理、税务申报等全面财务能力。

**技术栈**：Electron + React + TypeScript（前端）+ Python 3.11 + nanobot SDK（后端 AI）+ JSON-RPC over stdio（IPC）。

**当前阶段**：Phase 2 —— 桌面应用化（Week 5-12，2026-04 至 2026-06）。

**当前版本核心功能（Phase 2 交付）**：
- **PDF 解析器**：从银行流水提取交易（支持 4 家银行）
- **对账引擎**：银行流水 vs 台账匹配（4 阶段算法）
- **Excel 导出器**：生成格式化对账报告（5 个工作表）
- **Agent 聊天**：自然语言查询对账结果
- **规则引擎**：用户自定义匹配规则（别名映射、正则）

**未来扩展（Phase 3+）**：
- 成本分析与预算预测
- 现金流管理与预警
- 发票识别与管理
- 税务申报辅助
- 与财务软件（用友/金蝶）集成

**raw/ 中已有的文档**：
- PRD（`finance-agent - PRD.md`）
- 执行计划（`finance-agent - 执行计划.md`）
- 实施计划（`finance-agent - 实施计划.md`）
- 技术实施方案（`finance-agent - Electron + Python 实施方案.md`）
- nanobot SDK 指南
- Electron-Python 打包指南
- Electron-Python IPC 深入解析

**wiki/ 中已有的文档**：
- Phase 1 设计（银行对账系统一期实施方案）
- Tauri 架构备选方案
- 各类 ADR（决策记录）

---

## 演进原则

本 Schema **不是一成不变的**。随着使用，你可能会发现：
- 需要新的页面类型（如 `meetings/` 存放会议记录）
- 现有约定不适用（如命名方案需要调整）
- 需要额外的元数据字段

**当你发现这类需求时**：
1. 与你的 LLM Agent 讨论
2. 更新 CLAUDE.md
3. 回填现有页面（如必要）
4. 在 log.md 记录 schema 变更

Schema 随项目演进。这是一个**活文档**。

---

## 快速参考

| 操作 | 命令 / 步骤 |
|------|------------|
| Ingest 源文档 | 放入 `raw/` → 阅读 → 创建/更新 wiki 页面 → 更新 `index.md` → 追加 `log.md` |
| 查找信息 | 读 `index.md` → 搜索 → 跟随链接 |
| 创建决策记录 | `decisions/YYYY-MM-DD - 标题.md`，含 Context/Options/Decision/Rationale |
| 创建技术参考 | `tech-ref/YYYY-MM-DD - 主题.md` 从教程/文章 |
| 链接页面 | `[[页面名]]`（Obsidian 风格） |
| 记录事件 | 追加到 `log.md`，格式 `## [日期] 动作 | 描述` |

---

**记住**：Wiki 是一个**持久的、复合的工件**。每个摄入的源都让 wiki 更丰富。每个查询可能揭示值得归档的新洞见。每次 lint 都让其保持健康。LLM 负责维护，你负责策展来源和引导综合。

**最后更新**：2026-04-29  
**项目**：finance-agent（面向企业主的智能财务助手）
