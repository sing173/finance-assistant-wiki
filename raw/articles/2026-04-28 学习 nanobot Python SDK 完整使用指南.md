---
title: 2026-04-28 学习 nanobot Python SDK 完整使用指南
date: 2026-04-28
type: daily-note
tags: [nanobot, python-sdk, ai-agent, tutorial]
---

# 2026-04-28 学习 nanobot Python SDK 完整使用指南

## 📋 问题背景

用户想了解如何使用 **nanobot Python SDK** 将 nanobot 作为库嵌入到自己的项目中（而不是通过 CLI 命令行使用），特别是为后续的银行对账系统二期 Tauri 桌面应用做准备。

> **核心问题**：如何用 Python 代码直接调用 nanobot 的 AI 能力，实现程序化控制？

---

## ✅ 核心答案总结

### 最简单的用法（3 行代码）

```python
import asyncio
from nanobot import Nanobot

async def main():
    bot = Nanobot.from_config()  # 读取 ~/.nanobot/config.json
    result = await bot.run("帮我解析这张银行流水PDF")
    print(result.content)        # 获取最终回复

asyncio.run(main())
```

**关键入口**：
- `Nanobot.from_config()` — 初始化（`nanobot/nanobot.py:36-89`）
- `await bot.run(message)` — 发送消息
- 返回 `RunResult` 对象，包含 `content`（最终回复）

---

## 🔍 详细技术解析

### 1. SDK 初始化方式

#### 方式 A：默认配置
```python
bot = Nanobot.from_config()
# 自动读取 ~/.nanobot/config.json
# workspace 使用配置文件中的路径
```

#### 方式 B：自定义配置和 workspace
```python
bot = Nanobot.from_config(
    config_path="~/.nanobot/config.json",
    workspace="/my/custom/project"
)
```

#### 底层发生了什么（`nanobot.py:36-89`）

```
1. 读取 JSON 配置文件
   ↓
2. Pydantic 验证 + 环境变量解析（${VAR} 语法）
   ↓
3. 根据 model 字段匹配 LLM provider（Anthropic/OpenAI/Azure…）
   ↓
4. 创建 AgentLoop 并注入所有子系统：
   ├── MessageBus（消息队列）
   ├── ToolRegistry（15+ 内置工具自动注册）
   ├── SessionManager（会话持久化）
   ├── MemoryStore（三层记忆系统）
   ├── ContextBuilder（提示词组装）
   ├── MCP 服务器连接
   └── SkillsLoader（技能加载）
```

---

### 2. 会话隔离（session_key）

```python
# 独立对话（互不干扰）
await bot.run("你好", session_key="user:alice")
await bot.run("我叫 Alice", session_key="user:alice")

await bot.run("你好", session_key="user:bob")  # Bob 的历史独立

# 继续同一对话
await bot.run("还记得我吗？", session_key="user:alice")
# → "记得，你是 Alice"
```

**作用**：不同 `session_key` 对应不同的会话历史文件（存储在 `<workspace>/sessions/<key>.jsonl`）

---

### 3. 生命周期钩子（Hooks）

Hooks 让你在不修改 nanobot 源码的情况下，观察和干预 agent 运行。

#### Hook 生命周期表

| 方法 | 触发时机 |
|------|----------|
| `wants_streaming()` | 每次迭代前，返回 `True` 启用流式 |
| `before_iteration(context)` | LLM 调用前 |
| `on_stream(context, delta)` | 每个 token 流出时 |
| `on_stream_end(context, resuming)` | 流式结束 |
| `before_execute_tools(context)` | 工具执行前 ⭐ |
| `after_iteration(context)` | 每次迭代后 |
| `finalize_content(context, content)` | 最终输出前（可修改内容） |

#### Hook 上下文 `AgentHookContext` 字段

```python
context.iteration          # int: 当前迭代次数
context.messages          # list: 发送给 LLM 的消息列表
context.response          # LLMResponse 对象
context.usage             # dict: token 使用量 {"input": 123, "output": 456}
context.tool_calls        # list[ToolCallRequest]: 待执行工具
context.tool_results      # list: 工具执行结果
context.final_content     # str: 最终文本
context.stop_reason       # str: 结束原因
```

#### 示例 1：审计工具调用（最实用）

