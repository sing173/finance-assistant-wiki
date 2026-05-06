---
name: finance-agent Architecture Overview
description: finance-agent 项目高阶综述：架构总览、核心概念、数据流、技术栈与相关页面索引
type: overview
created: 2026-04-29
updated: 2026-04-29
scope: Phase 2 桌面应用化（Week 5-12），银行对账作为首个核心模块
---

# finance-agent — 项目综述

**项目名称**：finance-agent（财务助手）  
**产品定位**：面向企业主的智能财务助手  
**当前阶段**：Phase 2 — 桌面应用化（Week 5 启动，进行中 🚧）  
**核心模块（Phase 2 交付）**：银行流水解析 → 智能对账 → Excel 导出 → Agent 聊天

> **重要说明**：银行对账是 finance-agent 的**首个核心功能模块**，但不是最终产品。产品的终极愿景是成为企业主的全面财务助手，后续将扩展成本分析、现金流预测、发票管理、税务申报等更多能力。

---

## Scope（涵盖范围）

### 包含什么
- ✅ **Phase 2 桌面应用**：Electron + React + Python + nanobot 技术栈
- ✅ **银行对账核心流水线**：PDF 解析 → 四阶段匹配 → Excel 报告
- ✅ **AI Agent 聊天**：自然语言查询对账结果
- ✅ **Core Library 设计**：一次开发，两处运行（CLI + Skill）
- ✅ **契约优先并行开发**：6 阶段 S1-S6，27 个详细步骤
- ✅ **技术实施方案**：IPC 协议、打包策略、调试与安全

### 不包含什么
- ❌ Phase 1 CLI 工具的源代码（已完成，作为参考）
- ❌ Phase 3+ 扩展功能（成本分析、现金流等）的详细设计
- ❌ nanobot SDK 的完整 API 文档（见 Tech-Ref 链接）
- ❌ 第三方银行 PDF 模板的详细解析规则

---

## Key Concepts（核心概念）

### 1. 三层分离架构（Three-Layer Architecture）

```
┌────────────────────────────────────────────────────┐
│   Renderer (React + TypeScript + AntD)            │
│   - 文件拖拽上传                                    │
│   - 交易表格展示（三色高亮）                        │
│   - 对账仪表盘 + Agent 聊天窗口                     │
└─────────────────┬──────────────────────────────────┘
                  │ IPC (preload.js)
                  ↓
┌────────────────────────────────────────────────────┐
│   Main Process (Electron + TypeScript)            │
│   - PythonProcessManager（进程生命周期管理）        │
│   - IPC 路由（ipcMain.handle / ipcRenderer.invoke）│
│   - 文件系统访问                                    │
└─────────────────┬──────────────────────────────────┘
                  │ stdio JSON-RPC 2.0
                  ↓
┌────────────────────────────────────────────────────┐
│   Python Bridge (nanobot SDK + bank_parser)       │
│   - PDF 解析（4 家银行）                            │
│   - 对账算法（4 阶段匹配）                          │
│   - Excel 生成（5 个工作表）                        │
│   - Agent 会话管理（session_key 隔离）              │
└────────────────────────────────────────────────────┘
```

**关键洞察**：Electron 只负责 UI 和进程管理，Python 负责业务逻辑和 AI 能力，两者通过 stdio JSON-RPC 解耦。

**相关页面**：
- [[2026-04-27 - finance-agent Architecture]] — 系统架构详解
- [[2026-04-28 - Electron IPC Deep Dive]] — 11 步调用链

---

### 2. Core Library 解耦设计

**原则**：一次开发，两处运行

```
bank_parser/ (Core Library)
    ↓
├─ bank-parser CLI（独立 PyPI 包）
│   parse file.pdf → Excel
│
└─ nanobot Skill（tools.py）
    @tool def reconcile(...)
    → 集成到 Agent 流水线
```

**好处**：
- Phase 1 的 CLI 代码可直接复用到 Phase 2
- Core Library 不依赖 nanobot，可独立测试
- 未来可接入其他 AI 框架（不锁定 nanobot）

**相关页面**：
- [[2026-04-27 - Financial Automation System Requirements]] — Core Library 三层架构设计

---

### 3. 契约优先并行开发（Contract-First Parallel Development）

使用 `shared/types.ts` 作为**唯一事实来源**，前后端并行开发，通过 Mock 数据解耦。

**相关页面**：
- [[2026-04-27 - Finance-Agent - Project Management Implementation Plan]] — 6 阶段 27 步骤项目管理视图
- [[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan]] — 系统架构、IPC 协议技术视图

---

### 4. JSON-RPC over stdio 通信协议

Electron 主进程与 Python 子进程通过标准输入输出流传输 JSON-RPC 2.0 消息，实现进程间通信。

**相关页面**：
- [[2026-04-28 - Electron IPC Deep Dive]] — 11 步调用链详解、`PythonProcessManager` 实现、错误处理
- [[2026-04-28 - Electron + Python Packaging]] — 打包后路径处理、体积优化

---

### 5. nanobot SDK 集成

Python 后端基于 nanobot SDK 构建 Agent，提供智能聊天和工具调用能力。

**相关页面**：
- [[2026-04-28 - nanobot Python SDK]] — 核心 API、会话隔离、Hook 系统、自定义 Tool

---

## Data Flow（数据流）

### 对账流程
用户拖拽文件 → React 调用 IPC → Electron 主进程路由 → Python 解析/匹配/生成 → 返回 Excel 路径 → UI 展示结果

### 聊天流程
用户提问 → Agent 调用工具 → 流式 token 返回 → 逐字显示

