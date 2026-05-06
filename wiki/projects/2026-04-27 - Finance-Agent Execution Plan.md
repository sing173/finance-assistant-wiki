---
title: Finance-Agent 执行计划
type: project
subtype: plan
created: 2026-04-27
updated: 2026-04-29
status: active
tags: [finance-agent, execution-plan, roadmap, desktop-app]
source: raw/articles/finance-agent-执行计划.md
---

# finance-agent — 执行计划

**项目名称**：finance-agent（财务助手）  
**产品定位**：面向企业主的智能财务助手（银行对账是核心模块之一）

**版本**：1.0  
**日期**：2026-04-27  
**总周期**：8 周（Week 5–Week 12）  
**目标**：交付可打包分发的 Electron 桌面应用，核心功能：银行流水解析、智能对账、Excel 导出、Agent 聊天

**来源**：[原始文档](raw/articles/finance-agent-执行计划.md)

---

## 阶段划分总览

| 阶段 | 周次 | 核心目标 | 交付物 |
|------|------|---------|--------|
| **Phase 1: 基础设施** | Week 5-6 | 脚手架 + 进程通信打通 | Electron 项目 + Python 后端可启动 |
| **Phase 2: 核心功能** | Week 7-8 | 银行对账模块完整实现 | PDF 解析 → 匹配 → Excel 导出全流程 |
| **Phase 3: 产品化** | Week 9-10 | UI 打磨 + Agent 聊天 | 完整 UI + 智能助手对话 |
| **Phase 4: 高级特性** | Week 11-12 | 批量 + 规则 + 历史 | 批量处理、规则管理、历史记录 |
| **Phase 5: 测试发布** | Week 12+ | 测试 + 打包 + 发布 | 安装包、文档、发布 |

**并行策略**：前端（Renderer）与后端（Python）可并行开发，通过接口契约（JSON-RPC）联调。

---

## 团队角色与分工

| 角色 | 人数 | 职责 | 技能要求 |
|------|------|------|---------|
| **全栈工程师 A** | 1 | Electron 主进程 + IPC 通信 + 打包 | Node.js, Electron, Python 基础 |
| **前端工程师 B** | 1 | React UI 组件 + TypeScript | React 18+, TypeScript, AntD/MUI |
| **Python 工程师 C** | 1 | nanobot SDK 集成 + 对账算法 | Python, asyncio, nanobot, PDF 解析 |
| **测试/运维 D** | 0.5 | 跨平台测试 + 打包 + CI/CD | Windows/macOS/Linux, GitHub Actions |

**总人力**：3.5 FTE × 8 周 = 28 人周

---

## 里程碑（Milestones）

| 里程碑 | 时间 | 验收标准 | 产出物 |
|--------|------|---------|--------|
| **M1：基础设施就绪** | Week 6 结束 | 渲染进程可调用 Python，返回"Hello" | 可运行的最小 PoC |
| **M2：核心功能完成** | Week 8 结束 | PDF → 对账 → Excel 全流程 | E2E 测试通过，性能达标 |
| **M3：产品化完成** | Week 10 结束 | UI polished，聊天功能可用 | Beta 测试 SUS ≥ 70 |
| **M4：高级特性完成** | Week 12 结束 | 批量/规则/历史全部实现 | 10 用户 Beta，NPS ≥ 25 |
| **M5：正式发布** | Week 12+ | 三平台安装包，代码签名，文档齐全 | v1.0.0 发布到 GitHub Releases |

---

## 关键检查点（Checkpoints）

### Checkpoint 1：接口契约就绪（S1 结束）
- [ ] `shared/types.ts` 完成，三方（前端/主进程/后端）引用
- [ ] 接口评审通过

### Checkpoint 2：通信链路打通（S2 结束）
- [ ] `health` 接口端到端可用
- [ ] 延迟 ≤ 100ms
- [ ] 错误处理就绪（Python 崩溃提示）

### Checkpoint 3：核心流程联调（S3 结束）
- [ ] PDF 解析 → 匹配 → Excel 导出全流程
- [ ] 性能：200 笔 ≤ 20s
- [ ] 准确率：PDF ≥ 95%，匹配 ≥ 90%

### Checkpoint 4：Beta 测试通过（S4 结束）
- [ ] 10 名用户测试完成
- [ ] NPS ≥ 25，SUS ≥ 70
- [ ] P0 Bug 清零

### Checkpoint 5：发布就绪（S5 结束）
- [ ] 三平台打包成功
- [ ] 代码签名完成
- [ ] 体积 ≤ 150MB
- [ ] 文档齐全

---

## 风险登记册

| 风险 | 概率 | 影响 | 等级 | 缓解措施 | 负责人 |
|------|------|------|------|---------|--------|
| Python 进程启动失败（路径问题） | 中 | 高 | 🔴 P0 | 1. 确定路径策略；2. 开发/打包双路径测试 | 全栈 A |
| PDF 解析准确率不达标（<95%） | 中 | 高 | 🔴 P0 | 1. 收集 100+ 样本；2. OCR 备用方案 | Python C |
| 打包体积过大（>150MB） | 高 | 中 | 🟡 P1 | 1. UPX 压缩；2. 排除未用模块 | 全栈 A |
| 跨平台兼容性问题 | 中 | 中 | 🟡 P1 | 1. CI 矩阵构建；2. 三平台每日 build | 测试 D |

---

## 每周度量指标

| 指标 | 目标 | 测量方法 |
|------|------|---------|
| **任务完成率** | ≥ 90% | 每周五统计 GitHub Issues 完成数 |
| **代码覆盖率** | ≥ 70% | `pytest --cov` |
| **构建成功率** | 100% | CI 绿色通过率 |
| **Bug 数量（Open）** | ≤ 10 | GitHub Issues 开放数 |
| **P0 Bug 修复时间** | ≤ 1 天 | 从创建到关闭的时间 |

---

## 相关链接

- **Implementation Plans**：[[2026-04-27 - Finance-Agent - Project Management Implementation Plan.md]]（项目管理视角）、[[2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan.md]]（技术架构视角）
- **Architecture**：[[2026-04-27 - finance-agent Architecture]] — 系统架构
- **PRD**：[[Finance-Agent PRD]] — 产品需求

---

**Status**：📋 Planned（Week 5 启动）  
**Next**：立即启动 **S1 步骤 1-3**（创建仓库、定义接口、搭建脚手架）
