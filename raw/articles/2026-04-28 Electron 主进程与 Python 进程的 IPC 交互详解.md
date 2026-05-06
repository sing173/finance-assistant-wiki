---
title: 2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解
date: 2026-04-28
type: daily-note
tags: [electron, python, ipc, json-rpc, inter-process-communication, architecture]
---

# 2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解

## 📋 问题背景

在 **Electron + Python** 混合架构中，三层进程间的通信是整个系统的核心。用户需要了解：
1. 渲染进程（React）如何调用主进程暴露的 API
2. 主进程如何管理 Python 子进程（启动、通信、错误处理）
3. Python 子进程如何通过 stdio 与主进程进行 JSON-RPC 通信
4. 完整的调用链和数据流

本文详细拆解从用户点击按钮到 Python 执行完成的**完整 10 步调用链**。

---

## 🏗️ 三层进程架构总览

```
┌─────────────────────────────────────────────────────────────┐
│                    Renderer Process (React)                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Component: FileDropZone                               │ │
│  │  → window.electronAPI.reconcile({...})                │ │
│  └────────────────────────┬───────────────────────────────┘ │
│                           │ contextBridge (安全桥接)        │
│                           ▼                                │
└───────────────────────────┼────────────────────────────────┘
                            │ IPC (Main <-> Renderer)
                            │ 异步消息：ipcRenderer.invoke()
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Main Process (Node.js)                   │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  IPC Handler: ipcMain.handle('reconcile', ...)        │ │
│  │    → pythonBridge.call('reconcile', params)           │ │
│  └────────────────────────┬───────────────────────────────┘ │
│                           │ 进程管理                        │
│                           ▼                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  PythonProcessManager                                 │ │
│  │  - spawn('bank-recon-backend')                       │ │
│  │  - 维护 stdin/stdout 管道                            │ │
│  │  - 请求/响应映射（pendingRequests）                  │ │
│  └────────────────────────┬───────────────────────────────┘ │
│                           │ stdio 管道通信                   │
│                           │ (JSON-RPC 2.0)                 │
│                           ▼                                │
└───────────────────────────┼────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              Python Subprocess (bridge.py)                  │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  JSON-RPC Server                                      │ │
│  │  while True:                                          │ │
│  │    request = read_stdin()                            │ │
│  │    result = dispatch(request.method, params)         │ │
│  │    write_stdout(json.dumps(response))                │ │
│  └────────────────────────┬───────────────────────────────┘ │
│                           │ 调用 nanobot SDK                 │
│                           ▼                                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Nanobot SDK                                          │ │
│  │  bot = Nanobot.from_config()                         │ │
│  │  result = await bot.run(prompt)                      │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 完整调用链示例（10 步）

**场景**：用户点击"开始对账"按钮

```
Step 1: 用户点击按钮
  ↓
Step 2: React 组件调用 window.electronAPI.reconcile(options)
  ↓
Step 3: preload.ts contextBridge 转发到 ipcRenderer.invoke()
  ↓
Step 4: Main Process 的 ipcMain.handle('reconcile') 捕获
  ↓
Step 5: PythonProcessManager.call() 生成 requestId，存入 pendingRequests
  ↓
Step 6: 写入 Python stdin: {"jsonrpc":"2.0","id":"req-001","method":"reconcile","params":{...}}
  ↓
Step 7: Python bridge.py 读取 stdin，解析 JSON，调用 handle_reconcile()
  ↓
Step 8: handle_reconcile() 调用 nanobot SDK 执行对账
  ↓
Step 9: Python 写入 stdout: {"jsonrpc":"2.0","id":"req-001","result":{...}}
  ↓
Step 10: Main Process 捕获 stdout，匹配 requestId，resolve Promise
  ↓
Step 11: React 组件拿到结果，更新 UI
```

---

## 📜 详细代码实现

### 1. 渲染进程（Renderer）- React 调用

```typescript
// renderer/src/hooks/useReconciliation.ts
import { useState } from 'react';

