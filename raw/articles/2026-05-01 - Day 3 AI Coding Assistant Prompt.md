# finance-agent 项目 Day 3 开发任务

## 项目背景
finance-agent 是一个面向企业主的智能财务助手（桌面应用），采用 **Electron + React + TypeScript**（前端）与 **Python + nanobot SDK**（后端）的混合架构。前后端通过 **stdio JSON-RPC 2.0** 协议通信。

**当前阶段**：Phase 2 — S3 核心功能开发（Week 5 Day 3）  
**今日目标**：完成 S2 验收（M1 里程碑）+ 开始 S3 核心功能（Mock 服务器、PDF 解析、Excel 生成、对账算法、前端 UI）

**Day 2 已完成**：
- ✅ `PythonProcessManager` 实现（spawn、pendingRequests Map、stdout 解析、10s 超时）
- ✅ IPC 处理器注册（`health` 接口）
- ✅ 前端调用验证（点击按钮 → 1 秒内显示"后端状态：正常"）
- ✅ 错误处理（进程崩溃监听 + 前端状态更新）

**今日主题**：前后端并行开发，前端使用 Mock 数据，后端实现真实逻辑。

---

## 今日任务清单（S3 阶段）


### 任务 2：后端实现 PDF 解析工具（Python 工程师 C 负责）

**目标**：移植 Phase 1 的 `tools/pdf_parser.py`，支持 4 家银行，注册 IPC 方法 `parse_pdf`。

**参考文档**：
- Wiki Implementation Plan：步骤 8（第 202-206 行）
- Wiki Financial Requirements：`wiki/projects/2026-04-27 - Financial Automation System Requirements.md` — 数据模型 `Transaction`、`ParseResult`
- Wiki Technical Architecture：步骤 8（第 215-224 行）

**实现要求**：

#### 2.1 创建 `apps/python/src/tools/pdf_parser.py`
```python
import fitz  # PyMuPDF
import re
from typing import List, Dict, Optional
from datetime import datetime
from ..models import Transaction, ParseResult  # 假设有 models.py

class BankStatementParser:
    """银行流水解析器"""
    
    SUPPORTED_BANKS = ['中国银行', '招商银行', '工商银行', '建设银行']
    
    def __init__(self):
        self.confidence = 1.0
    
    def parse(self, file_path: str, bank: Optional[str] = None) -> ParseResult:
        """解析 PDF 银行流水"""
        doc = fitz.open(file_path)
        transactions = []
        
        # 自动识别银行（如果未指定）
        if not bank:
            bank = self._detect_bank(doc)
        
        # 按页解析
        for page_num in range(len(doc)):
            page = doc[page_num]
            text = page.get_text()
            page_transactions = self._parse_page(text, bank)
            transactions.extend(page_transactions)
        
        doc.close()
        
        return ParseResult(
            transactions=transactions,
            bank=bank,
            statement_date=self._extract_statement_date(transactions),
            opening_balance=None,
            closing_balance=None,
            confidence=self.confidence,
            errors=[],
            warnings=[]
        )
    
    def _detect_bank(self, doc) -> str:
        """通过前 3 页文本识别银行"""
        sample_text = ''
        for i in range(min(3, len(doc))):
            sample_text += doc[i].get_text()
        
        for bank in self.SUPPORTED_BANKS:
            if bank in sample_text:
                return bank
        return '未知银行'
    
    def _parse_page(self, text: str, bank: str) -> List[Transaction]:
        """解析单页文本，提取交易记录"""
        transactions = []
        # 简化示例：实际需根据银行格式定制正则
        lines = text.split('\n')
        for line in lines:
            # 示例正则：匹配日期 + 金额 + 描述
            match = re.search(r'(\d{4}-\d{2}-\d{2}).*?([\+\-]?\d+\.\d{2}).*?([一-鿿]+)', line)
            if match:
                date_str, amount_str, desc = match.groups()
                try:
                    transaction = Transaction(
                        date=datetime.strptime(date_str, '%Y-%m-%d').date(),
                        description=desc,
                        amount=Decimal(amount_str),
                        currency='CNY',
                        direction='income' if Decimal(amount_str) > 0 else 'expense',
                        counterparty=self._extract_counterparty(desc),
                        reference_number=None,
                        notes=None
                    )
                    transactions.append(transaction)
                except Exception as e:
                    self.confidence -= 0.01
        return transactions
    
    def _extract_counterparty(self, description: str) -> Optional[str]:
        """从描述中提取对方户名"""
        # 简化：实际需根据银行格式提取
        return description[:20] if description else None
    
    def _extract_statement_date(self, transactions: List[Transaction]) -> Optional[datetime.date]:
        """从交易中提取账单日期（最后一笔交易的日期）"""
        if transactions:
            return transactions[-1].date
        return None
```