```python
from nanobot.agent import AgentHook, AgentHookContext

class AuditHook(AgentHook):
    def __init__(self):
        super().__init__()
        self.calls = []
    
    async def before_execute_tools(self, context: AgentHookContext):
        for tc in context.tool_calls:
            self.calls.append(tc.name)
            print(f"[audit] 工具: {tc.name}({tc.arguments})")

# 使用
hook = AuditHook()
result = await bot.run("列出 /tmp 的文件", hooks=[hook])
print(f"调用的工具: {hook.calls}")  # → ['list_dir', 'read_file']
```

#### 示例 2：流式输出（打字机效果）

```python
class StreamingHook(AgentHook):
    def wants_streaming(self) -> bool:
        return True  # 启用流式
    
    async def on_stream(self, context: AgentHookContext, delta: str):
        print(delta, end="", flush=True)

result = await bot.run("写一篇短文", hooks=[StreamingHook()])
```

---

### 4. 内置工具（自动注册，无需配置）

| 工具名 | 用途 | 文件位置 |
|--------|------|---------|
| `read_file` | 读取文件（txt/pdf/docx/xlsx/图片） | `agent/tools/filesystem.py` |
| `write_file` | 写入文件 | 同上 |
| `edit_file` | 编辑文件（带 diff 预览） | 同上 |
| `list_dir` | 列出目录 | 同上 |
| `glob` | 通配符搜索 | `agent/tools/search.py` |
| `grep` | 文本搜索 | 同上 |
| `exec` | 执行 shell 命令 | `agent/tools/shell.py` |
| `web_search` | 网页搜索（DuckDuckGo 默认） | `agent/tools/web.py` |
| `web_fetch` | 抓取网页内容 | 同上 |
| `spawn` | 启动子 agent 并行处理 | `agent/tools/spawn.py` |
| `cron` | 定时任务 | `agent/tools/cron.py` |
| `message` | 跨频道发消息 | `agent/tools/message.py` |
| `my` | 查看 agent 运行时状态 | `agent/tools/self.py` |
| `notebook_edit` | 编辑 Jupyter notebook | `agent/tools/notebook.py` |
| `mcp_*` | MCP 服务器工具（动态） | `agent/tools/mcp.py` |

**示例**：
```python
# agent 可以自动使用这些工具
await bot.run("读取 nanobot/README.md 并总结")
await bot.run("运行 pytest 并报告结果")
await bot.run("搜索所有包含 'SessionManager' 的 .py 文件")
```

---

### 5. 自定义工具（3 步）

#### 步骤 1：定义工具类

```python
from nanobot.agent.tools.base import Tool, tool_parameters

@tool_parameters({
    "type": "object",
    "properties": {
        "city": {
            "type": "string",
            "description": "城市名称，如 'Beijing'、'Tokyo'"
        },
        "units": {
            "type": "string",
            "enum": ["celsius", "fahrenheit"],
            "description": "温度单位"
        }
    },
    "required": ["city"]
})
class WeatherTool(Tool):
    @property
    def name(self) -> str:
        return "weather"  # LLM 调用时用：weather(...)
    
    @property
    def description(self) -> str:
        return "获取指定城市的当前天气信息"
    
    async def execute(self, city: str, units: str = "celsius") -> str:
        # 实际业务逻辑（调用天气 API）
        temp = 22 if city == "Tokyo" else 18
        symbol = "°C" if units == "celsius" else "°F"
        return f"{city} 当前温度：{temp}{symbol}，晴朗"
```

#### 步骤 2：注册到 agent

```python
bot = Nanobot.from_config()
bot._loop.tools.register(WeatherTool())  # 注册
```

#### 步骤 3：使用

```python
result = await bot.run("东京天气如何？")
# → agent 自动调用 weather(city="Tokyo") 工具
```

---

### 6. 会话与内存系统

#### 三层内存架构

```
┌─────────────────────────────────────────┐
│  Layer 1: Short-term（会话内）          │
│  - 当前对话的 recent history           │
│  - 存储在内存 + sessions/*.jsonl       │
└─────────────────────────────────────────┘
              ↓ 接近上下文窗口时
┌─────────────────────────────────────────┐
│  Layer 2: Consolidator（摘要层）        │
│  - LLM 摘要旧消息 → memory/history.jsonl│
│  - 后台运行，不阻塞对话                 │
└─────────────────────────────────────────┘
              ↓ 每 2 小时
┌─────────────────────────────────────────┐
│  Layer 3: Dream（长期记忆）             │
│  - 分析 history.jsonl                  │
│  - 更新 SOUL.md / USER.md / MEMORY.md  │
│  - Git 提交版本历史                     │
└─────────────────────────────────────────┘
```

