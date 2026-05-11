# 06 SaaS API 接口设计

> 核心接口的 RESTful 设计，覆盖 PRD 里的六大模块。统一前缀 `/api/v1`。所有请求/响应均为 JSON。鉴权用 JWT Bearer Token。

## 一、领域模型核心实体

```
User             用户/老板
Tenant           租户
Entity           个体户/公司主体
Park             税收园区
Invoice          发票
Contract         合同
BankFlow         资金流水
LogisticsProof   物流凭证
ComplianceCheck  四流匹配检查
TaxFiling        税务申报
RebateRecord     园区返还记录
```

## 二、通用约定

### 鉴权
```
Authorization: Bearer <JWT>
```
JWT 载荷：`user_id`, `tenant_id`, `roles[]`

### 通用响应结构
```json
{
  "code": 0,
  "message": "ok",
  "data": { },
  "trace_id": "req-2026050810230012-a8f3"
}
```

### 分页
```
GET ...?page=1&page_size=20&sort=-created_at
```

### 错误码规范
- `0` 成功
- `4xxxx` 客户端错误
- `5xxxx` 服务端错误
- `6xxxx` 业务规则拒绝（如 60101 四流不匹配，60201 个体户额度超限）

## 三、模块 A：主体注册与管理

### A1 创建注册申请
```
POST /api/v1/entities/register
```
```json
{
  "owner_name": "王建国",
  "owner_id_card": "110101198001011234",
  "owner_id_card_front_url": "https://oss.../front.jpg",
  "owner_id_card_back_url": "https://oss.../back.jpg",
  "owner_phone": "13800001111",
  "entity_type": "INDIVIDUAL_BUSINESS",
  "preferred_park_id": "park_jx_001",
  "business_scope_tags": ["steel_trading", "logistics"],
  "preferred_name_candidates": ["XX市XX区建国钢材经营部", "XX市XX区建国商行"]
}
```

### A2 注册流程状态查询
```
GET /api/v1/entities/register/{register_id}
```
返回当前步骤、各步骤状态、预计完成时间。

### A3 主体矩阵查询（老板首页）
```
GET /api/v1/entities?status=ACTIVE
```
返回每个主体的：额度使用情况、合规评分、下次申报日期。

## 四、模块 B：智能开票引擎

### B1 智能分单（**最核心引擎**）
```
POST /api/v1/invoices/smart-allocate
```
请求：
```json
{
  "customer_id": "cust_77231",
  "amount_with_tax": 400000,
  "goods_items": [
    {"name": "螺纹钢 HRB400 Φ16", "qty": 50, "unit": "吨", "unit_price": 3800}
  ],
  "expected_invoice_date": "2026-05-09",
  "constraint": {
    "exclude_entity_ids": [],
    "max_split_count": 3
  }
}
```
响应：
```json
{
  "data": {
    "allocation_id": "alloc_20260508_55123",
    "splits": [
      {"entity_id": "ent_003", "amount": 280000, "reason": "..."},
      {"entity_id": "ent_005", "amount": 120000, "reason": "..."}
    ],
    "warnings": [],
    "compliance_pre_score": 95
  }
}
```

### B2 创建开票任务
```
POST /api/v1/invoices
```

### B3 发票池查询
```
GET /api/v1/invoices?entity_id=&customer_id=&date_from=&date_to=&status=
```

### B4 发票作废 / 红冲
```
POST /api/v1/invoices/{invoice_id}/cancel
POST /api/v1/invoices/{invoice_id}/redletter
```

### B5 额度查询
```
GET /api/v1/entities/{entity_id}/quota
```

## 五、模块 C：四流合一合规引擎

### C1 上传合同
```
POST /api/v1/contracts
```

### C2 上传/同步资金流水
```
POST /api/v1/bank-flows
POST /api/v1/bank-flows/sync
```

### C3 上传物流凭证（OCR 自动识别）
```
POST /api/v1/logistics-proofs
```
响应中包含 OCR 提取的金额、重量、车牌、时间。

