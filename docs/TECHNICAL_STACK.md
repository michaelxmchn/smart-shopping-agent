# 🛠️ 技术栈详解

## 一、前端技术

### 1. Next.js 14
**用途**：用户界面、网站前端

**特点**：
- React框架，服务端渲染(SSR)
- App Router新架构
- 自动代码分割
- 内置CSS支持

**安装**：
```bash
npx create-next-app@latest frontend
```

**核心依赖**：
```json
{
  "dependencies": {
    "next": "14.x",
    "react": "18.x",
    "react-dom": "18.x",
    "tailwindcss": "3.x",
    "axios": "1.x",
    "zustand": "4.x"
  }
}
```

---

### 2. Tailwind CSS
**用途**：样式框架

**特点**：
- 原子化CSS
- 响应式设计
- 快速开发

**配置**：
```javascript
// tailwind.config.js
module.exports = {
  content: ["./src/**/*.{js,ts,jsx,tsx}"],
  theme: { extend: {} },
  plugins: [],
}
```

---

## 二、后端技术

### 1. FastAPI
**用途**：RESTful API服务

**特点**：
- Python 3.7+
- 自动生成API文档
- 异步支持
- 类型检查

**示例**：
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class UserRequest(BaseModel):
    text: str
    image: str | None = None

@app.post("/api/analyze")
async def analyze(request: UserRequest):
    # 处理请求
    return {"result": "ok"}
```

**安装**：
```bash
pip install fastapi uvicorn
```

---

### 2. PostgreSQL
**用途**：主数据库

**表结构**：
```sql
-- 用户表
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE,
    name VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);

-- 订单表
CREATE TABLE orders (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id),
    status VARCHAR(50),
    requirements JSONB,
    result JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

**连接**：
```python
from sqlalchemy import create_engine
engine = create_engine("postgresql://user:pass@localhost:5432/shopping")
```

---

### 3. Redis
**用途**：缓存、任务队列

**用途**：
- 缓存搜索结果
- API限流
- 异步任务队列

**连接**：
```python
import redis
r = redis.Redis(host='localhost', port=6379, db=0)
```

---

## 三、AI 与 API

### 1. DeepSeek VL API
**用途**：图片理解、多模态分析

**文档**：
https://api.deepseek.com/docs

**调用示例**：
```python
import base64

def analyze_image(image_path: str, prompt: str) -> str:
    """分析图片"""
    with open(image_path, "rb") as f:
        base64_image = base64.b64encode(f.read()).decode()
    
    response = httpx.post(
        "https://api.deepseek.com/v1/chat/completions",
        headers={"Authorization": f"Bearer {DEEPSEEK_API_KEY}"},
        json={
            "model": "deepseek-chat",
            "messages": [{
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{base64_image}"}}
                ]
            }],
            "max_tokens": 1000
        }
    )
    return response.json()["choices"][0]["message"]["content"]
```

**价格**：约 ¥1/百万tokens

---

### 2. Brave Search API
**用途**：网络搜索

**文档**：
https://api-docs.brave.com/

**调用示例**：
```python
def search_products(query: str, count: int = 10) -> list:
    """搜索产品"""
    response = httpx.get(
        "https://api.search.brave.com/v1/search",
        params={"q": query, "count": count},
        headers={"Accept": "application/json", "X-Subscription-Token": BRAVE_API_KEY}
    )
    return response.json()["web"]["results"]
```

**价格**：$5/1000次搜索

---

### 3. SMTP 邮件
**用途**：发送邮件给供应商

**示例**：
```python
import smtplib
from email.mime.text import MIMEText

def send_email(to: str, subject: str, body: str):
    """发送邮件"""
    msg = MIMEText(body, 'html', 'utf-8')
    msg['Subject'] = subject
    msg['From'] = SMTP_USER
    msg['To'] = to
    
    with smtplib.SMTP(SMTP_HOST, SMTP_PORT) as server:
        server.starttls()
        server.login(SMTP_USER, SMTP_PASSWORD)
        server.send_message(msg)
```

---

## 四、开发工具

### 1. Docker
**用途**：容器化部署

**docker-compose.yml**：
```yaml
version: '3.8'
services:
  app:
    build: .
    ports: ["8000:8000"]
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/shopping
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: shopping
  
  redis:
    image: redis:7-alpine

volumes:
  postgres_data:
```

---

### 2. pytest
**用途**：测试框架

**示例测试**：
```python
# tests/test_api.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_analyze():
    response = client.post("/api/analyze", json={"text": "找蓝牙耳机"})
    assert response.status_code == 200
    assert "result" in response.json()
```

---

## 五、第三方服务

### 1. OpenClaw
**用途**：AI Agent编排

**功能**：
- 任务调度
- 多工具协调
- 会话管理

**集成**：
```python
from openclaw import Agent

agent = Agent(
    name="shopping_assistant",
    model="deepseek-chat",
    skills=["browser-use", "mcp-adapter"]
)
```

---

### 2. GitHub Actions
**用途**：CI/CD

**.github/workflows/ci.yml**：
```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: |
          pip install -r requirements.txt
          pytest
```

---

## 📊 成本估算（1000用户）

| 服务 | 月成本 |
|------|--------|
| DeepSeek API | ¥50-100 |
| Brave API | ¥100-200 |
| 服务器(2核4G) | ¥200 |
| 数据库 | ¥100 |
| 其他 | ¥50 |
| **总计** | **¥500-650/月** |

---

## 🔧 环境配置

### 本地开发
```bash
# 启动所有服务
docker-compose up -d

# 仅启动后端
uvicorn app.main:app --reload
```

### 生产部署
```bash
# 构建镜像
docker-compose -f docker-compose.prod.yml build

# 部署
docker-compose -f docker-compose.prod.yml up -d
```
