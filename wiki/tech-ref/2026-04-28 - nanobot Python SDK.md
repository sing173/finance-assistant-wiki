---
title: nanobot Python SDK 使用指南
type: tech-ref
created: 2026-04-28
updated: 2026-04-28
tags: [nanobot, python-sdk, ai-agent, tutorial]
source: raw/articles/2026-04-28 学习 nanobot Python SDK 完整使用指南.md
---

# nanobot Python SDK 完整使用指南

**来源**：[原始文档](raw/articles/2026-04-28 学习 nanobot Python SDK 完整使用指南.md)  
**日期**：2026-04-28

## What（这是什么）

nanobot Python SDK 允许你将 nanobot Agent 作为**嵌入式库**集成到 Python 项目中，而非仅通过 CLI 命令行使用。这对于将 AI 能力嵌入桌面应用（如 finance-agent）至关重要。

## Why in this project（在 finance-agent 中的作用）

finance-agent 的 Python 后端通过 SDK 嵌入 nanobot，提供：
- 智能 PDF 解析（银行流水识别）
- 对账算法执行
- Agent 聊天能力（流式响应）
- 工具调用（pdf_parser、reconciler、excel_builder）

## Key Points（核心要点）

### 1. 最简单的用法（3 行代码）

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
- `Nanobot.from_config()` — 初始化（读取配置、加载 LLM provider、注入子系统）
- `await bot.run(message)` — 发送消息并等待完成
- 返回 `RunResult` 对象，包含 `content`（最终回复）、`tools_used`（调用的工具）等

### 2. 会话隔离（session_key）

```python
# 独立对话（互不干扰）
await bot.run("你好", session_key="user:alice")
await bot.run("我叫 Alice", session_key="user:alice")  # Alice 的历史独立存储

await bot.run("你好", session_key="user:bob")  # Bob 的对话是独立的
```

**作用**：不同 `session_key` 对应不同的会话历史文件（存储在 `<workspace>/sessions/<key>.jsonl`），实现多用户/多任务隔离。

### 3. 生命周期钩子（Hooks）

Hooks 让你在不修改 nanobot 源码的情况下，观察和干预 agent 运行。

**Hook 方法**：
| 方法 | 触发时机 |
|------|---------|
| `wants_streaming()` | 每次迭代前，返回 `True` 启用流式 |
| `before_iteration(context)` | LLM 调用前 |
| `on_stream(context, delta)` | 每个 token 流出时 |
| `on_stream_end(context, resuming)` | 流式结束 |
| `before_execute_tools(context)` | 工具执行前 ⭐ |
| `after_iteration(context)` | 每次迭代后 |
| `finalize_content(context, content)` | 最终输出前（可修改内容） |

**Hook 上下文字段**：
```python
context.iteration          # 当前迭代次数
context.messages          # 发送给 LLM 的消息列表
context.response          # LLMResponse 对象
context.usage             # token 使用量 {"input": 123, "output": 456}
context.tool_calls        # 待执行工具列表
context.tool_results      # 工具执行结果
context.final_content     # 最终文本
context.stop_reason       # 结束原因
```

**示例：审计工具调用**
```python
class AuditHook(AgentHook):
    def __init__(self):
        super().__init__()
        self.calls = []

    async def before_execute_tools(self, context: AgentHookContext):
        for tc in context.tool_calls:
            self.calls.append(tc.name)
            print(f"[audit] 工具: {tc.name}({tc.arguments})")
```

### 4. 自定义工具（3 步）

**步骤 1**：定义工具类
```python
from nanobot.agent.tools.base import Tool, tool_parameters

@tool_parameters({
    "type": "object",
    "properties": {
        "city": {"type": "string", "description": "城市名称"},
        "units": {"type": "string", "enum": ["celsius", "fahrenheit"]}
    },
    "required": ["city"]
})
class WeatherTool(Tool):
    @property
    def name(self) -> str:
        return "weather"

    @property
    def description(self) -> str:
        return "获取指定城市的当前天气信息"

    async def execute(self, city: str, units: str = "celsius") -> str:
        # 实际业务逻辑
        return f"{city} 当前温度：22°C"
```

**步骤 2**：注册到 agent
```python
bot = Nanobot.from_config()
bot._loop.tools.register(WeatherTool())
```

**步骤 3**：使用
```python
result = await bot.run("东京天气如何？")
# Agent 自动调用 weather(city="Tokyo") 工具
```

### 5. 三层内存架构

```
Layer 1: Short-term（会话内）
  - 当前对话的 recent history
  - 存储在内存 + sessions/*.jsonl

Layer 2: Consolidator（摘要层）
  - LLM 摘要旧消息 → memory/history.jsonl
  - 后台运行，不阻塞对话

Layer 3: Dream（长期记忆）
  - 分析 history.jsonl
  - 更新 SOUL.md / USER.md / MEMORY.md
  - Git 提交版本历史
```

### 6. MCP 集成

MCP 服务器动态连接，工具名前缀为 `mcp_<server>_<tool>`。配置示例：
```json
{
  "tools": {
    "mcpServers": {
      "filesystem": {
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
      }
    }
  }
}
```

## 在 finance-agent 中的应用

finance-agent 的 Python 后端通过 SDK 嵌入 nanobot：

```python
# backend/src/bridge.py 核心逻辑
from nanobot import Nanobot

_bot: Optional[Nanobot] = None

async def get_bot() -> Nanobot:
    global _bot
    if _bot is None:
        # 懒加载，首次调用时初始化
        _bot = Nanobot.from_config(workspace=workspace_path)
    return _bot

# IPC 处理器中调用
async def handle_reconcile(params: dict):
    bot = await get_bot()
    # 将对账任务作为 prompt 发送给 agent
    result = await bot.run("执行银行对账...", session_key="recon:task1")
    return {"success": True, ...}
```

**为什么不直接调用 Claude API**？nanobot 提供完整的 Agent 运行时：会话管理、工具调用、技能系统、记忆存储，开箱即用。

## 关键源码文件索引

| 用途 | 文件路径 |
|------|---------|
| 公共 API 导出 | `nanobot/__init__.py` |
| Facade 实现 | `nanobot/nanobot.py` |
| 核心引擎 | `nanobot/agent/loop.py` |
| 工具基类 | `nanobot/agent/tools/base.py` |
| Hook 系统 | `nanobot/agent/hook.py` |
| 会话管理 | `nanobot/session/manager.py` |
| 配置加载 | `nanobot/config/loader.py` |

## 相关链接

- 本页来源：[[2026-04-28 学习 nanobot Python SDK 完整使用指南]]
- 技术实施方案：[[finance-agent - Electron + Python 实施方案]]
- IPC 交互：[[2026-04-28 Electron 主进程与 Python 进程的 IPC 交互详解]]
- nanobot 官方文档：`nanobot/docs/python-sdk.md`

---

**维护状态**：✅ 活跃（finance-agent 核心依赖）  
**最后验证**：2026-04-28（SDK 版本 0.1.5.post2）
