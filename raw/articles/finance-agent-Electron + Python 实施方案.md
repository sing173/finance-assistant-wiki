---
name: finance-agent Electron + Python 实施方案
description: finance-agent：Electron 前端 + Python 后端（nanobot SDK）架构设计与实施细节
type: project
tags:
  - bank-recon
  - electron
  - python
  - nanobot
  - architecture
date: 2026-04-28
---

# finance-agent - 二期 Electron + Python 实施方案

## 📋 方案概述

**采用方案**：Electron 前端 + Python 独立子进程（最成熟稳定）

**核心理念**：
- Electron 负责 UI、文件管理、用户体验
- Python 负责 AI 能力（nanobot SDK）、业务逻辑
- 进程间通过 stdio（JSON-RPC）通信，而非 HTTP

---

## 🏗️ 整体架构图

```
┌──────────────────────────────────────────────────────────┐
│                    Electron Main Process                 │
│  (Node.js + Electron API)                                │
│  ┌────────────────────────────────────────────────────┐ │
│  │  IPC Handler                                       │ │
│  │  - ipcMain.handle('reconcile', ...)               │ │
│  │  - ipcMain.handle('parse-pdf', ...)               │ │
│  │  - ipcMain.handle('generate-excel', ...)          │ │
│  └───────────────┬──────────────────────────────────┘ │
│                  │ spawn/stdio通信                      │
│                  │ (JSON-RPC over stdio)               │
│                  ▼                                      │
│  ┌────────────────────────────────────────────────────┐ │
│  │  Python Bridge Process（独立进程）                │ │
│  │  - 启动时加载 nanobot SDK                          │ │
│  │  - 维护 bot 单例（全局）                            │ │
│  │  - 接收 JSON 请求 → 调用 SDK → 返回 JSON 响应      │ │
│  │  - 支持异步流式响应（打字机效果）                   │ │
│  └───────────────┬──────────────────────────────────┘ │
└──────────────────┼─────────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────────┐
│               Electron Renderer Process                  │
│  (React + TypeScript + Vite)                            │
│  ┌────────────────────────────────────────────────────┐ │
│  │  React Components                                  │ │
│  │  ├── FileDropZone      (拖拽上传 PDF/Excel)       │ │
│  │  ├── TransactionTable  (交易表格，可编辑)         │ │
│  │  ├── ReconDashboard    (统计卡片 + 图表)          │ │
│  │  ├── ChatPanel         (Agent 聊天窗口)           │ │
│  │  └── StatusBar         (后端状态指示)             │ │
│  └────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

## 📁 项目结构

```
bank-recon/
├── electron/                          # Electron 主进程
│   ├── package.json                  # Electron + 构建脚本
│   ├── tsconfig.json
│   ├── electron.vite.config.ts       # Vite 构建配置
│   ├── src/
│   │   ├── main.ts                   # Electron 入口
│   │   ├── ipc/
│   │   │   ├── handlers.ts           # IPC 消息处理器
│   │   │   └── pythonBridge.ts       # Python 进程桥接
│   │   ├── services/
│   │   │   ├── fileService.ts        # 文件操作
│   │   │   └── processManager.ts     # Python 进程管理
│   │   └── preload.ts                # 安全上下文隔离
│   └── build/                        # 打包输出
│
├── renderer/                          # Electron 渲染进程（前端）
│   ├── package.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── index.html
│   ├── src/
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── FileDropZone.tsx
│   │   │   ├── TransactionTable.tsx
│   │   │   ├── ReconDashboard.tsx
│   │   │   ├── ChatPanel.tsx
│   │   │   └── StatusBar.tsx
│   │   ├── hooks/
│   │   │   └── usePythonBridge.ts     # 封装 Python 调用
│   │   ├── stores/                   # 状态管理（Zustand）
│   │   └── styles/
│   └── public/
│
├── backend/                           # Python 后端
│   ├── pyproject.toml                # Poetry/PDM 依赖管理
│   ├── requirements.txt
│   ├── .env.example
│   ├── .python-version               # 指定 Python 版本
│   ├── src/
│   │   ├── __init__.py
│   │   ├── bridge.py                 # stdio JSON-RPC 服务器
│   │   ├── bot.py                    # Nanobot 单例管理
│   │   ├── tools/
│   │   │   ├── __init__.py
│   │   │   ├── pdf_parser.py         # PDF 解析工具
│   │   │   ├── excel_builder.py      # Excel 生成工具
│   │   │   ├── reconciler.py         # 对账算法
│   │   │   └── schemas.py            # Pydantic 模型
│   │   ├── skills/                   # nanobot 技能定义
│   │   │   ├── bank-pdf-parser/
│   │   │   │   └── SKILL.md
│   │   │   ├── excel-generator/
│   │   │   │   └── SKILL.md
│   │   │   ├── reconciliation-agent/
│   │   │   │   └── SKILL.md
│   │   │   └── bank-recon-workflow/
│   │   │       └── SKILL.md
│   │   └── config/
│   │       └── default.json          # nanobot 配置
│   ├── tests/                        # 单元测试
│   └── README.md
│
├── scripts/                           # 构建脚本
│   ├── build-electron.sh
│   ├── package-python.sh             # 打包 Python 环境
│   └── dist.sh                       # 完整打包
│
├── .github/                           # CI/CD
│   └── workflows/
│       └── build.yml
│
├── .env.example                       # 环境变量模板
├── .gitignore
└── README.md
```

---

## 🔌 通信协议设计（关键）

### 为什么不用 HTTP？

- ❌ 端口占用（用户可能冲突）
- ❌ 网络栈开销（localhost 仍有 TCP/IP 开销）
- ❌ 进程管理复杂（需要 uvicorn 服务管理）
- ✅ **stdio + JSON-RPC 更轻量、更可靠**

### JSON-RPC 2.0 协议

**请求格式**：
```json
{
  "jsonrpc": "2.0",
  "id": "uuid-1234",
  "method": "reconcile",
  "params": {
    "pdf_path": "/path/to/statement.pdf",
    "ledger_path": "/path/to/ledger.xlsx",
    "output_path": "/path/to/result.xlsx"
  }
}
```

**响应格式**：
```json
{
  "jsonrpc": "2.0",
  "id": "uuid-1234",
  "result": {
    "success": true,
    "matched_count": 42,
    "unreconciled_bank": 3,
    "unreconciled_ledger": 2,
    "excel_path": "/path/to/result.xlsx",
    "message": "对账完成"
  }
}
```

**错误响应**：
```json
{
  "jsonrpc": "2.0",
  "id": "uuid-1234",
  "error": {
    "code": -32603,
    "message": "PDF 解析失败：文件格式不支持",
    "data": {
      "pdf_path": "/path/to/file.pdf"
    }
  }
}
```

**流式响应（Agent 聊天模式）**：
```json
{
  "jsonrpc": "2.0",
  "id": "uuid-5678",
  "method": "chat_stream",
  "params": {
    "message": "帮我分析一下流水"
  }
}
```

Python 侧持续发送：
```json
{"jsonrpc":"2.0","id":"uuid-5678","result":{"type":"token","content":"正在"}}
{"jsonrpc":"2.0","id":"uuid-5678","result":{"type":"token","content":"解析"}}
{"jsonrpc":"2.0","id":"uuid-5678","result":{"type":"token","content":"..."}}
{"jsonrpc":"2.0","id":"uuid-5678","result":{"type":"done","content":"完成"}}
```

---

## 🐍 Python 后端详细设计

### 1. Python 进程启动

```python
# backend/src/bridge.py
import sys
import json
import asyncio
from pathlib import Path

