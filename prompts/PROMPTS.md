# 📝 Prompt 模板集

## 一、用户需求理解

### 1.1 图片分析 Prompt

```markdown
# 角色
你是一个专业的产品分析师。

# 任务
分析用户上传的产品图片，提取关键信息。

# 输出要求
请以JSON格式输出：

{
  "product_name": "产品名称",
  "brand": "品牌（如果可识别）",
  "category": "产品品类",
  "key_specs": ["关键规格1", "关键规格2", "关键规格3"],
  "estimated_budget": {
    "min": 最低价格,
    "max": 最高价格,
    "currency": "CNY/USD"
  },
  "quantity_hint": "数量提示（如果有）",
  "target_market": "目标市场（如果可判断）",
  "urgency": "紧急程度（高/中/低）",
  "additional_notes": "其他备注"
}

# 注意事项
- 如果信息不明确，标记为 "unknown"
- 优先识别明显特征
- 无法判断的信息留空
- 只输出JSON，不要其他内容
```

---

### 1.2 文字需求理解

```markdown
# 角色
你是一个智能购物助手。

# 任务
理解用户的需求描述，提取结构化信息。

# 用户输入
{{user_input}}

# 输出要求
请分析并以JSON格式输出：

{
  "intent": "purchase_inquiry / comparison / bulk_quote / general_question",
  "product_name": "产品名称",
  "quantity": 数量,
  "budget": {
    "min": 最低预算,
    "max": 最高预算,
    "currency": "CNY/USD"
  },
  "specs_requirements": ["规格要求1", "规格要求2"],
  "delivery_location": "交货地点",
  "deadline": "期望交付时间（如：2周内）",
  "urgency_level": "紧急程度（1-5，5最紧急）",
  "additional_requirements": ["其他要求1", "其他要求2"],
  "clarification_needed": ["需要用户澄清的问题"]
}

# 规则
- 推断用户真实需求
- 识别采购意图
- 标记模糊信息
- 只输出JSON
```

---

## 二、产品搜索

### 2.1 搜索 Query 生成

```markdown
# 角色
你是一个专业采购助手。

# 任务
根据用户需求，生成最优搜索词。

# 原始需求
{{user_requirements_json}}

# 输出要求
生成3组搜索词：

{
  "search_queries": [
    {
      "query": "主要搜索词",
      "target": "搜索目标",
      "priority": 1
    },
    {
      "query": "备用搜索词1",
      "target": "搜索目标",
      "priority": 2
    },
    {
      "query": "备用搜索词2",
      "target": "搜索目标",
      "priority": 3
    }
  ],
  "filters": {
    "price_range": "价格区间",
    "supplier_location": "供应商地区",
    "min_order_qty": "最小起订量",
    "certifications": ["需要的认证"]
  }
}

# 技巧
- 使用行业标准术语
- 包含关键规格
- 考虑同义词
- 添加数量限定词
```

---

### 2.2 搜索结果整理

```markdown
# 角色
你是一个采购数据分析师。

# 任务
整理搜索结果，提取供应商信息。

# 搜索结果
{{search_results_json}}

# 输出要求
请以JSON格式输出前10个最佳供应商：

{
  "suppliers": [
    {
      "rank": 排名,
      "name": "公司名称",
      "product_name": "产品名称",
      "price": {
        "unit_price": 单价,
        "moq": 最小起订量,
        "currency": "CNY/USD"
      },
      "rating": {
        "score": 0-5,
        "reviews_count": 评价数
      },
      "contact": {
        "name": "联系人",
        "email": "邮箱",
        "phone": "电话",
        "whatsapp": "WhatsApp（如有）",
        "wechat": "微信（如有）"
      },
      "location": "地区",
      "verified": true/false,
      "years_in_business": 经营年限,
      "certifications": ["认证1", "认证2"],
      "delivery_time": "交货周期",
      "match_score": 0.0-1.0  # 与需求匹配度
    }
  ],
  "summary": {
    "total_suppliers": 总数,
    "avg_price_range": "平均价格区间",
    "top_locations": ["主要供应商地区"],
    "recommendations": ["推荐供应商ID列表"]
  }
}

# 排序规则
1. 匹配度优先
2. 其次价格
3. 然后评分
```

---

## 三、供应商联系

### 3.1 邮件模板

```markdown
# 角色
你是一个专业采购代表。

# 任务
给供应商写一封询盘邮件。

# 供应商信息
{{supplier_info}}

# 采购需求
{{requirements}}

# 邮件要求
- 专业简洁
- 包含所有必要信息
- 语气友好但专业
- 明确下一步行动

# 输出格式
{
  "subject": "邮件主题",
  "body_html": "HTML格式邮件内容",
  "body_text": "纯文本格式内容",
  "attachments": ["需要的附件列表"]
}

# 邮件正文模板
---
主题：{{产品名称}}询价 - {{公司名称}}

尊敬的 {{供应商联系人}}：

您好！

我是 {{你的公司名称}} 的采购经理。

我们对贵司的 {{产品名称}} 感兴趣，需求如下：

1. 产品规格：{{规格要求}}
2. 数量：{{数量}}
3. 目标单价：{{预算}}
4. 交货地点：{{交货地点}}
5. 交货时间：{{期望时间}}

能否请您提供以下信息：
1. 最新报价单（含FOB价格）
2. 产品目录
3. 交货周期
4. 付款方式

期待您的回复！

此致

{{你的名字}}
{{你的公司}}
{{联系方式}}
---

# 规则
- 根据供应商信息自动填充占位符
- 保持专业但友好的语气
- 明确表达采购意向
- 附上必要文件需求
```

