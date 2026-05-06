---
name: finance-agent - 项目实施计划
description: finance-agent：从零到上线，分 5 个阶段 16 个步骤，强调前后端并行与接口契约驱动开发
type: project
tags:
  - bank-recon
  - execution-plan
  - project-management
  - parallel-development
date: 2026-04-28
---

# finance-agent - 项目实施计划

**核心策略**：前后端并行开发，以 **接口契约**（TypeScript 类型定义）驱动，通过 Mock 数据解耦。

---

## 📋 总体策略

### 开发模式：契约优先（Contract-First）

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

### 并行策略矩阵

| 阶段 | 前端任务 | 后端任务 | 集成点 |
|------|---------|---------|--------|
| **S1: 基建** | 脚手架 + preload | 脚手架 + bridge.py | 接口定义 |
| **S2: 通信打通** | IPC 调用封装 | Python 进程管理 | `health` 接口 |
| **S3: 核心功能** | UI 组件开发（Mock 数据） | 工具实现 + IPC 注册 | `parse_pdf`, `reconcile` |
| **S4: 端到端联调** | 替换 Mock 为真实 IPC | 完善工具 + 错误处理 | 完整流程 |
| **S5: 产品化** | 聊天/批量/历史 UI | 聊天/批量/历史逻辑 | 所有接口 |
| **S6: 发布** | 打包前端 | 打包 Python | 合并资源 |

---

## 🗺️ 六阶段实施路线图

---

### **阶段 S1：项目初始化（Week 5 Day 1-2）**

**目标**：脚手架就绪，三方可同时开工

#### 步骤 1：创建 monorepo 结构

```bash
bank-recon/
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
│   ├── build-py.sh
│   ├── build-electron.sh
│   └── package-all.sh
│
├── .github/workflows/     # CI/CD
└── README.md
```

**产出**：
- [ ] Git 仓库初始化（含 .gitignore）
- [ ] 三应用目录结构创建
- [ ] `shared/types.ts` 接口定义（第一版）

---

#### 步骤 2：定义接口契约（Contract First）

```typescript
// shared/types.ts

// ============ 基础类型 ============
export interface FileInfo {
  path: string;
  name: string;
  size: number;
  type: 'pdf' | 'excel';
}

// ============ 对账相关 ============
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
  suspicious_count: number;
  excel_path: string;
  processing_time_ms: number;
}

// ============ PDF 解析 ============
export interface ParseRequest {
  filepath: string;
  preview_rows?: number;  // 预览行数，默认 20
}

export interface Transaction {
  date: string;           // "2025-03-15"
  amount: number;         // 正数=存入，负数=支出
  counterparty: string;
  description: string;
  reference_number?: string;
  balance?: number;
}

export interface ParseResponse {
  success: boolean;
  transactions: Transaction[];
  total_rows: number;
  bank_type?: string;     // 识别出的银行类型
}

// ============ Agent 聊天 ============
export interface ChatRequest {
  message: string;
  session_key?: string;
  context?: {
    // 可选：注入对账上下文
    reconciled_data?: ReconcileResponse;
  };
}

export interface ChatResponse {
  content: string;
  tools_used?: string[];
  session_key: string;
}

// ============ 流式聊天 ============
export interface ChatStreamStart {
  type: 'start';
  session_key: string;
}

export interface ChatStreamToken {
  type: 'token';
  content: string;
}

export interface ChatStreamDone {
  type: 'done';
  full_content: string;
}

export type ChatStreamEvent = ChatStreamStart | ChatStreamToken | ChatStreamDone;

// ============ 批量处理 ============
export interface BatchReconcileRequest {
  pdf_dir: string;
  ledger_dir: string;
  output_dir: string;
  concurrency?: number;   // 并发数，默认 2
}

export interface BatchTaskStatus {
  task_id: string;
  total: number;
  completed: number;
  failed: number;
  current_file?: string;
  status: 'pending' | 'running' | 'completed' | 'failed';
}

// ============ 规则引擎 ============
export interface Rule {
  id: string;
  pattern: string;        // 匹配模式（正则或精确）
  target: string;         // 目标值
  type: 'exact' | 'regex' | 'fuzzy';
  enabled: boolean;
}

export interface RuleListResponse {
  rules: Rule[];
}

// ============ 历史记录 ============
export interface HistoryTask {
  task_id: string;
  timestamp: string;
  pdf_files: string[];
  ledger_file: string;
  result: ReconcileResponse;
  duration_ms: number;
}

export interface HistoryListResponse {
  tasks: HistoryTask[];
}

// ============ 错误统一格式 ============
export interface ErrorResponse {
  code: number;
  message: string;
  data?: Record<string, any>;
}

// JSON-RPC 2.0 包装
export interface JSONRPCRequest<T = any> {
  jsonrpc: '2.0';
  id: number | string;
  method: string;
  params: T;
}

export interface JSONRPCResponse<T = any> {
  jsonrpc: '2.0';
  id: number | string;
  result?: T;
  error?: ErrorResponse;
}
```