class JSONRPCServer:
    """stdio 上的 JSON-RPC 服务器"""
    
    def __init__(self):
        self.bot = None
        self.methods = {
            "reconcile": self.handle_reconcile,
            "parse_pdf": self.handle_parse_pdf,
            "generate_excel": self.handle_generate_excel,
            "chat": self.handle_chat,
            "health": self.handle_health,
        }
    
    async def initialize(self):
        """初始化 nanobot agent（懒加载，首次调用时初始化）"""
        from bot import get_bot
        self.bot = await get_bot()
        print(json.dumps({
            "jsonrpc": "2.0",
            "result": {"status": "ready"}
        }), flush=True)
    
    async def handle_reconcile(self, params: dict):
        """处理对账请求"""
        pdf = params["pdf_path"]
        ledger = params["ledger_path"]
        output = params.get("output_path", "output.xlsx")
        
        # 调用 nanobot SDK
        from tools.reconciler import reconcile_workflow
        result = await reconcile_workflow(
            bot=self.bot,
            pdf_path=pdf,
            ledger_path=ledger,
            output_path=output
        )
        
        return {
            "success": True,
            "matched_count": result.matched_count,
            "unreconciled_bank": len(result.unreconciled_bank),
            "unreconciled_ledger": len(result.unreconciled_ledger),
            "excel_path": output,
            "suspicious_count": len(result.suspicious)
        }
    
    async def handle_chat(self, params: dict):
        """Agent 聊天（非流式）"""
        message = params["message"]
        session_key = params.get("session_key", "electron:default")
        
        result = await self.bot.run(
            message,
            session_key=session_key
        )
        
        return {"content": result.content}
    
    async def serve(self):
        """主循环：读取 stdin → 处理 → 写入 stdout"""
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
        
        while True:
            line = await reader.readline()
            if not line:
                break
            
            try:
                request = json.loads(line.decode('utf-8'))
                response = await self.dispatch(request)
                writer.write((json.dumps(response) + '\n').encode('utf-8'))
                await writer.drain()
            except Exception as e:
                error_response = {
                    "jsonrpc": "2.0",
                    "id": request.get("id"),
                    "error": {
                        "code": -32603,
                        "message": str(e)
                    }
                }
                writer.write((json.dumps(error_response) + '\n').encode('utf-8'))
                await writer.drain()

