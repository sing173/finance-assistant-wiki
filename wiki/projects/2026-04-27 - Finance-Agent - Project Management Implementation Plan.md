---
title: Finance-Agent — 项目管理实施计划
type: project
subtype: plan
created: 2026-04-27
updated: 2026-04-29
status: active
tags: [finance-agent, project-management, implementation-plan, parallel-dev]
source: raw/articles/finance-agent-项目实施计划.md
---

# finance-agent — 项目管理实施计划

**项目名称**：finance-agent（财务助手）  
**产品定位**：面向企业主的智能财务助手（银行对账是核心模块之一）

**核心策略**：前后端并行开发，以**接口契约**（TypeScript 类型定义）驱动，通过 Mock 数据解耦。

**来源**：[原始文档](raw/articles/finance-agent-项目实施计划.md)  
**日期**：2026-04-27

---

## 开发模式：契约优先（Contract-First）

```
1. 定义接口（shared/types.ts) ──┐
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

### **阶段 S1：项目初始化（Week 5 Day 1-2）**

**目标**：脚手架就绪，三方可同时开工

#### 步骤 1：创建 monorepo 结构

```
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
- [ ] Git 仓库初始化
- [ ] 三应用目录结构创建
- [ ] `shared/types.ts` 接口定义（第一版）

---

#### 步骤 2：定义接口契约（Contract First）

