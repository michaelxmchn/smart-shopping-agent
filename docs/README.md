# 🛒 智能购物 Agent - 项目文档

## 📋 项目概述

**目标**：创建一个智能购物助手网站，用户输入需求后，AI自动搜索、比价、联系供应商。

### 核心功能
1. 用户需求理解（文字+图片）
2. AI图片分析
3. 智能搜索（Brave API）
4. 供应商联系（邮件/WhatsApp）
5. 结果汇总反馈

---

## 🏗️ 技术架构

```
用户端 → Next.js网站 → FastAPI后端 → OpenClaw Agent → 各API
```

### 技术栈

| 层级 | 技术 | 用途 |
|------|------|------|
| **前端** | Next.js 14 | 用户界面 |
| **后端** | FastAPI | API服务 |
| **AI Agent** | OpenClaw | 任务编排 |
| **图片理解** | DeepSeek VL API | 图片分析 |
| **搜索** | Brave Search API | 网络搜索 |
| **邮件** | SMTP / Gmail API | 供应商联系 |
| **数据库** | PostgreSQL | 用户/订单 |
| **缓存** | Redis | 缓存/队列 |
| **部署** | Docker | 环境隔离 |

---

## 📁 项目结构

```
smart-shopping-agent/
├── docs/                    # 文档
│   ├── README.md           # 项目说明
│   ├── TECHNICAL_STACK.md   # 技术栈
│   ├── SKILLS.md           # Skills清单
│   ├── API_INTEGRATION.md  # API集成
│   ├── WORKFLOW.md         # 工作流程
│   └── DATA_FORMAT.md      # 数据格式
├── prompts/                 # Prompt模板
│   ├── user_understanding.md
│   ├── image_analysis.md
│   ├── product_search.md
│   ├── supplier_contact.md
│   └── result_summary.md
├── api_templates/          # API模板
│   ├── deepseek_vl.json
│   ├── brave_search.json
│   └── email_template.json
├── src/                    # 代码
│   ├── api/               # API路由
│   ├── agents/           # Agent逻辑
│   ├── services/         # 服务层
│   └── utils/            # 工具
├── tests/                  # 测试
└── scripts/               # 脚本
```

---

## 🚀 快速开始

```bash
# 1. 克隆项目
git clone <repo-url>
cd smart-shopping-agent

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 填入API Keys

# 4. 启动服务
docker-compose up -d

# 5. 测试
pytest tests/
```

---

## 📦 依赖

```txt
# requirements.txt
fastapi==0.109.0
uvicorn==0.27.0
openai==1.12.0
httpx==0.26.0
pydantic==2.5.3
redis==5.0.1
sqlalchemy==2.0.25
psycopg2-binary==2.9.9
python-dotenv==1.0.0
pytest==7.4.4
```

---

## ⚙️ 环境变量

```bash
# .env
DEEPSEEK_API_KEY=sk-xxx
BRAVE_API_KEY=xxx
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASSWORD=xxx
DATABASE_URL=postgresql://user:pass@localhost:5432/shopping
REDIS_URL=redis://localhost:6379
```

---

## 📝 许可证

MIT
