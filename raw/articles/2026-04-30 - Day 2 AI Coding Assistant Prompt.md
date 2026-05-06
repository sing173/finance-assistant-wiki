# finance-agent 项目 Day 2 开发任务

## 项目背景
finance-agent 是一个面向企业主的智能财务助手（桌面应用），采用 **Electron + React + TypeScript**（前端）与 **Python + nanobot SDK**（后端）的混合架构。前后端通过 **stdio JSON-RPC 2.0** 协议通信。

**当前阶段**：Phase 2 — S2 通信链路打通（Week 5 Day 2）  
**今日目标**：实现 `PythonProcessManager`，打通端到端 health 调用，完成 M1 里程碑（基础设施就绪）。

---

## 已完成的 S1 基础（Day 1）
- ✅ Monorepo 结构已创建：`apps/{electron, renderer, python}/` + `shared/`
- ✅ 接口契约已定义：`shared/types.ts`（包含 HealthParams/Result、ParsePDF、Reconcile、Chat 等接口）
- ✅ 前端脚手架就绪：Vite + React + TypeScript + AntD，开发服务器运行在 `localhost:5173`
- ✅ 后端骨架就绪：`apps/python/src/bridge.py` 已实现 `health` 接口（返回 `{"status": "ok", ...}`）
- ✅ 主进程骨架就绪：`apps/electron/src/main.ts` + `preload.ts`（暴露 `window.electronAPI.health()`）

---

## 今日任务清单（S2 阶段）

### 任务 1：实现 PythonProcessManager（全栈工程师 A 负责）

**目标**：创建 `apps/electron/src/services/pythonProcessManager.ts`，管理 Python 子进程生命周期，实现请求-响应匹配。

**参考文档**：
- Wiki Implementation Plan：`wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 4（第 167-173 行）
- Wiki Tech-Ref：`wiki/tech-ref/2026-04-28 - Electron IPC Deep Dive.md` 第 109-157 行（完整代码）
- Wiki Architecture：`wiki/architecture/2026-04-27 - finance-agent Architecture.md` 第 67-96 行（类图）

**实现要求**：
```typescript
// apps/electron/src/services/pythonProcessManager.ts
import { spawn, ChildProcess } from 'child_process';
import { EventEmitter } from 'events';
import path from 'path';

export class PythonProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private pendingRequests = new Map<number, {
    resolve: (value: any) => void;
    reject: (error: any) => void;
  }>();
  private requestId = 0;
  private stdoutBuffer = '';

  async start(): Promise<void> {
    const pythonExe = process.env.NODE_ENV === 'development' 
      ? 'python'  // 开发环境用系统 Python
      : path.join(__dirname, '../../python/dist/bank-recon-backend');  // 生产环境用打包后的

    this.process = spawn(pythonExe, ['src/bridge.py'], {
      env: { ...process.env, PYTHONUNBUFFERED: '1' },  // 关键：禁用 Python 输出缓冲
      stdio: ['pipe', 'pipe', 'pipe']
    });

    // 监听 stdout（Python 的输出）
    this.process.stdout?.on('data', (chunk: Buffer) => {
      this.handleStdout(chunk.toString());
    });

    // 监听 stderr（Python 的错误日志）
    this.process.stderr?.on('data', (chunk: Buffer) => {
      console.error('[Python]', chunk.toString());
    });

    // 监听进程退出
    this.process.on('exit', (code) => {
      console.log('[Python] Process exited with code', code);
      this.emit('status', 'offline');
      // TODO: 自动重启机制（步骤 1.9）
    });

    this.emit('status', 'online');
  }

  async call(method: string, params: object = {}): Promise<any> {
    if (!this.process) {
      throw new Error('Python process not started');
    }

    const id = ++this.requestId;
    const request = { jsonrpc: '2.0', id, method, params };

    // 创建 Promise，暂存到 pendingRequests
    const promise = new Promise<any>((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject });
    });

    // 写入 stdin（必须加换行符，Python readline 才能识别）
    this.process.stdin!.write(JSON.stringify(request) + '\n');

    // 超时保护：10 秒
    return Promise.race([
      promise,
      new Promise((_, reject) => 
        setTimeout(() => reject(new Error('请求超时（10s）')), 10000)
      )
    ]);
  }

  private handleStdout(chunk: string): void {
    // 拼接 buffer（可能一行被分多次发送）
    this.stdoutBuffer += chunk;
    const lines = this.stdoutBuffer.split('\n');
    this.stdoutBuffer = lines.pop() || '';  // 保留不完整行

    for (const line of lines) {
      if (line.trim()) {
        try {
          const response = JSON.parse(line);
          this.handleResponse(response);
        } catch (e) {
          console.error('[Python] Invalid JSON:', line);
        }
      }
    }
  }

  private handleResponse(response: any): void {
    const { id, result, error } = response;
    const pending = this.pendingRequests.get(id);
    
    if (pending) {
      if (error) {
        pending.reject(new Error(error.message));
      } else {
        pending.resolve(result);
      }
      this.pendingRequests.delete(id);
    }
  }

  stop(): void {
    this.process?.kill();
    this.process = null;
  }
}
```

**关键设计点**：
1. **`PYTHONUNBUFFERED=1`**：确保 Python 输出立即刷新，不缓冲（否则可能阻塞）
2. **`stdoutBuffer` 拼接**：解决 TCP 分片问题（一次 stdout 'data' 事件可能只包含半行）
3. **`pendingRequests` Map**：通过唯一 `id` 匹配请求和响应（JSON-RPC 核心机制）
4. **超时保护**：`Promise.race([promise, timeout])`，避免永久挂起

**验收标准**：
- ✅ `start()` 能成功 spawn Python 进程
- ✅ `call('health', {})` 能收到响应
- ✅ 进程崩溃时触发 `exit` 事件

---

### 任务 2：注册 IPC 处理器（全栈工程师 A 负责）

**目标**：在 `apps/electron/src/ipc/handlers.ts` 中注册 `health` IPC 处理器，调用 `pythonProcess.call()`。

**参考文档**：
- Wiki Implementation Plan：`wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 5（第 175-178 行）

