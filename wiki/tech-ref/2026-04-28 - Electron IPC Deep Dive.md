---
title: Electron 主进程与 Python 进程的 IPC 交互详解
type: tech-ref
created: 2026-04-28
updated: 2026-04-28
tags: [electron, python, ipc, json-rpc, inter-process-communication, architecture]
source: raw/articles/2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解.md
---

# Electron 主进程与 Python 进程的 IPC 交互详解

**来源**：[原始文档](raw/articles/2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解.md)  
**日期**：2026-04-28

## What

本文详细拆解 **finance-agent** 中 Electron 主进程与 Python 子进程之间的完整通信机制 —— 从用户点击按钮到 Python 执行完成返回结果的**11 步调用链**。

## Why in this project

IPC（进程间通信）是 finance-agent 的**核心基础设施**。前端 UI（Electron）和后端 AI（Python）必须可靠、高效地通信。理解此机制对调试、优化、扩展功能至关重要。

## Key Points

### 1. 三层进程架构总览

```
┌─────────────────────────────────────────────────────────────┐
│                    Renderer Process (React)                │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Component: FileDropZone                               │ │
│  │  → window.electronAPI.reconcile({...})                │ │
│  └────────────────────────┬───────────────────────────────┘ │
│                           │ contextBridge (安全桥接)        │
│                           ▼                                │
└───────────────────────────┼──────────────────────────────────┘
                            │ IPC (Main ↔ Renderer)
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
└───────────────────────────┼───────────────────────────────────┘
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

### 2. 完整 11 步调用链（以"开始对账"为例）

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

### 3. PythonProcessManager 核心实现（⭐⭐⭐）

**请求匹配机制**：
```typescript
export class PythonProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private pendingRequests = new Map<string | number, {
    resolve: (value: any) => void;
    reject: (error: any) => void;
  }>();
  private requestId = 0;
  private stdoutBuffer = '';

  async call(method: string, params: any = {}): Promise<any> {
    const id = ++this.requestId;
    const request = { jsonrpc: '2.0', id, method, params };

    // 创建 Promise，resolve/reject 暂存
    const promise = new Promise<any>((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject });
    });

    // 写入 stdin（必须加换行符，Python readline 才能识别）
    this.process.stdin!.write(JSON.stringify(request) + '\n');

    // 超时保护（10秒）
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
          this.handleResponse(response);  // 通过 id 匹配 pendingRequests
        } catch (e) {
          console.error('Invalid JSON from Python:', line);
        }
      }
    }
  }
}
```

**关键设计**：
- `pendingRequests` Map 存储未完成的 Promise，通过唯一 `id` 匹配响应
- `handleStdout` 按行解析（`\n` 分隔），使用 buffer 拼接解决数据分片问题
- `PYTHONUNBUFFERED=1` 环境变量确保 Python 输出立即刷新（不缓冲）
- 超时保护：`Promise.race([promise, timeout])`，10 秒超时

### 4. Python 侧 JSON-RPC 服务器（bridge.py）

```python
import sys, json, asyncio, logging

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
        """主循环：读取 stdin → 处理 → 写入 stdout"""
        loop = asyncio.get_event_loop()
        reader = asyncio.StreamReader()
        protocol = asyncio.StreamReaderProtocol(reader)
        await loop.connect_read_pipe(lambda: protocol, sys.stdin)

        writer_transport, writer_protocol = await loop.connect_write_pipe(
            asyncio.StreamWriterProtocol, sys.stdout
        )
        writer = asyncio.StreamWriter(writer_transport, writer_protocol, None, loop)

        await self.initialize()  # 懒加载 nanobot

        while True:
            chunk = await reader.read(1024)
            if not chunk:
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
```

**关键点**：
- 使用 `asyncio.StreamReader` 非阻塞读取 stdin
- 每行一个 JSON 对象（`\n` 分隔），便于流式解析
- `handle_request` 统一异常捕获，返回 JSON-RPC error 对象
- 懒加载：`Nanobot.from_config()` 在首次请求时初始化（而非启动时）

### 5. 流式响应（Agent 聊天模式）

**Python 侧**（多次写入 stdout）：
```python
async def handle_chat_stream(self, params: dict):
    message = params['message']
    session_key = params.get('session_key', 'electron:default')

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

**主进程侧**（特殊处理流式响应）：
```typescript
callStream('chat', {message: '你好'}, {
  onToken: (token) => {
    event.sender.send('chat-token', token);  // 实时转发到渲染进程
  },
  onDone: (full) => {
    resolve({ content: full });
  }
});
```

**渲染进程侧**（监听 token 事件）：
```typescript
window.electronAPI.onChatToken((token: string) => {
  setMessages(prev => [...prev, {role: 'agent', content: token}]);
});
```

### 6. 错误处理与恢复

**Python 进程崩溃**：
```typescript
python.process.on('exit', (code) => {
  console.error(`Python 进程崩溃，代码: ${code}`);
  emit('python-status', 'offline');
  // 自动重启（可选）
  setTimeout(() => python.restart(), 2000);
});
```

**请求超时**：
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

