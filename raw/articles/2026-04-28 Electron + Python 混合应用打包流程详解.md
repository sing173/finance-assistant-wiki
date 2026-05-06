---
title: 2026-04-28 Electron + Python 混合应用打包流程详解
date: 2026-04-28
type: daily-note
tags: [electron, python, pyinstaller, electron-builder, packaging, cross-platform, desktop-app]
---

# 2026-04-28 Electron + Python 混合应用打包流程详解

## 📋 问题背景

用户咨询银行对账系统二期采用的 **Electron + Python** 架构的完整打包流程。核心诉求：将 Python 后端（使用 nanobot SDK）和 Electron 前端打包为跨平台桌面应用（.exe/.dmg/.AppImage），确保可正常分发和使用。

---

## 🎯 整体打包策略

### 方案对比

| 方案 | 原理 | 优点 | 缺点 | 推荐度 |
|------|------|------|------|--------|
| **PyInstaller + electron-builder** ⭐⭐⭐⭐⭐ | Python 打包为单可执行文件，Electron 作为资源捆绑 | 简单、成熟、跨平台 | 体积较大、启动稍慢 | **强烈推荐** |
| **Nuitka 编译为 native** | Python → C → 原生二进制 | 体积小、启动快 | 复杂、兼容性问题多 | ⭐⭐⭐ |
| **Virtualenv 目录捆绑** | 直接复制整个 venv | 最简单、无打包损失 | 体积巨大（~200MB） | ⭐⭐ |
| **Docker 容器化** | 打包为容器镜像 | 环境隔离 | 需 Docker 运行时，不适合桌面 | ⭐ |

**选择理由**：PyInstaller 是最成熟的 Python 打包工具，electron-builder 是最成熟的 Electron 打包工具，两者结合稳定可靠，社区支持好。

---

## 📦 完整打包流程（7 步）

---

## 步骤 1：Python 后端打包（PyInstaller）

### 1.1 项目结构

```
python/
├── pyproject.toml          # 依赖声明（Poetry/PDM）
├── requirements.txt        # 或 pip freeze 生成
├── src/
│   ├── __init__.py
│   ├── bridge.py           # 入口：JSON-RPC 服务器 ⭐
│   ├── bot.py              # Nanobot 单例管理
│   ├── tools/
│   │   ├── pdf_parser.py
│   │   ├── excel_builder.py
│   │   └── reconciler.py
│   ├── skills/
│   │   └── bank-pdf-parser/SKILL.md
│   └── config/
│       └── default.json    # nanobot 配置
└── build.spec             # PyInstaller spec 文件
```

### 1.2 build.spec 关键配置

```python
# python/build.spec
a = Analysis(
    ['src/bridge.py'],  # 入口文件
    pathex=[str(project_root / 'src')],
    datas=[
        # 打包技能文件、配置模板（关键！）
        (str(project_root / 'src' / 'skills'), 'skills'),
        (str(project_root / 'src' / 'config'), 'config'),
    ],
    hiddenimports=[
        # nanobot 及所有依赖（PyInstaller 可能检测不到隐式导入）
        'nanobot',
        'nanobot.agent.loop',
        'nanobot.agent.tools',
        'nanobot.providers.anthropic_provider',
        # 银行对账工具
        'bank_recon.tools.pdf_parser',
        'bank_recon.tools.excel_builder',
        # 第三方库
        'pymupdf',
        'openpyxl',
        'rapidfuzz',
    ],
    excludes=[
        # 排除未使用模块，减小体积（关键！）
        'tkinter',      # 约 50MB
        'matplotlib',   # 约 30MB
        'scipy',        # 约 100MB
        'unittest',
        'email',
        'http',
        'xml',
    ],
)

pyz = PYZ(a.pure)
exe = EXE(
    pyz,
    a.scripts,
    name='bank-recon-backend',
    console=True,  # ✅ 保留控制台（调试）；发布时可去掉但需日志文件
    upx=True,      # 使用 UPX 压缩（减小 30-50%）
)
coll = COLLECT(exe, a.binaries, a.zipfiles, a.datas, name='bank-recon-backend')
```

### 1.3 构建命令

```bash
cd python
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pip install pyinstaller

# 打包为单文件
pyinstaller build.spec --onefile --clean

# 输出：python/dist/bank-recon-backend（Windows 为 .exe）
```

### 1.4 常见问题处理

