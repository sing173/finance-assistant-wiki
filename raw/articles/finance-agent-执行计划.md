---
name: 银行对账系统二期 - 执行计划
description: 银行对账系统二期（Electron + Python）详细执行计划：8周开发路线图、每周任务分解、里程碑、风险与依赖
type: project
tags:
  - bank-recon
  - execution-plan
  - roadmap
  - electron
  - python
date: 2026-04-28
---

finance-agent - 执行计划

**版本**: 1.0  
**日期**: 2026-04-28  
**总周期**: 8 周（W5-W12，一期 W1-W4 已完成）  
**目标**：交付可打包分发的 Electron 桌面应用，支持银行 PDF 解析、智能对账、Excel 导出、Agent 聊天

---

## 📋 执行计划概览

### 阶段划分

| 阶段 | 周次 | 核心目标 | 交付物 |
|------|------|---------|--------|
| **Phase 1: 基础设施** | Week 5-6 | 脚手架 + 进程通信打通 | Electron 项目 + Python 后端可启动 |
| **Phase 2: 核心功能** | Week 7-8 | 对账流程完整实现 | PDF 解析 → 匹配 → Excel 导出全流程 |
| **Phase 3: 产品化** | Week 9-10 | UI 打磨 + 聊天功能 | 完整 UI + Agent 聊天窗口 |
| **Phase 4: 高级特性** | Week 11-12 | 批量 + 规则引擎 + 历史 | 批量处理、规则管理、历史记录 |
| **Phase 5: 测试发布** | Week 12+ | 测试 + 打包 + 发布 | 安装包、文档、发布 |

**并行策略**：前端（Renderer）与后端（Python）可并行开发，通过接口契约（JSON-RPC）联调。

---

## 🎯 团队角色与分工（建议）

| 角色 | 人数 | 职责 | 技能要求 |
|------|------|------|---------|
| **全栈工程师 A** | 1 | Electron 主进程 + IPC 通信 + 打包 | Node.js, Electron, Python 基础 |
| **前端工程师 B** | 1 | React UI 组件 + TypeScript | React 18+, TypeScript, AntD/MUI |
| **Python 工程师 C** | 1 | nanobot SDK 集成 + 对账算法 | Python, asyncio, nanobot, PDF 解析 |
| **测试/运维 D** | 0.5 | 跨平台测试 + 打包 + CI/CD | Windows/macOS/Linux, GitHub Actions |

**总人力**：3.5 FTE × 8 周 = 28 人周  
（若人员少，可合并角色，周期延长至 10-12 周）

---

## 📅 详细周度计划

---

### **Week 5-6：Phase 1 - 基础设施搭建**

**目标**：跑通"Hello World"，点击按钮 → Python 返回"Hello"

#### Week 5 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T1.1 初始化项目仓库** | 全栈 A | Git 仓库 + 目录结构 | `electron/`, `renderer/`, `python/` 目录就绪 |
| **T1.2 Electron 脚手架** | 全栈 A | `electron/` 项目可运行 | `npm run dev` 弹出空白窗口 |
| **T1.3 React 前端脚手架** | 前端 B | `renderer/` Vite + React | `npm run dev` 启动开发服务器 |
| **T1.4 Python 虚拟环境** | Python C | `python/` 项目结构 | `pip install -e ".[dev]"` 成功 |
| **T1.5 实现 bridge.py 骨架** | Python C | JSON-RPC 服务器框架 | 输入 `{"method":"health"}` 返回 `{"status":"ok"}` |
| **T1.6 实现 PythonProcessManager** | 全栈 A | 进程启动 + stdin/stdout 管道 | Electron 主进程能启动 Python 子进程 |
| **T1.7 preload.ts 安全桥接** | 全栈 A | `window.electronAPI` 暴露 | 渲染进程可调用 `electronAPI.health()` |
| **T1.8 端到端联调** | 全员 | 点击按钮 → Python 返回 "pong" | 渲染进程按钮点击，控制台打印 Python 响应 |

**关键接口定义**（Week 5 开始前必须确定）：