#### 内存文件位置（默认 workspace = `~/.nanobot/workspace`）

```
~/.nanobot/workspace/
├── SOUL.md              # 机器人性格（Dream 管理）
├── USER.md              # 用户画像（Dream 管理）
└── memory/
    ├── MEMORY.md        # 长期事实记忆
    ├── history.jsonl    # 追加式摘要日志
    ├── .cursor          # Consolidator 读指针
    ├── .dream_cursor    # Dream 读指针
    └── .git/            # Git 历史（推荐）
```

#### 直接访问会话

```python
from nanobot import Nanobot

bot = Nanobot.from_config()
loop = bot._loop
session_mgr = loop.sessions  # SessionManager

# 创建/获取会话
session = session_mgr.get_or_create("my:session")

# 查看历史
history = session.get_history(max_messages=50)

# 列出所有会话
for key in session_mgr.list_sessions():
    print(key)

# 删除会话
session_mgr.delete_session("old:session")
```

---

### 7. MCP（Model Context Protocol）集成

MCP 服务器动态连接，工具名前缀为 `mcp_<server>_<tool>`。

#### 配置示例（`~/.nanobot/config.json`）

```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
      },
      "remote": {
        "url": "https://example.com/mcp/",
        "headers": {"Authorization": "Bearer xxx"},
        "toolTimeout": 120
      }
    }
  }
}
```

**自动发现**：agent 首次处理消息时连接服务器，无需手动注册。

---

### 8. 与 CLI 的对比

| 维度 | CLI (`nanobot agent`) | Python SDK |
|------|---------------------|------------|
| 运行模式 | 常驻 daemon，监听频道 | 按需创建，单次运行 |
| 频道集成 | ✅ 自动加载 Telegram/Discord 等 | ❌ 需手动集成 |
| 网关 | ✅ 内置 WebSocket/HTTP 网关 | ❌ 需自行启动 `nanobot serve` |
| Cron | ✅ 自动加载 `cron.jsonl` | ❌ 需手动调度 |
| 适用场景 | 生产部署、多频道 | 嵌入式、脚本、测试 |

**SDK 更适合**：
- 将 nanobot 嵌入现有 Python 应用（如 Tauri 后端通过 subprocess 调用）
- 单元测试和自动化脚本
- 一次性任务（如批量处理 PDF 对账单）

---

### 9. 在银行对账系统二期中的应用建议

根据两期实施方案，二期 Tauri 桌面应用的推荐架构：

```
┌─────────────────┐
│   Tauri Frontend│ ← React 界面
│  - 文件拖拽      │
│  - 表格展示      │
│  - 聊天窗口      │
└────────┬────────┘
         │ IPC
└────────┴────────┘
┌─────────────────┐
│   Rust Backend  │ ← Tauri 命令
│  - 启动子进程    │
│  - 文件管理      │
└────────┬────────┘
         │ stdio
└────────┴────────┘
┌─────────────────────────────────────┐
│   nanobot 打包为单二进制              │
│   PyInstaller: nanobot-core         │
│   - 内置 bank 技能                    │
│   - PDF 解析 + Excel 生成 + 对账算法  │
│   - 通过 stdin/stdout JSON 通信       │
└─────────────────────────────────────┘
```

**为什么不用 PyO3 直接嵌入**？
- 耦合太重，调试困难
- Python 环境隔离差
- **推荐**：stdin/stdout 子进程 + JSON 通信（`nanobot.py` 已支持 `process_direct`）

**一期 CLI 完成后，打包命令**：
```bash
pyinstaller --onefile --name nanobot-core nanobot/cli/agent.py
# 复制 dist/nanobot-core 到 Tauri 项目
# Rust 侧通过 Command::spawn 启动，传递 -m "用户消息"
```

---

## 🔗 关键源码文件索引