#### Q1：隐式导入检测失败
```python
# bridge.py 顶部添加显式导入，帮助 PyInstaller 检测
import nanobot  # noqa: F401
import bank_recon.tools.pdf_parser  # noqa: F401
```

#### Q2：技能文件（SKILL.md）未打包
```python
# spec 的 datas 参数必须包含
datas=[
    ('src/skills/bank-pdf-parser/SKILL.md', 'skills/bank-pdf-parser'),
    ('src/config/default.json', 'config'),
]
```

#### Q3：配置文件找不到（打包后路径变化）
```python
# bridge.py 中动态计算路径
import sys
import os

def get_resource_path(relative_path):
  if getattr(sys, 'frozen', False):
    # 打包后：使用 sys._MEIPASS（PyInstaller 临时解压目录）
    base_path = sys._MEIPASS
  else:
    # 开发环境
    base_path = os.path.dirname(__file__)
  return os.path.join(base_path, relative_path)

config_path = get_resource_path('config/default.json')
```

---

## ⚡ 步骤 2：Electron 打包配置（electron-builder）

### 2.1 package.json build 字段

```json
{
  "name": "bank-recon",
  "version": "1.0.0",
  "main": "dist/main/main.js",
  "build": {
    "appId": "com.bankrecon.app",
    "productName": "银行对账助手",
    "directories": {
      "output": "release",
      "buildResources": "assets"
    },
    "files": [
      "dist/**/*",
      "node_modules/**/*",
      {
        "from": "../../python/dist/bank-recon-backend",
        "to": "backend/bank-recon-backend",
        "filter": ["**/*"]
      },
      {
        "from": "../../python/src/config",
        "to": "backend/config",
        "filter": ["**/*"]
      },
      {
        "from": "../../python/src/skills",
        "to": "backend/skills",
        "filter": ["**/*"]
      }
    ],
    "extraResources": [
      {
        "from": "assets/",
        "to": "assets/",
        "filter": ["**/*"]
      }
    ],
    "asar": true,
    "asarUnpack": [
      "backend/bank-recon-backend"  // ⚠️ Python 可执行文件必须排除 asar 打包
    ]
  }
}
```

### 2.2 关键配置解析

- **`files`**：指定打包时包含的文件。Python 后端从 `../../python/dist/` 复制到 `backend/` 目录
- **`asarUnpack`**：Python 可执行文件不能打包进 asar（只读归档无法执行），必须排除
- **`extraResources`**：非代码资源（图标、示例数据、文档）

---

## 🔧 步骤 3：路径处理（最关键的坑）

### 开发 vs 打包路径差异

**开发环境**：
```
project/
├── electron/src/main.ts
├── python/dist/bank-recon-backend
└── python/src/config/default.json
```

**打包后**：
```
BankRecon.exe
└── resources/
    └── app/
        ├── dist/main/main.js
        ├── backend/bank-recon-backend  ← Python 可执行文件
        └── config/default.json
```

### 解决方案：运行时动态路径

```typescript
// electron/src/services/processManager.ts
import { app } from 'electron';
import * as path from 'path';
import * as fs from 'fs';

export class PythonProcessManager {
  private getPythonPath(): string {
    if (app.isPackaged) {
      // 打包后路径
      return path.join(
        app.getAppPath(),
        'backend',
        process.platform === 'win32' ? 'bank-recon-backend.exe' : 'bank-recon-backend'
      );
    } else {
      // 开发环境
      return path.join(__dirname, '..', '..', '..', 'python', 'dist',
        process.platform === 'win32' ? 'bank-recon-backend.exe' : 'bank-recon-backend'
      );
    }
  }

  private getConfigPath(): string {
    const pythonDir = path.dirname(this.getPythonPath());
    return path.join(pythonDir, 'config', 'default.json');
  }

  async start(): Promise<void> {
    const pythonExe = this.getPythonPath();
    
    if (!fs.existsSync(pythonExe)) {
      throw new Error(`Python 后端未找到: ${pythonExe}`);
    }

    this.process = spawn(
      pythonExe,
      [],  // bridge.py 的 main() 自动运行
      {
        cwd: path.dirname(pythonExe),
        env: {
          ...process.env,
          PYTHONUNBUFFERED: '1',  // ⚠️ 关键：禁用缓冲，实时输出
          NANOBOT_CONFIG: this.getConfigPath()
        },
        stdio: ['pipe', 'pipe', 'pipe']
      }
    );

    // 实时捕获输出
    this.process.stdout.on('data', (data) => {
      console.log('[Python]', data.toString());
    });
    
    this.process.stderr.on('data', (data) => {
      console.error('[Python Error]', data.toString());
    });
  }
}
```