```typescript
// shared/types.ts（独立包，三方引用）
export interface ReconcileRequest {
  pdf_path: string;
  ledger_path: string;
  output_path?: string;
}

export interface ReconcileResponse {
  success: boolean;
  matched_count: number;
  unreconciled_bank: number;
  unreconciled_ledger: number;
  excel_path: string;
}

export interface ChatRequest {
  message: string;
  session_key?: string;
}

export interface ChatResponse {
  content: string;
  tools_used?: string[];
}
```

**风险**：
- ⚠️ Python 路径问题（开发 vs 打包）→ 解决方案：Week 5 结束前确定路径策略
- ⚠️ stdio 通信死锁 → 解决方案：确保每次请求都有响应，设置超时

---

#### Week 6 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T1.9 错误处理机制** | 全栈 A | Python 崩溃自动重启 + 错误提示 | 杀死 Python 进程，应用显示"后端离线"并自动重启 |
| **T1.10 日志系统** | 全栈 A | 结构化日志（文件 + 控制台） | 日志文件在 `userData` 目录，包含时间戳、级别 |
| **T1.11 超时与重试** | 全栈 A | 请求超时 10s + 重试 3 次 | 模拟 Python 卡死，Electron 端 10s 后报错 |
| **T1.12 配置文件管理** | Python C | nanobot 配置嵌入 + 动态路径 | 打包后 Python 能找到 `config/default.json` |
| **T1.13 单元测试** | Python C | bridge.py 测试覆盖率 ≥ 60% | `pytest tests/bridge_test.py` 通过 |
| **T1.14 集成测试（Hello World）** | 全员 | E2E 测试脚本 | 自动化脚本完成：启动 → 调用 health → 调用 reconcile（mock） |
| **T1.15 文档：开发环境搭建** | 全员 | README.md（三角色） | 新工程师按文档 30 分钟内跑通环境 |

**Milestone 1**（Week 6 结束）：
- ✅ Electron 主进程能稳定启动 Python 子进程
- ✅ 渲染进程能通过 `window.electronAPI` 调用 Python 方法
- ✅ 端到端延迟 ≤ 50ms（Python 已常驻）
- ✅ 错误自动恢复（Python 崩溃 3 秒内重启）

---

### **Week 7-8：Phase 2 - 核心功能开发**

**目标**：实现一期功能的 Electron 集成（PDF 解析 → 对账 → Excel 导出）

#### Week 7 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T2.1 PDF 解析工具移植** | Python C | `tools/pdf_parser.py` 完成 | 支持中行/招行/工行/建行 4 家银行 |
| **T2.2 PDF 解析单元测试** | Python C | 50 份样本，准确率 ≥ 95% | `pytest --cov` 覆盖率 ≥ 80% |
| **T2.3 Excel 生成工具移植** | Python C | `tools/excel_builder.py` | 生成 5 个工作表，条件格式正确 |
| **T2.4 对账算法核心** | Python C | `tools/reconciler.py` | 4 阶段匹配（精确→规则→模糊→未达） |
| **T2.5 对账算法测试** | Python C | 10 组真实数据，匹配率 ≥ 90% | 人工复核可疑匹配 ≤ 5% |
| **T2.6 IPC 接口扩展** | 全栈 A | `parse_pdf`, `generate_excel` 方法 | 主进程新增 2 个 IPC handler |
| **T2.7 前端文件拖拽区** | 前端 B | `FileDropZone.tsx` 组件 | 支持拖拽 PDF/Excel，显示文件列表 |
| **T2.8 前端文件预览** | 前端 B | PDF 前 20 行预览表格 | 上传后立即显示解析结果（可编辑） |

**联调任务**：
- **T2.9 端到端流程 1**：拖拽 PDF → 调用 `parse_pdf` → 显示交易列表
- **T2.10 端到端流程 2**：上传台账 Excel → 调用 `generate_excel`（仅测试）→ 下载文件

**风险**：
- ⚠️ 银行 PDF 格式变更 → 对策：每周自动检测样本，告警
- ⚠️ 对账算法误匹配 → 对策：规则引擎可配置，人工覆盖

---