**性能目标**：
- PDF 解析：≤ 10 秒/份（50 页内）
- 对账匹配：≤ 20 秒（200 笔交易）
- 内存占用：空闲 ≤ 150MB，对账中 ≤ 300MB

---

## Technology Stack（技术栈）

| 层级 | 技术 | 说明 |
|------|------|------|
| **前端 UI** | React + TypeScript + Vite + AntD | 桌面界面 |
| **桌面框架** | Electron | 主进程 + 窗口管理 |
| **后端 AI** | Python 3.11 + nanobot SDK | 业务逻辑 + Agent |
| **PDF 解析** | PyMuPDF | 银行流水提取 |
| **Excel 生成** | openpyxl | 5 个工作表报告 |
| **模糊匹配** | rapidfuzz | 字符串相似度计算 |
| **打包工具** | electron-builder + PyInstaller | 三平台安装包 |

**依赖管理**：前端用 `package.json`，后端用 `pyproject.toml`

---

## Project Structure（项目结构）

**Monorepo 布局**：
```
finance-agent/
├── apps/
│   ├── electron/    # Electron 主进程（窗口管理 + IPC 路由）
│   ├── renderer/    # React 前端（UI 组件 + 状态管理）
│   └── python/      # Python 后端（nanobot + 业务逻辑）
├── shared/          # 共享类型（types.ts — 契约核心）
├── scripts/         # 构建脚本
└── .github/         # CI/CD
```

**关键设计**：
- `shared/types.ts` 是**唯一事实来源**，前后端都引用
- `PythonProcessManager` 管理 Python 子进程生命周期
- `bridge.py` 作为 JSON-RPC 服务器，通过 stdio 通信
- nanobot 懒加载（首次调用时初始化）

---

## Milestones（里程碑）

| 里程碑 | 时间点 | 目标 |
|--------|--------|------|
| M1：基础设施就绪 | Week 6 结束 | 通信链路打通（Hello World） |
| M2：核心功能完成 | Week 8 结束 | PDF→对账→Excel 全流程，性能达标 |
| M3：产品化完成 | Week 10 结束 | UI 完善 + 聊天功能 |
| M4：高级特性完成 | Week 12 结束 | 批量/规则/历史全部实现 |
| M5：正式发布 | Week 12+ | 三平台安装包 + 文档齐全 |

**关键检查点**：接口契约 → 通信打通 → 全流程联调 → Beta 测试 → 打包就绪

---

## Risk Register（主要风险）

| 风险 | 等级 | 缓解措施 |
|------|------|---------|
| Python 进程启动失败（路径问题） | 🔴 P0 | 开发/打包双路径测试 |
| PDF 解析准确率不达标（<95%） | 🔴 P0 | 收集 100+ 样本，OCR 备用 |
| 打包体积过大（>150MB） | 🟡 P1 | UPX 压缩，排除未用模块 |
| 跨平台兼容性问题 | 🟡 P1 | CI 矩阵构建，三平台每日 build |

---

## Further Reading（深入阅读）

### 按主题分类

**架构与设计**
- [[2026-04-27 - finance-agent Architecture]] — 三层架构总览、组件职责、质量属性
- [[2026-04-27 - Financial Automation System Requirements]] — Core Library 解耦设计原则

**实施计划（双视角）**
- **项目管理视角**：[[2026-04-27 - Finance-Agent - Project Management Implementation Plan]] — 6 阶段 S1-S6、27 步骤、里程碑、风险、团队分工
- **技术架构视角**：[[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan]] — IPC 协议细节、系统架构图、打包调试、安全性能

**执行路线图**
- [[2026-04-27 - Finance-Agent Execution Plan]] — 8 周时间线、团队角色（3.5 FTE）、关键检查点

**产品需求**
- [[2026-04-27 - Finance-Agent PRD]] — 完整 PRD（10 大功能、用户画像、20 条验收标准、4 个使用场景）

**技术参考**
- [[2026-04-28 - Electron IPC Deep Dive]] — IPC 11 步调用链、`PythonProcessManager` 实现、错误处理
- [[2026-04-28 - Electron + Python Packaging]] — PyInstaller + electron-builder 工作流、路径处理、体积优化（目标 80-120MB）
- [[2026-04-28 - nanobot Python SDK]] — `Nanobot.from_config()`、`session_key` 隔离、Hook 系统、自定义 Tool 类

---

## Open Questions（待解答问题）

- 多架构打包（macOS Apple Silicon vs Intel）流程能否完全自动化？
- Python 冷启动时间如何进一步优化？（当前 2-5s）
- 长期运行内存增长问题如何监控？
- 批量处理默认并发数设置？（建议 1-4 可配置）

---

## Quick Navigation（快速导航）

| 主题 | 页面 |
|------|------|
| 系统架构总览 | [[2026-04-27 - finance-agent Architecture]] |
| 并行开发策略 | [[2026-04-27 - Finance-Agent - Project Management Implementation Plan]] |
| IPC 协议详解 | [[2026-04-28 - Electron IPC Deep Dive]] |
| 打包与分发 | [[2026-04-28 - Electron + Python Packaging]] |
| nanobot SDK | [[2026-04-28 - nanobot Python SDK]] |
| 产品需求（PRD） | [[2026-04-27 - Finance-Agent PRD]] |
| 8 周执行路线 | [[2026-04-27 - Finance-Agent Execution Plan]] |
| Core Library 设计 | [[2026-04-27 - Financial Automation System Requirements]] |
| 技术实施方案 | [[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan]] |

---

**Last updated**：2026-04-29  
**Maintainer**：LLM Agent + 开发团队  
**Next review**：M1 里程碑完成后（Week 6 结束）