**产出**：
- [ ] `shared/types.ts` 完成并评审通过
- [ ] 生成 `shared/types.d.ts`（供前端/后端同时引用）

---

#### 步骤 3：脚手架搭建（并行）

**前端任务**（Renderer）：
- [ ] `renderer/` 初始化 Vite + React + TypeScript
- [ ] 安装依赖：`react`, `react-dom`, `antd`（UI 库）, `axios`（可选）
- [ ] 配置 `vite.config.ts`（路径别名 `@shared` → `../shared`）
- [ ] 创建基础组件：`App.tsx` + `index.html`
- [ ] 启动开发服务器：`npm run dev`（应能访问 localhost:5173）

**后端任务**（Python）：
- [ ] `python/` 初始化 `pyproject.toml`（依赖：`nanobot`, `pymupdf`, `openpyxl`, `rapidfuzz`）
- [ ] 创建虚拟环境，`pip install -e ".[dev]"`
- [ ] 编写 `src/bridge.py` 骨架（仅 `health` 方法）
- [ ] 编写 `src/bot.py`（`Nanobot.from_config()` 单例）
- [ ] 测试：`python src/bridge.py` 应输出就绪 JSON

**主进程任务**（Electron）：
- [ ] `electron/` 初始化 `package.json`（依赖：`electron`, `electron-builder`）
- [ ] 创建 `src/main.ts` 基础窗口
- [ ] 创建 `src/preload.ts`（暴露 `window.electronAPI.health()`）
- [ ] 启动 Electron：`npm run dev`（应弹出空白窗口）

**产出**：
- [ ] 三应用均可独立启动
- [ ] `shared/types.ts` 已被三方引用

---

### **阶段 S2：通信链路打通（Week 5 Day 3-5）**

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
# 手动测试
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

### **阶段 S3：核心功能开发（Week 6-7）**

**策略**：前后端并行，前端使用 Mock 数据，后端实现真实逻辑

#### 步骤 7：定义 Mock 服务器（前端用）

**前端任务**：
- [ ] 创建 `src/mock/mockServer.ts`
- [ ] 实现 `mockReconcile(req): Promise<ReconcileResponse>`
- [ ] 返回模拟数据（固定 156 笔交易，匹配率 91%）
- [ ] 条件：`if (window.electronAPI)` 判断是否使用真实 IPC

```typescript
// hooks/useReconciliation.ts
const reconcile = async (options) => {
  if (window.electronAPI) {
    // 真实调用
    return await window.electronAPI.reconcile(options);
  } else {
    // Mock 模式（开发阶段）
    return await mockReconcile(options);
  }
};
```

---

#### 步骤 8：后端实现 PDF 解析工具

**后端任务**：
- [ ] 移植一期 `tools/pdf_parser.py`（支持 4 家银行）
- [ ] 编写单元测试（50 份样本，准确率 ≥ 95%）
- [ ] 注册 IPC 方法 `parse_pdf`
- [ ] 返回 `ParseResponse`（符合 `shared/types.ts`）