### Python 侧路径处理

```python
# backend/src/bridge.py
import sys
import os

def get_resource_path(relative_path):
  """获取打包后资源的正确路径"""
  if getattr(sys, 'frozen', False):
    # PyInstaller 创建临时文件夹，路径存储在 sys._MEIPASS
    base_path = sys._MEIPASS
  else:
    base_path = os.path.dirname(__file__)
  return os.path.join(base_path, relative_path)

# 使用
config_path = get_resource_path('config/default.json')
skills_dir = get_resource_path('skills')
```

---

## 🐛 步骤 4：调试与问题排查

### 4.1 开发环境调试（推荐 workflow）

```bash
# 终端 1：独立启动 Python 后端（直接调试，有完整 traceback）
cd python
source .venv/bin/activate
python src/bridge.py
# 输出：{"jsonrpc":"2.0","result":{"status":"ready"}}

# 终端 2：启动 Electron（连接到已运行的 Python 进程）
cd electron
npm run dev
```

**优势**：
- Python 错误直接在终端显示
- 可在 VS Code 中调试 `bridge.py`（配置 launch.json）
- Electron 日志独立

### 4.2 打包后调试

**问题**：应用启动后 Python 进程无声崩溃  
**排查流程**：

1. **检查文件是否存在**：
```typescript
const pythonPath = this.getPythonPath();
console.log('Python 路径:', pythonPath);
console.log('存在:', fs.existsSync(pythonPath));
```

2. **提取 Python 可执行文件单独测试**：
```bash
# 从 .app 或 .exe 中解压出 backend/bank-recon-backend
# 手动运行
./bank-recon-backend
# 应输出：{"jsonrpc":"2.0","result":{"status":"ready"}}
# 如果报错，说明依赖缺失或路径问题
```

3. **查看系统日志**：
- **Windows**：事件查看器 → Windows 日志 → 应用程序
- **macOS**：控制台.app → 崩溃报告
- **Linux**：`journalctl -xe` 或 `dmesg`

4. **启用 PyInstaller 调试模式**：
```bash
# 重新打包，添加调试信息
pyinstaller build.spec --onefile --debug all
# 打包后的 exe 运行时会在控制台输出详细日志
```

### 4.3 常见打包错误对照表

| 错误现象 | 可能原因 | 解决方案 |
|---------|---------|---------|
| `Error: No module named 'nanobot'` | hiddenimports 未配置 | spec 中添加 `'nanobot'` |
| `FileNotFoundError: config/default.json` | 数据文件未打包或路径错误 | 1. spec `datas` 包含 config；2. 代码使用 `sys._MEIPASS` |
| Python 进程立即退出（code 1） | 依赖缺失（如 pymupdf） | 用 `ldd`/`otool` 检查动态库，安装缺失依赖 |
| 启动缓慢（>10秒） | UPX 压缩过慢或反病毒扫描 | 关闭 UPX（`--upx-exclude`）或添加数字签名 |
| 杀毒软件报毒 | UPX 压缩或 PyInstaller bootloader | 1. 关闭 UPX；2. 代码签名；3. 提交误报 |
| 内存占用过高（>500MB） | asar 未启用或 Python 未优化 | 1. 启用 `asar: true`；2. 排除未用模块；3. 检查内存泄漏 |

---

## 📉 步骤 5：体积优化策略

### 5.1 Python 侧优化（可减小 50-100MB）

```python
# build.spec  excludes 列表
excludes=[
    'tkinter',      # 50MB（GUI 库，不需要）
    'matplotlib',   # 30MB（绘图，不需要）
    'scipy',        # 100MB（科学计算，不需要）
    'numpy',        # 20MB（但 rapidfuzz 需要，不能排除）
    'pandas',       # 30MB（如果不用 pandas 可排除）
    'unittest',     # 测试框架
    'email',        # 邮件模块
    'http',         # HTTP 库
    'urllib',       # URL 处理
    'xml',
    'html',
    'sqlite3',      # 数据库，不需要
]

# hiddenimports 只保留实际使用的模块
hiddenimports=[
    'nanobot',
    'nanobot.agent.loop',
    'nanobot.agent.tools.filesystem',
    'nanobot.providers.anthropic_provider',
    'pymupdf',
    'openpyxl',
    'rapidfuzz',
]
```

