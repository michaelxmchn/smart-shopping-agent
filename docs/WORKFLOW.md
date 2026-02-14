# 🔄 工作流程设计

## 一、完整工作流概览

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           用户层                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  用户通过网站/小程序提交需求                                            │
│    - 输入文字描述                                                     │
│    - 上传产品图片（可选）                                             │
│    - 填写联系方式                                                     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          API 网关层                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  Nginx 负载均衡 + SSL + 限流                                           │
│    - 验证用户身份                                                    │
│    - 记录请求日志                                                    │
│    - 限流保护（100 req/min/user）                                     │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          后端服务层                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  FastAPI 应用                                                        │
│    /api/v1/analyze        - 需求分析                                  │
│    /api/v1/search         - 产品搜索                                  │
│    /api/v1/contact       - 供应商联系                                │
│    /api/v1/report        - 报告生成                                  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
            ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
            │  DeepSeek  │   │   Brave     │   │    SMTP     │
            │    API     │   │   Search    │   │   Service   │
            │  图片理解   │   │   网络搜索   │   │   邮件发送   │
            └─────────────┘   └─────────────┘   └─────────────┘
                    │                 │                 │
                    └─────────────────┼─────────────────┘
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          OpenClaw Agent                               │
├─────────────────────────────────────────────────────────────────────────┤
│  编排任务流程：                                                      │
│  1. 整理需求 → 2. 执行搜索 → 3. 提取信息 → 4. 联系供应商 → 5. 汇总  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          数据存储层                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  PostgreSQL（主数据） + Redis（缓存） + 文件存储（报告）              │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                          结果反馈                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  返回JSON报告 + 邮件通知                                               │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 二、详细流程步骤

### Step 1: 需求接收

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as API
    participant V as 验证
    participant D as 数据库
    
    U->>A: POST /api/v1/analyze
    Note over A: 验证请求格式
    A->>V: 验证token
    V-->>A: 验证结果
    alt token有效
        A->>D: 创建任务记录
        D-->>A: 任务ID
        A-->>U: {"task_id": "xxx", "status": "pending"}
    else token无效
        A-->>U: 401 Unauthorized
    end
```

---

### Step 2: 需求分析

```python
async def analyze_requirement(task_id: str, user_input: dict) -> dict:
    """
    分析用户需求
    
    输入:
    {
        "text": "我要找50个蓝牙耳机，降噪的，预算300以内",
        "image": base64_image  # 可选
    }
    
    输出:
    {
        "product_name": "无线蓝牙降噪耳机",
        "category": "电子产品",
        "quantity": 50,
        "budget": {"min": 0, "max": 300, "currency": "CNY"},
        "specs": ["蓝牙", "降噪"],
        "target_market": "中国",
        "delivery_deadline": "2周内"
    }
    """
    
    # 如果有图片，先分析图片
    if user_input.get("image"):
        image_analysis = await analyze_image(user_input["image"])
    else:
        image_analysis = None
    
    # 理解文字需求
    text_analysis = await understand_text(user_input["text"])
    
    # 合并分析结果
    result = merge_analysis(image_analysis, text_analysis)
    
    # 保存结果
    await save_analysis(task_id, result)
    
    return result
```

---

### Step 3: 产品搜索

```python
async def search_products(requirements: dict, count: int = 10) -> list:
    """
    搜索符合要求的产品
    
    步骤:
    1. 生成搜索词
    2. 调用Brave API
    3. 提取供应商信息
    4. 过滤和排序
    """
    
    # 1. 生成搜索词
    queries = generate_search_queries(requirements)
    
    # 2. 并行搜索
    import asyncio
    results = await asyncio.gather(*[
        brave_search(query) for query in queries
    ])
    
    # 3. 合并去重
    all_results = []
    for result_list in results:
        all_results.extend(result_list)
    
    # 去重
    unique_results = deduplicate(all_results)
    
    # 4. 提取详细信息
    detailed_results = []
    for item in unique_results[:count]:
        details = await extract_supplier_details(item)
        detailed_results.append(details)
    
    # 5. 排序（匹配度、价格、评分）
    sorted_results = sort_results(detailed_results, requirements)
    
    return sorted_results
