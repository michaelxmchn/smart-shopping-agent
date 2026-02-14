# 🔗 API 集成文档

## 一、DeepSeek API（多模态）

### 1.1 API 文档

**官方文档**：
https://api.deepseek.com/docs

**Base URL**：
```
https://api.deepseek.com/v1
```

---

### 1.2 图片分析 API

**端点**：
```
POST /chat/completions
```

**请求头**：
```http
Authorization: Bearer {API_KEY}
Content-Type: application/json
```

**请求体**：
```json
{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "请分析这张产品图片，提取产品名称、规格、预算等信息，返回JSON格式。"
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "data:image/jpeg;base64,{base64_encoded_image}"
          }
        }
      ]
    }
  ],
  "max_tokens": 1000,
  "temperature": 0.3
}
```

**完整请求示例**：
```python
import base64
import httpx

async def analyze_product_image(image_path: str) -> dict:
    """分析产品图片"""
    
    # 读取并编码图片
    with open(image_path, "rb") as f:
        base64_image = base64.b64encode(f.read()).decode()
    
    # 发送请求
    async with httpx.AsyncClient() as client:
        response = await client.post(
            "https://api.deepseek.com/v1/chat/completions",
            headers={
                "Authorization": f"Bearer {DEEPSEEK_API_KEY}",
                "Content-Type": "application/json"
            },
            json={
                "model": "deepseek-chat",
                "messages": [{
                    "role": "user",
                    "content": [
                        {
                            "type": "text",
                            "text": """你是一个专业的产品分析师。
分析这张产品图片，提取以下信息（JSON格式）：
- product_name: 产品名称
- category: 产品品类
- key_specs: 关键规格列表
- estimated_budget: 预估价格区间
- quantity_hint: 数量提示
- target_market: 目标市场
- urgency: 紧急程度

只输出JSON，不要其他内容。"""
                        },
                        {
                            "type": "image_url",
                            "image_url": {
                                "url": f"data:image/jpeg;base64,{base64_image}"
                            }
                        }
                    ]
                }],
                "max_tokens": 1000,
                "temperature": 0.3
            }
        )
    
    # 解析响应
    result = response.json()
    content = result["choices"][0]["message"]["content"]
    
    # 提取JSON
    import json
    # 清理markdown代码块
    content = content.replace("```json", "").replace("```", "")
    return json.loads(content)
```

---

### 1.3 对话理解 API

**端点**：
```
POST /chat/completions
```

**请求体**：
```json
{
  "model": "deepseek-chat",
  "messages": [
    {
      "role": "system",
      "content": "你是一个智能购物助手，帮助用户整理采购需求。"
    },
    {
      "role": "user",
      "content": "用户需求描述"
    }
  ],
  "max_tokens": 2000,
  "temperature": 0.7
}
```

---

### 1.4 价格与限制

| 项目 | 限制 |
|------|------|
| 每分钟请求数 | 60 |
| 单图大小 | < 20MB |
| 支持格式 | JPEG, PNG, GIF, WebP |
| 价格 | ¥1/百万tokens |

---

## 二、Brave Search API

### 2.1 API 文档

**官方文档**：
https://api-docs.brave.com/

**Base URL**：
```
https://api.search.brave.com
```

---

### 2.2 网页搜索 API

**端点**：
```
GET /v1/search
```

**请求头**：
```http
Accept: application/json
X-Subscription-Token: {API_KEY}
```

**请求参数**：
| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| q | string | 是 | 搜索词 |
| count | int | 否 | 结果数量（1-20，默认10） |
| offset | int | 否 | 偏移量 |
| country | string | 否 | 国家代码（默认US） |
| search_lang | string | 否 | 搜索语言 |
| freshness | string | 否 | 时间过滤（pd/pw/pm/py） |