export const useReconciliation = () => {
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState<any>(null);

  const reconcile = async (options: {
    pdf_path: string;
    ledger_path: string;
    output_path?: string;
  }) => {
    setLoading(true);
    try {
      // ⭐ 核心调用：通过 window.electronAPI
      const response = await window.electronAPI.reconcile(options);
      setResult(response);
      return response;
    } catch (error: any) {
      console.error('对账失败:', error);
      throw error;
    } finally {
      setLoading(false);
    }
  };

  return { reconcile, loading, result };
};

// 组件中使用
const App = () => {
  const { reconcile, loading } = useReconciliation();
  
  const handleClick = async () => {
    const res = await reconcile({
      pdf_path: '/path/to/statement.pdf',
      ledger_path: '/path/to/ledger.xlsx'
    });
    console.log('对账结果:', res);
  };
  
  return (
    <button onClick={handleClick} disabled={loading}>
      {loading ? '对账中...' : '开始对账'}
    </button>
  );
};
```

**关键点**：
- `window.electronAPI.reconcile()` 是异步函数，返回 Promise
- 无需关心底层通信细节，调用像普通函数一样简洁

---

### 2. 预加载脚本（Preload）- 安全桥接

```typescript
// electron/src/preload.ts
import { contextBridge, ipcRenderer } from 'electron';

// ⭐ 暴露给渲染进程的 API
contextBridge.exposeInMainWorld('electronAPI', {
  // 异步方法（推荐）
  reconcile: (options: any) =>
    ipcRenderer.invoke('reconcile', options),
  
  // 流式响应（Agent 聊天）
  chatStream: (message: string, sessionKey?: string) =>
    ipcRenderer.invoke('chat-stream', { message, sessionKey }),
  
  // 事件监听（Python 状态变化）
  onPythonStatus: (callback: (status: 'online'|'offline'|'error') => void) => {
    ipcRenderer.on('python-status', (_event, status) => callback(status));
  },
  
  // 文件选择对话框
  selectFile: (options: { filters?: { name: string; extensions: string[] } }) =>
    ipcRenderer.invoke('dialog:openFile', options),
});

// TypeScript 类型声明
declare global {
  interface Window {
    electronAPI: {
      reconcile: (options: any) => Promise<any>;
      chatStream: (message: string, sessionKey?: string) => Promise<any>;
      onPythonStatus: (cb: (status: string) => void) => void;
      selectFile: (options: any) => Promise<string[]>;
    };
  }
}
```

**为什么用 `contextBridge`**：
- 安全：隔离渲染进程和主进程，防止 XSS 攻击
- `invoke()` 自动处理请求-响应匹配（内部生成 `uuid`，无需手动管理）
- 不能直接使用 `ipcRenderer`（上下文隔离默认开启）

---

### 3. 主进程（Main）- IPC 处理器

```typescript
// electron/src/ipc/handlers.ts
import { ipcMain, app } from 'electron';
import { PythonProcessManager } from '../services/processManager';

const python = new PythonProcessManager();

// ⭐ 应用启动时初始化 Python 进程
app.whenReady().then(async () => {
  try {
    await python.start();
    console.log('✅ Python 后端已启动');
  } catch (error) {
    console.error('❌ Python 启动失败:', error);
  }
});

// ⭐ 应用退出时清理
app.on('before-quit', () => {
  python.stop();
});

// ⭐ IPC 处理器：对账请求
ipcMain.handle('reconcile', async (event, options: {
  pdf_path: string;
  ledger_path: string;
  output_path?: string;
}) => {
  // 参数验证
  if (!options.pdf_path?.endsWith('.pdf')) {
    throw new Error('无效的 PDF 文件路径');
  }
  
  // 转发给 Python 进程（await 等待结果）
  const result = await python.call('reconcile', options);
  return result;  // 自动序列化为 JSON，返回给渲染进程
});

// ⭐ IPC 处理器：聊天（流式）
ipcMain.handle('chat-stream', async (event, options) => {
  return new Promise((resolve, reject) => {
    python.callStream('chat', options, {
      onToken: (token: string) => {
        // 实时转发到渲染进程
        event.sender.send('chat-token', token);
      },
      onDone: (fullContent: string) => {
        resolve({ content: fullContent });
      },
      onError: (error: Error) => {
        reject(error);
      }
    });
  });
});

