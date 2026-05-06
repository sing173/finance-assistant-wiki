---
name: Finance-Agent — 技术架构实施方案
description: finance-agent技术实施方案：系统架构、IPC协议、组件设计、打包调试、安全性能
type: project
subtype: plan
created: 2026-04-28
updated: 2026-04-29
status: active
tags: [finance-agent, technical-architecture, implementation-plan, ipc, packaging]
source: raw/articles/finance-agent-Electron + Python 实施方案.md
---

# finance-agent — 技术架构实施方案

**项目名称**：finance-agent（财务助手）  
**产品定位**：面向企业主的智能财务助手（银行对账是核心模块之一）

**核心策略**：前后端并行开发，以**接口契约**（TypeScript 类型定义）驱动，通过 Mock 数据解耦。

> 来源：`raw/articles/finance-agent-Electron + Python 实施方案.md`

---

## 总体策略：契约优先（Contract-First）

```
1. 定义接口（shared/types.ts） ──┐
2. 后端实现 + Mock 服务器          ├─ 并行开发
3. 前端开发（使用 Mock 数据）       ├─ 互不阻塞
4. 联调集成（替换为真实 Python）    ┘
```

**优势**：
- ✅ 前后端可同时开工，无需等待对方完成
- ✅ 接口变更时，双方同时修改，减少集成摩擦
- ✅ Mock 服务器可独立测试前端逻辑

---

## 并行策略矩阵

| 阶段 | 前端任务 | 后端任务 | 集成点 |
|------|---------|---------|--------|
| **S1: 基建** | 脚手架 + preload | 脚手架 + bridge.py | 接口定义 |
| **S2: 通信打通** | IPC 调用封装 | Python 进程管理 | `health` 接口 |
| **S3: 核心功能** | UI 组件开发（Mock 数据） | 工具实现 + IPC 注册 | `parse_pdf`, `reconcile` |
| **S4: 端到端联调** | 替换 Mock 为真实 IPC | 完善工具 + 错误处理 | 完整流程 |
| **S5: 产品化** | 聊天/批量/历史 UI | 聊天/批量/历史逻辑 | 所有接口 |
| **S6: 发布** | 打包前端 | 打包 Python | 合并资源 |

---

## 六阶段实施路线图

### 阶段 S1：项目初始化（Week 5 Day 1-2）

**目标**：脚手架就绪，三方可同时开工

#### 步骤 1：创建 monorepo 结构

```bash
finance-agent/
├── apps/
│   ├── electron/           # Electron 主进程（Node.js）
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── main.ts
│   │   │   ├── preload.ts
│   │   │   └── services/
│   │   └── tsconfig.json
│   │
│   ├── renderer/           # React 前端（TypeScript）
│   │   ├── package.json
│   │   ├── vite.config.ts
│   │   ├── index.html
│   │   └── src/
│   │       ├── App.tsx
│   │       ├── components/
│   │       └── hooks/
│   │
│   └── python/             # Python 后端
│       ├── pyproject.toml
│       ├── src/
│       │   ├── __init__.py
│       │   ├── bridge.py
│       │   └── tools/
│       └── tests/
│
├── shared/                 # 共享类型定义（⭐⭐⭐关键）
│   └── types.ts           # 所有接口的 TypeScript 类型
│
├── scripts/               # 构建/打包脚本
├── .github/workflows/     # CI/CD
└── README.md
```

**产出**：
- [ ] Git 仓库初始化（含 .gitignore）
- [ ] 三应用目录结构创建
- [ ] `shared/types.ts` 接口定义（第一版）

---

#### 步骤 2：定义接口契约（Contract First）

详细接口定义见本文件源文档第2节，包括：
- 基础类型（FileInfo）
- 对账相关（ReconcileRequest/Response）
- PDF解析（ParseRequest/Response + Transaction）
- Agent聊天（ChatRequest/Response + 流式类型）
- 批量处理（BatchReconcileRequest + BatchTaskStatus）
- 规则引擎（Rule + RuleListResponse）
- 历史记录（HistoryTask + HistoryListResponse）
- JSON-RPC 2.0包装类型

**产出**：
- [ ] `shared/types.ts` 完成并评审通过
- [ ] 生成 `shared/types.d.ts`（供前端/后端同时引用）

---

#### 步骤 3：脚手架搭建（并行）

**前端任务**（Renderer）：
- [ ] `renderer/` 初始化 Vite + React + TypeScript
- [ ] 安装依赖：`react`, `react-dom`, `antd`, `axios`
- [ ] 配置 `vite.config.ts`（路径别名 `@shared` → `../shared`）
- [ ] 创建基础组件：`App.tsx` + `index.html`
- [ ] 启动开发服务器：`npm run dev`（localhost:5173）