### C4 四流匹配检查（**核心**）
```
POST /api/v1/compliance/check
```
响应：
```json
{
  "data": {
    "check_id": "chk_20260508_44511",
    "score": 88,
    "dimensions": {
      "contract_match": {"score": 100, "detail": "金额一致、品名一致"},
      "fund_match":     {"score": 95,  "detail": "到账金额=发票金额，到账时间T+1"},
      "goods_match":    {"score": 70,  "detail": "磅单数量略大于发票数量 0.16%"},
      "invoice_self":   {"score": 100, "detail": "发票本身合规"}
    },
    "warnings": [{"level": "MINOR", "message": "..."}],
    "blocked": false
  }
}
```

### C5 一键导出稽查应对包
```
POST /api/v1/compliance/audit-package
```

## 六、模块 D：自动报税与代缴

```
GET  /api/v1/tax-filings?entity_id=&period=2026Q2
POST /api/v1/tax-filings/{filing_id}/submit
POST /api/v1/tax-filings/auto-debit-authorization
GET  /api/v1/rebates?entity_id=&period=2026Q1
```

## 七、模块 E：金融服务

```
GET  /api/v1/finance/factoring/quota?entity_id=
POST /api/v1/finance/discount
GET  /api/v1/finance/repayments?entity_id=
```

## 八、Webhook（事件推送）

平台向外部系统推送事件：
```json
{
  "event": "INVOICE_ISSUED",
  "occurred_at": "2026-05-08T15:23:11Z",
  "payload": { "invoice_id": "inv_xxx" },
  "signature": "hmac-sha256-base64..."
}
```

支持事件：
- `ENTITY_REGISTERED`
- `INVOICE_ISSUED` / `INVOICE_CANCELLED`
- `COMPLIANCE_WARNING`
- `QUOTA_NEAR_LIMIT`（剩余 ≤10%）
- `REBATE_RECEIVED`
- `TAX_FILING_DUE` / `TAX_FILING_DONE`

## 九、数据库关键表（PostgreSQL）

```sql
CREATE TABLE entities (
  entity_id      VARCHAR(32) PRIMARY KEY,
  tenant_id      VARCHAR(32) NOT NULL,
  name           VARCHAR(128) NOT NULL,
  tax_no         VARCHAR(32) UNIQUE,
  park_id        VARCHAR(32),
  entity_type    VARCHAR(32),
  tax_mode       VARCHAR(32),
  status         VARCHAR(32),
  created_at     TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE invoices (
  invoice_id     VARCHAR(32) PRIMARY KEY,
  entity_id      VARCHAR(32) REFERENCES entities,
  customer_id    VARCHAR(32),
  contract_id    VARCHAR(32),
  amount         DECIMAL(18,2) NOT NULL,
  tax_amount     DECIMAL(18,2) NOT NULL,
  invoice_no     VARCHAR(32) UNIQUE,
  status         VARCHAR(16),
  issued_at      TIMESTAMPTZ
);

CREATE TABLE compliance_checks (
  check_id       VARCHAR(32) PRIMARY KEY,
  invoice_id     VARCHAR(32) REFERENCES invoices,
  score          INT,
  contract_score INT, fund_score INT, goods_score INT, invoice_score INT,
  blocked        BOOLEAN DEFAULT FALSE,
  detail_json    JSONB,
  checked_at     TIMESTAMPTZ DEFAULT NOW()
);
```

## 十、技术栈建议

| 层 | 选型 |
|---|---|
| 网关 | Kong / APISIX |
| 应用 | Java Spring Boot 或 Go |
| 异步任务 | RabbitMQ / Kafka |
| 数据库 | PostgreSQL + Redis + ElasticSearch |
| 对象存储 | OSS / S3 |
| OCR | 阿里 OCR / 百度 OCR |
| 电子发票 | 百望/航信/诺诺 OpenAPI |
| 银企直连 | 工行/建行/招商财资管理 API |