// ⭐ Python 进程崩溃恢复
python.on('exit', (code) => {
  console.error(`Python 进程退出，代码: ${code}`);
  mainWindow?.webContents.send('python-status', 'offline');
  
  // 自动重启（可选）
  setTimeout(() => python.restart(), 2000);
});
```

**关键点**：
- `ipcMain.handle()` 注册处理器，`invoke()` 调用时会执行
- `python.call()` 内部维护 Promise，自动 resolve/reject
- 流式响应需用 `event.sender.send()` 主动推送

---

### 4. Python 进程管理器（核心⭐⭐⭐）

```typescript
// electron/src/services/processManager.ts
import { spawn, ChildProcess } from 'child_process';
import { EventEmitter } from 'events';
import * as path from 'path';
import * as fs from 'fs';

interface JSONRPCRequest {
  jsonrpc: '2.0';
  id: string | number;
  method: string;
  params?: any;
}

interface JSONRPCResponse {
  jsonrpc: '2.0';
  id: string | number;
  result?: any;
  error?: { code: number; message: string; data?: any };
}

export class PythonProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private pendingRequests = new Map<string | number, {
    resolve: (value: any) => void;
    reject: (error: any) => void;
  }>();
  private requestId = 0;
  private stdoutBuffer = '';

  async start(): Promise<void> {
    return new Promise((resolve, reject) => {
      const pythonExe = this.getPythonPath();
      
      // ⭐ 启动 Python 子进程
      this.process = spawn(pythonExe, [], {
        cwd: path.dirname(pythonExe),
        env: {
          ...process.env,
          PYTHONUNBUFFERED: '1',  // ⚠️ 关键：禁用缓冲，实时输出
          NANOBOT_CONFIG: path.join(path.dirname(pythonExe), 'config', 'default.json')
        },
        stdio: ['pipe', 'pipe', 'pipe']
      });

      // ⭐ 捕获 stdout（Python 的 print 输出）
      this.process.stdout.on('data', (data: Buffer) => {
        this.handleStdout(data.toString());
      });

      // ⭐ 捕获 stderr（错误日志）
      this.process.stderr.on('data', (data: Buffer) => {
        console.error('[Python stderr]', data.toString());
        this.logToFile(data.toString());
      });

      // ⭐ 进程退出处理
      this.process.on('exit', (code) => {
        console.log(`Python 进程退出，代码: ${code}`);
        this.emit('exit', code);
        this.rejectAll(new Error(`Python process exited with code ${code}`));
      });

      this.process.on('error', (err) => {
        console.error('Python 进程启动失败:', err);
        reject(err);
      });

      setTimeout(() => resolve(), 2000);
    });
  }

  private handleStdout(chunk: string): void {
    // 拼接 buffer（可能一行被分多次发送）
    this.stdoutBuffer += chunk;
    const lines = this.stdoutBuffer.split('\n');
    this.stdoutBuffer = lines.pop() || '';  // 保留不完整行
    
    for (const line of lines) {
      if (line.trim()) {
        try {
          const response = JSON.parse(line) as JSONRPCResponse;
          this.handleResponse(response);
        } catch (e) {
          console.error('解析 Python 输出失败:', line);
        }
      }
    }
  }

  private handleResponse(response: JSONRPCResponse): void {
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

  /**
   * ⭐ 核心方法：调用 Python 方法
   */
  async call(method: string, params: any = {}): Promise<any> {
    if (!this.process || this.process.exitCode !== null) {
      throw new Error('Python 进程未运行');
    }

    const id = ++this.requestId;
    const request: JSONRPCRequest = {
      jsonrpc: '2.0',
      id,
      method,
      params
    };

    // 创建 Promise，resolve/reject 暂存
    const promise = new Promise<any>((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject });
    });

    // ⭐ 写入 stdin（必须加换行符，Python readline 才能识别）
    this.process.stdin!.write(JSON.stringify(request) + '\n');

    // 超时保护（10秒）
    return Promise.race([
      promise,
      new Promise((_, reject) => 
        setTimeout(() => reject(new Error('请求超时（10s）')), 10000)
      )
    ]);
  }

  /**
   * 流式调用（Agent 聊天）
   */
  callStream(
    method: string, 
    params: any, 
    callbacks: {
      onToken: (token: string) => void;
      onDone: (full: string) => void;
      onError: (err: Error) => void;
    }
  ): void {
    const id = ++this.requestId;
    
    this.process.stdin!.write(JSON.stringify({
      jsonrpc: '2.0',
      id,
      method,
      params
    }) + '\n');

    // 流式响应特殊处理
    let fullContent = '';
    const originalHandleResponse = this.handleResponse.bind(this);
    
    this.handleResponse = (response: JSONRPCResponse) => {
      if (response.id !== id) {
        return originalHandleResponse(response);
      }
      
      if (response.result?.type === 'token') {
        fullContent += response.result.content;
        callbacks.onToken(response.result.content);
      } else if (response.result?.type === 'done') {
        callbacks.onDone(fullContent);
        this.handleResponse = originalHandleResponse;
      }
    };
  }

  stop(): void {
    this.process?.kill('SIGTERM');
  }

  restart(): void {
    this.stop();
    setTimeout(() => this.start(), 2000);
  }

  private rejectAll(error: Error): void {
    for (const [id, pending] of this.pendingRequests) {
      pending.reject(error);
      this.pendingRequests.delete(id);
    }
  }

  private logToFile(message: string): void {
    const logDir = app.getPath('userData');
    const logFile = path.join(logDir, 'python_error.log');
    try {
      fs.appendFileSync(logFile, `[${new Date().toISOString()}] ${message}\n`);
    } catch (e) {}
  }

  private getPythonPath(): string {
    if (app.isPackaged) {
      return path.join(
        app.getAppPath(),
        'backend',
        process.platform === 'win32' ? 'bank-recon-backend.exe' : 'bank-recon-backend'
      );
    } else {
      return path.join(__dirname, '..', '..', '..', 'python', 'dist',
        process.platform === 'win32' ? 'bank-recon-backend.exe' : 'bank-recon-backend'
      );
    }
  }
}
```

**核心设计**：
- `pendingRequests` Map 存储未完成的 Promise，通过 `id` 匹配响应
- `handleStdout` 按行解析（`\n` 分隔），一行一个 JSON-RPC 消息
- `PYTHONUNBUFFERED=1` 确保 Python 输出立即刷新（不缓冲）
- 超时保护：`Promise.race([promise, timeout])`

---

### 5. Python 子进程（bridge.py）- JSON-RPC 服务器

```python
# backend/src/bridge.py
import sys
import json
import asyncio
import logging
from pathlib import Path

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[logging.StreamHandler(sys.stdout)]
)
logger = logging.getLogger(__name__)

