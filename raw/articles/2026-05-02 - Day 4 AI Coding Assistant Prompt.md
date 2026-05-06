# finance-agent 项目 Day 4 开发任务

## 项目背景
finance-agent 是一个面向企业主的智能财务助手（桌面应用），采用 **Electron + React + TypeScript**（前端）与 **Python + nanobot SDK**（后端）的混合架构。前后端通过 **stdio JSON-RPC 2.0** 协议通信。

**当前阶段**：Phase 2 — S3 核心功能开发（Week 5 Day 4）  
**今日目标**：完成前端 UI 组件（交易表格、仪表盘、进度条）+ 端到端联调，为 M2 里程碑（核心功能完整）做准备。

**Day 1-3 已完成**：
- ✅ S1：Monorepo 结构、接口契约、三方脚手架
- ✅ S2：PythonProcessManager、IPC 处理器、端到端 health 验证
- ✅ S3 开始：Mock 服务器、PDF 解析、Excel 生成、对账算法（后端工具就绪）
- ✅ 前端：FileDropZone 组件、文件拖拽与预览

---

## 今日任务清单（S3 阶段：步骤 11-13）

### 任务 1：实现交易表格组件（前端工程师 B 负责）

**目标**：创建 `apps/renderer/src/components/TransactionTable.tsx`，展示解析后的交易列表，支持三色高亮（已匹配/未达/可疑）。

**参考文档**：
- Wiki Implementation Plan：`wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 12（第 226-230 行）
- Wiki Technical Architecture：步骤 11-12（第 247-263 行）

**实现要求**：
```tsx
// apps/renderer/src/components/TransactionTable.tsx
import { Table, Tag, Space, Button, Typography } from 'antd';
import type { ColumnsType } from 'antd/es/table';
import { Transaction } from '@shared/types';

const { Text } = Typography;

interface TransactionTableProps {
  transactions: Transaction[];
  loading?: boolean;
  highlight?: 'matched' | 'unreconciled' | 'suspicious';
}

export function TransactionTable({ transactions, loading, highlight }: TransactionTableProps) {
  const columns: ColumnsType<Transaction>[] = [
    {
      title: '日期',
      dataIndex: 'date',
      key: 'date',
      sorter: (a, b) => a.date.localeCompare(b.date),
      width: 120,
    },
    {
      title: '描述',
      dataIndex: 'description',
      key: 'description',
      ellipsis: true,
      width: 300,
    },
    {
      title: '金额',
      dataIndex: 'amount',
      key: 'amount',
      render: (amount: number) => (
        <Text strong style={{ color: amount >= 0 ? '#52c41a' : '#ff4d4f' }}>
          {amount.toFixed(2)}
        </Text>
      ),
      sorter: (a, b) => a.amount - b.amount,
      width: 120,
    },
    {
      title: '方向',
      dataIndex: 'direction',
      key: 'direction',
      render: (dir: string) => (
        <Tag color={dir === 'income' ? 'green' : dir === 'expense' ? 'red' : 'blue'}>
          {dir === 'income' ? '收入' : dir === 'expense' ? '支出' : '转账'}
        </Tag>
      ),
      filters: [
        { text: '收入', value: 'income' },
        { text: '支出', value: 'expense' },
        { text: '转账', value: 'transfer' },
      ],
      onFilter: (value, record) => record.direction === value,
      width: 100,
    },
    {
      title: '对方户名',
      dataIndex: 'counterparty',
      key: 'counterparty',
      ellipsis: true,
      width: 200,
    },
    {
      title: '流水号',
      dataIndex: 'reference_number',
      key: 'reference_number',
      width: 150,
    },
    {
      title: '操作',
      key: 'action',
      render: (_, record) => (
        <Space>
          <Button type="link" size="small">编辑</Button>
          <Button type="link" size="small" danger>删除</Button>
        </Space>
      ),
      width: 120,
    },
  ];

  // 根据 highlight 类型设置行样式
  const rowClassName = (record: Transaction) => {
    if (highlight === 'matched') return 'row-matched';
    if (highlight === 'unreconciled') return 'row-unreconciled';
    if (highlight === 'suspicious') return 'row-suspicious';
    return '';
  };

  return (
    <Table
      columns={columns}
      dataSource={transactions}
      rowKey={(record, index) => `${record.reference_number || index}`}
      loading={loading}
      pagination={{ pageSize: 20, showSizeChanger: true, showTotal: (total) => `共 ${total} 条` }}
      scroll={{ y: 400 }}
      bordered
      size="middle"
      rowClassName={rowClassName}
    />
  );
}
```

**添加样式**（在 `App.css` 或 `index.css` 中）：
```css
.row-matched {
  background-color: #f6ffed;  /* 绿色 */
}

.row-unreconciled {
  background-color: #fffbe6;  /* 黄色 */
}