**请求示例**：
```python
import httpx

async def search_products(query: str, count: int = 10) -> list:
    """搜索产品"""
    async with httpx.AsyncClient() as client:
        response = await client.get(
            "https://api.search.brave.com/v1/search",
            params={
                "q": query,
                "count": count,
                "freshness": "py"  # 过去一年
            },
            headers={
                "Accept": "application/json",
                "X-Subscription-Token": BRAVE_API_KEY
            }
        )
    
    data = response.json()
    
    results = []
    for item in data.get("web", {}).get("results", []):
        results.append({
            "title": item.get("title"),
            "url": item.get("url"),
            "description": item.get("description"),
            "displayed_url": item.get("displayed_url")
        })
    
    return results
```

---

### 2.3 提取联系方式

```python
import re

def extract_contact_info(html_content: str) -> dict:
    """从网页提取联系方式"""
    
    contacts = {
        "emails": list(set(re.findall(r"[\w\.-]+@[\w\.-]+\.\w+", html_content))),
        "phones": list(set(re.findall(r"\+?[\d\s\-()]{10,}", html_content))),
        "whatsapp": [],
        "wechat": []
    }
    
    # 查找WhatsApp
    wa_matches = re.findall(r"whatsapp[:\s]*\+?[\d\s\-()]{10,}", html_content, re.IGNORECASE)
    contacts["whatsapp"] = wa_matches[:5]
    
    # 查找微信
    wx_matches = re.findall(r"微信[：:\s]*[\w]+", html_content)
    contacts["wechat"] = wx_matches[:5]
    
    return contacts
```

---

### 2.4 价格与限制

| 项目 | 免费版 | 付费版 |
|------|--------|--------|
| 每月搜索 | 1,000 | 100,000+ |
| 单次结果 | 20 | 100 |
| 支持国家 | 全部 | 全部 |
| 价格 | 免费 | $5/1000次 |

---

## 三、邮件发送（SMTP）

### 3.1 Gmail SMTP

**服务器**：
```
smtp.gmail.com
端口: 587 (TLS) / 465 (SSL)
```

**配置**：
```python
SMTP_CONFIG = {
    "host": "smtp.gmail.com",
    "port": 587,
    "user": "your@gmail.com",
    "password": "your-app-password"
}
```

**注意**：需要开启两步验证，使用应用专用密码

---

### 3.2 发送邮件示例

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.header import Header

class EmailSender:
    """邮件发送器"""
    
    def __init__(self, config: dict):
        self.config = config
    
    async def send_inquiry(self, to: str, supplier_name: str, requirements: dict) -> dict:
        """发送询盘邮件"""
        
        # 构建邮件
        msg = MIMEMultipart('alternative')
        msg['Subject'] = f"询价 - {requirements['product_name']} - {self.config['company_name']}"
        msg['From'] = self.config['user']
        msg['To'] = to
        
        # HTML内容
        html_content = f"""
        <html>
        <body>
        <h2>询价请求</h2>
        <p>尊敬的 {supplier_name}，</p>
        
        <p>我们对贵司的 <b>{requirements['product_name']}</b> 有采购需求：</p>
        
        <ul>
            <li><b>产品：</b> {requirements['product_name']}</li>
            <li><b>数量：</b> {requirements['quantity']}</li>
            <li><b>预算：</b> {requirements['budget']}</li>
            <li><b>交货：</b> {requirements['delivery']}</li>
        </ul>
        
        <p>请提供报价单、产品目录和交货周期。</p>
        
        <p>谢谢！</p>
        
        <hr>
        <p><b>{self.config['company_name']}</b></p>
        <p>联系人：{self.config['contact_name']}</p>
        <p>电话：{self.config['phone']}</p>
        <p>邮箱：{self.config['email']}</p>
        </body>
        </html>
        """
        
        msg.attach(MIMEText(html_content, 'html', 'utf-8'))
        
        # 发送
        try:
            with smtplib.SMTP(self.config['host'], self.config['port']) as server:
                server.starttls()
                server.login(self.config['user'], self.config['password'])
                server.send_message(msg)
            
            return {"status": "success", "to": to}
        except Exception as e:
            return {"status": "failed", "error": str(e)}
```

---

## 四、API 响应格式统一

### 4.1 统一响应格式

```python
from pydantic import BaseModel
from typing import Generic, TypeVar, List, Optional
from enum import Enum