**实现要求**：
```typescript
// apps/electron/src/ipc/handlers.ts
import { ipcMain } from 'electron';
import { pythonProcess } from './pythonProcessManager';  // 单例

export function registerHandlers(): void {
  // health 接口（最简单的验证接口）
  ipcMain.handle('health', async (event, ...args) => {
    try {
      const result = await pythonProcess.call('health', {});
      return { success: true, data: result };
    } catch (error: any) {
      return { success: false, error: error.message };
    }
  });

  // TODO: 后续步骤添加：
  // ipcMain.handle('parse_pdf', ...)
  // ipcMain.handle('reconcile', ...)
  // ipcMain.handle('chat', ...)
}
```

**更新 `apps/electron/src/main.ts`**：
```typescript
import { app, BrowserWindow, ipcMain } from 'electron';
import path from 'path';
import { pythonProcess } from './services/pythonProcessManager';
import { registerHandlers } from './ipc/handlers';

let mainWindow: BrowserWindow | null = null;

function createWindow() {
  mainWindow = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
    },
  });

  if (process.env.NODE_ENV === 'development') {
    mainWindow.loadURL('http://localhost:5173');
    mainWindow.webContents.openDevTools();
  } else {
    mainWindow.loadFile(path.join(__dirname, '../renderer/dist/index.html'));
  }
}

app.whenReady().then(async () => {
  // 启动 Python 子进程
  await pythonProcess.start();
  
  // 注册 IPC 处理器
  registerHandlers();
  
  createWindow();
});

app.on('window-all-closed', () => {
  pythonProcess.stop();
  if (process.platform !== 'darwin') app.quit();
});
```

**验收标准**：
- ✅ Electron 启动时自动启动 Python 进程
- ✅ `ipcMain.handle('health', ...)` 注册成功
- ✅ 前端调用 `window.electronAPI.health()` 能收到响应

---

### 任务 3：前端调用验证（前端工程师 B 负责）

**目标**：在 `apps/renderer/src/App.tsx` 中添加"测试连接"按钮，调用 `window.electronAPI.health()` 并显示结果。

**参考文档**：
- Wiki Implementation Plan：`wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 6（第 180-183 行）

**实现要求**：
```tsx
// apps/renderer/src/App.tsx
import { useState } from 'react';
import { Button, message } from 'antd';

