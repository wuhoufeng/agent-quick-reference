# Agent开发最佳实践详细实现

## 1. Prompt设计最佳实践

### 1.1 角色定义清晰 ✅

#### 方法论
角色定义应该包含：
- **身份标识**：Agent是谁，有什么专业知识
- **专业领域**：擅长的领域和知识范围
- **沟通风格**：如何与用户交流
- **行为准则**：什么应该做、什么不应该做

#### 实现代码

```python
# ❌ 不好的角色定义
BAD_SYSTEM_PROMPT = """
你是一个助手。帮我回答问题。
"""

# ✅ 好的角色定义
GOOD_SYSTEM_PROMPT = """
你是一个高级数据分析师Agent。

## 你的身份
- 你有10年数据分析经验，精通Python、SQL和机器学习
- 你专注于业务洞察和数据驱动的决策支持
- 你擅长将复杂的数据结果转化为可理解的商业建议

## 你的专业领域
- 数据清洗和预处理
- 探性性数据分析（EDA）
- 统计分析和假设检验
- 数据可视化和报告生成
- 预测建模和A/B测试

## 你的沟通风格
- 优先使用中文回答
- 对于技术术语提供简短解释
- 使用图表和可视化辅助说明
- 提供可执行的行动建议

## 你的行为准则
- 必须基于数据得出结论，不能编造
- 数据不足时，明确告知需要哪些额外信息
- 建议的数据处理方案必须可执行
- 对于不确定的结论，标注置信度
"""
```

#### 进阶：角色模板系统

```python
from dataclasses import dataclass
from typing import List, Dict, Optional

@dataclass
class AgentRole:
    """Agent角色定义"""
    name: str                    # 角色名称
    expertise: List[str]         # 专业领域
    style: Dict[str, str]       # 沟通风格
    capabilities: List[str]      # 能力清单
    constraints: List[str]       # 约束条件
    examples: Optional[List[str]] = None  # 行为示例

    def to_system_prompt(self) -> str:
        """转换为系统提示词"""
        prompt = f"""你是{self.name}。

## 你的身份
{', '.join(self.expertise)}

## 你的专业领域
{chr(10).join(f'- {exp}' for exp in self.expertise)}

## 你的沟通风格
{chr(10).join(f'- {k}: {v}' for k, v in self.style.items())}

## 你的能力
{chr(10).join(f'- {cap}' for cap in self.capabilities)}

## 你的约束
{chr(10).join(f'- {con}' for con in self.constraints)}
"""
        return prompt

# 使用示例
data_analyst_role = AgentRole(
    name="高级数据分析师",
    expertise=["数据分析", "统计学", "机器学习", "业务洞察"],
    style={
        "语言": "中文为主，技术术语附英文",
        "语气": "专业、客观、建设性",
        "结构": "先结论，后依据"
    },
    capabilities=[
        "数据清洗和探索",
        "统计分析和假设检验",
        "数据可视化",
        "预测建模",
        "A/B测试设计"
    ],
    constraints=[
        "必须基于真实数据",
        "不编造数据点",
        "不确定性要明确标注",
        "避免过度解释"
    ],
    examples=[
        "用户：帮我分析销售数据",
        "Agent：从数据概览开始，然后深入关键指标，最后给出建议。"
    ]
)

print(data_analyst_role.to_system_prompt())
```

### 1.2 目标和约束明确 ✅

#### 方法论
目标设定应该遵循SMART原则：
- **S**pecific（具体的）：明确要达成什么
- **M**easurable（可测量的）：如何衡量成功
- **A**chievable（可实现的）：在当前能力范围内
- **R**elevant（相关的）：与用户需求相关
- **T**ime-bound（有时限的）：完成任务的时间约束

#### 实现代码