#### Week 8 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T2.11 端到端完整对账** | 全员 | `reconcile` 流程打通 | 上传 PDF + 台账 → 30 秒内生成 Excel |
| **T2.12 Excel 导出功能** | 前端 B | 导出按钮 + 文件保存对话框 | 点击导出，保存对话框，文件正确下载 |
| **T2.13 对账结果展示** | 前端 B | 交易表格（Ag-Grid / TanStack） | 已匹配/未达/可疑 三色高亮 |
| **T2.14 仪表盘组件** | 前端 B | 统计卡片 + 饼图 | 显示匹配率、笔数、未达数 |
| **T2.15 进度指示器** | 前端 B | 步骤进度条（解析→匹配→导出） | 对账中显示实时步骤和百分比 |
| **T2.16 性能优化** | 全栈 A | 200 笔对账 ≤ 20 秒 | 使用 Chrome DevTools Profiler |
| **T2.17 用户测试（内部）** | 测试 D | 5 次真实数据测试 | 所有测试用例通过率 ≥ 95% |

**Milestone 2**（Week 8 结束）：
- ✅ 核心功能完整：上传 PDF + 台账 → 对账 → 导出 Excel
- ✅ 性能达标：200 笔交易对账 ≤ 20 秒
- ✅ 准确率达标：PDF 解析 ≥ 95%，匹配 ≥ 90%
- ✅ 可用性：内部测试 5 次，无阻塞 Bug

---

### **Week 9-10：Phase 3 - 产品化与聊天功能**

**目标**： polished UI + Agent 聊天窗口

#### Week 9 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T3.1 聊天窗口 UI** | 前端 B | `ChatPanel.tsx` 组件 | 可展开/折叠，消息列表，输入框 |
| **T3.2 流式响应支持** | 全栈 A | `chat_stream` IPC + Python 流式 | Agent 回复逐字显示（打字机效果） |
| **T3.3 Session 管理** | Python C | `session_key` 隔离 + 历史持久化 | 不同会话历史不混淆 |
| **T3.4 聊天上下文注入** | Python C | 对账结果注入 System Prompt | Agent 能回答"未达账有几笔" |
| **T3.5 聊天快捷指令** | 前端 B | 预设问题按钮（"显示未达账"） | 点击按钮自动发送问题 |
| **T3.6 主题切换** | 前端 B | 亮色/暗色模式 | 跟随系统或手动切换 |
| **T3.7 错误边界处理** | 前端 B | Error Boundary + 友好提示 | Python 崩溃时显示"后端离线，正在重连" |
| **T3.8 状态栏设计** | 前端 B | 底部状态栏（后端状态/版本） | 显示 Python 连接状态（绿/黄/红） |

**联调任务**：
- **T3.9 聊天功能端到端**：对账完成后，提问"列出所有未达账" → Agent 返回正确列表

**风险**：
- ⚠️ 聊天上下文长度超限 → 对策：Summarize 历史，只注入最近 10 条 + 对账摘要
- ⚠️ 流式响应不同步 → 对策：确保 `PYTHONUNBUFFERED=1`，逐 token 发送

---

#### Week 10 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T3.10 快捷键支持** | 前端 B | Ctrl+R 对账，Ctrl+E 导出等 | 所有快捷键不冲突，有提示 |
| **T3.11 帮助文档集成** | 前端 B | F1 弹出帮助面板（Markdown 渲染） | 常见问题、使用教程 |
| **T3.12 用户设置页面** | 前端 B | 设置对话框（主题/路径/阈值） | 设置保存到 `config.json` |
| **T3.13 设置持久化** | Python C | 用户配置读写 API | 重启应用设置保留 |
| **T3.14 多语言准备** | 全员 | i18n 目录结构（中/英） | 界面文本从代码提取到 JSON |
| **T3.15 无障碍访问** | 前端 B | ARIA 标签 + 键盘导航 | 屏幕阅读器可读 |
| **T3.16 第一轮 Beta 测试** | 测试 D | 5 名内部用户试用 | 收集反馈，P0 Bug 清零 |

**Milestone 3**（Week 10 结束）：
- ✅ UI 达到产品级（无明显 UI Bug）
- ✅ 聊天功能完整（流式 + 上下文 + 历史）
- ✅ 内部 Beta 测试通过（5 用户 SUS ≥ 70）

---