class JSONRPCServer:
    """基于 stdio 的 JSON-RPC 2.0 服务器"""
    
    def __init__(self):
        self.bot = None
        self.methods = {
            'reconcile': self.handle_reconcile,
            'parse_pdf': self.handle_parse_pdf,
            'generate_excel': self.handle_generate_excel,
            'chat': self.handle_chat,
            'health': self.handle_health,
        }
    
    async def initialize(self):
        """懒加载 nanobot（首次调用时初始化）"""
        logger.info('正在初始化 nanobot agent...')
        from bot import get_bot
        self.bot = await get_bot()
        logger.info('✅ nanobot agent 就绪')

    async def handle_reconcile(self, params: dict):
        """处理对账请求"""
        pdf = params['pdf_path']
        ledger = params['ledger_path']
        output = params.get('output_path', '对账结果.xlsx')
        
        logger.info(f'开始对账: pdf={pdf}, ledger={ledger}')
        
        from tools.reconciler import reconcile_workflow
        result = await reconcile_workflow(
            bot=self.bot,
            pdf_path=pdf,
            ledger_path=ledger,
            output_path=output
        )
        
        return {
            'success': True,
            'matched_count': result.matched_count,
            'unreconciled_bank': len(result.unreconciled_bank),
            'unreconciled_ledger': len(result.unreconciled_ledger),
            'excel_path': output,
            'suspicious_count': len(result.suspicious),
            'processing_time_ms': result.processing_time_ms
        }

    async def handle_chat(self, params: dict):
        """Agent 聊天（非流式）"""
        message = params['message']
        session_key = params.get('session_key', 'electron:default')
        result = await self.bot.run(message, session_key=session_key)
        return {
            'content': result.content,
            'tools_used': result.tools_used
        }

    async def handle_request(self, request: dict):
        """分发单个 JSON-RPC 请求"""
        method = request.get('method')
        params = request.get('params', {})
        request_id = request.get('id')
        
        if method not in self.methods:
            return {
                'jsonrpc': '2.0',
                'id': request_id,
                'error': {
                    'code': -32601,
                    'message': f'方法未找到: {method}'
                }
            }
        
        try:
            result = await self.methods[method](params)
            return {
                'jsonrpc': '2.0',
                'id': request_id,
                'result': result
            }
        except Exception as e:
            logger.error(f'处理请求失败: {e}', exc_info=True)
            return {
                'jsonrpc': '2.0',
                'id': request_id,
                'error': {
                    'code': -32603,
                    'message': str(e)
                }
            }

    async def serve(self):
        """主循环：读取 stdin → 处理 → 写入 stdout"""
        logger.info('JSON-RPC 服务器启动，等待请求...')
        
        loop = asyncio.get_event_loop()
        reader = asyncio.StreamReader()
        protocol = asyncio.StreamReaderProtocol(reader)
        await loop.connect_read_pipe(lambda: protocol, sys.stdin)
        
        writer_transport, writer_protocol = await loop.connect_write_pipe(
            asyncio.StreamWriterProtocol,
            sys.stdout
        )
        writer = asyncio.StreamWriter(writer_transport, writer_protocol, None, loop)

        await self.initialize()
        
        # 发送就绪信号
        writer.write(json.dumps({
            'jsonrpc': '2.0',
            'result': {'status': 'ready'}
        }).encode('utf-8') + b'\n')
        await writer.drain()

        # 主循环
        buffer = ''
        while True:
            try:
                chunk = await reader.read(1024)
                if not chunk:
                    logger.info('收到 EOF，退出')
                    break
                
                buffer += chunk.decode('utf-8')
                lines = buffer.split('\n')
                buffer = lines.pop()
                
                for line in lines:
                    if line.strip():
                        request = json.loads(line)
                        response = await self.handle_request(request)
                        writer.write(json.dumps(response).encode('utf-8') + b'\n')
                        await writer.drain()
                        
            except json.JSONDecodeError as e:
                logger.error(f'JSON 解析失败: {e}')
            except Exception as e:
                logger.error(f'服务器错误: {e}', exc_info=True)