#### 2.2 注册 IPC 方法到 `bridge.py`
```python
from .tools.pdf_parser import BankStatementParser

parser = BankStatementParser()

async def handle_parse_pdf(params: dict) -> dict:
    file_path = params.get('file_path')
    bank = params.get('bank')
    
    if not file_path:
        return {'success': False, 'error': '缺少 file_path 参数'}
    
    try:
        result = parser.parse(file_path, bank)
        return {
            'success': True,
            'transactions': [t.__dict__ for t in result.transactions],
            'bank': result.bank,
            'statement_date': result.statement_date.isoformat() if result.statement_date else None,
            'confidence': result.confidence,
            'errors': result.errors
        }
    except Exception as e:
        return {'success': False, 'error': str(e)}

# 在 JSONRPCServer 的 methods 中添加
self.methods = {
    'health': self.handle_health,
    'parse_pdf': handle_parse_pdf,  # 新增
}
```

#### 2.3 编写单元测试 `apps/python/tests/test_pdf_parser.py`
```python
import pytest
from src.tools.pdf_parser import BankStatementParser

@pytest.mark.asyncio
async def test_parse_sample_pdf():
    parser = BankStatementParser()
    result = parser.parse('tests/samples/bank_sample.pdf')
    
    assert result.success
    assert len(result.transactions) > 0
    assert result.bank in parser.SUPPORTED_BANKS
    assert result.confidence >= 0.95
```

**验收标准**：
- ✅ 支持 4 家银行（中行、招行、工行、建行）
- ✅ 提取 6 个核心字段：date、amount、counterparty、description、reference_number、balance
- ✅ 解析准确率 ≥ 95%（基于 50 份样本测试）
- ✅ IPC 方法 `parse_pdf` 已注册，`shared/types.ts` 类型匹配

---

### 任务 3：后端实现 Excel 生成工具（Python 工程师 C 负责）

**目标**：创建 `tools/excel_builder.py`，生成 5 个工作表，注册 IPC 方法 `generate_excel`。

**参考文档**：
- Wiki Implementation Plan：步骤 9（第 208-212 行）
- Wiki Technical Architecture：步骤 9（第 225-232 行）