**后端任务**（Python）：
- [ ] `python/` 初始化 `pyproject.toml`（依赖：nanobot, pymupdf, openpyxl, rapidfuzz）
- [ ] 创建虚拟环境，`pip install -e ".[dev]"`
- [ ] 编写 `src/bridge.py` 骨架（仅 `health` 方法）
- [ ] 编写 `src/bot.py`（`Nanobot.from_config()` 单例）
- [ ] 测试：`python src/bridge.py` 应输出就绪 JSON

**主进程任务**（Electron）：
- [ ] `electron/` 初始化 `package.json`（依赖：electron, electron-builder）
- [ ] 创建 `src/main.ts` 基础窗口
- [ ] 创建 `src/preload.ts`（暴露 `window.electronAPI.health()`）
- [ ] 启动 Electron：`npm run dev`（弹出空白窗口）

**产出**：
- [ ] 三应用均可独立启动
- [ ] `shared/types.ts` 已被三方引用

---

### 阶段 S2：通信链路打通（Week 5 Day 3-5）

**目标**：Hello World 端到端打通

#### 步骤 4：实现 Python 进程管理器

**后端任务**：
- [ ] 编写 `PythonProcessManager` 类（`spawn` Python 进程）
- [ ] 实现 `call(method, params)` 方法（写入 stdin + 等待响应）
- [ ] 实现 `pendingRequests` Map 请求匹配
- [ ] 实现 `handleStdout` 行解析（`\n` 分隔）
- [ ] 添加超时保护（10s）
- [ ] 添加 `PYTHONUNBUFFERED=1` 环境变量

**测试**：
```bash
echo '{"jsonrpc":"2.0","id":1,"method":"health"}' | python src/bridge.py
# 应输出：{"jsonrpc":"2.0","id":1,"result":{"status":"ok"}}
```

---

#### 步骤 5：注册 IPC 处理器

**主进程任务**：
- [ ] 在 `handlers.ts` 注册 `ipcMain.handle('health', ...)`
- [ ] 调用 `python.call('health', {})`
- [ ] 返回结果给渲染进程

**产出**：
- [ ] `ipcRenderer.invoke('health')` 能收到 `{status: 'ok'}`

---

#### 步骤 6：前端调用验证

**前端任务**：
- [ ] 在 `App.tsx` 添加按钮"测试连接"
- [ ] 点击调用 `window.electronAPI.health()`
- [ ] 显示返回结果（"后端状态：正常"）

**验收标准**：
- [ ] 点击按钮 → 1 秒内显示"后端状态：正常"
- [ ] 杀死 Python 进程 → 前端显示"后端离线"
- [ ] 重启 Python → 前端自动恢复

**Milestone M1**（Week 5 结束）：
✅ 三进程通信链路完全打通，延迟 ≤ 100ms

---

### 阶段 S3：核心功能开发（Week 6-7）

**策略**：前后端并行，前端使用 Mock 数据，后端实现真实逻辑

#### 步骤 7：定义 Mock 服务器（前端用）

**前端任务**：
- [ ] 创建 `src/mock/mockServer.ts`
- [ ] 实现 `mockReconcile(req): Promise<ReconcileResponse>`
- [ ] 返回模拟数据（固定 156 笔交易，匹配率 91%）
- [ ] 条件：`if (window.electronAPI)` 判断是否使用真实 IPC

---

#### 步骤 8：后端实现 PDF 解析工具

**后端任务**：
- [ ] 移植一期 `tools/pdf_parser.py`（支持 4 家银行）
- [ ] 编写单元测试（50 份样本，准确率 ≥ 95%）
- [ ] 注册 IPC 方法 `parse_pdf`
- [ ] 返回 `ParseResponse`（符合 `shared/types.ts`）

---

#### 步骤 9：后端实现 Excel 生成工具

**后端任务**：
- [ ] 移植 `tools/excel_builder.py`
- [ ] 生成 5 个工作表（已匹配/未达/可疑/摘要/原始）
- [ ] 应用条件格式（绿/黄/红高亮）
- [ ] 注册 IPC 方法 `generate_excel`

---

#### 步骤 10：后端实现对账算法

**后端任务**：
- [ ] 移植 `tools/reconciler.py`
- [ ] 实现 4 阶段匹配（精确 → 规则 → 模糊 → 未达）
- [ ] 注册 IPC 方法 `reconcile`（完整流程：parse → reconcile → generate_excel）
- [ ] 性能优化：200 笔交易 ≤ 20s

**验收**：10 组真实数据测试，匹配率 ≥ 90%

---

#### 步骤 11-13：前端 UI 与联调

**前端任务**：
- [ ] `FileDropZone.tsx`（拖拽 PDF/Excel）
- [ ] 文件列表 + 解析预览表格
- [ ] 交易表格（Ag-Grid / TanStack Table）+ 三色高亮
- [ ] `ReconDashboard` 统计卡片 + 饼图
- [ ] 进度条（步骤：解析 → 匹配 → 导出）