| 用途 | 文件路径 | 说明 |
|------|---------|------|
| **公共 API 导出** | `nanobot/__init__.py` | 导出 `Nanobot`, `RunResult` |
| **Facade 实现** | `nanobot/nanobot.py` | `Nanobot.from_config()`, `run()` |
| **核心引擎** | `nanobot/agent/loop.py` | `AgentLoop` 主循环 |
| **工具基类** | `nanobot/agent/tools/base.py` | `Tool` 抽象基类 |
| **工具注册表** | `nanobot/agent/tools/registry.py` | `ToolRegistry` |
| **Hook 系统** | `nanobot/agent/hook.py` | `AgentHook`, `AgentHookContext` |
| **会话管理** | `nanobot/session/manager.py` | `SessionManager` |
| **配置加载** | `nanobot/config/loader.py` | `load_config()` |
| **配置 Schema** | `nanobot/config/schema.py` | Pydantic 模型 |
| **提供商注册** | `nanobot/providers/registry.py` | `PROVIDERS` |
| **SDK 文档** | `docs/python-sdk.md` | 官方指南 |

---

## 📊 配置示例（`~/.nanobot/config.json`）

```json
{
  "agents": {
    "defaults": {
      "model": "anthropic/claude-opus-4-5",
      "max_tool_iterations": 200,
      "temperature": 0.1,
      "context_window_tokens": 65536,
      "max_tool_result_chars": 16000,
      "workspace": "~/.nanobot/workspace"
    }
  },
  "providers": {
    "anthropic": {
      "apiKey": "sk-ant-..."
    }
  },
  "tools": {
    "web": {
      "enable": true,
      "search": {"provider": "duckduckgo", "maxResults": 5}
    },
    "exec": {
      "enable": true,
      "timeout": 60,
      "sandbox": ""
    },
    "restrict_to_workspace": false
  }
}
```

---

## 🎯 实际应用：银行对账 SDK 示例

```python
import asyncio
from nanobot import Nanobot
from nanobot.agent import AgentHook, AgentHookContext

class ReconProgressHook(AgentHook):
    """跟踪对账进度的 Hook"""
    def __init__(self):
        super().__init__()
        self.steps = []
    
    async def before_execute_tools(self, context: AgentHookContext):
        for tc in context.tool_calls:
            self.steps.append(tc.name)
            print(f"🔧 执行步骤: {tc.name}")

async def reconcile_statement(pdf: str, ledger: str, output: str):
    bot = Nanobot.from_config(workspace="/home/sing/nanobot_workspace")
    hook = ReconProgressHook()
    
    prompt = f"""
    执行银行对账任务：
    1. 解析 PDF：{pdf}
    2. 读取台账：{ledger}
    3. 智能匹配交易（金额+日期+对方户名）
    4. 生成 Excel 报告：{output}
    5. 列出所有未达账项
    
    使用 bank-recon-workflow 技能完成。
    """
    
    result = await bot.run(
        prompt,
        session_key="bank-recon:task1",
        hooks=[hook]
    )
    
    print(f"✅ 完成！工具调用链: {hook.steps}")
    return result

# 运行
asyncio.run(reconcile_statement(
    "招商银行_202503.pdf",
    "台账_202503.xlsx",
    "对账结果_202503.xlsx"
))
```

---

## ⚠️ 注意事项

1. **`RunResult.tools_used` 当前可能为空**：如需工具调用详情，使用 `AgentHook.before_execute_tools`
2. **配置必须存在**：`Nanobot.from_config()` 要求 `~/.nanobot/config.json` 存在，否则 `FileNotFoundError`
3. **异步必须**：所有方法都是 `async`，必须在 asyncio 事件循环中调用
4. **并发安全**：同一 `session_key` 有独立锁，自动排队；不同会话可并行

---

## 📝 相关文档链接

- 本地文档：`nanobot/docs/python-sdk.md`
- 官方 wiki（访问失败，403）：https://nanobot.wiki/cn/docs/0.1.5.post2/advanced/python-sdk
- 配置文档：`nanobot/docs/configuration.md`
- 技能系统：`nanobot/agent/skills.py`
- 工具注册：`nanobot/agent/tools/registry.py`
- 项目记忆：`architecture/银行对账系统架构设计-两期实施方案.md`
- Tauri 架构：`2026-04-27-Tauri-桌面应用架构设计.md`

---

## 🔗 Obsidian 双向链接

- [[银行对账系统架构设计-两期实施方案]]
- [[Tauri 桌面应用架构设计-银行流水自动化系统]]
- [[nanobot Python SDK]]
- [[Python asyncio 编程]]

---

**结论**：nanobot Python SDK 非常简单，核心就是 `Nanobot.from_config()` + `await bot.run()` + `Hooks` 观察。对于银行对账系统二期，推荐用 PyInstaller 打包为二进制，Rust 通过 stdio 子进程调用，而非 PyO3 直接嵌入。
