# 📦 OpenClaw Skills 清单

## 一、必装 Skills（核心功能）

### 1. browser-use
**用途**：网页自动化搜索

**安装**：
```bash
clawhub install browser-use
```

**配置**：
```json
{
  "skills": {
    "entries": {
      "browser-use": {
        "apiKey": "bu_xxx"
      }
    }
  }
}
```

**功能**：
- 打开浏览器
- 网页搜索
- 点击/滚动
- 截图
- 表单填写

**使用示例**：
```python
# 搜索产品
result = await browser_use.search("无线蓝牙耳机 降噪")
```

---

### 2. mcp-adapter
**用途**：调用外部API

**安装**：
```bash
clawhub install mcp-adapter
```

**功能**：
- DeepSeek API集成
- Brave Search API集成
- 自定义API调用

**配置**：
```json
{
  "mcpServers": {
    "deepseek": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-deepseek"]
    },
    "brave-search": {
      "command": "npx", 
      "args": ["-y", "@modelcontextprotocol/server-brave-search"]
    }
  }
}
```

---

### 3. deepseek-chat（或 deepseek-vl）
**用途**：AI对话和图片理解

**安装**：
```bash
# 已集成，通过 mcp-adapter 调用
```

**功能**：
- 自然语言理解
- 图片分析
- 需求整理

**Prompt示例**：
```markdown
你是一个购物助手。用户会发送产品图片或描述。

请分析后输出JSON格式：
{
  "product_name": "产品名称",
  "category": "品类",
  "key_specs": ["关键参数1", "参数2"],
  "budget_range": "预算范围",
  "quantity": "数量"
}
```

---

## 二、推荐 Skills（增强功能）

### 4. baidu-search
**用途**：百度搜索（国内用户）

**安装**：
```bash
clawhub install baidu-search
```

**用途**：
- 备用搜索引擎
- 百度结果更懂中文

---

### 5. github
**用途**：代码管理和协作

**安装**：
```bash
clawhub install github
```

**用途**：
- 版本控制
- CI/CD集成
- 问题跟踪

---

### 6. markdown-converter
**用途**：文档格式转换

**安装**：
```bash
clawhub install markdown-converter
```

**用途**：
- JSON ↔ Markdown
- 报告生成
- 数据导出

---

### 7. cron-mastery
**用途**：定时任务

**安装**：
```bash
clawhub install cron-mastery
```

**用途**：
- 定期搜索更新
- 定时发送报告
- 数据同步

---

### 8. email-sender（或 smtp）
**用途**：邮件发送

**安装**：
```bash
# 需要自定义开发或找相关Skill
```

**用途**：
- 联系供应商
- 发送报告
- 通知用户

---

### 9. social-media-scheduler
**用途**：社媒管理

**安装**：
```bash
clawhub install social-media-scheduler
```

**用途**：
- WhatsApp联系
- 社媒发布
- 客户沟通

---

## 三、备选 Skills

| Skill | 用途 | 优先级 |
|--------|------|--------|
| planning-with-files | 项目规划 | ⭐⭐ |
| automation-workflows | 工作流自动化 | ⭐⭐ |
| ai-automation-workflows | AI自动化 | ⭐⭐ |
| content-repurposing-engine | 内容再利用 | ⭐ |
| pdf-extract | PDF处理 | ⭐ |
| openai-whisper | 语音转文字 | ⭐ |

---

## 四、所需 API Keys

### 必需
| API | 获取地址 | 用途 |
|-----|----------|------|
| DeepSeek API | https://platform.deepseek.com | 图片理解、对话 |
| Brave Search API | https://api-docs.brave.com/ | 网络搜索 |

### 推荐
| API | 获取地址 | 用途 |
|-----|----------|------|
| SMTP服务 | Gmail/QQ邮箱 | 发送邮件 |
| Redis Cloud | https://redis.io | 缓存/队列 |
| PostgreSQL | Supabase/Neon | 数据库 |

---

## 五、安装脚本

```bash
#!/bin/bash
# install_skills.sh

echo "=== 安装 OpenClaw Skills ==="

# 核心Skills
echo "1. 安装 browser-use..."
clawhub install browser-use

echo "2. 安装 mcp-adapter..."
clawhub install mcp-adapter

echo "3. 安装 baidu-search..."
clawhub install baidu-search

echo "4. 安装 github..."
clawhub install github

echo "5. 安装 markdown-converter..."
clawhub install markdown-converter

echo "6. 安装 cron-mastery..."
clawhub install cron-mastery

echo "7. 安装 social-media-scheduler..."
clawhub install social-media-scheduler

echo "8. 安装 content-repurposing-engine..."
clawhub install content-repurposing-engine

echo "=== 完成 ==="
```

---

## 六、Skills 使用示例

### 完整工作流

```python
from openclaw import Agent

# 创建Agent
agent = Agent(
    name="smart_shopping_assistant",
    model="deepseek-chat",
    skills=[
        "browser-use",           # 搜索
        "mcp-adapter",          # API调用
        "markdown-converter",   # 格式转换
        "cron-mastery",         # 定时任务
    ]
)

# 处理用户请求
async def handle_user_request(text: str, image: str = None):
    # 1. 图片分析
    if image:
        requirements = await agent.run(f"""
            分析这张产品图片，提取：
            - 产品名称
            - 关键规格
            - 预算范围
            - 数量需求
            返回JSON格式。
        """, attachments=[image])
    
    # 2. 搜索产品
    search_results = await agent.run(f"""
        搜索符合要求的产品：{requirements}
        返回10个供应商信息。
    """, skills=["browser-use"])
    
    # 3. 整理结果
    result = await agent.run(f"""
        整理搜索结果，提取：
        - 产品名称
        - 价格
        - 供应商联系方式
        - 评分/口碑
        返回JSON格式。
    """, skills=["mcp-adapter"])
    
    return result
```

---

## 七、Skill 配置示例

### openclaw.json

```json
{
  "skills": {
    "entries": {
      "browser-use": {
        "apiKey": "bu_xxx",
        "defaultBrowser": "chromium"
      },
      "mcp-adapter": {
        "servers": {
          "deepseek": {
            "command": "npx",
            "args": ["-y", "@modelcontextprotocol/server-deepseek"],
            "env": {
              "DEEPSEEK_API_KEY": "sk-xxx"
            }
          },
          "brave-search": {
            "command": "npx", 
            "args": ["-y", "@modelcontextprotocol/server-brave-search"],
            "env": {
              "BRAVE_API_KEY": "xxx"
            }
          }
        }
      },
      "cron-mastery": {
        "enabled": true
      }
    }
  }
}
```
