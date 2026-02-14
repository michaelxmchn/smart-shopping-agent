# 📊 数据格式规范

## 一、JSON Schema 定义

### 1.1 用户请求格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["text"],
  "properties": {
    "text": {
      "type": "string",
      "description": "用户文字描述",
      "minLength": 5,
      "maxLength": 2000
    },
    "image": {
      "type": "string",
      "description": "Base64编码的图片",
      "format": "base64"
    },
    "notify_url": {
      "type": "string",
      "description": "完成后的回调URL",
      "format": "uri"
    },
    "user_id": {
      "type": "string",
      "description": "用户ID"
    }
  }
}
```

**示例**：
```json
{
  "text": "我要找50个蓝牙耳机，降噪的，预算300以内，能送货到广州",
  "image": "/9j/4AAQSkZJRgABAQAAAQABAAD...",
  "notify_url": "https://example.com/webhook",
  "user_id": "user_001"
}
```

---

### 1.2 需求分析结果格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "intent": {
      "type": "string",
      "enum": ["purchase_inquiry", "comparison", "bulk_quote", "general_question"]
    },
    "product_name": {
      "type": "string",
      "description": "产品名称"
    },
    "category": {
      "type": "string",
      "description": "产品品类"
    },
    "quantity": {
      "type": "integer",
      "minimum": 1
    },
    "budget": {
      "type": "object",
      "required": ["min", "max", "currency"],
      "properties": {
        "min": {"type": "number"},
        "max": {"type": "number"},
        "currency": {"type": "string", "enum": ["CNY", "USD", "EUR"]}
      }
    },
    "specs_requirements": {
      "type": "array",
      "items": {"type": "string"}
    },
    "target_market": {
      "type": "string"
    },
    "delivery_location": {
      "type": "string"
    },
    "delivery_deadline": {
      "type": "string",
      "description": "期望交付时间，如：2周内、2026-03-31"
    },
    "urgency_level": {
      "type": "integer",
      "minimum": 1,
      "maximum": 5
    }
  }
}
```

**示例**：
```json
{
  "intent": "purchase_inquiry",
  "product_name": "无线蓝牙降噪耳机",
  "category": "电子产品",
  "quantity": 50,
  "budget": {
    "min": 0,
    "max": 300,
    "currency": "CNY"
  },
  "specs_requirements": [
    "蓝牙5.0以上",
    "主动降噪",
    "续航8小时以上",
    "Type-C充电"
  ],
  "target_market": "中国",
  "delivery_location": "广州市",
  "delivery_deadline": "2周内",
  "urgency_level": 3
}
```

---

### 1.3 供应商数据格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "id": {
      "type": "string",
      "description": "唯一标识符"
    },
    "name": {
      "type": "string",
      "description": "公司名称"
    },
    "product_name": {
      "type": "string"
    },
    "price": {
      "type": "object",
      "properties": {
        "unit_price": {"type": "number"},
        "currency": {"type": "string"},
        "moq": {"type": "integer"},
        "price_unit": {"type": "string", "enum": ["个", "件", "套", "箱"]}
      }
    },
    "rating": {
      "type": "object",
      "properties": {
        "score": {"type": "number", "minimum": 0, "maximum": 5},
        "reviews_count": {"type": "integer"}
      }
    },
    "contact": {
      "type": "object",
      "properties": {
        "name": {"type": "string"},
        "title": {"type": "string"},
        "email": {"type": "string", "format": "email"},
        "phone": {"type": "string"},
        "whatsapp": {"type": "string"},
        "wechat": {"type": "string"},
        "website": {"type": "string", "format": "uri"}
      }
    },
    "location": {
      "type": "object",
      "properties": {
        "country": {"type": "string"},
        "province": {"type": "string"},
        "city": {"type": "string"},
        "address": {"type": "string"}
      }
    },
    "verified": {"type": "boolean"},
    "years_in_business": {"type": "integer"},
    "certifications": {
      "type": "array",
      "items": {"type": "string"}
    },
    "delivery_time": {"type": "string"},
    "match_score": {
      "type": "number",
      "minimum": 0,
      "maximum": 1
    },
    "source_url": {"type": "string", "format": "uri"},
    "created_at": {"type": "string", "format": "date-time"}
  }
}
```

**示例**：
```json
{
  "id": "sup_001",
  "name": "深圳市汇创电子科技有限公司",
  "product_name": "无线蓝牙降噪耳机 ANC-200",
  "price": {
    "unit_price": 158,
    "currency": "CNY",
    "moq": 50,
    "price_unit": "个"
  },
  "rating": {
    "score": 4.8,
    "reviews_count": 328
  },
  "contact": {
    "name": "张经理",
    "title": "销售经理",
    "email": "zhang@huichuang.com",
    "phone": "+86 755 12345678",
    "whatsapp": "+86 13812345678",
    "wechat": "HC13812345678",
    "website": "https://www.huichuang.com"
  },
  "location": {
    "country": "中国",
    "province": "广东省",
    "city": "深圳市",
    "address": "南山区科技园路100号"
  },
  "verified": true,
  "years_in_business": 8,
  "certifications": ["ISO9001", "CE", "FCC", "RoHS"],
  "delivery_time": "3-5个工作日",
  "match_score": 0.92,
  "source_url": "https://www.alibaba.com/product-detail/123456789.html",
  "created_at": "2026-02-14T10:30:00Z"
}
```

---

### 1.4 沟通记录格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "task_id": {"type": "string"},
    "supplier_id": {"type": "string"},
    "method": {
      "type": "string",
      "enum": ["email", "whatsapp", "phone", "form"]
    },
    "status": {
      "type": "string",
      "enum": ["pending", "sent", "delivered", "opened", "replied", "failed"]
    },
    "sent_at": {"type": "string", "format": "date-time"},
    "delivered_at": {"type": "string", "format": "date-time"},
    "reply_at": {"type": "string", "format": "date-time"},
    "reply_content": {"type": "string"},
    "attempts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "timestamp": {"type": "string"},
          "status": {"type": "string"},
          "error": {"type": "string"}
        }
      }
    }
  }
}
```