class Status(str, Enum):
    SUCCESS = "success"
    FAILED = "failed"
    PENDING = "pending"

T = TypeVar("T")

class APIResponse(BaseModel, Generic[T]):
    """统一API响应格式"""
    status: Status
    data: Optional[T] = None
    error: Optional[str] = None
    metadata: Optional[dict] = None

# 使用示例
class ProductAnalysisResponse(APIResponse):
    """图片分析响应"""
    data: {
        "product_name": str,
        "category": str,
        "key_specs": List[str],
        "budget_range": dict
    }
```

---

### 4.2 错误码定义

| 错误码 | 说明 |
|--------|------|
| 400 | 请求参数错误 |
| 401 | 认证失败 |
| 429 | 请求过频 |
| 500 | 服务器错误 |
| 1001 | 图片解析失败 |
| 1002 | 搜索无结果 |
| 1003 | 供应商联系失败 |

---

## 五、API 调用示例

### 5.1 完整工作流

```python
async def smart_shopping_workflow(user_request: dict, image: bytes = None) -> dict:
    """
    完整购物助手工作流
    
    1. 分析需求
    2. 搜索产品
    3. 联系供应商
    4. 汇总结果
    """
    
    results = {
        "request": user_request,
        "analysis": None,
        "suppliers": [],
        "communications": [],
        "summary": None
    }
    
    # Step 1: 分析需求/图片
    if image:
        results["analysis"] = await analyze_product_image(image)
    else:
        results["analysis"] = await understand_requirement(user_request["text"])
    
    # Step 2: 生成搜索词
    queries = generate_search_queries(results["analysis"])
    
    # Step 3: 搜索产品
    all_suppliers = []
    for query in queries:
        suppliers = await search_products(query["query"])
        all_suppliers.extend(suppliers)
    
    # Step 4: 整理供应商信息
    results["suppliers"] = await organize_suppliers(all_suppliers)
    
    # Step 5: 联系供应商
    contacted = 0
    for supplier in results["suppliers"][:3]:  # 只联系前3个
        # 发送邮件
        email_result = await email_sender.send_inquiry(
            to=supplier["email"],
            supplier_name=supplier["name"],
            requirements=results["analysis"]
        )
        
        results["communications"].append({
            "supplier_id": supplier["id"],
            "method": "email",
            "status": email_result["status"],
            "timestamp": datetime.now().isoformat()
        })
        
        if email_result["status"] == "success":
            contacted += 1
    
    # Step 6: 生成汇总
    results["summary"] = generate_summary(results)
    
    return results
```

---

## 六、速率限制与优化

### 6.1 速率限制配置

```python
RATE_LIMITS = {
    "deepseek": {
        "requests_per_minute": 30,
        "tokens_per_minute": 100000
    },
    "brave_search": {
        "requests_per_minute": 5,
        "requests_per_day": 1000
    },
    "smtp": {
        "emails_per_hour": 50,
        "emails_per_day": 500
    }
}
```

### 6.2 优化策略

```python
from redis import asyncio as aioredis

class RateLimiter:
    """速率限制器"""
    
    def __init__(self, redis_url: str):
        self.redis = aioredis.from_url(redis_url)
    
    async def check_limit(self, api_name: str) -> bool:
        """检查是否超限"""
        key = f"ratelimit:{api_name}"
        current = await self.redis.incr(key)
        
        # 设置过期时间（1分钟）
        if current == 1:
            await self.redis.expire(key, 60)
        
        limit = RATE_LIMITS[api_name]["requests_per_minute"]
        return current <= limit
```

---

## 七、API Key 安全

### 7.1 环境变量管理

```bash
# .env
DEEPSEEK_API_KEY=sk-xxx
BRAVE_API_KEY=xxx
SMTP_PASSWORD=xxx
DATABASE_URL=postgresql://user:pass@host:5432/db
REDIS_URL=redis://:pass@host:6379/0
```

### 7.2 代码中使用

```python
import os
from dotenv import load_dotenv

load_dotenv()

DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
BRAVE_API_KEY = os.getenv("BRAVE_API_KEY")

# 永远不要在代码中硬编码API Key！
```