async def main():
    server = JSONRPCServer()
    await server.serve()

if __name__ == '__main__':
  try:
    asyncio.run(main())
  except KeyboardInterrupt:
    logger.info('收到中断信号，退出')
    sys.exit(0)
```

**关键点**：
- 使用 `asyncio.StreamReader` 非阻塞读取 stdin
- `PYTHONUNBUFFERED=1` 确保 Python 输出立即刷新
- 每行一个 JSON 对象（`\n` 分隔），便于流式解析
- `handle_request` 统一异常捕获，返回 JSON-RPC error 对象

---

## 🔁 流式响应（Agent 聊天）

流式响应需要特殊处理，Python 需要多次写入 stdout：

### 方案 A：EventEmitter 模式（推荐）

**Python 侧**：
```python
# backend/src/bridge.py（流式版本）
async def handle_chat_stream(self, params: dict):
    """流式聊天：多次发送 token"""
    message = params['message']
    session_key = params.get('session_key', 'electron:default')
    
    # 使用 nanobot 的流式能力（需配置 hooks）
    class StreamHook(AgentHook):
        def wants_streaming(self) -> bool:
            return True
        
        async def on_stream(self, context, delta: str):
            # 每收到一个 token，立即发送
            print(json.dumps({
                'jsonrpc': '2.0',
                'id': request_id,
                'result': {'type': 'token', 'content': delta}
            }), flush=True)
    
    hook = StreamHook()
    result = await self.bot.run(message, session_key=session_key, hooks=[hook])
    
    # 发送完成信号
    print(json.dumps({
        'jsonrpc': '2.0',
        'id': request_id,
        'result': {'type': 'done', 'content': result.content}
    }), flush=True)