### 5.2 Electron 侧优化（可减小 20-40MB）

```json
{
  "asar": true,  // 打包为 asar 归档（压缩 20-30%）
  "asarUnpack": [
    "backend/bank-recon-backend"  // Python 可执行文件不解包
  ],
  "files": [
    "dist/**/*",
    "!dist/**/*.map",   // 排除 source map
    "!**/*.ts",
    "!**/*.tsx",
    "!**/*.test.*"      // 排除测试文件
  ]
}
```

### 5.3 预期体积对比

| 组件 | 优化前 | 优化后 |
|------|-------|-------|
| Electron 运行时 | 50MB | 50MB（固定） |
| Python 解释器 | 50MB（完整安装） | 15-25MB（最小化） |
| nanobot + 依赖 | 40MB | 20-30MB（排除未用） |
| 银行对账工具 | 5MB | 5MB |
| React 前端资源 | 10MB | 5-8MB（压缩） |
| **总计** | **155MB+** | **80-120MB** ✅ |

---

## 🌍 步骤 6：跨平台打包流程

### Windows（NSIS 安装器）

```bash
# 在 Windows 10/11 上（或 GitHub Actions Windows Runner）
cd python
python -m venv .venv
.\.venv\Scripts\activate
pip install -e ".[dev]"
pip install pyinstaller
pyinstaller build.spec --onefile --clean

cd ..\electron
npm ci
npm run build
npm run package:win

# 输出：release/BankRecon Setup 1.0.0.exe（推荐，可创建快捷方式）
# 或：release/BankRecon-1.0.0-portable.exe（便携版，免安装）
```

**代码签名（强烈推荐）**：
```powershell
# 使用 Windows Authenticode 签名（需 EV 代码签名证书）
signtool sign /fd SHA256 /a /tr http://timestamp.digicert.com /td SHA256 /v "BankRecon Setup 1.0.0.exe"
```
未签名的 exe 会显示"未知发布者"警告，用户可能不敢安装。

### macOS（.dmg 镜像）

```bash
# 在 macOS 12+ 上
cd python
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pip install pyinstaller

# Apple Silicon Mac 需单独打包 ARM 架构
pyinstaller build.spec --onefile --target-arch arm64

# Intel Mac 需单独打包 x86_64 架构
pyinstaller build.spec --onefile --target-arch x86_64

# 合并为 universal2（fat binary，同时支持 Intel + ARM）
lipo -create \
  dist/bank-recon-backend-x86_64 \
  dist/bank-recon-backend-arm64 \
  -output dist/bank-recon-backend-universal

cd ../electron
npm ci
npm run build
npm run package:mac

# 输出：release/BankRecon-1.0.0.dmg
```

**代码签名（必须，否则 Gatekeeper 阻止运行）**：
```bash
# 1. 申请 Apple Developer 证书（$99/年）
# 2. 配置 electron-builder 的 entitlements
# 3. 自动签名（electron-builder 读取系统钥匙串）
```
未签名的应用首次打开需右键 → 打开，体验差。

### Linux（AppImage / DEB）

```bash
# 在 Ubuntu 22.04+ 或 Docker 容器中
cd python
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pip install pyinstaller
pyinstaller build.spec --onefile

cd ../electron
npm ci
npm run build
npm run package:linux

# 输出：
# - BankRecon-1.0.0.AppImage  (通用，推荐)
# - bank-recon_1.0.0_amd64.deb  (Debian/Ubuntu 专用)
```

**AppImage 优势**：
- 双击即可运行，无需安装
- 自带依赖，兼容性好
- 体积稍大（~100MB）但可接受

---

## 🤖 步骤 7：CI/CD 自动化打包（GitHub Actions）

### 矩阵构建配置

```yaml
# .github/workflows/build.yml
name: Build & Release

on:
  push:
    tags:
      - 'v*'  # 打标签时自动构建
  workflow_dispatch:  # 手动触发

jobs:
  build:
    strategy:
      matrix:
        os: [windows-latest, macos-latest, ubuntu-latest]
        include:
          - os: windows-latest
            artifact: bank-recon-windows
            command: npm run package:win
          - os: macos-latest
            artifact: bank-recon-macos
            command: npm run package:mac
          - os: ubuntu-latest
            artifact: bank-recon-linux
            command: npm run package:linux

    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install Python dependencies
        run: |
          cd python
          python -m pip install --upgrade pip
          pip install -e ".[dev]"
          pip install pyinstaller

      - name: Build Python backend
        run: |
          cd python
          pyinstaller build.spec --onefile --clean

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '20'

      - name: Install Electron dependencies
        run: |
          cd electron
          npm ci

      - name: Build Electron frontend
        run: |
          cd electron
          npm run build

      - name: Package Electron
        run: |
          cd electron
          ${{ matrix.command }}

      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: ${{ matrix.artifact }}
          path: electron/release/*
```