**示例**：
```json
{
  "id": "comm_001",
  "task_id": "task_abc123",
  "supplier_id": "sup_001",
  "method": "email",
  "status": "replied",
  "sent_at": "2026-02-14T10:31:00Z",
  "delivered_at": "2026-02-14T10:31:05Z",
  "opened_at": "2026-02-14T10:45:00Z",
  "reply_at": "2026-02-14T11:20:00Z",
  "reply_content": "您好，已收到询价。我们可以提供报价：单价145元，50个起订，3天内发货。",
  "attempts": [
    {
      "timestamp": "2026-02-14T10:31:00Z",
      "status": "success"
    }
  ]
}
```

---

### 1.5 任务状态格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "id": {"type": "string"},
    "user_id": {"type": "string"},
    "status": {
      "type": "string",
      "enum": ["pending", "analyzing", "searching", "contacting", "completed", "failed"]
    },
    "progress": {
      "type": "number",
      "minimum": 0,
      "maximum": 100
    },
    "input": {
      "type": "object"
    },
    "analysis": {"type": "object"},
    "suppliers_count": {"type": "integer"},
    "contacted_count": {"type": "integer"},
    "result": {"type": "object"},
    "error": {
      "type": "object",
      "properties": {
        "code": {"type": "string"},
        "message": {"type": "string"}
      }
    },
    "created_at": {"type": "string", "format": "date-time"},
    "updated_at": {"type": "string", "format": "date-time"},
    "completed_at": {"type": "string", "format": "date-time"}
  }
}
```

**示例**：
```json
{
  "id": "task_abc123",
  "user_id": "user_001",
  "status": "completed",
  "progress": 100,
  "input": {
    "text": "找50个蓝牙耳机"
  },
  "analysis": {},
  "suppliers_count": 25,
  "contacted_count": 3,
  "result": {
    "report_url": "/reports/task_abc123.md"
  },
  "created_at": "2026-02-14T10:30:00Z",
  "updated_at": "2026-02-14T10:45:00Z",
  "completed_at": "2026-02-14T10:45:00Z"
}
```

---

### 1.6 最终报告格式

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "report_id": {"type": "string"},
    "task_id": {"type": "string"},
    "generated_at": {"type": "string", "format": "date-time"},
    "executive_summary": {
      "type": "object",
      "properties": {
        "total_suppliers_found": {"type": "integer"},
        "contacted_suppliers": {"type": "integer"},
        "replies_received": {"type": "integer"},
        "avg_price_range": {"type": "string"},
        "estimated_savings": {"type": "string"}
      }
    },
    "requirements": {"type": "object"},
    "recommended_suppliers": {
      "type": "array",
      "items": {"type": "object"}
    },
    "all_suppliers": {
      "type": "array",
      "items": {"type": "object"}
    },
    "communication_summary": {
      "type": "array"
    },
    "next_steps": {
      "type": "array",
      "items": {"type": "string"}
    }
  }
}
```