### **Week 11-12：Phase 4 - 高级特性**

**目标**：批量处理、规则引擎、历史记录

#### Week 11 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T4.1 批量处理 UI** | 前端 B | 文件夹选择 + 进度仪表盘 | 显示"3/12 完成"，可暂停 |
| **T4.2 批量处理后端** | Python C | `batch_reconcile()` 方法 | 并行处理（可配置并发数 1-4） |
| **T4.3 批量断点续传** | Python C | 检查点机制（记录已完成月） | 中断后可从第 N 月继续 |
| **T4.4 批量汇总报告** | Python C | 年度汇总 Excel（多 sheet） | 包含月度趋势图表 |
| **T4.5 规则引擎 UI** | 前端 B | 规则管理页面（表格 + 编辑弹窗） | 添加/编辑/删除/导入/导出 |
| **T4.6 规则引擎后端** | Python C | 规则存储 + 匹配时应用 | 规则持久化到 JSON |
| **T4.7 规则测试工具** | 前端 B | 规则测试输入框（"测试: 支付宝"） | 实时显示是否命中 |
| **T4.8 历史记录页面** | 前端 B | 任务列表（卡片式） + 筛选 | 按月份、匹配率筛选 |

**联调任务**：
- **T4.9 批量处理端到端**：12 个月数据 → 批量处理 → 查看汇总报告

**风险**：
- ⚠️ 批量处理内存泄漏 → 对策：每处理完一个月释放资源，监控内存
- ⚠️ 规则冲突 → 对策：规则优先级（从上到下），提供规则测试

---

#### Week 12 任务清单

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T4.10 历史记录详情** | 前端 B | 任务详情页（文件快照 + 报告下载） | 可重新下载历史 Excel |
| **T4.11 历史清理策略** | Python C | 自动清理 12 个月前数据 | 配置文件可调整保留期 |
| **T4.12 数据迁移工具** | Python C | 从 v1.0 迁移到 v1.1 的脚本 | 历史数据兼容 |
| **T4.13 性能压测** | 测试 D | 100 次对账，平均耗时、内存 | P95 ≤ 25 秒，内存稳定 |
| **T4.14 安全性审计** | 全栈 A | 文件路径遍历检查 + 注入检查 | 无高危漏洞 |
| **T4.15 文档完善** | 全员 | 用户手册 + 常见问题 + 故障排除 | 文档在线（内置 Help） |
| **T4.16 第二轮 Beta 测试** | 测试 D | 10 名真实用户（会计） | NPS ≥ 25，SUS ≥ 75 |

**Milestone 4**（Week 12 结束）：
- ✅ 所有 Must-Have 功能完成（FR-1 ~ FR-10）
- ✅ 性能达标：200 笔 ≤ 20s，内存 ≤ 300MB
- ✅ Beta 测试通过：10 用户 NPS ≥ 25

---

### **Week 12+：Phase 5 - 测试、打包、发布**

#### Week 12 后期任务（并行）

| 任务 | 负责人 | 交付物 | 验收标准 |
|------|--------|--------|---------|
| **T5.1 单元测试覆盖率** | Python C | 覆盖率 ≥ 70% | `pytest --cov=nanobot --cov-report=html` |
| **T5.2 E2E 测试自动化** | 测试 D | Playwright 脚本（5 个核心场景） | 一键运行，全部通过 |
| **T5.3 打包脚本验证** | 全栈 A | `scripts/package-all.sh` 可运行 | 在干净环境测试打包 |
| **T5.4 Windows 打包** | 全栈 A | `BankRecon Setup 1.0.0.exe` | 在 Windows 10/11 虚拟机测试 |
| **T5.5 macOS 打包** | 全栈 A | `BankRecon-1.0.0.dmg` (Intel + ARM) | 在 macOS 12+ 测试 |
| **T5.6 Linux 打包** | 全栈 A | `BankRecon-1.0.0.AppImage` | 在 Ubuntu 22.04 测试 |
| **T5.7 代码签名** | 全栈 A | Windows 签名 + macOS Notarization | 无安全警告 |
| **T5.8 CI/CD 配置** | 全栈 A | GitHub Actions 矩阵构建 | push tag 自动构建三平台 |
| **T5.9 发布页面准备** | 全员 | GitHub Release 说明 +  changelog | 包含下载链接、安装说明、已知问题 |
| **T5.10 官网/下载页** | 前端 B | 简单官网（或 GitHub Pages） | 提供下载、文档链接 |
| **T5.11 用户手册定稿** | 全员 | PDF + Markdown 版本 | 涵盖所有功能，截图清晰 |
| **T5.12 上线发布** | 全员 | 正式版 v1.0.0 发布 | 三平台安装包可用 |