**实现要求**：
```python
import openpyxl
from openpyxl.styles import Font, PatternFill, Alignment
from typing import List
from ..models import Transaction, ReconcileResult

class ExcelBuilder:
    """对账结果 Excel 生成器"""
    
    def build(self, result: ReconcileResult, output_path: str) -> str:
        """生成 5 个工作表"""
        wb = openpyxl.Workbook()
        
        # 删除默认 Sheet
        wb.remove(wb.active)
        
        # 1. 对账摘要
        ws_summary = wb.create_sheet('对账摘要')
        self._write_summary(ws_summary, result)
        
        # 2. 已匹配
        ws_matched = wb.create_sheet('已匹配')
        self._write_transactions(ws_matched, result.matched, fill=PatternFill(start_color='C6EFCE', end_color='C6EFCE', fill_type='solid'))
        
        # 3. 银行未达
        ws_bank_unreconciled = wb.create_sheet('银行未达')
        self._write_transactions(ws_bank_unreconciled, result.unreconciled_bank, fill=PatternFill(start_color='FFEB9C', end_color='FFEB9C', fill_type='solid'))
        
        # 4. 台账未达
        ws_ledger_unreconciled = wb.create_sheet('台账未达')
        self._write_transactions(ws_ledger_unreconciled, result.unreconciled_ledger, fill=PatternFill(start_color='FFEB9C', end_color='FFEB9C', fill_type='solid'))
        
        # 5. 可疑匹配
        ws_suspicious = wb.create_sheet('可疑匹配')
        self._write_transactions(ws_suspicious, result.suspicious, fill=PatternFill(start_color='FFC7CE', end_color='FFC7CE', fill_type='solid'))
        
        # 保存
        wb.save(output_path)
        return output_path
    
    def _write_summary(self, ws, result):
        """写入摘要统计"""
        ws['A1'] = '对账结果摘要'
        ws['A1'].font = Font(bold=True, size=14)
        
        ws['A3'] = '总交易数'
        ws['B3'] = len(result.matched) + len(result.unreconciled_bank) + len(result.unreconciled_ledger)
        ws['A4'] = '已匹配'
        ws['B4'] = len(result.matched)
        ws['A5'] = '银行未达'
        ws['B5'] = len(result.unreconciled_bank)
        ws['A6'] = '台账未达'
        ws['B6'] = len(result.unreconciled_ledger)
        ws['A7'] = '可疑匹配'
        ws['B7'] = len(result.suspicious)
        ws['A8'] = '匹配率'
        ws['B8'] = f'{len(result.matched) / (len(result.matched) + len(result.unreconciled_bank) + len(result.unreconciled_ledger)) * 100:.1f}%'
    
    def _write_transactions(self, ws, transactions: List[Transaction], fill=None):
        """写入交易列表"""
        headers = ['日期', '描述', '金额', '币种', '方向', '对方户名', '流水号']
        for col, header in enumerate(headers, start=1):
            cell = ws.cell(row=1, column=col, value=header)
            cell.font = Font(bold=True)
            cell.fill = PatternFill(start_color='4472C4', end_color='4472C4', fill_type='solid')
            cell.font = Font(bold=True, color='FFFFFF')
        
        for row, t in enumerate(transactions, start=2):
            ws.cell(row=row, column=1, value=t.date.isoformat())
            ws.cell(row=row, column=2, value=t.description)
            ws.cell(row=row, column=3, value=float(t.amount))
            ws.cell(row=row, column=4, value=t.currency)
            ws.cell(row=row, column=5, value=t.direction)
            ws.cell(row=row, column=6, value=t.counterparty)
            ws.cell(row=row, column=7, value=t.reference_number)
        
        if fill:
            for row in range(2, len(transactions) + 2):
                for col in range(1, 8):
                    ws.cell(row=row, column=col).fill = fill
        
        # 冻结首行
        ws.freeze_panes = 'A2'
```

**注册 IPC 方法**：
```python
async def handle_generate_excel(params: dict) -> dict:
    result = params.get('reconcile_result')
    output_path = params.get('output_path', 'reconcile_result.xlsx')
    
    builder = ExcelBuilder()
    saved_path = builder.build(result, output_path)
    return {'success': True, 'excel_path': saved_path}
```

**验收标准**：
- ✅ 生成 5 个工作表（对账摘要、已匹配、银行未达、台账未达、可疑匹配）
- ✅ 条件格式：已匹配绿、未达黄、可疑红
- ✅ 自动列宽、冻结首行、插入统计公式
- ✅ IPC 方法 `generate_excel` 已注册

---

### 任务 4：后端实现对账算法（Python 工程师 C 负责）

**目标**：创建 `tools/reconciler.py`，实现 4 阶段匹配，注册 IPC 方法 `reconcile`。

**参考文档**：
- Wiki Implementation Plan：步骤 10（第 214-218 行）
- Wiki Technical Architecture：步骤 10（第 235-244 行）