```

---

### Step 4: 联系供应商

```python
async def contact_suppliers(suppliers: list, requirements: dict) -> dict:
    """
    联系供应商
    
    策略:
    - 只联系TOP 3供应商
    - 优先使用邮件
    - 保留沟通记录
    """
    
    communications = []
    
    for supplier in suppliers[:3]:
        contact_result = {
            "supplier_id": supplier["id"],
            "timestamp": datetime.now().isoformat(),
            "status": "pending",
            "attempts": []
        }
        
        # 尝试邮件联系
        if supplier.get("email"):
            email_result = await send_inquiry_email(supplier, requirements)
            contact_result["attempts"].append({
                "method": "email",
                "result": email_result["status"],
                "timestamp": datetime.now().isoformat()
            })
            
            if email_result["status"] == "success":
                contact_result["status"] = "contacted"
        
        communications.append(contact_result)
    
    return {
        "total": len(suppliers),
        "contacted": len([c for c in communications if c["status"] == "contacted"]),
        "communications": communications
    }
```

---

### Step 5: 生成报告

```python
async def generate_report(task_id: str) -> dict:
    """
    生成最终采购报告
    """
    
    # 获取所有数据
    task = await get_task(task_id)
    analysis = task["analysis"]
    suppliers = task["suppliers"]
    communications = task["communications"]
    
    # 生成报告
    report = {
        "task_id": task_id,
        "generated_at": datetime.now().isoformat(),
        "summary": {
            "total_suppliers_found": len(suppliers),
            "contacted_suppliers": len([s for s in communications if s["status"] == "contacted"]),
            "top_recommendations": suppliers[:3]
        },
        "requirements": analysis,
        "supplier_details": suppliers[:10],
        "communication_history": communications,
        "next_steps": [
            "等待供应商回复",
            "对比报价",
            "选择供应商并下单"
        ]
    }
    
    # 保存报告
    await save_report(task_id, report)
    
    # 发送邮件通知
    await send_report_email(task["user_email"], report)
    
    return report
```

---

## 三、异常处理

### 3.1 错误处理策略

```python
from enum import Enum
from typing import Optional

class ErrorType(Enum):
    """错误类型"""
    VALIDATION_ERROR = "validation_error"
    API_ERROR = "api_error"
    TIMEOUT = "timeout"
    RATE_LIMIT = "rate_limit"
    UNKNOWN = "unknown"

async def handle_error(error: Exception, context: dict) -> dict:
    """
    统一错误处理
    """
    
    error_type = classify_error(error)
    
    # 记录错误
    await log_error(error_type, context)
    
    # 根据类型处理
    if error_type == ErrorType.RATE_LIMIT:
        # 限流，等待后重试
        await asyncio.sleep(60)
        return {"action": "retry", "wait_seconds": 60}
    
    elif error_type == ErrorType.TIMEOUT:
        # 超时，减少请求量
        return {"action": "retry", "strategy": "reduced_scope"}
    
    elif error_type == ErrorType.API_ERROR:
        # API错误，尝试备用方案
        return {"action": "fallback", "fallback_to": "backup_api"}
    
    else:
        # 未知错误，记录并返回用户
        return {"action": "report", "message": str(error)}
```

---

### 3.2 重试机制

```python
async def retry_with_backoff(func, max_retries: int = 3):
    """
    指数退避重试
    """
    for attempt in range(max_retries):
        try:
            return await func()
        except Exception as e:
            wait_time = (2 ** attempt) * 10  # 10, 20, 40秒
            if attempt < max_retries - 1:
                await asyncio.sleep(wait_time)
            else:
                raise e