```

**主进程侧**：
```typescript
// electron/src/services/processManager.ts
private handleStreamingResponse(response: JSONRPCResponse) {
  const { id, result } = response;
  const pending = this.streamingRequests.get(id);
  
  if (pending && result.type === 'token') {
    pending.onToken?.(result.content);
  } else if (pending && result.type === 'done') {
    pending.onDone?.(result.content);
    this.streamingRequests.delete(id);
  }
}

// 使用
callStream('chat', {message: '你好'}, {
  onToken: (token) => {
    event.sender.send('chat-token', token);  // 实时转发
  },
  onDone: (full) => {
    resolve({ content: full });
  }
});
```

**渲染进程侧**：
```typescript
// 监听流式 token
window.electronAPI.onChatToken((token: string) => {
  setMessages(prev => [...prev, {role: 'agent', content: token}]);
});
```

---

## 🚨 错误处理与恢复

### Python 进程崩溃

```typescript
// 监听 exit 事件
python.process.on('exit', (code) => {
  console.error(`Python 进程崩溃，代码: ${code}`);
  emit('python-status', 'offline');
  
  // 自动重启（可选）
  setTimeout(() => {
    console.log('尝试重启 Python 进程...');
    python.start();
  }, 3000);
});

// 渲染进程监听状态
window.electronAPI.onPythonStatus((status) => {
  if (status === 'offline') {
    message.error('Python 后端异常，请重启应用');
  }
});
```

### 请求超时

```typescript
async call(method: string, params: any): Promise<any> {
  const id = ++this.requestId;
  const promise = new Promise<any>((resolve, reject) => {
    this.pendingRequests.set(id, { resolve, reject });
  });
  
  this.process.stdin!.write(JSON.stringify({
    jsonrpc: '2.0', id, method, params
  }) + '\n');
  
  // 超时保护（10秒）
  const timeout = setTimeout(() => {
    this.pendingRequests.delete(id);
    reject(new Error('请求超时'));
  }, 10000);
  
  try {
    const result = await promise;
    clearTimeout(timeout);
    return result;
  } catch (error) {
    clearTimeout(timeout);
    throw error;
  }
}
```

### Python 异常透传

```python
# bridge.py - 捕获所有异常
try:
    result = await self.methods[method](params)
    return {'jsonrpc': '2.0', 'id': request_id, 'result': result}
except ValueError as e:
    # 业务错误（如文件不存在）
    return {
        'jsonrpc': '2.0',
        'id': request_id,
        'error': {
            'code': -32000,
            'message': str(e),
            'data': {'type': 'value_error'}
        }
    }
except Exception as e:
    # 未知错误
    logger.error(f'未捕获异常: {e}', exc_info=True)
    return {
        'jsonrpc': '2.0',
        'id': request_id,
        'error': {'code': -32603, 'message': '内部错误'}
    }
```

---

## 📊 数据流时序图

```
Renderer              Main Process              Python Bridge          Nanobot SDK
   |                       |                         |                     |
   | window.electronAPI.reconcile(options)          |                     |
   |──────────────────────>|                         |                     |
   |                       | python.call('reconcile')|                     |
   |                       |────────────────────────>|                     |
   |                       |                         | bot.run("对账...")  |
   |                       |                         |───────────────────>|
   |                       |                         |        LLM 调用     |
   |                       |                         |<───────────────────|
   |                       |                         |   工具调用（pdf_parser, reconciler）|
   |                       |                         |                     |
   |                       |   {"result": {...}}     |                     |
   |                       |<────────────────────────|                     |
   | Promise.resolve(result)                        |                     |
   |<──────────────────────|                         |                     |
   | setResult(result)                             |                     |
   | UI 更新                                       |                     |