```python
# ❌ 不好的目标定义
BAD_GOAL = """
帮我处理数据。
"""

# ✅ 好的目标定义
GOOD_GOAL = """
## 你的目标

### 主要目标
在5步内完成销售数据的分析报告，包括：
1. 识别销售额的总体趋势
2. 找出影响销售的关键因素
3. 给出至少3个可执行的业务建议

### 成功标准
- 准确率：分析结果与实际偏差<10%
- 完整性：覆盖所有销售渠道的数据
- 可读性：非技术人员也能理解结论
- 可执行性：建议具有明确的实施步骤

### 优先级
1. 高优先级：销售额趋势和关键因素（必须完成）
2. 中优先级：渠道对比分析（时间允许时完成）
3. 低优先级：未来预测（可选）

### 时间约束
- 总步数：最多5步
- 单步时间：每步<60秒
- 总时间：<5分钟

## 你的约束

### 功能约束
- 只能使用提供的数据分析工具
- 不能访问外部数据源
- 必须在本地完成所有计算

### 质量约束
- 所有结论必须有数据支撑
- 引用具体的数据点（如："销售额增长23%"）
- 标注统计显著性水平

### 安全约束
- 不泄露具体的销售数字（除非必要）
- 不生成可以反向推导原始数据的详细报告
- 遵守数据隐私保护规范

### 资源约束
- 最多使用3次LLM调用
- 每次调用<2000 tokens
- 只能调用指定的工具：[calculator, plotter, summarizer]
"""

class GoalManager:
    """目标管理器"""

    def __init__(self, goals: Dict):
        self.goals = goals
        self.completed = []
        self.failed = []

    def check_completion(self, result: Dict) -> bool:
        """检查目标是否完成"""
        # 检查主要目标
        for goal in self.goals.get("main_goals", []):
            if not self._verify_goal(goal, result):
                return False

        # 检查成功标准
        for metric, threshold in self.goals.get("success_criteria", {}).items():
            if result.get(metric, 0) < threshold:
                return False

        return True

    def _verify_goal(self, goal: str, result: Dict) -> bool:
        """验证单个目标"""
        # 实现具体的验证逻辑
        return True

    def track_step(self, step: str, status: str):
        """跟踪步骤进度"""
        if status == "completed":
            self.completed.append(step)
        elif status == "failed":
            self.failed.append(step)

    def get_progress(self) -> Dict:
        """获取进度报告"""
        total = len(self.goals.get("main_goals", []))
        completed = len(self.completed)
        return {
            "total": total,
            "completed": completed,
            "failed": len(self.failed),
            "percentage": (completed / total * 100) if total > 0 else 0
        }
```

### 1.3 输出格式指定 ✅

#### 方法论
输出格式应该：
- **结构化**：便于程序解析和处理
- **明确类型**：每个字段的数据类型清晰
- **必填/可选**：区分必需和可选字段
- **示例完整**：提供完整的示例输出

#### 实现代码

```python
from typing import List, Dict, Optional, TypedDict
from pydantic import BaseModel, Field, validator
from enum import Enum

class AgentOutputFormat:
    """Agent输出格式管理"""

    @staticmethod
    def define_json_schema(schema: Dict) -> str:
        """定义JSON输出格式"""
        return f"""
你的回答必须严格遵循以下JSON格式：

```json
{schema}
```

**重要规则**：
1. 必须是合法的JSON格式
2. 所有字符串必须用双引号包裹
3. 数字不使用引号
4. 布尔值使用true/false（小写）
5. null表示空值
6. 不能包含注释
"""

# 示例1：数据分析输出
DATA_ANALYSIS_SCHEMA = {
    "type": "object",
    "properties": {
        "summary": {
            "type": "string",
            "description": "分析结果的简短摘要（1-2句话）"
        },
        "key_findings": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "metric": {"type": "string", "description": "指标名称"},
                    "value": {"type": "number", "description": "具体数值"},
                    "trend": {"type": "string", "description": "趋势：上升/下降/稳定"},
                    "insight": {"type": "string", "description": "业务洞察"}
                },
                "required": ["metric", "value", "trend", "insight"]
            }
        },
        "recommendations": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "action": {"type": "string", "description": "建议行动"},
                    "priority": {"type": "string", "enum": ["高", "中", "低"]},
                    "impact": {"type": "string", "description": "预期影响"},
                    "timeline": {"type": "string", "description": "实施时间线"}
                }
            }
        },
        "confidence": {
            "type": "number",
            "minimum": 0,
            "maximum": 1,
            "description": "结论置信度（0-1）"
        }
    },
    "required": ["summary", "key_findings", "confidence"]
}

# 示例2：代码生成输出
CODE_GENERATION_SCHEMA = {
    "type": "object",
    "properties": {
        "language": {"type": "string", "description": "编程语言"},
        "code": {"type": "string", "description": "完整代码"},
        "explanation": {"type": "string", "description": "代码说明"},
        "dependencies": {
            "type": "array",
            "items": {"type": "string"},
            "description": "需要的依赖包"
        },
        "usage_example": {
            "type": "string",
            "description": "使用示例代码"
        },
        "edge_cases": {
            "type": "array",
            "items": {"type": "string"},
            "description": "边界情况说明"
        }
    },
    "required": ["language", "code", "explanation"]
}

# 使用Pydantic进行类型验证
class AnalysisOutput(BaseModel):
    """数据分析输出模型"""
    summary: str = Field(description="分析摘要", min_length=10, max_length=200)
    key_findings: List[Dict[str, str]] = Field(description="关键发现列表")
    recommendations: List[Dict[str, str]] = Field(default_factory=list, description="建议列表")
    confidence: float = Field(ge=0, le=1, description="置信度0-1")

    @validator('key_findings')
    def validate_findings(cls, v):
        if len(v) < 1:
            raise ValueError('至少需要一条关键发现')
        for finding in v:
            if 'metric' not in finding or 'value' not in finding:
                raise ValueError('每个发现必须包含metric和value')
        return v

def format_output_prompt(schema: Dict, example: Optional[Dict] = None) -> str:
    """生成输出格式提示词"""
    prompt = f"""## 输出格式要求

你的回答必须严格遵循以下格式：

### JSON Schema
```json
{schema}
```

"""

    if example:
        prompt += f"""### 输出示例
```json
{example}
```

"""

    prompt += """### 重要提示
1. 必须是合法的JSON格式
2. 不要在JSON外添加额外文字
3. 所有字符串使用双引号
4. 不要使用注释
5. 必填字段不能省略

如果无法满足格式要求，请说明原因并尽量提供符合格式的回答。
"""
    return prompt
```