**核心接口**（详见 `shared/types.ts`）：
```typescript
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
  processing_time_ms: number;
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

---

#### 步骤 3：脚手架搭建（并行）

**前端任务**：
- [ ] `renderer/` 初始化 Vite + React + TypeScript
- [ ] 安装依赖：`react`, `react-dom`, `antd`, `axios`
- [ ] 配置 `vite.config.ts`（路径别名 `@shared` → `../shared`）
- [ ] 创建基础组件：`App.tsx` + `index.html`
- [ ] 启动开发服务器：`npm run dev`

**后端任务**：
- [ ] `python/` 初始化 `pyproject.toml`（依赖：`nanobot`, `pymupdf`, `openpyxl`, `rapidfuzz`）
- [ ] 创建虚拟环境，`pip install -e ".[dev]"`
- [ ] 编写 `src/bridge.py` 骨架（仅 `health` 方法）
- [ ] 编写 `src/bot.py`（`Nanobot.from_config()` 单例）
- [ ] 测试：`python src/bridge.py` 应输出就绪 JSON

**主进程任务**：
- [ ] `electron/` 初始化 `package.json`
- [ ] 创建 `src/main.ts` 基础窗口
- [ ] 创建 `src/preload.ts`（暴露 `window.electronAPI.health()`）
- [ ] 启动 Electron：`npm run dev`

**Milestone M1**（Week 5 结束）：
✅ 三进程通信链路完全打通，延迟 ≤ 100ms

---

### **阶段 S2：通信链路打通（Week 5 Day 3-5）**

**目标**：Hello World 端到端打通

#### 步骤 4：实现 Python 进程管理器
- [ ] 编写 `PythonProcessManager` 类（`spawn` Python 进程）
- [ ] 实现 `call(method, params)` 方法（写入 stdin + 等待响应）
- [ ] 实现 `pendingRequests` Map 请求匹配
- [ ] 实现 `handleStdout` 行解析（`\n` 分隔）
- [ ] 添加超时保护（10s）
- [ ] 添加 `PYTHONUNBUFFERED=1` 环境变量

#### 步骤 5：注册 IPC 处理器
- [ ] 在 `handlers.ts` 注册 `ipcMain.handle('health', ...)`
- [ ] 调用 `python.call('health', {})`
- [ ] 返回结果给渲染进程

#### 步骤 6：前端调用验证
- [ ] 在 `App.tsx` 添加按钮"测试连接"
- [ ] 点击调用 `window.electronAPI.health()`
- [ ] 显示返回结果（"后端状态：正常"）

**验收标准**：
- [ ] 点击按钮 → 1 秒内显示"后端状态：正常"
- [ ] 杀死 Python 进程 → 前端显示"后端离线"
- [ ] 重启 Python → 前端自动恢复

---

### **阶段 S3：核心功能开发（Week 6-7）**

**策略**：前后端并行，前端使用 Mock 数据，后端实现真实逻辑

#### 步骤 7：定义 Mock 服务器（前端用）
- [ ] 创建 `src/mock/mockServer.ts`
- [ ] 实现 `mockReconcile(req): Promise<ReconcileResponse>`
- [ ] 返回模拟数据（固定 156 笔交易，匹配率 91%）
- [ ] 条件：`if (window.electronAPI)` 判断是否使用真实 IPC

#### 步骤 8：后端实现 PDF 解析工具
- [ ] 移植一期 `tools/pdf_parser.py`（支持 4 家银行）
- [ ] 编写单元测试（50 份样本，准确率 ≥ 95%）
- [ ] 注册 IPC 方法 `parse_pdf`
- [ ] 返回 `ParseResponse`（符合 `shared/types.ts`）

#### 步骤 9：后端实现 Excel 生成工具
- [ ] 移植 `tools/excel_builder.py`
- [ ] 生成 5 个工作表（已匹配/未达/可疑/摘要/原始）
- [ ] 应用条件格式（绿/黄/红高亮）
- [ ] 注册 IPC 方法 `generate_excel`

#### 步骤 10：后端实现对账算法
- [ ] 移植 `tools/reconciler.py`
- [ ] 实现 4 阶段匹配（精确 → 规则 → 模糊 → 未达）
- [ ] 注册 IPC 方法 `reconcile`（完整流程）
- [ ] 性能优化：200 笔交易 ≤ 20s

#### 步骤 11：前端文件拖拽与预览
- [ ] 实现 `FileDropZone.tsx`（拖拽 PDF/Excel）
- [ ] 显示文件列表（文件名、大小、状态）
- [ ] 上传后调用 `parse_pdf`（先 Mock，后真实）
- [ ] 展示解析预览表格（前 20 行，可编辑）

#### 步骤 12：前端对账结果展示
- [ ] 实现交易表格（`ag-grid` 或 `tanstack-table`）
- [ ] 三色高亮：已匹配（绿）、未达（黄）、可疑（红）
- [ ] 实现 `ReconDashboard` 统计卡片 + 饼图
- [ ] 实现进度条（步骤：解析 → 匹配 → 导出）

#### 步骤 13：端到端联调（Week 7 结束）
**前后端协同**：
1. 前端调用真实 `window.electronAPI.reconcile()`
2. 后端执行完整流程
3. 前端展示结果
4. 性能测试（200 笔交易计时）

**验收标准**：
- [ ] 上传 PDF + 台账 Excel → 30 秒内生成 Excel 文件
- [ ] 表格正确高亮
- [ ] 仪表盘统计数据准确
- [ ] 导出按钮可下载文件

**Milestone M2**（Week 7 结束）：
✅ 核心功能完整，性能达标（200 笔 ≤ 20s，准确率 ≥ 90%）

---

### **阶段 S4：产品化打磨（Week 8-9）**

#### 步骤 14：Agent 聊天功能
**后端任务**：
- [ ] 实现 `chat` IPC 方法（非流式）
- [ ] Session 管理（`session_key` 隔离）
- [ ] 将对账结果注入 System Prompt
- [ ] 实现 `chat_stream`（流式，逐 token 发送）

**前端任务**：
- [ ] 实现 `ChatPanel.tsx` 组件（可展开/折叠）
- [ ] 消息列表（用户/AI 交替）
- [ ] 流式显示（打字机效果）
- [ ] 快捷指令按钮（"显示未达账"、"总结结果"）

**联调**：
- [ ] 对账完成后，提问"未达账有几笔" → Agent 正确回答

---

#### 步骤 15：UI/UX 完善
- [ ] 主题切换（亮色/暗色，跟随系统）
- [ ] 快捷键支持（Ctrl+R 对账，Ctrl+E 导出，Esc 取消）
- [ ] 错误提示（Toast / AntD message）
- [ ] 帮助文档（F1 唤起，Markdown 渲染）
- [ ] 设置页面（默认路径、匹配阈值、主题）
- [ ] 设置持久化（保存到 `config.json`）

---

#### 步骤 16：错误处理与恢复
**后端任务**：
- [ ] Python 异常统一转换为 JSON-RPC error
- [ ] 进程崩溃监听（`exit` 事件）
- [ ] 自动重启机制（3 秒后重试）
- [ ] 日志持久化（`userData/python.log`）

**前端任务**：
- [ ] 监听 `python-status` 事件
- [ ] Python 离线时显示"后端未就绪，请等待"
- [ ] 自动重连提示

---

#### 步骤 17：内部 Beta 测试
- [ ] 邀请 5 名内部用户（会计/财务）
- [ ] 提供测试数据（3 月真实 PDF + 台账）
- [ ] 收集反馈（SUS 问卷）
- [ ] P0 Bug 清零

**验收**：
- [ ] SUS ≥ 70
- [ ] 所有用户能在 15 分钟内完成首次对账

**Milestone M3**（Week 9 结束）：
✅ 产品化完成，UI polished，聊天功能可用

---

### **阶段 S5：高级特性（Week 10-11）**

#### 步骤 18：批量处理
**后端任务**：
- [ ] `batch_reconcile` IPC 方法
- [ ] 按月自动配对文件
- [ ] 并行处理（`asyncio.Semaphore` 控制并发数）
- [ ] 进度回调（通过 EventSource 或轮询）
- [ ] 年度汇总报告生成

**前端任务**：
- [ ] 批量模式 UI（文件夹选择）
- [ ] 整体进度条（3/12...）
- [ ] 暂停/继续按钮
- [ ] 年度汇总仪表盘

---

#### 步骤 19：规则引擎
**后端任务**：
- [ ] `rules` 存储（JSON 文件）
- [ ] `get_rules`, `set_rules` IPC 方法
- [ ] 匹配时应用规则（别名映射、正则）
- [ ] 规则测试 API

**前端任务**：
- [ ] 规则管理页面（表格：模式 → 目标）
- [ ] 添加/编辑/删除规则表单
- [ ] 规则测试输入框 + 实时反馈

---

#### 步骤 20：历史记录
**后端任务**：
- [ ] 每次对账保存任务元数据（`history/` 目录）
- [ ] 文件快照（复制 PDF/Excel 到 `history/<task_id>/`）
- [ ] `list_history`, `get_task_detail` IPC 方法
- [ ] 自动清理（12 个月前）

**前端任务**：
- [ ] 历史记录页面（时间轴卡片）
- [ ] 筛选（月份、匹配率）
- [ ] 任务详情页（下载报告、查看文件快照）

---

#### 步骤 21：第二轮 Beta 测试
- [ ] 邀请 10 名真实用户（外部会计）
- [ ] 收集 NPS 和 SUS
- [ ] 整理需求变更请求（进入 v1.1 backlog）

**验收**：
- [ ] NPS ≥ 25
- [ ] P0 Bug 清零
- [ ] 无严重可用性问题

**Milestone M4**（Week 11 结束）：
✅ 所有 Must-Have 功能完成，Beta 测试通过

---

### **阶段 S6：测试、打包、发布（Week 12）**

#### 步骤 22：测试覆盖率提升
- [ ] Python 单元测试覆盖率 ≥ 70% (`pytest --cov`)
- [ ] React 组件测试 ≥ 60% (Vitest + Testing Library)
- [ ] E2E 测试 5 个核心场景（Playwright）

#### 步骤 23：打包准备
**后端任务**：
- [ ] 编写 `python/build.spec`（PyInstaller）
- [ ] 测试打包：`pyinstaller build.spec --onefile`
- [ ] 验证打包后的 `bank-recon-backend` 可独立运行
- [ ] 优化体积（排除未用模块，目标 ≤ 40MB）

**主进程任务**：
- [ ] 配置 `electron-builder.json`
- [ ] `files` 字段包含 Python 可执行文件
- [ ] `asarUnpack` 排除 Python 文件
- [ ] 测试开发环境打包：`npm run package`

**前端任务**：
- [ ] 构建生产版本：`npm run build`
- [ ] 验证构建产物大小（≤ 10MB）

---

#### 步骤 24：跨平台打包

| 平台 | 命令 | 输出 | 测试 |
|------|------|------|------|
| **Windows** | `npm run package:win` | `Setup.exe` / `portable.exe` | Windows 10/11 VM |
| **macOS** | `npm run package:mac` | `.dmg`（Intel + ARM） | macOS 12+ (Both arch) |
| **Linux** | `npm run package:linux` | `.AppImage` / `.deb` | Ubuntu 22.04 |

**验证**：
- [ ] 安装包可正常安装
- [ ] 应用可正常启动
- [ ] 核心功能可用（端到端 smoke test）

---

#### 步骤 25：代码签名（可选但推荐）

**Windows**：
- [ ] 购买/使用 EV 代码签名证书
- [ ] 签名：`signtool sign /fd SHA256 /a BankReconSetup.exe`
- [ ] 验证：无"未知发布者"警告

**macOS**：
- [ ] Apple Developer 账号（$99/年）
- [ ] 配置 `entitlements.mac.plist`
- [ ] 自动签名（electron-builder 集成）
- [ ] Notarization（苹果公证）

---

#### 步骤 26：CI/CD 自动化

**配置 GitHub Actions**：
- [ ] 创建 `.github/workflows/build.yml`
- [ ] 矩阵构建：Windows / macOS / Linux
- [ ] 触发条件：`push tag v*`
- [ ] 自动上传 Artifact
- [ ] 自动创建 GitHub Release

**测试**：
```bash
git tag v1.0.0-alpha
git push origin v1.0.0-alpha
# 观察 Actions 自动构建三平台
```

---

#### 步骤 27：文档与发布

**文档任务**：
- [ ] 用户手册（Markdown + PDF）
  - 安装指南
  - 快速开始（5 分钟对账）
  - 功能说明（各模块）
  - 常见问题（FAQ）
  - 故障排除
- [ ] 开发者文档
- [ ] CHANGELOG.md

**发布任务**：
- [ ] 创建 GitHub Release v1.0.0
- [ ] 上传三平台安装包
- [ ] 填写 Release Notes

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
───────────────────────────────────────── 并行开始 ─────────────────────────────────────────
│                                                                                          │
│ 后端路径（Python C）                                 前端路径（前端 B）                  │
├─ T2.1 PDF 解析工具                                    ├─ T2.7 文件拖拽区                  │
├─ T2.2 PDF 测试                                        ├─ T2.8 文件预览                    │
├─ T2.3 Excel 工具                                      └─ T2.9 联调（解析）                │
├─ T2.4 对账算法
├─ T2.5 算法测试
├─ T2.6 IPC 接口扩展
└─ T2.10 联调（完整对账） ──────────────────────────────┘
  ↓
T2.11 端到端对账 + T2.12 Excel 导出 + T2.13 结果展示
  ↓
───────────────────────────────────────── 并行 ─────────────────────────────────────────
│                                                                          │
│ 聊天功能路径                            批量/规则/历史路径                  │
├─ T3.1 聊天 UI                                 ├─ T4.1 批量 UI     │
├─ T3.2 流式支持                                 ├─ T4.2 批量后端     │
└─ T3.3-9  polish + 测试 ──────────────────────────────────────────────┘
  ↓
T3.10-16  polish + Beta
  ↓
───────────────────────────────────────── 合并 ─────────────────────────────────────────
  ↓
T5.1-12 测试、打包、发布
```

---

## 相关链接

- **PRD**：[[Finance-Agent PRD]] — 产品需求
- **Architecture**：[[2026-04-27 - finance-agent Architecture]] — 技术架构
- **IPC Deep Dive**：[[2026-04-28 - Electron IPC Deep Dive]] — 通信机制
- **Packaging Guide**：[[2026-04-28 - Electron + Python Packaging]]

---

**Status**：📋 Planned（Week 5 启动）  
**Last updated**：2026-04-27  
**Next Milestone**：M1 — 基础设施就绪（Week 6 结束）