async def main():
    server = JSONRPCServer()
    await server.serve()

if __name__ == "__main__":
    asyncio.run(main())
```

### 2. Bot 单例管理

```python
# backend/src/bot.py
from nanobot import Nanobot
from typing import Optional

_bot: Optional[Nanobot] = None

async def get_bot() -> Nanobot:
    """获取或创建 nanobot 单例"""
    global _bot
    if _bot is None:
        # 读取配置（从打包资源或 workspace）
        import os
        workspace = os.path.dirname(os.path.dirname(__file__))
        _bot = Nanobot.from_config(workspace=workspace)
    return _bot
```

### 3. 工具实现

```python
# backend/src/tools/pdf_parser.py
from nanobot.agent.tools.base import Tool, tool_parameters
from pydantic import BaseModel
from typing import List
import pymupdf  # 保持一期实现

class TransactionModel(BaseModel):
    date: str
    amount: float
    counterparty: str
    description: str
    reference_number: str = None

@tool_parameters({
    "type": "object",
    "properties": {
        "filepath": {"type": "string", "description": "PDF 文件路径"}
    },
    "required": ["filepath"]
})
class BankPDFParserTool(Tool):
    """银行 PDF 解析工具（nanobot 可直接调用）"""
    
    @property
    def name(self) -> str:
        return "bank_pdf_parser"
    
    @property
    def description(self) -> str:
        return "解析银行对账单 PDF，提取交易记录"
    
    async def execute(self, filepath: str) -> str:
        # 一期实现
        transactions = parse_pdf_with_pymupdf(filepath)
        return json.dumps([t.model_dump() for t in transactions])
```

### 4. 技能定义（复用一期）

```markdown
# backend/src/skills/bank-pdf-parser/SKILL.md
---
name: bank-pdf-parser
description: 解析银行对账单 PDF 文件，提取标准化交易记录
triggers:
  - "解析.*PDF"
  - "读取.*银行流水"
---

## 能力

提取字段：日期、金额、对方户名、摘要、流水号、余额。

## 工具调用

调用 `bank_pdf_parser` 工具，传入 `filepath` 参数。

## 输出格式

JSON 数组：
```json
[
  {
    "date": "2025-03-15",
    "amount": -1234.56,
    "counterparty": "支付宝",
    "description": "转账支出",
    "reference_number": "202503151234567890"
  }
]
```
```

---

## ⚡ Electron 主进程设计

### 1. Python 进程管理器

```typescript
// electron/src/services/processManager.ts
import { spawn, ChildProcess } from 'child_process';
import { EventEmitter } from 'events';