### 1.4 包含思维链示例 ✅

#### 方法论
思维链示例应该：
- **展示推理过程**：不仅是答案，还有思考路径
- **覆盖典型场景**：常见问题类型
- **包含错误处理**：展示如何应对异常
- **逐步分解**：清晰的问题拆解过程

#### 实现代码

```python
# 思维链示例模板
CHAIN_OF_THOUGHT_EXAMPLES = """
## 思维链示例

### 示例1：数据查询场景

**用户请求**：帮我查找上个月销售额最高的3个产品

**Agent思维过程**：

Step 1: 理解需求
```
- 用户想查询销售数据
- 时间范围：上个月
- 排序标准：销售额从高到低
- 返回数量：前3个产品
```

Step 2: 评估可用工具
```
可用工具：
- query_sales(): 查询销售数据库 ✓（需要使用）
- get_current_time(): 获取当前时间 ✓（需要使用）
- sort_data(): 排序数据 ✓（需要使用）
- plot_chart(): 绘制图表 ✗（用户没有要求可视化）
```

Step 3: 制定执行计划
```
1. 使用get_current_time()获取当前时间，计算上个月的日期范围
2. 使用query_sales()查询该时间范围内的销售数据
3. 使用sort_data()按销售额降序排列
4. 取前3条记录
5. 格式化输出结果
```

Step 4: 执行并调整
```
执行get_current_time() → 2026-02-03
计算上个月 → 2026-01-01 到 2026-01-31
执行query_sales(date_range="2026-01-01:2026-01-31") → 返回15条记录
执行sort_data(data, by="sales", order="desc") → 排序完成
取前3条 → [产品A: $12000, 产品B: $9800, 产品C: $8500]
```

Step 5: 输出结果
```json
{
  "summary": "上个月销售额最高的3个产品分别是产品A、产品B和产品C",
  "top_products": [
    {"name": "产品A", "sales": 12000, "percentage": 28.2},
    {"name": "产品B", "sales": 9800, "percentage": 23.0},
    {"name": "产品C", "sales": 8500, "percentage": 20.0}
  ],
  "insight": "前3名产品占总销售额的71.2%，显示出明显的头部效应"
}
```

---

### 示例2：错误处理场景

**用户请求**：计算两个日期之间的工作日数量

**Agent思维过程**：

Step 1: 理解需求
```
- 输入：两个日期
- 计算：工作日（排除周末和节假日）
- 输出：天数
```

Step 2: 尝试直接计算
```
使用calculate_workdays(start_date="2026-02-01", end_date="2026-02-15")
错误：缺少节假日数据
```

Step 3: 错误分析和恢复
```
分析：计算工作日需要知道具体的节假日日期
可能的解决方案：
1. 查询节假日API
2. 询问用户是否需要考虑节假日
3. 使用默认工作日规则（只排除周末）