**触发自动发布**：
```yaml
      - name: Create Release
        if: startsWith(github.ref, 'refs/tags/')
        uses: softprops/action-gh-release@v1
        with:
          files: electron/release/*
```

---

## 📋 打包检查清单

### 打包前（Pre-flight）

- [ ] Python 依赖已锁定（`requirements.txt` 或 `poetry.lock`）
- [ ] 所有银行 PDF 解析器通过测试（中行/招行/工行/建行）
- [ ] 技能文件（`skills/`）完整，已包含在 spec `datas` 中
- [ ] 配置文件路径使用动态计算（`sys._MEIPASS` 或 `app.getAppPath()`）
- [ ] 日志输出到 stdout/stderr（便于 Electron 捕获）
- [ ] Python 异常有友好提示（不抛出完整 traceback 给用户）
- [ ] 隐藏敏感信息（API keys 从环境变量读取，不硬编码）

### 打包后验证（Smoke Test）

- [ ] **安装**：安装包可正常安装（无权限错误）
- [ ] **启动**：应用能正常启动（Python 进程成功启动，无崩溃）
- [ ] **文件拖拽**：拖拽 PDF/Excel 文件正常
- [ ] **PDF 解析**：上传测试 PDF，解析成功（测试 1 份招行 PDF）
- [ ] **对账**：完整对账流程完成，生成 Excel
- [ ] **聊天**：Agent 聊天窗口能正常问答
- [ ] **内存**：任务管理器查看内存占用（空闲 ≤ 150MB，对账中 ≤ 300MB）
- [ ] **退出**：关闭应用，Python 进程正确退出（无僵尸进程）
- [ ] **重启**：再次启动应用正常（状态清零）

---

## ⚠️ 关键陷阱与解决方案

### 陷阱 1：Python 路径硬编码

❌ 错误：
```python
sys.path.append('/Users/xxx/project/python/src')
```

✅ 正确：
```python
import sys, os
if getattr(sys, 'frozen', False):
    base = sys._MEIPASS  # PyInstaller 临时目录
else:
    base = os.path.dirname(__file__)
sys.path.insert(0, os.path.join(base, 'src'))
```

---

### 陷阱 2：配置文件找不到

❌ 错误：
```python
with open('config/default.json') as f:  # 相对路径错误
    pass
```

✅ 正确：
```python
def get_config_path():
    if getattr(sys, 'frozen', False):
        return os.path.join(os.path.dirname(sys.executable), 'config', 'default.json')
    else:
        return os.path.join(os.path.dirname(__file__), '..', 'config', 'default.json')
```

---

### 陷阱 3：Python 进程崩溃无日志

**问题**：Python 进程崩溃，Electron 只收到 exit code，看不到错误信息

**解决**：重定向 stderr 到文件

```typescript
this.process.stderr.on('data', (data) => {
  const logDir = app.getPath('userData');
  fs.appendFileSync(path.join(logDir, 'python_error.log'), data.toString());
});
```

---

### 陷阱 4：多架构打包（macOS）

**问题**：Apple Silicon (ARM) 和 Intel (x64) 需要分别打包

```bash
# 分别打包
pyinstaller build.spec --onefile --target-arch x86_64
pyinstaller build.spec --onefile --target-arch arm64

# 合并为 universal2（fat binary）
lipo -create \
  dist/bank-recon-backend-x86_64 \
  dist/bank-recon-backend-arm64 \
  -output dist/bank-recon-backend-universal
```

---

### 陷阱 5：杀毒软件误报

**原因**：PyInstaller 的 bootloader + UPX 压缩容易触发 heuristic 检测

**解决方案**：
1. **关闭 UPX**：
```bash
pyinstaller build.spec --onefile --upx-exclude
```

2. **添加代码签名**（最有效）：
   - Windows：EV 代码签名证书（$300-500/年）
   - macOS：Apple Developer 证书（$99/年）

3. **提交误报**：
   - Windows：https://www.microsoft.com/wdsi/filesubmission
   - 告知是 PyInstaller 打包的 Python 应用