.row-suspicious {
  background-color: #fff2e8;  /* 红色 */
}
```

**验收标准**：
- ✅ 表格展示交易列表（前 20 行，可编辑）
- ✅ 三色高亮：已匹配（绿）、未达（黄）、可疑（红）
- ✅ 支持排序、分页、筛选（按方向）
- ✅ 可编辑（点击"编辑"按钮弹出编辑框）

---

### 任务 2：实现对账结果展示（前端工程师 B 负责）

**目标**：创建 `apps/renderer/src/components/ReconDashboard.tsx`，展示对账统计卡片 + 饼图。

**参考文档**：
- Wiki Implementation Plan：步骤 12（第 226-230 行）

**实现要求**：
```tsx
// apps/renderer/src/components/ReconDashboard.tsx
import { Card, Statistic, Row, Col, Progress, Tag } from 'antd';
import { ReconcileResult } from '@shared/types';
import { useEffect, useState } from 'react';
import { Pie } from '@ant-design/charts';

interface ReconDashboardProps {
  result: ReconcileResult | null;
}

export function ReconDashboard({ result }: ReconDashboardProps) {
  if (!result) {
    return <div>暂无对账结果</div>;
  }

  const {
    matched_count,
    unreconciled_bank,
    unreconciled_ledger,
    processing_time_ms,
  } = result;

  const total = matched_count + unreconciled_bank + unreconciled_ledger;
  const matchRate = total > 0 ? ((matched_count / total) * 100).toFixed(1) : '0.0';

  // 饼图数据
  const pieData = [
    { type: '已匹配', value: matched_count, itemStyle: { color: '#52c41a' } },
    { type: '银行未达', value: unreconciled_bank, itemStyle: { color: '#faad14' } },
    { type: '台账未达', value: unreconciled_ledger, itemStyle: { color: '#ff4d4f' } },
  ];

  return (
    <div>
      <Row gutter={16}>
        <Col span={6}>
          <Card>
            <Statistic
              title="匹配率"
              value={matchRate}
              suffix="%"
              valueStyle={{ color: '#3f8600' }}
            />
          </Card>
        </Col>
        <Col span={6}>
          <Card>
            <Statistic
              title="已匹配"
              value={matched_count}
              valueStyle={{ color: '#52c41a' }}
            />
          </Card>
        </Col>
        <Col span={6}>
          <Card>
            <Statistic
              title="银行未达"
              value={unreconciled_bank}
              valueStyle={{ color: '#faad14' }}
            />
          </Card>
        </Col>
        <Col span={6}>
          <Card>
            <Statistic
              title="台账未达"
              value={unreconciled_ledger}
              valueStyle={{ color: '#ff4d4f' }}
            />
          </Card>
        </Col>
      </Row>

      <Row gutter={16} style={{ marginTop: '16px' }}>
        <Col span={12}>
          <Card title="对账结果分布">
            <Pie
              data={pieData}
              angleField="value"
              colorField="type"
              radius={0.8}
              label={{ type: 'spider', content: '{name}\n{percentage}' }}
              interactions={[{ type: 'element-active' }]}
            />
          </Card>
        </Col>
        <Col span={12}>
          <Card title="处理信息">
            <p>处理时间：{(processing_time_ms / 1000).toFixed(2)} 秒</p>
            <p>Excel 路径：{result.excel_path}</p>
            <p>
              状态：
              <Tag color="green">完成</Tag>
            </p>
          </Card>
        </Col>
      </Row>
    </div>
  );
}
```

**验收标准**：
- ✅ 统计卡片显示匹配率、已匹配数、未达数
- ✅ 饼图可视化对账结果分布
- ✅ 显示处理时间和 Excel 路径
- ✅ 状态标签显示"完成"（绿色）

---

### 任务 3：实现进度条组件（前端工程师 B 负责）

**目标**：创建 `apps/renderer/src/components/ProgressSteps.tsx`，展示对账进度（解析 → 匹配 → 导出）。

**实现要求**：
```tsx
// apps/renderer/src/components/ProgressSteps.tsx
import { Steps, Typography } from 'antd';
import { useState, useEffect } from 'react';

const { Text } = Typography;

interface ProgressStepsProps {
  currentStep: number; // 0-3: 未开始、解析中、匹配中、导出中、完成
  processingTime?: number; // 毫秒
}

export function ProgressSteps({ currentStep, processingTime }: ProgressStepsProps) {
  const steps = [
    { title: '解析 PDF', description: '正在解析银行流水' },
    { title: '智能匹配', description: '执行四阶段对账算法' },
    { title: '生成 Excel', description: '输出对账报告' },
    { title: '完成', description: '对账完成' },
  ];

  return (
    <div>
      <Steps
        current={currentStep}
        items={steps}
        status={currentStep === steps.length - 1 ? 'finish' : 'process'}
      />
      {processingTime && (
        <Text type="secondary" style={{ marginTop: '8px', display: 'block' }}>
          总耗时：{(processingTime / 1000).toFixed(2)} 秒
        </Text>
      )}
    </div>
  );
}
```

**集成到 `App.tsx`**：
```tsx
const [currentStep, setCurrentStep] = useState(0);