**实现要求**：
```python
from rapidfuzz import fuzz
from typing import List, Dict
from ..models import Transaction, ReconcileResult

class Reconciler:
    """四阶段对账算法"""
    
    def __init__(self):
        self.stage_weights = {
            'exact': 1.0,      # 精确匹配
            'rule': 0.95,      # 规则匹配
            'fuzzy': 0.85,     # 模糊匹配
            'unreconciled': 0.0  # 未达
        }
    
    def reconcile(self, bank_transactions: List[Transaction], 
                 ledger_transactions: List[Transaction]) -> ReconcileResult:
        """执行四阶段对账"""
        matched = []
        bank_unreconciled = list(bank_transactions)
        ledger_unreconciled = list(ledger_transactions)
        suspicious = []
        
        # 阶段 1：精确匹配
        self._exact_match(bank_unreconciled, ledger_unreconciled, matched)
        
        # 阶段 2：规则匹配
        self._rule_match(bank_unreconciled, ledger_unreconciled, matched, suspicious)
        
        # 阶段 3：模糊匹配
        self._fuzzy_match(bank_unreconciled, ledger_unreconciled, matched, suspicious)
        
        # 阶段 4：未达分类
        # 剩余的 bank_unreconciled 和 ledger_unreconciled 即为未达账
        
        return ReconcileResult(
            matched=matched,
            bank_unreconciled=bank_unreconciled,
            ledger_unreconciled=ledger_unreconciled,
            suspicious=suspicious,
            total_bank=len(bank_transactions),
            total_ledger=len(ledger_transactions),
            match_rate=len(matched) / len(bank_transactions) if bank_transactions else 0
        )
    
    def _exact_match(self, bank_list, ledger_list, matched):
        """精确匹配：金额相同（±0.01）+ 日期差 ≤ 3 天 + 户名相似度 ≥ 0.9"""
        for bank_tx in list(bank_list):
            for ledger_tx in list(ledger_list):
                if (abs(bank_tx.amount - ledger_tx.amount) <= 0.01 and
                    abs((bank_tx.date - ledger_tx.date).days) <= 3 and
                    fuzz.ratio(bank_tx.counterparty or '', ledger_tx.counterparty or '') >= 90):
                    matched.append({'bank': bank_tx, 'ledger': ledger_tx, 'method': 'exact'})
                    bank_list.remove(bank_tx)
                    ledger_list.remove(ledger_tx)
                    break
    
    def _rule_match(self, bank_list, ledger_list, matched, suspicious):
        """规则匹配：预定义映射规则（如"支付宝"→"支付宝备付金"）"""
        rules = [
            {'pattern': '支付宝', 'replace': '支付宝备付金'},
            {'pattern': '微信', 'replace': '微信支付科技有限公司'},
        ]
        
        for rule in rules:
            for bank_tx in list(bank_list):
                if rule['pattern'] in (bank_tx.counterparty or ''):
                    bank_tx.counterparty = rule['replace']
        
        # 重新执行精确匹配
        self._exact_match(bank_list, ledger_list, matched)
    
    def _fuzzy_match(self, bank_list, ledger_list, matched, suspicious):
        """模糊匹配：剩余交易按综合相似度匹配（阈值 0.85）"""
        for bank_tx in list(bank_list):
            best_match = None
            best_score = 0.85  # 阈值
            
            for ledger_tx in list(ledger_list):
                score = fuzz.ratio(bank_tx.description or '', ledger_tx.description or '')
                if score > best_score:
                    best_score = score
                    best_match = ledger_tx
            
            if best_match:
                matched.append({'bank': bank_tx, 'ledger': best_match, 'method': 'fuzzy', 'score': best_score})
                bank_list.remove(bank_tx)
                ledger_list.remove(best_match)
            else:
                # 相似度 0.8-0.85 的归入可疑
                score = fuzz.ratio(bank_tx.description or '', '') if ledger_list else 0
                if 0.80 <= score < 0.85:
                    suspicious.append({'bank': bank_tx, 'score': score})
```

**注册 IPC 方法**：
```python
# 在 bridge.py 中添加
reconciler = Reconciler()

async def handle_reconcile(params: dict) -> dict:
    pdf_path = params.get('pdf_path')
    ledger_path = params.get('ledger_path')
    output_path = params.get('output_path')
    
    # 解析 PDF
    parser = BankStatementParser()
    parse_result = parser.parse(pdf_path)
    
    # 读取台账（简化：实际需解析 Excel）
    ledger_transactions = []  # TODO: 实现台账读取
    
    # 执行对账
    reconcile_result = reconciler.reconcile(parse_result.transactions, ledger_transactions)
    
    # 生成 Excel
    builder = ExcelBuilder()
    excel_path = builder.build(reconcile_result, output_path or 'reconcile_result.xlsx')
    
    return {
        'success': True,
        'matched_count': len(reconcile_result.matched),
        'unreconciled_bank': len(reconcile_result.bank_unreconciled),
        'unreconciled_ledger': len(reconcile_result.ledger_unreconciled),
        'excel_path': excel_path,
        'processing_time_ms': 15000  # TODO: 实际计时
    }
```

**性能优化**：
- ✅ 200 笔交易 ≤ 20 秒
- ✅ 匹配率 ≥ 90%（人工复核后）

---

### 任务 5：前端文件拖拽与预览（前端工程师 B 负责）