---

### 陷阱 6：Python 子进程启动慢

**问题**：Python 解释器启动 + 依赖加载需要 2-5 秒

**解决方案**：
1. **进程常驻**：Electron 启动时启动 Python 进程，一直保持运行
2. **预热**：首次调用 `Nanobot.from_config()` 后缓存 bot 实例
3. **懒加载**：按需加载技能（首次调用时加载）

---

### 陷阱 7：asar 打包导致 Python 文件无法执行

**错误**：将 `bank-recon-backend` 打包进 asar 归档，导致无法执行

**解决**：`electron-builder.json` 中配置 `asarUnpack`：
```json
{
  "asar": true,
  "asarUnpack": [
    "backend/bank-recon-backend"
  ]
}
```

---

## 🎯 打包后文件结构

```
BankRecon Setup 1.0.0.exe（或 BankRecon.app）
└── resources/
    └── app/
        ├── dist/                    # Electron 前端编译文件
        │   ├── main.js
        │   └── renderer/
        ├── backend/                 # Python 后端
        │   ├── bank-recon-backend   # 可执行文件（PyInstaller 打包）
        │   ├── config/
        │   │   └── default.json     # nanobot 配置
        │   └── skills/              # nanobot 技能定义
        │       └── bank-pdf-parser/SKILL.md
        ├── node_modules/            # Electron 依赖
        └── package.json
```

---

## 📊 打包耗时估算

| 阶段 | 耗时 | 说明 |
|------|------|------|
| Python 虚拟环境创建 | 30s | 首次 |
| 依赖安装 | 1-2 分钟 | 取决于网络 |
| PyInstaller 打包 | 2-5 分钟 | 分析 + 打包 + 压缩 |
| Electron 前端构建 | 30-60s | Vite 编译 |
| electron-builder 打包 | 1-3 分钟 | 拷贝 + 压缩 + 签名 |
| **总计** | **5-10 分钟** | 单平台 |

**多平台**：需在每个平台分别打包（或使用 CI 矩阵构建，并行耗时 ~10 分钟）

---

## 🏆 最佳实践总结

### 1. 路径处理原则
- ✅ 开发环境：相对路径（`path.join(__dirname, '..', '..', 'python')`）
- ✅ 打包环境：`app.isPackaged` 判断 + `app.getAppPath()` 或 `sys._MEIPASS`
- ✅ 配置文件：通过环境变量 `NANOBOT_CONFIG` 传递路径

### 2. 进程通信原则
- ✅ 使用 stdio（stdin/stdout）JSON-RPC，而非 HTTP（避免端口冲突）
- ✅ Python 侧设置 `PYTHONUNBUFFERED=1`，禁用缓冲，实时输出
- ✅ 添加心跳机制（定期发送 `ping`，检测进程存活）

### 3. 错误处理原则
- ✅ Python 异常捕获后转换为 JSON-RPC error 响应
- ✅ Electron 侧监听 `exit` 事件，自动重启 Python 进程
- ✅ 日志持久化到文件（`userData` 目录），便于排查

### 4. 体积优化原则
- ✅ Python 侧：`excludes` 排除未用模块 + `hiddenimports` 仅保留需要的
- ✅ Electron 侧：`asar: true` + 排除 source map + 压缩图片
- ✅ 资源文件：只打包必要的技能文件、配置模板

### 5. 调试原则
- ✅ 开发阶段：独立运行 Python 后端 + Electron 连接（方便调试）
- ✅ 打包阶段：先打包 Python 为可执行文件，单独测试通过再集成
- ✅ 发布阶段：CI/CD 自动化，人工验证 smoke test

---

## 🔗 相关文档

- 技术实施方案：`architecture/银行对账系统-二期 Electron + Python 实施方案.md`
- 产品需求说明书：`architecture/银行对账系统二期-需求说明书.md`
- nanobot SDK 指南：`daily/2026-04-28 学习 nanobot Python SDK 完整使用指南.md`
- 一期实施方案：`architecture/银行对账系统-一期实施方案.md`

---

**结论**：Electron + Python 混合打包的**核心挑战是路径管理和体积控制**。通过 PyInstaller 的 `--onefile` + `datas` 数据文件 + 动态路径计算，可以可靠地打包。目标是最终安装包体积控制在 **80-120MB**（可接受范围），支持 Windows/macOS/Linux 三平台自动构建与分发。