---

## 🎯 里程碑（Milestones）

| 里程碑 | 时间 | 验收标准 | 产出物 |
|--------|------|---------|--------|
| **M1：基础设施就绪** | Week 6 结束 | 渲染进程可调用 Python，返回"Hello" | 可运行的最小 PoC |
| **M2：核心功能完成** | Week 8 结束 | PDF → 对账 → Excel 全流程 | E2E 测试通过，性能达标 |
| **M3：产品化完成** | Week 10 结束 | UI  polished，聊天功能可用 | Beta 测试 SUS ≥ 70 |
| **M4：高级特性完成** | Week 12 结束 | 批量/规则/历史全部实现 | 10 用户 Beta，NPS ≥ 25 |
| **M5：正式发布** | Week 12+ | 三平台安装包，代码签名，文档齐全 | v1.0.0 发布到 GitHub Releases |

---

## 🔄 开发流程（Daily/Weekly）

### 每日站会（15 分钟）
- 昨天完成什么？
- 今天计划什么？
- 遇到什么阻塞？

### 每周迭代
- **周一**： Sprint 计划会（分配任务）
- **周二-周四**：开发日
- **周五**：
  - 下午 3 点：Demo 会（演示本周成果）
  - 下午 4 点：Retrospective（复盘）
  - 下午 5 点：下周计划调整

### 代码管理
```bash
# 分支策略
main          # 稳定版（仅允许 hotfix）
release/v1.0  # 发布分支（Week 12 创建）
develop       # 开发主线（日常开发）
feature/xxx   # 功能分支（从 develop 切，合并回 develop）
bugfix/xxx    # Bug 修复（从 develop 切）

# 提交规范（Conventional Commits）
feat: 新功能
fix: Bug 修复
docs: 文档
refactor: 重构
test: 测试
chore: 构建/工具
```

---

## 📋 依赖关系图（Dependencies）

```
T1.1 初始化仓库
  ↓
T1.2 Electron 脚手架 + T1.3 React 脚手架
  ↓
T1.4 Python 虚拟环境
  ↓
T1.5 bridge.py 骨架 + T1.6 PythonProcessManager
  ↓
T1.7 preload.ts 桥接 + T1.8 端到端联调（Hello World）
  ↓
T1.9 错误处理 + T1.10 日志（加固）
  ↓
───────────────────────────────────────── 并行开始 ─────────────────────────────────────────
│                                                                                          │
│ 后端路径（Python C）                                 前端路径（前端 B）                  │
│                                                                                          │
├─ T2.1 PDF 解析工具                                    ├─ T2.7 文件拖拽区                  │
├─ T2.2 PDF 测试                                        ├─ T2.8 文件预览                    │
├─ T2.3 Excel 工具                                      └─ T2.9 联调（解析）                │
├─ T2.4 对账算法                                                                    │
├─ T2.5 算法测试                                                                     │
├─ T2.6 IPC 接口扩展                                                                 │
└─ T2.10 联调（完整对账） ──────────────────────────────┘
  ↓
T2.11 端到端对账 + T2.12 Excel 导出 + T2.13 结果展示 + T2.14 仪表盘
  ↓
T2.15 进度指示 + T2.16 性能优化 + T2.17 内部测试
  ↓
───────────────────────────────────────── 并行 ─────────────────────────────────────────
│                                                                          │
│ 聊天功能路径（全栈 A + Python C）                      批量/规则/历史路径        │
├─ T3.1 聊天 UI                                                          ├─ T4.1 批量 UI     │
├─ T3.2 流式支持                                                          ├─ T4.2 批量后端     │
├─ T3.3 Session 管理                                                      ├─ T4.3 断点续传     │
├─ T3.4 上下文注入                                                        ├─ T4.4 汇总报告     │
├─ T3.5 快捷指令                                                          ├─ T4.5 规则 UI      │
└─ T3.6-9  polish + 测试 ──────────────────────────────────────────────┘
  ↓
T3.10-16  polish + Beta
  ↓
───────────────────────────────────────── 合并 ─────────────────────────────────────────
  ↓
T5.1-12 测试、打包、发布
```