**联调（Week 7 结束）**：
- [ ] 上传 PDF + 台账 Excel → 30 秒内生成 Excel
- [ ] 表格正确高亮，仪表盘统计准确

**Milestone M2**：
✅ 核心功能完整，性能达标（200 笔 ≤ 20s，准确率 ≥ 90%）

---

### 阶段 S4：产品化打磨（Week 8-9）

#### 步骤 14：Agent 聊天功能

**后端**：
- [ ] `chat` IPC 方法 + 流式 `chat_stream`
- [ ] Session 管理（`session_key` 隔离）
- [ ] 对账结果注入 System Prompt

**前端**：
- [ ] `ChatPanel.tsx` 组件（展开/折叠）
- [ ] 流式显示（打字机效果）
- [ ] 快捷指令按钮

---

#### 步骤 15-17：UI/UX 完善、错误处理、内部 Beta

**前端**：
- [ ] 主题切换、快捷键、错误提示
- [ ] 帮助文档（F1，Markdown渲染）
- [ ] 设置页面 + 持久化

**后端**：
- [ ] Python 异常统一转换为 JSON-RPC error
- [ ] 进程崩溃监听 + 自动重启
- [ ] 日志持久化

**测试**：5名内部用户，SUS ≥ 70，P0 Bug 清零

**Milestone M3**（Week 9 结束）：
✅ 产品化完成，聊天功能可用

---

### 阶段 S5：高级特性（Week 10-11）

#### 步骤 18：批量处理
- [ ] `batch_reconcile` IPC 方法
- [ ] 并行处理（asyncio.Semaphore 控制并发）
- [ ] 进度回调 + 年度汇总报告

#### 步骤 19：规则引擎
- [ ] `get_rules`, `set_rules` IPC 方法
- [ ] 匹配时应用规则
- [ ] 规则测试 API

#### 步骤 20：历史记录
- [ ] 保存任务元数据 + 文件快照
- [ ] `list_history`, `get_task_detail` IPC 方法
- [ ] 自动清理（12个月前）

#### 步骤 21：第二轮 Beta 测试
- [ ] 10名真实用户，NPS ≥ 25
- [ ] P0 Bug 清零

**Milestone M4**（Week 11 结束）：
✅ 所有 Must-Have 功能完成，Beta 测试通过

---

### 阶段 S6：测试、打包、发布（Week 12）

#### 步骤 22：测试覆盖率提升
- [ ] Python 单元测试覆盖率 ≥ 70%
- [ ] React 组件测试 ≥ 60%
- [ ] E2E 测试 5 个核心场景（Playwright）

#### 步骤 23：打包准备
- [ ] PyInstaller 打包 Python（目标 ≤40MB）
- [ ] electron-builder 配置
- [ ] 前端生产构建（≤10MB）

#### 步骤 24：跨平台打包
- [ ] Windows（NSIS Setup.exe）
- [ ] macOS（Intel + ARM DMG）
- [ ] Linux（AppImage / DEB）

#### 步骤 25：代码签名
- [ ] Windows Authenticode
- [ ] macOS Notarization

#### 步骤 26：CI/CD 自动化
- [ ] GitHub Actions 矩阵构建
- [ ] push tag 自动构建 + 自动创建 Release

#### 步骤 27：文档与发布
- [ ] 用户手册 + 开发者文档 + CHANGELOG
- [ ] 创建 GitHub Release v1.0.0

**Milestone M5**（Week 12 结束）：
✅ 三平台安装包就绪，文档齐全，正式发布 v1.0.0

---

## 依赖关系图（Dependencies）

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
3. T2.7 → T2.13 → T3.1 → T3.6（UI渐进）

---

## 风险登记册

| 风险 | 阶段 | 影响 | 应对措施 |
|------|------|------|---------|
| 前后端接口理解不一致 | S2-S3 | 高 | 1. 接口评审会；2. 提供Mock服务器；3. 集成测试用例 |
| Python进程通信不稳定 | S2 | 高 | 1. 超时重试；2. 心跳检测；3. 自动重启 |
| PDF解析准确率不达标 | S3 | 高 | 1. 人工校正界面；2. 持续优化解析器；3. OCR备用方案 |
| 打包体积超标 | S5 | 中 | 1. UPX压缩；2. 排除未用模块；3. asar压缩 |
| 跨平台兼容性问题 | S5 | 中 | 1. CI矩阵构建；2. 三平台每日build；3. VM测试 |

---

## 关联文档

- **PRD**: [[2026-04-27 - Finance-Agent PRD.md]]
- **Execution Plan**: [[2026-04-27 - Finance-Agent Execution Plan.md]]
- **Architecture**: [[2026-04-27 - finance-agent Architecture.md]]
- **Financial Automation Requirements**: [[2026-04-27 - Financial Automation System Requirements.md]]

---

**状态**：📋 Planned（Week 5 启动）  
**下一步**：立即启动 **S1 步骤 1-3**（创建仓库、定义接口、搭建脚手架）