```

---

## 🎯 关键设计决策

### Q1：为什么用 `ipcRenderer.invoke()` 而不是 `send` + `on`？

| 方式 | 代码复杂度 | 自动匹配 | 错误处理 |
|------|-----------|---------|---------|
| `invoke()` | 简单（1 行） | ✅ 自动 `uuid` | ✅ Promise reject |
| `send` + `on` | 复杂（需手动管理 `messageId`） | ❌ 手动 | ❌ 易漏处理 |

**结论**：`invoke()` 更简洁、安全，推荐。

---

### Q2：为什么用 stdio 而不是 HTTP？

| 维度 | stdio (JSON-RPC) | HTTP (localhost:5678) |
|------|-----------------|---------------------|
| 端口占用 | ❌ 无 | ✅ 需占用端口（可能冲突） |
| 网络开销 | ❌ 无 | ✅ TCP/IP 栈（即使 localhost） |
| 进程管理 | ✅ 随主进程启停 | ❌ 需独立管理生命周期 |
| 调试 | ⚠️ 需查看 stdout | ✅ curl/postman 直接测试 |
| 打包 | ✅ 简单（无端口） | ⚠️ 需确保端口可用 |

**选择 stdio**：无端口冲突、进程生命周期绑定、更轻量。

---

### Q3：为什么 Python 侧用 `asyncio` 而不用同步？

- nanobot SDK 本身是 async/await
- 避免阻塞事件循环（支持多个并发请求）
- 与 Node.js 的异步模型一致（非阻塞 I/O）

---

### Q4：如何支持多个并发请求？

`PythonProcessManager.pendingRequests` 使用 Map 存储多个 Promise：

```typescript
// 同时发起 2 个请求
const p1 = python.call('reconcile', options1);  // id=1, pendingRequests[1] = {resolve, reject}
const p2 = python.call('parse_pdf', options2);  // id=2, pendingRequests[2] = {resolve, reject}

// Python 返回顺序可能不同
// stdout: {"id":2,"result":{...}}  → 匹配 id=2，resolve p2
// stdout: {"id":1,"result":{...}}  → 匹配 id=1，resolve p1
```

**关键**：每个请求有唯一 `id`，响应通过 `id` 精确匹配。

---

### Q5：为什么不用 WebSocket 或 Unix Domain Socket？

- **WebSocket**：需要额外库、端口、握手协议，过度复杂
- **Unix Domain Socket**：跨平台支持不一致（Windows 命名管道不同）
- **stdio**：最简单、跨平台一致、无外部依赖

---

## ⚠️ 常见问题与陷阱

### 陷阱 1：Python 输出缓冲导致延迟

**现象**：Python 打印了日志，但 Electron 半天收不到  
**原因**：Python 默认行缓冲（或全缓冲），`print()` 不立即刷新  
**解决**：
```typescript
// 设置环境变量
env: { ...process.env, PYTHONUNBUFFERED: '1' }
```
或 Python 代码：
```python
import sys
sys.stdout.reconfigure(line_buffering=True)  # Python 3.7+
```

---

### 陷阱 2：stdout 数据分片（一行被分成多次）

**现象**：`{"jsonrpc":"2.0","id":` 和 `"result":{...}}` 分成两次 `data` 事件  
**原因**：操作系统管道缓冲区大小限制（通常 64KB）  
**解决**：`PythonProcessManager.handleStdout()` 使用 `buffer` 拼接：

```typescript
private stdoutBuffer = '';
private handleStdout(chunk: string): void {
  this.stdoutBuffer += chunk;
  const lines = this.stdoutBuffer.split('\n');
  this.stdoutBuffer = lines.pop() || '';  // 保留不完整行
  
  for (const line of lines) {
    if (line.trim()) {
      const response = JSON.parse(line);
      this.handleResponse(response);
    }
  }
}
```

---

### 陷阱 3：Python 进程启动慢（2-5秒）

**问题**：每次启动 Electron 都要等 Python 初始化  
**解决**：
1. **进程常驻**：Electron 启动时启动 Python，一直保持运行
2. **懒加载**：首次调用 `Nanobot.from_config()` 时初始化（而非启动时）
3. **预热**：启动后立即发 `health` 请求，触发初始化

---

### 陷阱 4：死锁（双方都在等待）

**场景**：Python 等待 Electron 响应，Electron 等待 Python 响应  
**原因**：双向同步调用（如 Python 调用 `ipcRenderer.send`）  
**解决**：
- 单向通信：Python 只写 stdout，不读 stdin（除非需要配置）
- 如需双向，使用独立的 stdin 通道或另起端口

---

### 陷阱 5：JSON 序列化问题

**问题**：Python 返回 `datetime` 对象，JSON 序列化失败  
**解决**：
```python
import json
from datetime import datetime