**目标**：实现 `FileDropZone.tsx`（拖拽上传）+ 交易表格预览。

**参考文档**：
- Wiki Implementation Plan：步骤 11（第 220-224 行）
- Wiki Technical Architecture：步骤 11-12（第 250-263 行）

**实现要求**：
```tsx
// apps/renderer/src/components/FileDropZone.tsx
import { useState, useCallback } from 'react';
import { Upload, message } from 'antd';

export function FileDropZone({ onFilesSelected }: { onFilesSelected: (files: File[]) => void }) {
  const [files, setFiles] = useState<File[]>([]);
  
  const handleDrop = useCallback((e: React.DragEvent<HTMLDivElement>) => {
    e.preventDefault();
    const droppedFiles = Array.from(e.dataTransfer.files);
    const validFiles = droppedFiles.filter(f => 
      f.name.endsWith('.pdf') || f.name.endsWith('.xlsx') || f.name.endsWith('.xls')
    );
    
    if (validFiles.length < droppedFiles.length) {
      message.warning('仅支持 PDF 和 Excel 文件');
    }
    
    setFiles(prev => [...prev, ...validFiles]);
    onFilesSelected(validFiles);
  }, [onFilesSelected]);
  
  return (
    <div 
      onDrop={handleDrop}
      onDragOver={(e) => e.preventDefault()}
      style={{
        border: '2px dashed #ccc',
        borderRadius: '8px',
        padding: '40px',
        textAlign: 'center',
        backgroundColor: '#fafafa'
      }}
    >
      <Upload.Trigger>
        <p>拖拽文件到此处，或点击上传</p>
        <p>支持 PDF、Excel 格式</p>
      </Upload.Trigger>
      
      {files.length > 0 && (
        <ul>
          {files.map((f, i) => (
            <li key={i}>{f.name} ({(f.size / 1024).toFixed(1)} KB)</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

**验收标准**：
- ✅ 拖拽文件视觉高亮反馈
- ✅ 自动识别文件类型（PDF/Excel）
- ✅ 显示文件列表（文件名、大小、状态）
- ✅ 支持删除已选择文件

---

## 交付物清单

| 任务   | 交付文件                                                           | 状态    |
| ---- | -------------------------------------------------------------- | ----- |
| 任务 2 | `apps/python/src/tools/pdf_parser.py` + 注册 `parse_pdf`         | ⏳ 待完成 |
| 任务 3 | `apps/python/src/tools/excel_builder.py` + 注册 `generate_excel` | ⏳ 待完成 |
| 任务 4 | `apps/python/src/tools/reconciler.py` + 注册 `reconcile`         | ⏳ 待完成 |
| 任务 5 | `apps/renderer/src/components/FileDropZone.tsx`                | ⏳ 待完成 |

**整体验收标准**（S3 阶段）：
- ✅ 后端实现 PDF 解析、Excel 生成、对账算法三大核心工具
- ✅ IPC 方法全部注册（`parse_pdf`、`generate_excel`、`reconcile`）
- ✅ 前端文件拖拽 + 预览功能就绪

---

## 技术约束与注意事项

1. **类型一致性**：所有 IPC 方法的参数/返回值必须符合 `shared/types.ts`
2. **Phase 1 代码复用**：从 `bank_parser/` 包移植代码，保持 Core Library 独立性
3. **性能目标**：PDF 解析 ≤ 10 秒/份（50 页内），对账 ≤ 20 秒（200 笔）

---

## 遇到问题时的参考资源

| 问题 | 查阅 Wiki 页面 |
|------|---------|
| PDF 解析如何实现？ | `wiki/tech-ref/2026-04-28 - nanobot Python SDK.md`（参考工具设计模式） |
| Excel 如何生成带格式？ | `wiki/projects/2026-04-27 - Financial Automation System Requirements.md`（数据模型） |
| 对账算法细节？ | `wiki/projects/2026-04-27 - Finance-Agent - Project Management Implementation Plan.md` 步骤 10 |
| 前端 Mock 如何设计？ | `wiki/projects/2026-04-28 - Finance-Agent - Technical Architecture Implementation Plan.md` 步骤 7 |

---

**提示词结束** — 现在可以复制上述内容发送给 AI Coding 助手，它会按照结构化任务清单执行 Day 3 的开发工作。