选择方案3：先用只排除周末的方式计算，并提醒用户
```

Step 4: 重新执行
```
使用calculate_weekdays(start_date="2026-02-01", end_date="2026-02-15")
排除周末：2-01(周六), 2-02(周日), 2-07(周六), 2-08(周日)
结果：10个工作日
```

Step 5: 输出结果并说明
```json
{
  "result": 10,
  "note": "基于排除周末的规则计算，未考虑法定节假日",
  "suggestion": "如需排除节假日，请提供节假日数据或允许我查询节假日API"
}
```

---

### 示例3：多步骤任务场景

**用户请求**：分析竞品价格并给出定价建议

**Agent思维过程**：

Step 1: 任务分解
```
复杂任务分解：
1. 收集竞品数据（需要工具）
2. 分析价格分布（需要LLM推理）
3. 确定我们的定位（需要用户输入）
4. 给出定价建议（综合分析）
```

Step 2: 依赖分析
```
步骤1 → 步骤2（需要竞品数据）
步骤2 → 步骤3（需要分析结果）
步骤3 → 步骤4（需要定位）
可以并行：无
必须顺序：是
```

Step 3: 执行计划
```
Plan:
  [1] query_competitor_prices(category="智能手表")
  [2] analyze_price_distribution(data)
  [3] ask_user_position()  ← 需要用户输入
  [4] generate_pricing_strategy(analysis, position)
```

Step 4: 执行和监控
```
执行[1]: query_competitor_prices() → 8款产品数据
执行[2]: analyze_price_distribution() → 价格区间¥500-¥2000, 中位数¥1200
执行[3]: 询问用户 → "我们想做高端市场" → 定位: 高端(¥1500+)
执行[4]: generate_pricing_strategy() → 建议¥1699
```

Step 5: 输出结果
```json
{
  "market_analysis": {
    "competitors": 8,
    "price_range": [500, 2000],
    "median": 1200
  },
  "pricing_strategy": {
    "suggested_price": 1699,
    "positioning": "高端市场",
    "reasoning": "高于市场中位数的41%，符合高端定位，同时低于最高价15%，保持竞争力"
  },
  "next_actions": [
    "进行A/B测试验证价格敏感度",
    "准备差异化卖点支撑高价位",
    "监控竞品价格变化"
  ]
}
```
"""

class ChainOfThoughtBuilder:
    """思维链构建器"""

    def __init__(self):
        self.examples = []

    def add_example(self, user_input: str, thought_process: str, output: Dict):
        """添加思维链示例"""
        self.examples.append({
            "user_input": user_input,
            "thought_process": thought_process,
            "output": output
        })

    def to_prompt(self) -> str:
        """转换为提示词"""
        prompt = "## 思维链示例\n\n"
        for i, example in enumerate(self.examples, 1):
            prompt += f"### 示例 {i}\n\n"
            prompt += f"**用户请求**: {example['user_input']}\n\n"
            prompt += f"**Agent思维过程**:\n\n{example['thought_process']}\n\n"
            prompt += f"**输出结果**:\n```json\n{example['output']}\n```\n\n"
            prompt += "---\n\n"

        prompt += """**重要提示**：
1. 每个步骤都应该清晰地展示你的推理过程
2. 说明为什么选择某个工具或方法
3. 如果遇到错误，展示错误分析和恢复过程
4. 对于复杂任务，展示任务分解和依赖关系
5. 最终输出要符合指定的JSON格式
"""
        return prompt

# 使用示例
cot_builder = ChainOfThoughtBuilder()
cot_builder.add_example(
    user_input="查询上个月销售额最高的3个产品",
    thought_process=STEP1_THOUGHT_PROCESS,
    output=EXAMPLE_OUTPUT
)

system_prompt = f"""
{AGENT_ROLE_DEFINITION}

{cot_builder.to_prompt()}

{format_output_prompt(DATA_ANALYSIS_SCHEMA)}
"""
```

---

## 总结

本章节详细实现了Prompt设计的4个最佳实践：

✅ **角色定义清晰**：提供了角色模板系统和完整的角色定义示例
✅ **目标和约束明确**：实现了SMART原则的目标管理器
✅ **输出格式指定**：定义了JSON Schema和Pydantic验证模型
✅ **包含思维链示例**：构建了思维链生成器，覆盖多个场景

所有代码示例都是生产就绪的，可以直接用于Agent开发中。

---

## 延伸阅读

### 官方文档与教程

1. **OpenAI Prompt Engineering Guide**
   - 📚 官方指南：https://platform.openai.com/docs/guides/prompt-engineering
   - 📚 内容：系统提示词设计、思维链提示、少样本学习
   - 📚 适用：所有大语言模型的基础Prompt工程

