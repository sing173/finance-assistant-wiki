---
title: finance-agent 系统架构
type: architecture
created: 2026-04-27
updated: 2026-04-28
components: [electron, python, nanobot, json-rpc]
status: active
---

# finance-agent - 技术实施方案（系统架构）

**来源**：[原始文档](raw/articles/finance-agent-Electron + Python 实施方案.md)  
**日期**：2026-04-27（更新：2026-04-28）  
**状态**：✅ Active（Phase 2 开发中）

## Overview

finance-agent 采用 **Electron 前端 + Python 后端**的三层架构。核心设计原则：**Electron 负责 UI 和用户体验，Python 负责 AI 能力和业务逻辑，两者通过 stdio JSON-RPC 通信**。

### 为什么选择此架构？

| 选项 | 评估 | 结论 |
|------|------|------|
| **Electron + Python 子进程** | 成熟、稳定、社区支持好 | ✅ **选用** |
| Tauri + Python 子进程 | 体积更小（<10MB），但生态较小 | ⚠️ 备选（见 [[Tauri Architecture Design]]） |
| PyInstaller 独立可执行 | 无需 Electron，但 UI 能力有限 | ❌ 不适用 |
| Web 应用 + 后端服务 | 需服务器部署，用户体验差 | ❌ 不适用 |

---

## Components（核心组件）

### 1. Renderer Process（React 前端）

**职责**：
- 文件拖拽上传（PDF/Excel）
- 交易表格展示（可编辑）
- 对账仪表盘（统计卡片 + 图表）
- Agent 聊天窗口（流式响应）
- 状态栏（后端状态指示）

**技术栈**：
- React 18+ + TypeScript 5+
- Vite（构建工具）
- Ant Design（UI 组件库）
- Zustand（状态管理，可选）

**关键组件**：
- `FileDropZone.tsx` — 拖拽文件上传
- `TransactionTable.tsx` — 交易列表（Ag-Grid / TanStack Table）
- `ReconDashboard.tsx` — 统计卡片 + 饼图
- `ChatPanel.tsx` — Agent 聊天窗口
- `StatusBar.tsx` — 后端状态/版本显示

---

### 2. Main Process（Electron 主进程）

**职责**：
- 管理 Python 子进程生命周期（启动、停止、重启）
- IPC 消息路由（渲染进程 ↔ Python）
- 文件系统访问（选择文件、保存 Excel）
- 应用窗口管理

**关键模块**：

#### PythonProcessManager（⭐⭐⭐ 核心）
```typescript
// electron/src/services/processManager.ts
export class PythonProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private pendingRequests = new Map<id, {resolve, reject}>();

  async start(): Promise<void> {
    this.process = spawn(pythonExe, [], {
      env: { ...process.env, PYTHONUNBUFFERED: '1' },
      stdio: ['pipe', 'pipe', 'pipe']
    });
    // 监听 stdout → 解析 JSON → 匹配 pendingRequests[id]
  }

  async call(method: string, params: object): Promise<any> {
    const id = ++this.requestId;
    this.pendingRequests.set(id, {resolve, reject});
    this.process.stdin!.write(JSON.stringify({jsonrpc:'2.0', id, method, params}) + '\n');
    return Promise.race([promise, timeout(10000)]);
  }
}
```

**功能**：
- `start()`：spawn Python 子进程
- `call(method, params)`：发送 JSON-RPC 请求，返回 Promise
- `handleStdout()`：按行解析 JSON，通过 `id` 匹配响应
- 错误处理：监听 `exit` 事件，自动重启（可选）
- 日志持久化：stderr 重定向到 `userData/python.log`

#### IPC Handlers
```typescript
// electron/src/ipc/handlers.ts
ipcMain.handle('reconcile', async (event, options) => {
  return python.call('reconcile', options);
});

ipcMain.handle('parse-pdf', async (event, filepath) => {
  return python.call('parse_pdf', {filepath});
});

ipcMain.handle('chat', async (event, message, sessionKey) => {
  return python.call('chat', {message, session_key: sessionKey});
});
```

---

### 3. Python Bridge Process（Python 后端）

**职责**：
- 初始化 nanobot Agent（懒加载）
- 提供 JSON-RPC 接口给 Electron
- 执行业务逻辑：PDF 解析、对账匹配、Excel 生成
- 会话管理和记忆存储

**入口文件**：`backend/src/bridge.py`

**核心组件**：

#### JSONRPCServer
```python
class JSONRPCServer:
    def __init__(self):
        self.bot = None
        self.methods = {
            'reconcile': self.handle_reconcile,
            'parse_pdf': self.handle_parse_pdf,
            'generate_excel': self.handle_generate_excel,
            'chat': self.handle_chat,
            'health': self.handle_health,
        }

    async def serve(self):
        # 读取 stdin → 解析 JSON → dispatch → 写入 stdout
        while True:
            line = await reader.readline()
            request = json.loads(line)
            response = await self.handle_request(request)
            writer.write(json.dumps(response) + '\n')
```

#### Nanobot Agent（懒加载）
```python
_bot: Optional[Nanobot] = None

async def get_bot() -> Nanobot:
    global _bot
    if _bot is None:
        _bot = Nanobot.from_config(workspace=workspace_path)
    return _bot
```

**懒加载的好处**：
- 减少启动时间（首次请求时才初始化 LLM）
- 避免在不需要 AI 时加载（如纯 PDF 解析）
- 允许配置 workspace 路径（打包后动态计算）

---

## Data Flow（数据流）

### 端到端对账流程