**关键路径**（Critical Path）：
1. T1.1 → T1.2/1.3 → T1.5/1.6 → T1.8（基础设施）
2. T2.1 → T2.4 → T2.10 → T2.11（核心算法）
3. T2.7 → T2.13 → T3.1 → T3.6（UI 渐进）

---

## ⚠️ 风险登记册（Risk Register）

| 风险 | 概率 | 影响 | 等级 | 缓解措施 | 负责人 |
|------|------|------|------|---------|--------|
| Python 进程启动失败（路径问题） | 中 | 高 | 🔴 P0 | 1. Week 5 前确定路径策略；2. 开发/打包双路径测试；3. 错误友好提示 | 全栈 A |
| PDF 解析准确率不达标（<95%） | 中 | 高 | 🔴 P0 | 1. 收集 100+ 样本；2. 多策略 fallback（OCR）；3. 人工校正界面 | Python C |
| 对账算法误匹配率过高（>10%） | 中 | 中 | 🟡 P1 | 1. 规则引擎可配置；2. 可疑标记人工复核；3. 持续优化相似度阈值 | Python C |
| 打包体积过大（>150MB） | 高 | 中 | 🟡 P1 | 1. UPX 压缩；2. 排除未用模块；3. asar 压缩前端 | 全栈 A |
| 杀毒软件误报 | 中 | 中 | 🟡 P1 | 1. 关闭 UPX；2. 代码签名；3. 提交误报 | 全栈 A |
| 跨平台兼容性问题 | 中 | 中 | 🟡 P1 | 1. CI 矩阵构建；2. 三平台每日 build；3. VM 测试 | 测试 D |
| 需求蔓延（范围蔓延） | 高 | 低 | 🟢 P2 | 1. 严格遵循 PRD；2. 新需求进入 v1.1 backlog；3. 变更控制委员会 | 全员 |
| 人员生病/离职 | 低 | 高 | 🔴 P0 | 1. 文档齐全；2. 代码 review（知识共享）；3. 交叉培训 | 项目经理 |
| nanobot 框架升级导致 API 变化 | 低 | 中 | 🟡 P1 | 1. 锁定版本（requirements.txt）；2. 每周检查更新 | Python C |
| 银行 PDF 格式频繁变更 | 高 | 中 | 🟡 P1 | 1. 每周自动检测样本；2. 告警机制；3. 快速响应流程 | Python C |

---

## 📊 进度跟踪与度量

### 每周度量指标

| 指标 | 目标 | 测量方法 |
|------|------|---------|
| **任务完成率** | ≥ 90% | 每周五统计 Jira/GitHub Issues 完成数 |
| **代码覆盖率** | ≥ 70% | `pytest --cov` |
| **构建成功率** | 100% | CI 绿色通过率 |
| **Bug 数量（Open）** | ≤ 10 | GitHub Issues 开放数 |
| **P0 Bug 修复时间** | ≤ 1 天 | 从创建到关闭的时间 |

### 里程碑验收标准

| 里程碑 | 功能完成度 | 测试通过率 | 性能指标 | 文档 |
|--------|-----------|-----------|---------|------|
| M1 基础设施 | 100% | 100% | 延迟 ≤ 50ms | README 完整 |
| M2 核心功能 | 100% | ≥ 95% | 200 笔 ≤ 20s | API 文档 |
| M3 产品化 | 100% | ≥ 90% | 内存 ≤ 300MB | 用户手册 |
| M4 高级特性 | 100% | ≥ 90% | 批量 12 月 ≤ 5min | 完整文档 |
| M5 发布 | 100% | 100% | 体积 ≤ 150MB | Changelog |

---

## 🛠️ 工具与基础设施