**验收**：
```bash
# 手动测试
echo '{"jsonrpc":"2.0","id":1,"method":"parse_pdf","params":{"filepath":"test.pdf"}}' | python src/bridge.py
# 应返回 JSON 交易列表
```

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

**验收**：
- [ ] 使用 10 组真实数据测试，匹配率 ≥ 90%（人工复核后）

---

#### 步骤 11：前端文件拖拽与预览

**前端任务**：
- [ ] 实现 `FileDropZone.tsx`（拖拽 PDF/Excel）
- [ ] 显示文件列表（文件名、大小、状态）
- [ ] 上传后调用 `parse_pdf`（先 Mock，后真实）
- [ ] 展示解析预览表格（前 20 行，可编辑）

---

#### 步骤 12：前端对账结果展示

**前端任务**：
- [ ] 实现交易表格（使用 `ag-grid` 或 `tanstack-table`）
- [ ] 三色高亮：已匹配（绿）、未达（黄）、可疑（红）
- [ ] 实现 `ReconDashboard` 统计卡片（匹配率、笔数）
- [ ] 实现饼图（ECharts / Recharts）
- [ ] 实现进度条（步骤：解析 → 匹配 → 导出）

---

#### 步骤 13：端到端联调（Week 7 结束）

**前后端协同**：
1. 前端调用真实 `window.electronAPI.reconcile()`
2. 后端执行完整流程
3. 前端展示结果
4. 性能测试（200 笔交易计时）

**验收标准**：
- [ ] 上传 PDF + 台账 Excel → 30 秒内生成 Excel 文件
- [ ] 表格正确高亮（绿/黄/红）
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
- [ ] 将对账结果注入 System Prompt（Agent 可查询）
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

**前端任务**：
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

**测试任务**：
- [ ] 邀请 5 名内部用户（会计/财务）
- [ ] 提供测试数据（3 月真实 PDF + 台账）
- [ ] 收集反馈（SUS 问卷）
- [ ] P0 Bug 清零

**验收**：
- [ ] SUS ≥ 70
- [ ] 所有用户能在 15 分钟内完成首次对账

**Milestone M3**（Week 9 结束）：
✅ 产品化完成，UI  polished，聊天功能可用

---

### **阶段 S5：高级特性（Week 10-11）**

#### 步骤 18：批量处理

**后端任务**：
- [ ] `batch_reconcile` IPC 方法
- [ ] 按月自动配对文件（文件名包含月份）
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
- [ ] 规则测试 API（输入样例 → 返回是否命中）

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

**测试任务**：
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

**测试任务**：
- [ ] Python 单元测试覆盖率 ≥ 70% (`pytest --cov`)
- [ ] React 组件测试 ≥ 60% (Vitest + Testing Library)
- [ ] E2E 测试 5 个核心场景（Playwright）
  - 场景 1：上传 PDF → 解析 → 显示
  - 场景 2：完整对账流程
  - 场景 3：聊天问答
  - 场景 4：批量处理（3 个月）
  - 场景 5：规则添加/编辑

---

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

**全平台任务**（可使用 CI）：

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
- [ ] 自动创建 GitHub Release（使用 `softprops/action-gh-release`）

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
- [ ] 开发者文档（面向贡献者）
  - 开发环境搭建
  - 架构设计
  - API 参考
  - 测试指南
- [ ] CHANGELOG.md（从 v1.0.0-alpha 开始记录）

**发布任务**：
- [ ] 创建 GitHub Release v1.0.0
- [ ] 上传三平台安装包
- [ ] 填写 Release Notes（新功能、已知问题、升级说明）
- [ ] 发布到官网/下载页（如有）

**Milestone M5**（Week 12 结束）：
✅ 三平台安装包就绪，文档齐全，正式发布 v1.0.0

---

## 📊 关键检查点（Checkpoints）

### Checkpoint 1：接口契约就绪（S1 结束）

- [ ] `shared/types.ts` 完成
- [ ] 三方（前端/主进程/后端）均引用该文件
- [ ] 接口评审通过

---

### Checkpoint 2：通信链路打通（S2 结束）