```

---

## 四、任务状态流转

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│ pending  │ ──► │ analyzing│ ──► │ searching│ ──► │contacting│
└──────────┘     └──────────┘     └──────────┘     └──────────┘
      │                                                      │
      │                                                      ▼
      │                                                ┌──────────┐
      │                                                │completed│
      │                                                └──────────┘
      │
      ▼
┌──────────┐
│  failed  │
└──────────┘
```

| 状态 | 说明 | 下一状态 |
|------|------|---------|
| pending | 等待处理 | analyzing |
| analyzing | 分析需求 | searching |
| searching | 搜索产品 | contacting |
| contacting | 联系供应商 | completed |
| completed | 完成 | - |
| failed | 失败 | pending（重试） |

---

## 五、并发与队列

### 5.1 Celery 任务配置

```python
# tasks.py
from celery import Celery

app = Celery('tasks', broker='redis://localhost:6379/0')

@app.task(
    bind=True,
    max_retries=3,
    default_retry_delay=60
)
def process_shopping_request(self, task_id: str):
    """处理购物请求"""
    
    try:
        # 获取任务
        task = get_task(task_id)
        
        # 分析需求
        analysis = analyze_requirement(task_id, task["input"])
        
        # 搜索产品
        suppliers = search_products(analysis)
        
        # 联系供应商
        communications = contact_suppliers(suppliers, analysis)
        
        # 生成报告
        report = generate_report(task_id)
        
        # 更新状态
        update_task(task_id, {
            "status": "completed",
            "result": report
        })
        
        return {"status": "success", "task_id": task_id}
    
    except Exception as e:
        self.retry(exc=e)
```

### 5.2 启动任务

```python
from tasks import process_shopping_request

# 异步提交任务
task = process_shopping_request.apply_async(
    args=["task_123"],
    countdown=1  # 1秒后执行
)

# 获取任务ID
task_id = task.id

# 检查结果
result = task.get()
```

---

## 六、监控与日志

### 6.1 请求追踪

```python
import uuid
from contextlib import asynccontextmanager

@asynccontextmanager
async def track_request(request_id: str):
    """追踪请求"""
    
    start_time = datetime.now()
    
    logger.info(f"[{request_id}] 请求开始")
    
    try:
        yield
        duration = (datetime.now() - start_time).total_seconds()
        logger.info(f"[{request_id}] 完成，耗时: {duration}s")
    except Exception as e:
        duration = (datetime.now() - start_time).total_seconds()
        logger.error(f"[{request_id}] 失败: {e}，耗时: {duration}s")
        raise
```

### 6.2 性能指标

```python
# metrics.py
from prometheus_client import Counter, Histogram, start_http_server

# 启动指标服务器
start_http_server(8000)

# 定义指标
REQUESTS = Counter(
    'shopping_requests_total',
    'Total requests',
    ['status', 'step']
)

LATENCY = Histogram(
    'shopping_request_duration_seconds',
    'Request duration',
    ['step']
)

# 使用
REQUESTS.labels(status='completed', step='analysis').inc()
```

---

## 七、API 端点

### 7.1 API 列表

| 方法 | 路径 | 说明 | 状态 |
|------|------|------|------|
| POST | /api/v1/analyze | 提交需求分析 | ✅ |
| GET | /api/v1/tasks/{id} | 查询任务状态 | ✅ |
| GET | /api/v1/tasks/{id}/report | 获取报告 | ✅ |
| POST | /api/v1/feedback | 用户反馈 | ⏳ |
| GET | /api/v1/health | 健康检查 | ✅ |

### 7.2 请求示例

```bash
# 提交分析请求
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "找50个蓝牙耳机，降噪的",
    "notify_url": "https://your-app.com/webhook"
  }'

# 响应
{
  "task_id": "task_abc123",
  "status": "pending",
  "estimated_time": 60
}
```