function App() {
  const [status, setStatus] = useState<string>('检测中...');
  const [loading, setLoading] = useState(false);

  const testConnection = async () => {
    setLoading(true);
    try {
      const result = await window.electronAPI.health();
      if (result.success) {
        setStatus(`后端状态：正常（Python ${result.data.python_version}）`);
        message.success('连接成功！');
      } else {
        setStatus(`后端错误：${result.error}`);
        message.error('连接失败！');
      }
    } catch (error: any) {
      setStatus(`连接失败：${error.message}`);
      message.error(error.message);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div style={{ padding: '20px' }}>
      <h1>finance-agent 财务助手</h1>
      <p>后端状态：{status}</p>
      <Button 
        type="primary" 
        loading={loading} 
        onClick={testConnection}
      >
        测试连接
      </Button>
    </div>
  );
}

export default App;
```

**验收标准**（来自 Wiki）：
- ✅ 点击按钮 → 1 秒内显示"后端状态：正常"
- ✅ 杀死 Python 进程 → 前端显示"后端离线"
- ✅ 重启 Python → 前端自动恢复（需实现自动重启，或手动刷新）

---

### 任务 4：错误处理与恢复（全栈工程师 A 负责）

**目标**：监听 Python 进程崩溃事件，通知渲染进程更新状态。

**参考文档**：
- Wiki Technical Architecture：`wiki/projects/2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan.md` 第 280-286 行

**实现要求**：

#### 4.1 更新 `pythonProcessManager.ts`，添加进程监听
```typescript
private setupProcessListeners(): void {
  this.process?.on('exit', (code, signal) => {
    console.log(`[Python] Process exited: code=${code}, signal=${signal}`);
    this.emit('status', 'offline');
    
    // 可选：3 秒后自动重启
    // setTimeout(() => this.start(), 3000);
  });

  this.process?.on('error', (err) => {
    console.error('[Python] Process error:', err);
    this.emit('status', 'error', err.message);
  });
}
```

#### 4.2 更新 `preload.ts`，暴露事件监听
```typescript
contextBridge.exposeInMainWorld('electronAPI', {
  // ... 其他方法
  onPythonStatus: (callback: (status: string) => void) => {
    ipcRenderer.on('python-status', (event, status) => callback(status));
  },
});
```

#### 4.3 在 `pythonProcessManager.ts` 中 emit 状态时，同时通知渲染进程
```typescript
// 在 emit('status', ...) 后添加：
mainWindow?.webContents.send('python-status', status);
```

**验收标准**：
- ✅ 杀死 Python 进程（`kill <pid>`）→ 前端显示"后端离线"
- ✅ 重启 Python（`python src/bridge.py`）→ 前端恢复"后端状态：正常"

---

## 交付物清单

| 任务 | 交付文件 | 状态 |
|------|---------|------|
| 任务 1 | `apps/electron/src/services/pythonProcessManager.ts` | ⏳ 待完成 |
| 任务 2 | `apps/electron/src/ipc/handlers.ts` + `main.ts` | ⏳ 待完成 |
| 任务 3 | `apps/renderer/src/App.tsx` | ⏳ 待完成 |
| 任务 4 | `pythonProcessManager.ts` + `preload.ts` | ⏳ 待完成 |

**整体验收标准**（M1 里程碑）：
- ✅ 三进程通信链路完全打通（Renderer ↔ Main ↔ Python）
- ✅ `health` 接口端到端可用，延迟 ≤ 100ms
- ✅ Python 崩溃时前端有提示（"后端离线"）

---

## 技术约束与注意事项

1. **路径策略**：开发环境用 `python` 命令，生产环境用打包后的 `bank-recon-backend`（参考 `wiki/tech-ref/2026-04-28 - Electron + Python Packaging.md`）
2. **TypeScript 路径别名**：`shared/types.ts` 通过 Vite 的 `alias` 配置引用（`@shared`）
3. **Python 虚拟环境**：开发时使用 `.venv/bin/python`，确保安装了 `pyproject.toml` 中的依赖
4. **并发运行**：
   - 终端 1：`cd apps/renderer && npm run dev`（Vite 开发服务器）
   - 终端 2：`cd apps/electron && npm run dev`（Electron 应用）
   - 终端 3（可选）：手动运行 `python apps/python/src/bridge.py` 测试

---

## 遇到问题时的参考资源

| 问题 | 查阅 Wiki 页面 |
|------|---------|
| PythonProcessManager 如何实现？ | `wiki/tech-ref/2026-04-28 - Electron IPC Deep Dive.md` 第 109-157 行 |
| IPC 调用链是怎样的？ | `wiki/architecture/2026-04-27 - finance-agent Architecture.md` 第 67-96 行 |
| 打包后路径如何处理？ | `wiki/tech-ref/2026-04-28 - Electron + Python Packaging.md` |
| nanobot SDK 如何集成？ | `wiki/tech-ref/2026-04-28 - nanobot Python SDK.md` |

---

## 明日计划（Day 3）

### 主题：完成 S2 阶段 + 开始 S3 准备

**任务清单**：
1. ✅ 完善错误处理（自动重启机制）
2. ✅ 前端实时监听 Python 状态（事件驱动，而非手动点击）
3. 🚀 开始 S3 步骤 7：定义 Mock 服务器（前端 B）
4. 🚀 开始 S3 步骤 8：移植 PDF 解析工具（Python C）

**验收标准**：
- ✅ 三进程通信链路完全打通，延迟 ≤ 100ms
- ✅ Python 崩溃自动恢复（3 秒后重试）
- ✅ 前端状态栏实时显示后端状态

---

**提示词结束** — 现在可以复制上述内容发送给 AI Coding 助手（Claude、GPT、Copilot 等），它会按照结构化任务清单执行 Day 2 的开发工作。