export class PythonProcessManager extends EventEmitter {
  private process: ChildProcess | null = null;
  private pendingRequests: Map<string, {
    resolve: (value: any) => void;
    reject: (error: any) => void;
  }> = new Map();
  private requestId = 0;

  async start(): Promise<void> {
    return new Promise((resolve, reject) => {
      // 启动 Python 桥接进程
      this.process = spawn(
        process.execPath, // Python 解释器路径（可选：从配置读取）
        ['-u', '-c', `import bridge; import asyncio; asyncio.run(bridge.main())`],
        {
          cwd: path.join(__dirname, '..', '..', 'backend'),
          env: { ...process.env, PYTHONUNBUFFERED: '1' }
        }
      );

      // 处理 Python 输出
      let buffer = '';
      this.process.stdout?.on('data', (data) => {
        buffer += data.toString();
        const lines = buffer.split('\n');
        buffer = lines.pop() || '';
        
        for (const line of lines) {
          if (line.trim()) {
            try {
              const response = JSON.parse(line);
              this.handleResponse(response);
            } catch (e) {
              console.error('Invalid JSON from Python:', line);
            }
          }
        }
      });

      this.process.stderr?.on('data', (data) => {
        console.error('[Python]', data.toString());
      });

      this.process.on('close', (code) => {
        this.emit('exit', code);
        this.rejectAll(new Error(`Python process exited with code ${code}`));
      });

      // 等待就绪
      setTimeout(() => resolve(), 2000);
    });
  }

  private handleResponse(response: any) {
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

  async call(method: string, params: object = {}): Promise<any> {
    if (!this.process || this.process.exitCode !== null) {
      throw new Error('Python process not running');
    }

    const id = String(++this.requestId);
    const request = {
      jsonrpc: '2.0',
      id,
      method,
      params
    };

    return new Promise((resolve, reject) => {
      this.pendingRequests.set(id, { resolve, reject });
      this.process!.stdin!.write(JSON.stringify(request) + '\n');
    });
  }

  stop(): void {
    this.process?.kill('SIGTERM');
  }

  private rejectAll(error: Error): void {
    for (const [id, pending] of this.pendingRequests) {
      pending.reject(error);
    }
    this.pendingRequests.clear();
  }
}
```

### 2. IPC 处理器

```typescript
// electron/src/ipc/handlers.ts
import { ipcMain } from 'electron';
import { PythonProcessManager } from '../services/processManager';

const python = new PythonProcessManager();

// 启动时初始化 Python 进程
app.whenReady().then(async () => {
  await python.start();
});

// IPC 处理器
ipcMain.handle('reconcile', async (event, options) => {
  return python.call('reconcile', options);
});

ipcMain.handle('parse-pdf', async (event, filepath: string) => {
  return python.call('parse_pdf', { filepath });
});

ipcMain.handle('generate-excel', async (event, data: any) => {
  return python.call('generate_excel', data);
});

ipcMain.handle('chat', async (event, message: string, sessionKey?: string) => {
  return python.call('chat', { message, session_key: sessionKey });
});
```

### 3. 预加载脚本（安全隔离）

```typescript
// electron/src/preload.ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {
  reconcile: (options: any) =>
    ipcRenderer.invoke('reconcile', options),
  
  parsePdf: (filepath: string) =>
    ipcRenderer.invoke('parse-pdf', filepath),
  
  chat: (message: string, sessionKey?: string) =>
    ipcRenderer.invoke('chat', message, sessionKey),
  
  onPythonExit: (callback: (code: number) => void) => {
    ipcRenderer.on('python-exit', (_event, code) => callback(code));
  }
});

// 类型声明
declare global {
  interface Window {
    electronAPI: {
      reconcile: (options: any) => Promise<any>;
      parsePdf: (filepath: string) => Promise<any>;
      chat: (message: string, sessionKey?: string) => Promise<any>;
      onPythonExit: (callback: (code: number) => void) => void;
    };
  }
}
```

---

## 🎨 React 前端组件设计

### 1. 文件拖拽区

```typescript
// renderer/src/components/FileDropZone.tsx
import React, { useCallback } from 'react';
import { useDropzone } from 'react-dropzone';