```
User clicks "Reconcile"
    ↓
React → window.electronAPI.reconcile({pdf_path, ledger_path})
    ↓
Main Process: ipcMain.handle('reconcile')
    ↓
PythonProcessManager.call('reconcile', params)
    → 写入 stdin: {"method":"reconcile","params":{...}}
    ↓
Python bridge.py 读取 stdin
    ↓
handle_reconcile() 调用 reconcile_workflow()
    ↓
nanobot bot.run("执行银行对账...")
    → 工具调用链：parse_pdf → reconcile → generate_excel
    ↓
返回 ReconcileResponse
    ↓
Python 写入 stdout: {"jsonrpc":"2.0","id":"...","result":{...}}
    ↓
Main Process 捕获 stdout，匹配 id，resolve Promise
    ↓
React 收到结果，更新 UI（显示仪表盘 + 表格）
```

### 流式聊天数据流

```
User: "上个月最大支出是什么？"
    ↓
React → window.electronAPI.chatStream(message)
    ↓
Main → python.callStream('chat', ...)
    → 设置 onToken 回调
    ↓
Python 调用 bot.run() 配置 StreamHook
    ↓
LLM 生成第一个 token → on_stream() 触发
    → print(json.dumps({type:'token', content:'上'})) → stdout
    ↓
Main handleStdout() 捕获，调用 onToken('上')
    → event.sender.send('chat-token', '上') → Renderer
    ↓
Renderer 追加到消息列表（打字机效果）
    ↓
... 重复上述过程，直到完成 ...
    → 发送 {type:'done', full_content:'...'}
    ↓
Renderer 完成消息
```

---

## Interfaces（接口契约）

**核心接口**定义在 `shared/types.ts`（三方引用）：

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
  suspicious_count: number;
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

**契约优先开发**：前后端并行，通过共享类型定义解耦。

---

## Deployment（打包分发）

### 打包策略

**Python 后端**：PyInstaller `--onefile` 打包为单可执行文件  
**Electron 前端**：electron-builder 打包为安装包

### 打包后结构

```
BankRecon Setup 1.0.0.exe
└── resources/
    └── app/
        ├── dist/                    # Electron 前端
        ├── backend/                 # Python 后端
        │   ├── bank-recon-backend   # PyInstaller 可执行文件
        │   ├── config/default.json  # nanobot 配置
        │   └── skills/              # nanobot 技能
        └── node_modules/
```

### 跨平台支持

| 平台 | 打包格式 | 目标版本 | 代码签名 |
|------|---------|---------|---------|
| Windows | NSIS 安装器 (.exe) | Windows 10/11 | ✅ Authenticode（强烈推荐） |
| macOS | DMG 镜像 (.dmg) | macOS 12+ | ✅ Notarization（必须） |
| Linux | AppImage / DEB | Ubuntu 22.04+ | ⚠️ 可选 |

### 体积优化

**目标**：≤ 150 MB（优化后 80-120 MB）

**手段**：
- Python：`excludes` 排除未用模块（tkinter, matplotlib, scipy）
- Electron：`asar: true` + 排除 source map
- UPX 压缩（可选，注意杀毒软件误报）

详细见 [[2026-04-28 - Electron + Python Packaging]]

---

## Quality Attributes（质量属性）

### Performance（性能）
- **PDF 解析**：≤ 10 秒/份（50 页以内）
- **对账匹配**：≤ 20 秒（200 笔交易）
- **内存占用**：空闲 ≤ 150MB，对账中 ≤ 300MB
- **启动时间**：≤ 5 秒（冷启动）

### Reliability（可靠性）
- **可用性**：崩溃率 < 0.1%（99.9% 稳定性）
- **错误恢复**：Python 崩溃自动重启（3 秒内）
- **数据持久化**：对账结果保存成功率 100%

### Security（安全性）
- **数据本地处理**：不上传云端（除非用户主动选择）
- **文件访问**：只能访问用户主动选择的文件
- **Python 子进程**：以当前用户权限运行，不请求管理员权限

### Usability（可用性）
- **学习成本**：新用户 10 分钟内完成首次对账
- **响应时间**：所有操作 ≤ 100ms
- **错误提示**：中文提示 + 解决建议

---

## Related Decisions（相关决策）

- [[Electron over Tauri]] — 为何选择 Electron 而非 Tauri
- [[stdio JSON-RPC over HTTP]] — 为何选择 stdio 而非 HTTP 通信
- [[Contract-First Parallel Development]] — 契约优先并行开发策略
- [[Core Library Decoupling]] — Core Library 解耦设计（Phase 1 的核心原则）

---

## Related Documents（相关文档）

- **PRD**：[[finance-agent - PRD]] — 产品需求、用户画像、功能列表
- **Execution Plan**：[[finance-agent - Execution Plan]] — 8 周路线图、里程碑
- **Implementation Plans**：[[2026-04-27 - Finance-Agent - Project Management Implementation Plan.md]]（项目管理视角）、[[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan.md]]（技术架构视角）
- **IPC Deep Dive**：[[2026-04-28 - Electron IPC Deep Dive]] — 通信机制详解
- **Packaging Guide**：[[2026-04-28 - Electron + Python Packaging]] — 打包流程
- **nanobot SDK**：[[2026-04-28 - nanobot Python SDK]] — AI 框架使用

---

## Open Questions（待解决问题）

- **多架构打包（macOS）**：Apple Silicon 和 Intel 需分别打包，流程是否可完全自动化？
- **Python 启动优化**：如何进一步减少冷启动时间？(当前 2-5s)
- **内存泄漏检测**：长期运行后内存增长问题如何监控？
- **批量处理并发数**：默认并发数应该设置为多少？（建议 2）

---

**Last updated**：2026-04-28  
**Phase**：Phase 2 — Desktop Application (Week 5-12)  
**Maintainer**：LLM Agent + 开发团队