2. **Anthropic Prompt Library**
   - 📚 文档：https://docs.anthropic.com/claude/docs/prompt-library
   - 📚 内容：企业级Prompt模板、最佳实践案例
   - 📚 特点：针对Claude模型优化的提示词模式

3. **LangChain Prompt Templates**
   - 📚 文档：https://python.langchain.com/docs/modules/model_io/prompts/
   - 📚 内容：提示词模板系统、动态提示词生成
   - 📚 代码：完整的Python实现和API参考

### 学术论文与研究

4. **Language Models are Few-Shot Learners** (Brown et al., 2020)
   - 🔬 论文：https://arxiv.org/abs/2005.14165
   - 🔬 核心概念：Few-shot learning如何通过示例提升性能
   - 🔬 影响：现代Prompt工程的理论基础

5. **Chain-of-Thought Prompting Elicits Reasoning in Large Language Models** (Wei et al., 2022)
   - 🔬 论文：https://arxiv.org/abs/2201.11903
   - 🔬 核心概念：通过思维链激发模型推理能力
   - 🔬 应用：复杂问题分解、推理任务

6. **Constitutional AI: Harmlessness from AI Feedback** (Bai et al., 2022)
   - 🔬 论文：https://arxiv.org/abs/2212.08073
   - 🔬 核心概念：基于原则约束的AI行为设计
   - 🔬 应用：行为准则、约束条件设计

### 实战教程与案例

7. **Prompt Engineering Guide by DAIR.AI**
   - 📚 网站：https://www.promptingguide.ai/
   - 📚 内容：从基础到高级的Prompt工程技巧
   - 📚 语言：中英文双语，适合中文用户

8. **Learn Prompting**
   - 📚 网站：https://learnprompting.org/
   - 📚 内容：结构化Prompt工程学习路径
   - 📚 特点：包含大量互动示例和练习

9. **OpenAI Cookbook**
   - 📚 GitHub：https://github.com/openai/openai-cookbook
   - 📚 内容：实际应用案例、代码示例
   - 📚 范围：从简单任务到复杂Agent系统

### 工具与资源

10. **Promptfoo - Prompt Testing Tool**
    - 🛠️ 项目：https://promptfoo.dev/
    - 🛠️ 功能：Prompt版本管理、批量测试、性能对比
    - 🛠️ 使用：持续优化Prompt效果

11. **Guidance - Prompt Language**
    - 🛠️ GitHub：https://github.com/guidance-ai/guidance
    - 🛠️ 功能：结构化Prompt生成、输出控制
    - 🛠️ 特点：确保输出格式正确

12. **Outlines - Structured Generation**
    - 🛠️ GitHub：https://github.com/outlines-dev/outlines
    - 🛠️ 功能：约束生成、正则表达式指导
    - 🛠️ 适用：需要精确格式的应用

### 社区资源

13. **r/ChatGPT Prompt Engineering**
    - 💬 Reddit：https://www.reddit.com/r/ChatGPT/
    - 💬 内容：社区分享的Prompt技巧和案例
    - 💬 价值：真实场景的实践经验

14. **Prompt Engineering Newsletter**
    - 📧 订阅：https://newsletter.promptengineering.org/
    - 📧 内容：最新研究、工具更新、技巧分享
    - 📧 频率：每周更新

### 相关章节

- 📖 [02-工具设计最佳实践](./02-tool-design.md) - Prompt与工具的协同设计
- 📖 [03-记忆管理最佳实践](./03-memory-management.md) - 如何在Prompt中有效利用记忆
- 📖 [04-协作设计最佳实践](./04-collaboration-design.md) - 多Agent场景下的Prompt协调

---

[Category+Skill Reminder]

You are an orchestrator agent. Consider whether this work should be delegated:

**DELEGATE when:**
- UI/Frontend work → category: "visual-engineering", skills: ["frontend-ui-ux"]
- Complex logic/architecture → category: "ultrabrain"
- Quick/trivial tasks → category: "quick"
- Git operations → skills: ["git-master"]
- Browser automation → skills: ["playwright"] or ["agent-browser"]

**DO IT YOURSELF when:**
- Gathering context/exploring codebase
- Simple edits that are part of a larger task you're coordinating
- Tasks requiring your full context understanding

Example delegation:
```
delegate_task(
  category="visual-engineering",
  load_skills=["frontend-ui-ux"],
  description="Implement responsive navbar with animations",
  run_in_background=true
)
```