def default_serializer(obj):
  if isinstance(obj, datetime):
    return obj.isoformat()
  raise TypeError(f'Object of type {type(obj)} is not JSON serializable')

json.dumps(data, default=default_serializer)
```

---

## 📋 调试技巧

### 1. 开发环境独立调试

```bash
# 终端 1：单独运行 Python 后端
cd python
source .venv/bin/activate
python src/bridge.py
# 测试：echo '{"jsonrpc":"2.0","id":1,"method":"health"}' | python src/bridge.py

# 终端 2：运行 Electron（连接到已启动的 Python）
cd electron
npm run dev
```

**优势**：Python 错误直接在终端显示，可在 VS Code 中调试。

---

### 2. 日志文件持久化

```typescript
// 将 Python stderr 保存到文件
this.process.stderr.on('data', (data) => {
  const logDir = app.getPath('userData');
  const logFile = path.join(logDir, 'python_stderr.log');
  fs.appendFileSync(logFile, data.toString());
});
```

---

### 3. 使用 Wireshark/tcpdump 监控管道（高级）

stdio 本质是文件描述符，可用 `strace`（Linux）或 `Process Monitor`（Windows）监控：

```bash
# Linux
strace -p <python_pid> -e write,read

# Windows
# 使用 Process Monitor 过滤 "bridge.py" 的读写操作
```

---

## 🔗 相关文档

- 技术实施方案：`architecture/银行对账系统-二期 Electron + Python 实施方案.md`
- 产品需求说明书：`architecture/银行对账系统二期-需求说明书.md`
- 打包流程详解：`daily/2026-04-28 Electron + Python 混合应用打包流程详解.md`
- nanobot SDK 指南：`daily/2026-04-28 学习 nanobot Python SDK 完整使用指南.md`

---

## 📝 核心要点总结

| 要点 | 说明 |
|------|------|
| **通信协议** | JSON-RPC 2.0 over stdio（一行一个 JSON 对象） |
| **请求匹配** | 主进程生成唯一 `id`，通过 `pendingRequests` Map 匹配响应 |
| **流式处理** | Python 多次发送 `{type:'token'}` 消息，主进程特殊处理 |
| **路径处理** | 开发环境用相对路径，打包后用 `app.getAppPath()` + `sys._MEIPASS` |
| **错误恢复** | 监听 `exit` 事件，可选自动重启 |
| **性能** | 单请求 ~100ms（Python 启动）+ 实际业务时间；常驻进程后续请求 < 10ms |
| **并发** | 多个请求并发，通过不同 `id` 区分，互不阻塞 |

---

**结论**：Electron + Python 的 IPC 核心是 **"主进程管理 Python 子进程，通过 stdio 传递 JSON-RPC 消息，使用 Promise 封装异步调用"**。这套模式成熟、稳定、跨平台兼容性好，是桌面应用集成 Python 能力的推荐方案。