interface FileDropZoneProps {
  onPdfDrop: (file: File) => void;
  onLedgerDrop: (file: File) => void;
}

export const FileDropZone: React.FC<FileDropZoneProps> = ({
  onPdfDrop,
  onLedgerDrop
}) => {
  const onDrop = useCallback((acceptedFiles: File[]) => {
    for (const file of acceptedFiles) {
      if (file.name.toLowerCase().endsWith('.pdf')) {
        onPdfDrop(file);
      } else if (file.name.match(/\.(xlsx|xls)$/)) {
        onLedgerDrop(file);
      }
    }
  }, [onPdfDrop, onLedgerDrop]);

  const { getRootProps, getInputProps, isDragActive } = useDropzone({
    onDrop,
    accept: {
      'application/pdf': ['.pdf'],
      'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet': ['.xlsx'],
      'application/vnd.ms-excel': ['.xls']
    }
  });

  return (
    <div {...getRootProps()} className="dropzone">
      <input {...getInputProps()} />
      {isDragActive ? (
        <p>释放文件以上传...</p>
      ) : (
        <p>拖拽银行流水 PDF 和台账 Excel 到此处</p>
      )}
    </div>
  );
};
```

### 2. 对账仪表盘

```typescript
// renderer/src/components/ReconDashboard.tsx
import React from 'react';
import { Card, Row, Col, Statistic, Progress } from 'antd';
import { Pie } from '@ant-design/charts';

interface ReconDashboardProps {
  stats: {
    matched: number;
    unreconciledBank: number;
    unreconciledLedger: number;
    suspicious: number;
    total: number;
  };
}

export const ReconDashboard: React.FC<ReconDashboardProps> = ({ stats }) => {
  const matchRate = (stats.matched / stats.total * 100).toFixed(1);
  
  const data = [
    { type: '已匹配', value: stats.matched },
    { type: '银行未达', value: stats.unreconciledBank },
    { type: '台账未达', value: stats.unreconciledLedger },
    { type: '可疑', value: stats.suspicious },
  ];

  return (
    <Row gutter={16}>
      <Col span={6}>
        <Card>
          <Statistic title="总交易数" value={stats.total} />
        </Card>
      </Col>
      <Col span={6}>
        <Card>
          <Statistic title="匹配数" value={stats.matched} />
        </Card>
      </Col>
      <Col span={6}>
        <Card>
          <Statistic title="匹配率" value={matchRate} suffix="%" />
        </Card>
      </Col>
      <Col span={6}>
        <Card>
          <Statistic title="未达账项" value={stats.unreconciledBank + stats.unreconciledLedger} />
        </Card>
      </Col>
      <Col span={24}>
        <Card title="对账分布">
          <Pie data={data} angleField="value" colorField="type" />
        </Card>
      </Col>
    </Row>
  );
};
```

### 3. 聊天窗口

```typescript
// renderer/src/components/ChatPanel.tsx
import React, { useState, useRef, useEffect } from 'react';
import { Input, Button, message, Spin } from 'antd';
import { SendOutlined } from '@ant-design/icons';