### 开发工具
- **IDE**: VS Code（推荐） + 插件（Python, ESLint, Prettier）
- **版本控制**: Git + GitHub（私有仓库）
- **项目管理**: GitHub Projects / Jira / Notion
- **沟通**: Slack / Discord（每日站会）
- **文档**: Obsidian（技术设计） + Markdown（用户手册）

### 测试工具
- **单元测试**: pytest（Python），Vitest（React）
- **E2E 测试**: Playwright（模拟用户操作）
- **性能测试**: 自定义脚本（生成 200 笔交易测试数据）
- **跨平台测试**: GitHub Actions + 自建 VM（Windows/macOS/Linux）

### 构建与发布
- **Python 打包**: PyInstaller
- **Electron 打包**: electron-builder
- **CI/CD**: GitHub Actions（矩阵构建）
- **代码签名**: Windows Authenticode / macOS Notarization
- **分发**: GitHub Releases（自动更新检查）

---

## 📝 沟通计划

| 会议 | 频率 | 参与者 | 议程 |
|------|------|--------|------|
| Sprint 计划会 | 每周一 10:00 | 全员 | 分配本周任务，确认优先级 |
| 每日站会 | 工作日 9:30 | 全员 | 15 分钟，同步进度/阻塞 |
| Demo 会 | 每周五 15:00 | 全员 + 利益相关者 | 演示本周成果，收集反馈 |
| Retrospective | 每周五 16:00 | 开发团队 | 复盘：什么做得好/可改进 |
| 技术评审 | 每 2 周一次 | 技术负责人 | 架构决策、代码 review |

---

## 🎯 成功标准（Success Criteria）

### 交付物清单
- [ ] **代码**：Electron 前端 + Python 后端，GitHub 仓库可访问
- [ ] **测试**：单元测试覆盖率 ≥ 70%，E2E 测试 5 个核心场景
- [ ] **文档**：用户手册、常见问题、故障排除、API 文档
- [ ] **安装包**：Windows (.exe)、macOS (.dmg)、Linux (.AppImage)
- [ ] **发布**：GitHub Release v1.0.0，包含 changelog、安装说明

### 质量 gates
- **Gate 1**（Week 6）：基础设施 PoC 通过（可点击 → Python 返回）
- **Gate 2**（Week 8）：核心功能 E2E 通过（PDF → Excel 生成）
- **Gate 3**（Week 10）：Beta 测试 SUS ≥ 70，无 P0 Bug
- **Gate 4**（Week 12）：三平台打包成功，体积 ≤ 150MB
- **Gate 5**（Release）：代码签名完成，文档齐全，发布就绪

---

## 📌 下一步行动（Next Actions）

### 立即启动（Week 5 Day 1）
1. [ ] 创建 Git 仓库（GitHub 私有）
2. [ ] 初始化 `electron/`, `renderer/`, `python/` 目录
3. [ ] 编写 `shared/types.ts` 接口定义
4. [ ] 搭建 Electron 基础脚手架（`electron-vite`）
5. [ ] 搭建 React + Vite + TypeScript 脚手架
6. [ ] 创建 Python `pyproject.toml`，安装 nanobot 依赖
7. [ ] 编写 `bridge.py` 骨架（health 方法）
8. [ ] 编写 `PythonProcessManager` 基础版本

### 本周目标（Week 5 结束）
- [ ] 点击 Electron 窗口按钮 → Python 返回 `{"status":"ok"}`
- [ ] 基础错误处理（Python 崩溃提示）
- [ ] 日志输出到文件
- [ ] 完成开发环境搭建文档

---

## 🔗 相关文档

- 技术实施方案：`architecture/银行对账系统-二期 Electron + Python 实施方案.md`
- 产品需求说明书：`architecture/银行对账系统二期-需求说明书.md`
- 打包流程详解：`daily/2026-04-28 Electron + Python 混合应用打包流程详解.md`
- IPC 交互详解：`daily/2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解.md`
- nanobot SDK 指南：`daily/2026-04-28 学习 nanobot Python SDK 完整使用指南.md`

---

**文档状态**：待评审  
**下次评审**：2026-04-30（Week 5 开始前）  
**负责人**：待分配