- [ ] `health` 接口端到端可用
- [ ] 延迟 ≤ 100ms
- [ ] 错误处理就绪（Python 崩溃提示）

---

### Checkpoint 3：核心流程联调（S3 结束）

- [ ] PDF 解析 → 对账 → Excel 导出全流程
- [ ] 性能：200 笔 ≤ 20s
- [ ] 准确率：PDF ≥ 95%，匹配 ≥ 90%

---

### Checkpoint 4：Beta 测试通过（S4 结束）

- [ ] 10 名用户测试完成
- [ ] NPS ≥ 25，SUS ≥ 70
- [ ] P0 Bug 清零
- [ ] 需求变更进入 v1.1 backlog

---

### Checkpoint 5：发布就绪（S5 结束）

- [ ] 三平台打包成功
- [ ] 代码签名完成
- [ ] 体积 ≤ 150MB
- [ ] 文档齐全
- [ ] CI/CD 自动构建

---

## ⚠️ 风险与应对

| 风险 | 阶段 | 影响 | 应对措施 |
|------|------|------|---------|
| 前后端接口理解不一致 | S2-S3 | 高 | 1. 接口评审会；2. 提供 Mock 服务器；3. 集成测试用例 |
| Python 进程通信不稳定 | S2 | 高 | 1. 超时重试；2. 心跳检测；3. 自动重启 |
| PDF 解析准确率不达标 | S3 | 高 | 1. 人工校正界面；2. 持续优化解析器；3. OCR 备用方案 |
| 打包体积超标 | S5 | 中 | 1. UPX 压缩；2. 排除未用模块；3. asar 压缩 |
| 跨平台兼容性问题 | S5 | 中 | 1. CI 矩阵构建；2. 三平台每日 build；3. VM 测试 |

---

## 📈 进度跟踪

### 每周完成度评估

| 周次 | 计划任务数 | 完成数 | 完成率 | 状态 |
|------|-----------|--------|--------|------|
| Week 5 | 10 | 10/10 | 100% | ✅ |
| Week 6 | 6 | - | - | ⏳ |
| Week 7 | 6 | - | - | ⏳ |
| Week 8 | 5 | - | - | ⏳ |
| Week 9 | 4 | - | - | ⏳ |
| Week 10 | 4 | - | - | ⏳ |
| Week 11 | 4 | - | - | ⏳ |
| Week 12 | 5 | - | - | ⏳ |

### 交付物清单

- [ ] **代码**：GitHub 仓库（前端 + 主进程 + Python 后端）
- [ ] **测试**：单元测试 + E2E 测试脚本
- [ ] **文档**：用户手册 + API 文档 + 故障排除
- [ ] **安装包**：Windows + macOS + Linux
- [ ] **发布**：GitHub Release v1.0.0

---

## 🎯 成功标准

### 功能完整性
- [x] PDF 解析（4 家银行）
- [x] 智能对账（4 阶段匹配）
- [x] Excel 导出（5 个工作表）
- [x] Agent 聊天（流式）
- [x] 批量处理（12 个月）
- [x] 规则引擎
- [x] 历史记录

### 非功能指标
- [ ] 性能：200 笔对账 ≤ 20 秒
- [ ] 准确率：PDF ≥ 95%，匹配 ≥ 90%
- [ ] 体积：安装包 ≤ 150MB
- [ ] 稳定性：崩溃率 < 0.1%
- [ ] 可用性：SUS ≥ 70，NPS ≥ 25

---

## 🔗 关联文档

- PRD：`architecture/银行对账系统二期-需求说明书.md`
- 技术方案：`architecture/银行对账系统-二期 Electron + Python 实施方案.md`
- 打包流程：`daily/2026-04-28 Electron + Python 混合应用打包流程详解.md`
- IPC 详解：`daily/2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解.md`
- SDK 指南：`daily/2026-04-28 学习 nanobot Python SDK 完整使用指南.md`

---

**下一步**：立即启动 **S1 步骤 1-3**（创建仓库、定义接口、搭建脚手架），预计 2 天完成。