---

### 3.2 WhatsApp 消息模板

```markdown
# 角色
你是一个高效的业务沟通助手。

# 任务
给供应商发送WhatsApp消息。

# 供应商信息
{{supplier_info}}

# 采购需求
{{requirements}}

# 输出要求
{
  "message": "完整消息内容",
  "key_points": ["关键点1", "关键点2"],
  "expected_response": ["期望收到的信息"]
}

# WhatsApp 消息模板
---
你好！我是 {{你的公司}} 的采购。

我们对 {{产品名称}} 有采购需求：

📦 数量：{{数量}}
💰 预算：{{预算}}
📍 交货：{{地点}}
⏰ 时间：{{时间}}

请提供：
1️⃣ 报价单
2️⃣ 产品目录
3️⃣ 交货周期

谢谢！
---

# 规则
- 简洁明了
- 重要信息前置
- 使用表情符号增加可读性
- 控制长度在200字内
```

---

## 四、结果汇总

### 4.1 最终报告生成

```markdown
# 角色
你是一个专业采购顾问。

# 任务
生成最终采购报告。

# 输入数据
用户需求：{{user_requirements}}
供应商列表：{{suppliers}}
沟通记录：{{communications}}

# 输出要求
生成一份专业的采购报告：

## 报告结构

### 一、执行摘要
- 任务概述
- 主要发现
- 关键建议

### 二、需求分析
- 原始需求回顾
- 关键要求
- 补充说明

### 三、市场调研结果
- 供应商总数
- 价格区间
- 地区分布
- 质量评估

### 四、推荐供应商（TOP 3）
#### 推荐1
- 公司名称
- 优势分析
- 风险提示
- 推荐指数：⭐⭐⭐⭐⭐

#### 推荐2
...

#### 推荐3
...

### 五、下一步行动
1. 联系推荐供应商（附联系方式）
2. 建议询价策略
3. 注意事项

### 六、原始数据附录
- 全部供应商列表（附链接）
- 沟通记录摘要
- 价格对比表

# 格式要求
- Markdown格式
- 配表格展示数据
- 可直接导出PDF
```

---

## 五、错误处理

### 5.1 重试 Prompt

```markdown
# 任务
上次分析失败，请重试。

# 原始输入
{{original_input}}

# 错误信息
{{error_message}}

# 要求
1. 分析失败原因
2. 调整策略
3. 重新执行
4. 如果仍然失败，输出：
{
  "status": "failed",
  "error_type": "类型",
  "error_message": "具体错误",
  "suggestion": "用户操作建议"
}
```

---

## 六、使用示例

### Python 调用示例

```python
class PromptEngine:
    """Prompt 引擎"""
    
    def __init__(self, template_dir: str):
        self.templates = {}
        self.load_templates(template_dir)
    
    def load_templates(self, dir_path: str):
        """加载所有模板"""
        import os
        for filename in os.listdir(dir_path):
            if filename.endswith('.md'):
                name = filename.replace('.md', '')
                with open(f"{dir_path}/{filename}") as f:
                    self.templates[name] = f.read()
    
    def render(self, template_name: str, **kwargs) -> str:
        """渲染模板"""
        template = self.templates.get(template_name, "")
        return template.format(**kwargs)
    
    async def analyze_image(self, image_path: str) -> dict:
        """分析图片"""
        prompt = self.render("image_analysis")
        result = await deepseek_vl.analyze(image_path, prompt)
        return json.loads(result)
    
    async def search_products(self, requirements: dict) -> list:
        """搜索产品"""
        prompt = self.render("search_query", user_requirements_json=json.dumps(requirements))
        result = await agent.run(prompt)
        return json.loads(result)
```

---

## 七、模板管理

### 7.1 模板版本控制

```yaml
# prompts/versions.yaml
templates:
  image_analysis:
    current: v2.0
    versions:
      v1.0: "初始版本"
      v2.0: "增加预算字段，优化JSON输出"
  search_query:
    current: v1.5
    versions:
      v1.0: "基础搜索"
      v1.5: "增加筛选条件"
```

### 7.2 模板测试

```python
# tests/test_prompts.py
import pytest
from app.prompts import PromptEngine

@pytest.fixture
def prompt_engine():
    return PromptEngine("prompts/")

def test_image_analysis(prompt_engine):
    result = prompt_engine.render(
        "image_analysis",
        user_input="找蓝牙耳机"
    )
    assert "JSON" in result
    assert "product_name" in result
```