**Python 异常透传**：
```python
try:
    result = await self.methods[method](params)
    return {'jsonrpc': '2.0', 'id': request_id, 'result': result}
except ValueError as e:
    return {
        'jsonrpc': '2.0', 'id': request_id, 'error': {
            'code': -32000, 'message': str(e), 'data': {'type': 'value_error'}
        }
    }
except Exception as e:
    logger.error(f'未捕获异常: {e}', exc_info=True)
    return {'jsonrpc': '2.0', 'id': request_id, 'error': {'code': -32603, 'message': '内部错误'}}
```

### 7. 常见问题与陷阱

#### 陷阱 1：Python 输出缓冲导致延迟

**现象**：Python 打印了日志，但 Electron 半天收不到  
**原因**：Python 默认行缓冲（或全缓冲），`print()` 不立即刷新  
**解决**：
```typescript
env: { ...process.env, PYTHONUNBUFFERED: '1' }
```
或 Python 代码：
```python
import sys
sys.stdout.reconfigure(line_buffering=True)  # Python 3.7+
```

#### 陷阱 2：stdout 数据分片（一行被分成多次）

**现象**：`{"jsonrpc":"2.0","id":` 和 `"result":{...}}` 分成两次 `data` 事件  
**原因**：操作系统管道缓冲区大小限制（通常 64KB）  
**解决**：使用 buffer 拼接（见 `handleStdout` 实现）

#### 陷阱 3：Python 进程启动慢（2-5秒）

**解决**：
1. **进程常驻**：Electron 启动时启动 Python，一直保持运行
2. **懒加载**：首次调用 `Nanobot.from_config()` 时初始化
3. **预热**：启动后立即发 `health` 请求触发初始化

#### 陷阱 4：死锁（双方都在等待）

**场景**：Python 等待 Electron 响应，Electron 等待 Python 响应  
**原因**：双向同步调用  
**解决**：单向通信 —— Python 只写 stdout，不读 stdin（除非需要配置）

#### 陷阱 5：JSON 序列化问题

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

## 性能与并发

**单请求耗时**：~100ms（Python 启动）+ 实际业务时间；进程常驻后续请求 < 10ms

**并发支持**：`pendingRequests` Map 存储多个 Promise，每个请求有唯一 `id`，响应通过 `id` 精确匹配 —— 多个请求并发互不阻塞。

## 调试技巧

### 开发环境独立调试

```bash
# 终端 1：单独运行 Python 后端
cd python && source .venv/bin/activate
python src/bridge.py
# 测试：echo '{"jsonrpc":"2.0","id":1,"method":"health"}' | python src/bridge.py

# 终端 2：运行 Electron（连接到已启动的 Python）
cd electron && npm run dev
```

**优势**：Python 错误直接在终端显示，可在 VS Code 中调试。

### 日志文件持久化

```typescript
this.process.stderr.on('data', (data) => {
  const logDir = app.getPath('userData');
  const logFile = path.join(logDir, 'python_error.log');
  fs.appendFileSync(logFile, data.toString());
});
```

### 使用 Wireshark/strace 监控管道

```bash
# Linux
strace -p <python_pid> -e write,read
```

## 关键设计决策

### Q1：为什么用 `ipcRenderer.invoke()` 而不是 `send` + `on`？

| 方式 | 代码复杂度 | 自动匹配 | 错误处理 |
|------|-----------|---------|---------|
| `invoke()` | 简单（1 行） | ✅ 自动 `uuid` | ✅ Promise reject |
| `send` + `on` | 复杂（需手动管理 `messageId`） | ❌ 手动 | ❌ 易漏处理 |

**结论**：`invoke()` 更简洁、安全，推荐。

### Q2：为什么用 stdio 而不是 HTTP？

| 维度 | stdio (JSON-RPC) | HTTP (localhost:5678) |
|------|-----------------|---------------------|
| 端口占用 | ❌ 无 | ✅ 需占用端口（可能冲突） |
| 网络开销 | ❌ 无 | ✅ TCP/IP 栈（即使 localhost） |
| 进程管理 | ✅ 随主进程启停 | ❌ 需独立管理生命周期 |
| 调试 | ⚠️ 需查看 stdout | ✅ curl/postman 直接测试 |
| 打包 | ✅ 简单（无端口） | ⚠️ 需确保端口可用 |

**选择 stdio**：无端口冲突、进程生命周期绑定、更轻量。

### Q3：如何支持多个并发请求？

`PythonProcessManager.pendingRequests` 使用 Map 存储多个 Promise：
```typescript
// 同时发起 2 个请求
const p1 = python.call('reconcile', options1);  // id=1
const p2 = python.call('parse_pdf', options2);  // id=2
// Python 返回顺序可能不同，通过 id 精确匹配
```

### Q4：为什么不用 WebSocket 或 Unix Domain Socket？

- **WebSocket**：需要额外库、端口、握手协议，过度复杂
- **Unix Domain Socket**：跨平台支持不一致（Windows 命名管道不同）
- **stdio**：最简单、跨平台一致、无外部依赖

## 相关链接

- 本页来源：[[2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解]]
- 技术实施方案：[[finance-agent - Electron + Python 实施方案]]
- 打包流程：[[2026-04-28 - Electron + Python Packaging]]
- nanobot SDK：[[2026-04-28 - nanobot Python SDK]]

---

**维护状态**：✅ 活跃（核心基础设施）  
**最后验证**：2026-04-28  
**相关组件**：`PythonProcessManager`、`bridge.py`、`ipc/handlers.ts`