export const ChatPanel: React.FC = () => {
  const [messages, setMessages] = useState<Array<{role: 'user'|'agent', content: string}>>([]);
  const [input, setInput] = useState('');
  const [loading, setLoading] = useState(false);
  const messagesEnd = useRef<HTMLDivElement>(null);

  const sendMessage = async () => {
    if (!input.trim()) return;
    
    const userMsg = { role: 'user' as const, content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput('');
    setLoading(true);

    try {
      const result = await window.electronAPI.chat(input, 'chat:default');
      setMessages(prev => [...prev, { role: 'agent', content: result.content }]);
    } catch (error: any) {
      message.error(`调用失败: ${error.message}`);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="chat-panel">
      <div className="messages">
        {messages.map((msg, i) => (
          <div key={i} className={`message ${msg.role}`}>
            {msg.content}
          </div>
        ))}
        {loading && <Spin />}
        <div ref={messagesEnd} />
      </div>
      <div className="input-area">
        <Input
          value={input}
          onChange={e => setInput(e.target.value)}
          onPressEnter={sendMessage}
          placeholder="询问 Agent 关于对账的问题..."
        />
        <Button icon={<SendOutlined />} onClick={sendMessage} />
      </div>
    </div>
  );
};
```

---

## 🛠️ 开发环境配置

### 1. 依赖安装

```bash
# 后端 Python
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"     # 安装 nanobot + 开发依赖

# 前端
cd renderer
npm install

# Electron 主进程
cd electron
npm install
```

### 2. 开发启动

```bash
# 终端 1：启动 Python 后端（调试用）
cd backend
python src/bridge.py

# 终端 2：启动 Electron
cd electron
npm run dev
```

### 3. 热重载配置

```json
// electron/package.json scripts
{
  "scripts": {
    "dev": "electron-vite dev",
    "build": "electron-vite build",
    "preview": "electron-vite preview"
  }
}
```

---

## 📦 打包发布策略

### 方案 A：使用 `electron-builder`（推荐）

```json
// electron/package.json
{
  "name": "bank-recon",
  "version": "1.0.0",
  "main": "dist/main/main.js",
  "build": {
    "appId": "com.bankrecon.app",
    "productName": "银行对账助手",
    "directories": {
      "output": "release"
    },
    "files": [
      "dist/**/*",
      "backend/**/*",  // 捆绑 Python 代码
      "node_modules/**/*"
    ],
    "extraResources": [
      {
        "from": "backend/venv/Lib/site-packages",  // Windows: 打包 Python 依赖
        "to": "python/lib"
      }
    ],
    "mac": {
      "target": ["dmg", "zip"],
      "category": "public.app-category.finance"
    },
    "win": {
      "target": ["nsis", "portable"]
    },
    "linux": {
      "target": ["AppImage", "deb"]
    }
  }
}
```

### 方案 B：Python 环境分离（用户已安装 Python）

```bash
# 打包时不捆绑 Python，要求用户预装
npm run build
# 生成 .exe/.dmg，运行时检查 python3 是否存在
```

**推荐方案 A**：捆绑最小化 Python 环境（约 50MB），用户体验好。

---

## 🚀 核心流程示例

### 完整对账流程（前端 → 后端）

```typescript
// renderer/src/hooks/useReconciliation.ts
export const useReconciliation = () => {
  const [status, setStatus] = useState<'idle'|'processing'|'done'|'error'>('idle');
  const [progress, setProgress] = useState<string[]>([]);

  const reconcile = async (pdf: string, ledger: string, output: string) => {
    setStatus('processing');
    setProgress(['开始对账...']);
    
    try {
      // 1. 调用 Python 后端
      const result = await window.electronAPI.reconcile({
        pdf_path: pdf,
        ledger_path: ledger,
        output_path: output
      });
      
      setProgress(prev => [...prev, '✅ 对账完成']);
      setStatus('done');
      
      // 2. 加载生成的 Excel
      loadExcel(result.excel_path);
      
      return result;
    } catch (error: any) {
      setStatus('error');
      message.error(`对账失败: ${error.message}`);
    }
  };

  return { reconcile, status, progress };
};
```

### 流式聊天（Agent 模式）

```typescript
// renderer/src/components/ChatPanel.tsx（流式版本）
const sendMessageStream = async () => {
  const id = uuid();
  
  // 启动流式请求
  window.electronAPI.chatStream(message, (chunk) => {
    // 增量更新 UI
    setMessages(prev => prev.map(msg =>
      msg.id === id
        ? { ...msg, content: msg.content + chunk }
        : msg
    ));
  });
};
```

---

## 🐛 调试与错误处理

### 1. Python 进程崩溃恢复

```typescript
// electron/src/services/processManager.ts
python.on('exit', (code) => {
  if (code !== 0) {
    message.error(`Python 后端异常退出，代码: ${code}`);
    // 自动重启
    setTimeout(() => python.start(), 2000);
  }
});
```

### 2. 日志收集

```typescript
// 将 Python stderr 转发到 Electron 主进程日志
python.process.stderr.on('data', (data) => {
  log.error('[Python]', data.toString());
});
```

### 3. 开发调试

```bash
# Electron 开发者工具
npm run dev  # 自动打开 DevTools

# Python 调试（VS Code）
# 在 backend/ 配置 launch.json，附加到进程
```

---

## 🔐 安全性考虑

### 1. 文件路径验证

```typescript
// electron/src/services/fileService.ts
import { resolve, isAbsolute } from 'path';

export function validatePath(path: string, allowedDir: string): boolean {
  const resolved = resolve(path);
  return resolved.startsWith(allowedDir);
}
```

### 2. IPC 消息验证

```typescript
// 使用 Zod 验证 IPC 参数
import { z } from 'zod';

const reconcileSchema = z.object({
  pdf_path: z.string().endsWith('.pdf'),
  ledger_path: z.string().endsWith('.xlsx'),
  output_path: z.string().optional()
});
```

### 3. Python 子进程沙箱（可选）

```python
# 限制 Python 可访问的目录
import os
os.chdir(allowed_workspace)
```

---

## 📊 性能优化

### 1. 进程池（避免重复启动）

```typescript
// 维护 Python 进程池，支持并发请求
class PythonPool {
  private processes: PythonProcessManager[] = [];
  
  async acquire(): Promise<PythonProcessManager> {
    if (this.processes.length > 0) {
      return this.processes.pop()!;
    }
    const proc = new PythonProcessManager();
    await proc.start();
    return proc;
  }
  
  release(proc: PythonProcessManager): void {
    this.processes.push(proc);
  }
}
```

### 2. 缓存 Bot 实例

```python
# backend/src/bot.py - 全局单例
_bot: Optional[Nanobot] = None

async def get_bot():
    global _bot
    if _bot is None:
        _bot = Nanobot.from_config()
    return _bot
```

### 3. 懒加载技能

仅在首次调用时加载对应技能，减少启动时间。

---

## 🎯 开发里程碑

### Week 1-2：基础设施
- [ ] Electron + React + TypeScript 脚手架
- [ ] Python 后端基础架构（bridge.py + bot.py）
- [ ] stdio JSON-RPC 通信打通（Hello World）
- [ ] 进程管理（启动/停止/重启/日志）
- [ ] IPC 安全配置（contextBridge）

### Week 3-4：一期功能移植
- [ ] `bank_pdf_parser` 工具（一期代码）
- [ ] `excel_builder` 工具
- [ ] `reconciler` 核心算法
- [ ] 前端文件拖拽上传
- [ ] 解析结果展示（表格）
- [ ] Excel 导出功能

### Week 5-6：聊天功能
- [ ] Agent 聊天窗口 UI
- [ ] 流式响应支持
- [ ] Session 管理（多对话隔离）
- [ ] 聊天历史持久化

### Week 7-8：打磨与打包
- [ ] 错误处理与恢复
- [ ] 进度指示（进度条）
- [ ] 打包测试（Windows/macOS）
- [ ] 用户文档
- [ ] Beta 测试

---

## ⚠️ 潜在风险与对策

| 风险 | 影响 | 对策 |
|------|------|------|
| Python 进程意外退出 | 高 | 自动重启 + 错误提示 |
| 进程间通信死锁 | 中 | 设置超时（10s）+ 请求队列 |
| 打包体积过大（>200MB） | 中 | 使用 PyInstaller 排除未用模块 |
| GIL 导致并发瓶颈 | 低 | 并发请求走进程池 |
| 不同平台路径差异 | 中 | 统一使用 `path` 模块，测试三平台 |

---

## 📚 相关资源

- Electron 官方文档：https://www.electronjs.org/docs
- Node.js `child_process`：https://nodejs.org/api/child_process.html
- JSON-RPC 2.0 规范：https://www.jsonrpc.org/specification
- nanobot SDK 文档：`docs/python-sdk.md`
- 一期实施方案：`architecture/银行对账系统-一期实施方案.md`

---

**总结**：Electron + Python 子进程 + stdio JSON-RPC 是最成熟、最稳定的方案。核心设计原则：**Electron 负责 UI，Python 负责 AI**，两者通过轻量级 RPC 协议解耦，既保证了开发效率，又获得了跨平台桌面应用的完整能力。
