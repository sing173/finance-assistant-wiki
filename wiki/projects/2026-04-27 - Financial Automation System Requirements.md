---
title: Finance-Agent 核心架构需求
type: project
subtype: requirements
created: 2026-04-27
updated: 2026-04-29
status: implemented
tags: [finance-agent, core-architecture, bank-recon-module]
source: raw/articles/2026-04-27-财务流水自动化系统需求分析.md
---

# finance-agent — 核心架构需求

**项目名称**：finance-agent（财务助手）  
**产品定位**：面向企业主的智能财务助手

> **重要说明**：银行流水解析与对账是 finance-agent 的**首个核心功能模块**，但不是产品的最终形态。产品将逐步扩展为全面的财务助手，服务于企业主（boss）的财务管理需求。

**来源**：[原始文档](raw/articles/2026-04-27-财务流水自动化系统需求分析.md)  
**日期**：2026-04-27  
**状态**：✅ Implemented（Core Library 设计已应用于 Phase 1 & 2）

## 文档目的

定义 Core Library 的核心需求和技术方案，为 Phase 1（CLI 工具）和 Phase 2（桌面应用）提供架构基础。

## 核心设计原则：一次开发，两处运行

**逻辑与运行时解耦**：Core Library 独立于 nanobot，可同时用于 CLI 和 Skill 两种运行方式。

```
┌──────────────────────────────────────────────────────────┐
│            Core Library (bank_parser 包)                  │
│  • parse(file) → ParseResult                              │
│  • validate(transactions)                                 │
│  • export(result, format)                                 │
│  • 银行规则注册表                                          │
└────────────┬─────────────────────────────┬────────────────┘
             │                             │
    ┌────────┴────────┐          ┌────────┴────────┐
    │  CLI 入口         │          │  nanobot Skill  │
    │  bank-parser    │          │  tools.py       │
    │  parse file.pdf │          │  @tool 装饰器    │
    └─────────────────┘          └─────────────────┘
             │                             │
    ┌────────┴────────┐          ┌────────┴────────┐
    │  独立使用         │          │  集成到 Agent   │
    │  脚本/RPA/手动   │          │  自动流水线      │
    └─────────────────┘          └─────────────────┘
```

**三层架构**：
1. **Core Library**（`bank_parser/`）- 纯 Python 库，无 nanobot 依赖
2. **CLI Tool**（`bank_parser_cli/`）- Typer 命令行界面
3. **Skill Wrapper**（`nanobot/skills/finance/`）- 封装为 `@tool` 供 nanobot 调用

## Key Technical Decision（核心设计决策）

### 方案：一次开发，两处运行

**原则**：逻辑与运行时解耦，Core Library 独立于 nanobot。

```
┌──────────────────────────────────────────────────────────┐
│            Core Library (bank_parser 包)                  │
│  • parse(file) → ParseResult                              │
│  • validate(transactions)                                 │
│  • export(result, format)                                 │
│  • 银行规则注册表                                          │
└────────────┬─────────────────────────────┬────────────────┘
             │                             │
    ┌────────┴────────┐          ┌────────┴────────┐
    │  CLI 入口         │          │  nanobot Skill  │
    │  bank-parser    │          │  tools.py       │
    │  parse file.pdf │          │  @tool 装饰器    │
    └─────────────────┘          └─────────────────┘
             │                             │
    ┌────────┴────────┐          ┌────────┴────────┐
    │  独立使用         │          │  集成到 Agent   │
    │  脚本/RPA/手动   │          │  自动流水线      │
    └─────────────────┘          └─────────────────┘
```

**三层架构**：

1. **Core Library**（`bank_parser/`）
   - 纯 Python 库，**无 nanobot 依赖**
   - 数据模型：`Transaction`、`ParseResult`
   - 解析器接口：`BankStatementParser.parse(file, bank=None)`
   - 验证、归一化、导出功能

2. **CLI Tool**（`bank_parser_cli/`）
   - Typer 命令行界面
   - 命令：`parse`、`batch`、`validate`、`export`
   - 独立发布到 PyPI：`pip install bank-parser`

3. **Skill Wrapper**（`nanobot/skills/finance/`）
   - 封装为 `@tool` 供 nanobot 调用
   - 编排完整流水线：监听 → 解析 → 汇总 → 汇报

**为何不采用 MCP**？
- 数据安全考虑：产品化上云时，MCP 服务器可能涉及数据外传
- 控制粒度：Skill 方式更易集成到现有 nanobot 架构
- 部署简化：无需额外进程管理

## Impact on finance-agent（对项目的影响）

### Phase 1（已完成 ✅）
- 基于 Core Library 实现了 CLI 工具
- 支持 4 家银行 PDF 解析
- 实现 4 阶段对账算法
- 生成 5 个工作表 Excel 报告

### Phase 2（进行中 🚧）
- 复用 Core Library 代码
- 通过 IPC 暴露功能给 Electron 前端
- 集成 nanobot Skill 提供 Agent 聊天
- 保持 Core Library 独立性不变

## Data Model（核心数据模型）

```python
from dataclasses import dataclass
from datetime import date
from decimal import Decimal
from typing import List, Optional

@dataclass
class Transaction:
    date: date                    # 交易日期
    description: str              # 摘要/用途
    amount: Decimal               # 金额（正数为收入，负数为支出）
    currency: str = "CNY"         # 币种
    balance: Decimal | None       # 余额（可选）
    direction: str                # "income" | "expense" | "transfer"
    counterparty: str | None      # 对方账号/名称
    reference_number: str | None  # 流水号
    notes: str | None             # 备注

@dataclass
class ParseResult:
    transactions: List[Transaction]
    bank: str                     # 识别的银行
    statement_date: date          # 账单日期
    opening_balance: Decimal | None
    closing_balance: Decimal | None
    confidence: float             # 解析置信度 0-1
    errors: List[ParseError]
    warnings: List[str]
```

## Related Architecture（相关架构页面）

- [[2026-04-27 - Financial Automation System Requirements.md]] — Core Library 设计（应用于 Phase 1 CLI 和 Phase 2 桌面应用）
- [[2026-04-27 - finance-agent Architecture.md]] — Phase 2 技术架构（Electron + Python + nanobot）
- [[2026-04-27 - Finance-Agent PRD.md]] — 产品需求（包含 Phase 1 回顾和 Phase 2 目标）

---

**维护状态**：✅ 已实现（设计原则延续到 Phase 2）  
**核心贡献**：Core Library 解耦设计使代码在 CLI 和桌面应用间复用