**示例**：
```json
{
  "report_id": "report_abc123",
  "task_id": "task_abc123",
  "generated_at": "2026-02-14T10:45:00Z",
  "executive_summary": {
    "total_suppliers_found": 25,
    "contacted_suppliers": 3,
    "replies_received": 2,
    "avg_price_range": "130-180 CNY",
    "estimated_savings": "通过比价可节省约15%"
  },
  "requirements": {
    "product_name": "无线蓝牙降噪耳机",
    "quantity": 50,
    "budget": "300 CNY/个以内"
  },
  "recommended_suppliers": [
    {
      "id": "sup_001",
      "name": "深圳汇创电子",
      "match_reason": "价格最优，认证最全，响应最快"
    }
  ],
  "all_suppliers": [],
  "communication_summary": [],
  "next_steps": [
    "1. 查看推荐供应商详情",
    "2. 联系供应商确认报价",
    "3. 对比后下单"
  ]
}
```

---

## 二、数据库 Schema

### 2.1 PostgreSQL 表结构

```sql
-- 用户表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 任务表
CREATE TABLE tasks (
    id VARCHAR(50) PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    status VARCHAR(20) DEFAULT 'pending',
    progress INTEGER DEFAULT 0,
    input_data JSONB,
    analysis_data JSONB,
    suppliers JSONB DEFAULT '[]',
    communications JSONB DEFAULT '[]',
    result JSONB,
    error JSONB,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 供应商表（缓存）
CREATE TABLE suppliers (
    id VARCHAR(50) PRIMARY KEY,
    name VARCHAR(200),
    contact JSONB,
    location JSONB,
    rating JSONB,
    certifications TEXT[],
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- 索引
CREATE INDEX idx_tasks_user_id ON tasks(user_id);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_suppliers_name ON suppliers(name);
```

---

### 2.2 Redis 缓存

```python
# 缓存键设计
CACHE_KEYS = {
    "task": "task:{task_id}",
    "analysis": "analysis:{task_id}",
    "suppliers_list": "suppliers:{query_hash}",
    "user_rate_limit": "ratelimit:{user_id}"
}

# 过期时间
CACHE_TTL = {
    "task": 86400,      # 24小时
    "analysis": 3600,    # 1小时
    "suppliers_list": 300, # 5分钟
    "rate_limit": 60     # 1分钟
}
```

---

## 三、文件存储格式

### 3.1 报告文件 (Markdown)

```markdown
# 智能购物报告

**报告ID**: report_abc123  
**生成时间**: 2026-02-14 10:45  
**任务ID**: task_abc123

---

## 一、执行摘要

- 找到供应商：25家
- 已联系：3家
- 收到回复：2家
- 平均价格：130-180 CNY

---

## 二、需求分析

- **产品**：无线蓝牙降噪耳机
- **数量**：50个
- **预算**：300 CNY/个以内
- **交货**：广州市

---

## 三、推荐供应商（TOP 3）

### 1. 深圳汇创电子
- **匹配度**：92%
- **价格**：145 CNY/个（50个起订）
- **认证**：ISO9001, CE, FCC, RoHS
- **交货**：3天
- **联系方式**：
  - 邮箱：zhang@huichuang.com
  - 电话：+86 755 12345678
  - WhatsApp：+86 13812345678

...

---

## 四、沟通记录

| 供应商 | 方式 | 状态 | 回复 |
|--------|------|------|------|
| 深圳汇创电子 | 邮件 | 已回复 | 价格可商议 |
| 广州创科 | 邮件 | 已发送 | 待回复 |

---

## 五、下一步

1. 查看推荐供应商详情
2. 联系供应商确认报价
3. 对比后下单
```

---

## 四、错误码定义

```json
{
  "errors": {
    "VALIDATION_ERROR": {
      "code": "VALIDATION_ERROR",
      "message": "请求参数验证失败",
      "http_status": 400
    },
    "UNAUTHORIZED": {
      "code": "UNAUTHORIZED", 
      "message": "认证失败",
      "http_status": 401
    },
    "RATE_LIMIT": {
      "code": "RATE_LIMIT",
      "message": "请求过于频繁，请稍后再试",
      "http_status": 429
    },
    "TASK_NOT_FOUND": {
      "code": "TASK_NOT_FOUND", 
      "message": "任务不存在",
      "http_status": 404
    },
    "IMAGE_PARSE_ERROR": {
      "code": "IMAGE_PARSE_ERROR",
      "message": "图片解析失败",
      "http_status": 400
    },
    "SEARCH_FAILED": {
      "code": "SEARCH_FAILED",
      "message": "搜索服务异常",
      "http_status": 500
    },
    "EMAIL_FAILED": {
      "code": "EMAIL_FAILED",
      "message": "邮件发送失败",
      "http_status": 500
    }
  }
}
```

---

## 五、版本历史

| 版本 | 日期 | 修改内容 |
|------|------|----------|
| 1.0.0 | 2026-02-14 | 初始版本 |
| 1.0.1 | 2026-02-15 | 增加沟通记录字段 |
```