// 在对账时更新步骤
const handleReconcile = async () => {
  setCurrentStep(0); // 开始
  setLoading(true);
  
  try {
    setCurrentStep(1); // 解析中
    // 调用 parse_pdf
    setCurrentStep(2); // 匹配中
    // 调用 reconcile
    setCurrentStep(3); // 导出中
    // 生成 Excel
    setCurrentStep(4); // 完成
  } finally {
    setLoading(false);
  }
};

return (
  <div>
    <ProgressSteps currentStep={currentStep} processingTime={processingTimeMs} />
    {/* 其他组件 */}
  </div>
);
```

**验收标准**：
- ✅ 步骤条显示当前进度（解析 → 匹配 → 导出 → 完成）
- ✅ 完成时显示总耗时
- ✅ 步骤状态正确（process/finish）

---

### 任务 4：端到端联调（前后端协同）

**目标**：前端调用真实 `window.electronAPI.reconcile()`，后端执行完整流程，前端展示结果。

**参考文档**：
- Wiki Implementation Plan：步骤 13（第 232-243 行）
- Wiki Technical Architecture：联调（第 256-263 行）

**测试流程**：
```tsx
// 在 App.tsx 中添加对账按钮和逻辑
const [reconcileResult, setReconcileResult] = useState<ReconcileResult | null>(null);
const [selectedFiles, setSelectedFiles] = useState<File[]>([]);
const [loading, setLoading] = useState(false);
const [currentStep, setCurrentStep] = useState(0);
const [processingTimeMs, setProcessingTimeMs] = useState(0);

const handleReconcile = async () => {
  if (selectedFiles.length < 2) {
    message.warning('请选择 PDF 和 Excel 文件');
    return;
  }

  const pdfFile = selectedFiles.find(f => f.name.endsWith('.pdf'));
  const ledgerFile = selectedFiles.find(f => f.name.endsWith('.xlsx') || f.name.endsWith('.xls'));

  if (!pdfFile || !ledgerFile) {
    message.error('请选择 PDF 和 Excel 文件各一个');
    return;
  }

  setLoading(true);
  setCurrentStep(0);
  const startTime = Date.now();

  try {
    setCurrentStep(1);
    message.info('正在解析 PDF...');

    // 调用对账接口
    const result = await window.electronAPI.reconcile({
      pdf_path: pdfFile.path || pdfFile.name,
      ledger_path: ledgerFile.path || ledgerFile.name,
    });

    setCurrentStep(4);
    setProcessingTimeMs(Date.now() - startTime);

    if (result.success) {
      setReconcileResult(result);
      message.success('对账完成！');
    } else {
      message.error(`对账失败：${result.error}`);
    }
  } catch (error: any) {
    message.error(`对账出错：${error.message}`);
  } finally {
    setLoading(false);
  }
};
```

**验收标准**（来自 Wiki）：
- ✅ 上传 PDF + 台账 Excel → 30 秒内生成 Excel 文件
- ✅ 表格正确高亮（已匹配绿、未达黄、可疑红）
- ✅ 仪表盘统计数据准确
- ✅ 导出按钮可下载文件

**性能测试**（200 笔交易计时）：
- ✅ 对账 ≤ 20 秒
- ✅ 匹配率 ≥ 90%

---

## 交付物清单

| 任务 | 交付文件 | 状态 |
|------|---------|------|
| 任务 1 | `apps/renderer/src/components/TransactionTable.tsx` + 样式 | ⏳ 待完成 |
| 任务 2 | `apps/renderer/src/components/ReconDashboard.tsx` | ⏳ 待完成 |
| 任务 3 | `apps/renderer/src/components/ProgressSteps.tsx` | ⏳ 待完成 |
| 任务 4 | 更新 `App.tsx` 对账功能 + 端到端联调 | ⏳ 待完成 |

**整体验收标准**（S3 阶段 + M2 里程碑）：
- ✅ 前端 UI 组件完整（文件拖拽、交易表格、仪表盘、进度条）
- ✅ 端到端对账流程打通（PDF → 匹配 → Excel）
- ✅ 性能达标（200 笔 ≤ 20s，准确率 ≥ 90%）
- ✅ 三色高亮正确（已匹配绿、未达黄、可疑红）

---

## 技术约束与注意事项

1. **表格组件选择**：示例使用 AntD Table，可用 `ag-grid` 或 `tanstack-table` 替代
2. **图表库**：示例使用 G2Plot Pie，可用 `echarts` 或 `recharts` 替代
3. **Mock 与真实切换**：`if (window.electronAPI)` 判断是否有真实后端
4. **性能优化**：大数据量时使用虚拟滚动（react-window）

---

## 遇到问题时的参考资源

| 问题 | 查阅 Wiki 页面 |
|------|---------|
| 对账算法如何工作？ | `wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 10 |
| IPC 调用链是怎样的？ | `wiki/tech-ref/2026-04-28 - Electron IPC Deep Dive.md` |
| nanobot 如何集成？ | `wiki/tech-ref/2026-04-28 - nanobot Python SDK.md` |

---

**提示词结束** — 现在可以复制上述内容发送给 AI Coding 助手（Claude、GPT、Copilot 等），它会按照结构化任务清单执行 Day 4 的开发工作。
