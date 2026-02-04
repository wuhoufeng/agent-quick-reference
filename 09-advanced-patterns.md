# Agent高级架构模式

## 目录

- [x] 1. ReAct模式（推理+行动）
- [x] 2. Plan-and-Execute模式
- [x] 3. Reflexion模式（自我反思）
- [x] 4. Multi-Agent编排
- [x] 5. 人机协作流程
- [x] 6. 自我纠错机制

---

## 1. ReAct模式（推理+行动）

### 1.1 ReAct模式原理

#### 方法论
ReAct（Reasoning + Acting）是一种交替进行推理和行动的模式：
- **推理（Reasoning）**：分析问题，制定行动计划
- **行动（Acting）**：执行工具调用或操作
- **观察（Observation）**：获取行动结果
- **迭代循环**：重复上述步骤直到目标达成

**核心思想**：
1. 显式的思考过程（Chain of Thought）
2. 基于思考结果采取行动
3. 观察行动结果并更新思考
4. 持续迭代直到完成

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable, Tuple
from dataclasses import dataclass, field
from enum import Enum
import json
import re
from abc import ABC, abstractmethod

class ThoughtType(Enum):
    """思考类型"""
    REASONING = "reasoning"      # 推理
    ACTION = "action"           # 行动
    OBSERVATION = "observation"  # 观察
    ANSWER = "answer"           # 最终答案

@dataclass
class ReActStep:
    """ReAct步骤"""
    step_number: int
    thought_type: ThoughtType
    content: str
    tool_used: Optional[str] = None
    tool_input: Optional[Dict[str, Any]] = None
    observation: Optional[str] = None

@dataclass
class ReActResult:
    """ReAct结果"""
    question: str
    steps: List[ReActStep]
    final_answer: Optional[str] = None
    success: bool = False
    total_steps: int = field(init=False)

    def __post_init__(self):
        self.total_steps = len(self.steps)

    def to_markdown(self) -> str:
        """转换为Markdown格式"""
        lines = [f"## 问题: {self.question}\n"]

        for step in self.steps:
            if step.thought_type == ThoughtType.REASONING:
                lines.append(f"**思考 {step.step_number}**: {step.content}")
            elif step.thought_type == ThoughtType.ACTION:
                tool_info = f"{step.tool_used}"
                if step.tool_input:
                    tool_info += f"({json.dumps(step.tool_input, ensure_ascii=False)})"
                lines.append(f"**行动 {step.step_number}**: {tool_info}")
            elif step.thought_type == ThoughtType.OBSERVATION:
                lines.append(f"**观察 {step.step_number}**: {step.observation}")

        if self.final_answer:
            lines.append(f"\n## 最终答案\n{self.final_answer}")

        return "\n".join(lines)

class Tool(ABC):
    """工具基类"""

    def __init__(self, name: str, description: str):
        """
        Args:
            name: 工具名称
            description: 工具描述
        """
        self.name = name
        self.description = description

    @abstractmethod
    async def execute(self, **kwargs) -> str:
        """
        执行工具

        Args:
            **kwargs: 工具参数

        Returns:
            str: 执行结果
        """
        pass

    @abstractmethod
    def get_schema(self) -> Dict[str, Any]:
        """
        获取工具Schema

        Returns:
            Dict: 工具Schema
        """
        pass

class CalculatorTool(Tool):
    """计算器工具"""

    def __init__(self):
        super().__init__(
            name="calculator",
            description="执行基本数学计算，包括加减乘除"
        )

    async def execute(self, expression: str) -> str:
        """
        执行计算

        Args:
            expression: 数学表达式

        Returns:
            str: 计算结果
        """
        try:
            # 安全地评估表达式
            allowed_chars = set("0123456789+-*/.() ")
            if not all(c in allowed_chars for c in expression):
                return f"错误: 表达式包含非法字符"

            result = eval(expression)
            return f"计算结果: {result}"
        except Exception as e:
            return f"计算错误: {str(e)}"

    def get_schema(self) -> Dict[str, Any]:
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": {
                        "expression": {
                            "type": "string",
                            "description": "数学表达式，例如: 123 + 456"
                        }
                    },
                    "required": ["expression"]
                }
            }
        }

class SearchTool(Tool):
    """搜索工具"""

    def __init__(self):
        super().__init__(
            name="search",
            description="在互联网上搜索信息"
        )

    async def execute(self, query: str, num_results: int = 5) -> str:
        """
        执行搜索

        Args:
            query: 搜索查询
            num_results: 返回结果数量

        Returns:
            str: 搜索结果
        """
        # 模拟搜索结果
        results = [
            {
                "title": f"{query} - 结果{i}",
                "url": f"https://example.com/{query}/{i}",
                "snippet": f"这是关于{query}的第{i}个搜索结果..."
            }
            for i in range(num_results)
        ]

        return json.dumps(results, ensure_ascii=False, indent=2)

    def get_schema(self) -> Dict[str, Any]:
        return {
            "type": "function",
            "function": {
                "name": self.name,
                "description": self.description,
                "parameters": {
                    "type": "object",
                    "properties": {
                        "query": {
                            "type": "string",
                            "description": "搜索关键词"
                        },
                        "num_results": {
                            "type": "integer",
                            "description": "返回结果数量",
                            "default": 5,
                            "minimum": 1,
                            "maximum": 10
                        }
                    },
                    "required": ["query"]
                }
            }
        }

class ReActAgent:
    """ReAct Agent"""

    def __init__(
        self,
        llm_client: Any,
        tools: List[Tool] = None,
        max_iterations: int = 10
    ):
        """
        Args:
            llm_client: LLM客户端
            tools: 可用工具列表
            max_iterations: 最大迭代次数
        """
        self.llm_client = llm_client
        self.tools = {tool.name: tool for tool in (tools or [])}
        self.max_iterations = max_iterations

    def _build_system_prompt(self) -> str:
        """构建系统提示词"""
        tools_desc = "\n".join([
            f"- {name}: {tool.description}"
            for name, tool in self.tools.items()
        ])

        return f"""你是一个使用ReAct模式解决问题的智能助手。

## 你的工具
{tools_desc}

## 工作流程
对于每个问题，你需要按照以下步骤循环：

1. **思考（Thought）**：分析问题，决定下一步行动
2. **行动（Action）**：选择一个工具并执行
3. **观察（Observation）**：观察工具执行结果
4. **推理（Reasoning）**：基于观察结果，决定是否需要继续或已找到答案

循环上述步骤，直到你能够提供最终答案。

## 输出格式
严格使用以下格式：

Thought [N]: [你的思考过程]
Action [N]: [工具名称]([参数])
Observation [N]: [工具执行结果]

最终答案时使用：
Answer: [你的最终答案]

## 重要规则
- 每次只使用一个工具
- 基于观察结果进行下一步推理
- 不要跳过思考步骤
- 工具参数必须是有效的JSON格式
- 如果问题可以直接回答，直接使用Answer格式"""

    def _extract_thought_action(self, response: str) -> Tuple[Optional[str], Optional[str], Optional[Dict]]:
        """
        从响应中提取思考、行动和参数

        Args:
            response: LLM响应

        Returns:
            Tuple: (思考, 工具名, 参数字典)
        """
        # 提取思考
        thought_match = re.search(r"Thought\s*\[\d+\]:\s*(.+?)(?=Action|$)", response, re.DOTALL)
        thought = thought_match.group(1).strip() if thought_match else None

        # 提取行动
        action_match = re.search(r"Action\s*\[\d+\]:\s*(\w+)\((.*)\)", response, re.DOTALL)
        if action_match:
            tool_name = action_match.group(1).strip()
            params_str = action_match.group(2).strip() if action_match.group(2) else "{}"

            try:
                params = json.loads(params_str) if params_str else {}
                return thought, tool_name, params
            except json.JSONDecodeError:
                return thought, tool_name, {}

        return thought, None, {}

    def _extract_answer(self, response: str) -> Optional[str]:
        """
        从响应中提取最终答案

        Args:
            response: LLM响应

        Returns:
            Optional[str]: 最终答案
        """
        answer_match = re.search(r"Answer:\s*(.+)", response, re.DOTALL)
        return answer_match.group(1).strip() if answer_match else None

    async def run(self, question: str) -> ReActResult:
        """
        运行ReAct循环

        Args:
            question: 用户问题

        Returns:
            ReActResult: 执行结果
        """
        result = ReActResult(
            question=question,
            steps=[]
        )

        messages = [
            {"role": "system", "content": self._build_system_prompt()},
            {"role": "user", "content": question}
        ]

        for iteration in range(1, self.max_iterations + 1):
            # 调用LLM
            response = await self.llm_client.chat(
                messages=messages,
                model="gpt-4o"
            )

            response_text = response.content

            # 检查是否有最终答案
            answer = self._extract_answer(response_text)
            if answer:
                result.final_answer = answer
                result.success = True

                result.steps.append(ReActStep(
                    step_number=len(result.steps) + 1,
                    thought_type=ThoughtType.ANSWER,
                    content=answer
                ))
                break

            # 提取思考和行动
            thought, tool_name, params = self._extract_thought_action(response_text)

            if thought:
                result.steps.append(ReActStep(
                    step_number=len(result.steps) + 1,
                    thought_type=ThoughtType.REASONING,
                    content=thought
                ))

            if tool_name:
                if tool_name not in self.tools:
                    # 工具不存在
                    result.steps.append(ReActStep(
                        step_number=len(result.steps) + 1,
                        thought_type=ThoughtType.OBSERVATION,
                        observation=f"错误: 工具 {tool_name} 不存在"
                    ))

                    messages.append({
                        "role": "assistant",
                        "content": f"错误: 工具 {tool_name} 不存在。请选择可用的工具。"
                    })
                    continue

                # 执行工具
                tool = self.tools[tool_name]
                observation = await tool.execute(**params)

                result.steps.append(ReActStep(
                    step_number=len(result.steps) + 1,
                    thought_type=ThoughtType.ACTION,
                    content=f"使用工具: {tool_name}",
                    tool_used=tool_name,
                    tool_input=params
                ))

                result.steps.append(ReActStep(
                    step_number=len(result.steps) + 1,
                    thought_type=ThoughtType.OBSERVATION,
                    observation=observation
                ))

                # 将观察结果添加到对话历史
                messages.append({
                    "role": "assistant",
                    "content": f"Thought: {thought}\nAction: {tool_name}({json.dumps(params, ensure_ascii=False)})\nObservation: {observation}"
                })

        if not result.success:
            result.steps.append(ReActStep(
                step_number=len(result.steps) + 1,
                thought_type=ThoughtType.ANSWER,
                content="未能找到答案，已达到最大迭代次数"
            ))

        return result

# 使用示例
async def example_react():
    """ReAct模式示例"""
    # 模拟LLM客户端
    class MockLLMClient:
        def __init__(self):
            self.responses = [
                "Thought 1: 需要计算两个数字的乘积\nAction 1: calculator({\"expression\": \"23 * 45\"})",
                "Thought 2: 观察到计算结果为 1035\nAnswer: 23乘以45等于1035"
            ]
            self.step = 0

        async def chat(self, messages, model):
            response = self.responses[self.step]
            self.step = min(self.step + 1, len(self.responses) - 1)

            from dataclasses import dataclass
            @dataclass
            class MockResponse:
                content: str

            return MockResponse(content=response)

    # 创建ReAct Agent
    agent = ReActAgent(
        llm_client=MockLLMClient(),
        tools=[CalculatorTool()],
        max_iterations=5
    )

    # 运行
    result = await agent.run("23乘以45等于多少？")

    # 输出结果
    print(result.to_markdown())
    print(f"\n总步骤数: {result.total_steps}")
    print(f"成功: {result.success}")

if __name__ == "__main__":
    import asyncio
    asyncio.run(example_react())
```

---

## 2. Plan-and-Execute模式

### 2.1 Plan-and-Execute原理

#### 方法论
Plan-and-Execute模式将任务分解为两个阶段：
- **计划阶段（Planning）**：分析任务，制定详细执行计划
- **执行阶段（Executing）**：按照计划逐步执行，每步执行后可调整

**优势**：
1. 减少不必要的工具调用
2. 提前发现潜在问题
3. 更好的可追溯性
4. 支持复杂任务分解

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import json
import re

class PlanStatus(Enum):
    """计划状态"""
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    SKIPPED = "skipped"

@dataclass
class PlanStep:
    """计划步骤"""
    step_id: int
    description: str
    tool: str
    parameters: Dict[str, Any] = field(default_factory=dict)
    depends_on: List[int] = field(default_factory=list)
    status: PlanStatus = PlanStatus.PENDING
    result: Optional[str] = None
    error: Optional[str] = None

    @property
    def is_ready(self) -> bool:
        """是否可以执行（依赖已完成）"""
        return all(dep_status == PlanStatus.COMPLETED
                   for dep_status in self.depends_on)

@dataclass
class ExecutionPlan:
    """执行计划"""
    steps: List[PlanStep]
    objective: str
    estimated_steps: int = field(init=False)

    def __post_init__(self):
        self.estimated_steps = len(self.steps)

    def get_next_step(self) -> Optional[PlanStep]:
        """获取下一个可执行的步骤"""
        for step in self.steps:
            if step.status == PlanStatus.PENDING and step.is_ready:
                return step
        return None

    def mark_step_result(
        self,
        step_id: int,
        status: PlanStatus,
        result: str = None,
        error: str = None
    ):
        """
        标记步骤结果

        Args:
            step_id: 步骤ID
            status: 新状态
            result: 执行结果
            error: 错误信息
        """
        for step in self.steps:
            if step.step_id == step_id:
                step.status = status
                step.result = result
                step.error = error
                break

    def get_statistics(self) -> Dict[str, int]:
        """获取统计信息"""
        status_counts = {s: 0 for s in PlanStatus}
        for step in self.steps:
            status_counts[step.status] += 1

        return status_counts

    def to_markdown(self) -> str:
        """转换为Markdown格式"""
        lines = [f"# 执行计划\n\n**目标**: {self.objective}\n\n## 步骤\n"]

        for step in self.steps:
            status_icon = {
                PlanStatus.PENDING: "⬜",
                PlanStatus.IN_PROGRESS: "⏳",
                PlanStatus.COMPLETED: "✅",
                PlanStatus.FAILED: "❌",
                PlanStatus.SKIPPED: "⏭"
            }.get(step.status, "❓")

            dep_str = f" (依赖: {', '.join(map(str, step.depends_on))})" if step.depends_on else ""

            lines.append(
                f"{status_icon} **步骤 {step.step_id}**: {step.description}{dep_str}"
            )

            if step.tool:
                lines.append(f"   工具: `{step.tool}`")
                lines.append(f"   参数: `{json.dumps(step.parameters, ensure_ascii=False)}`")

            if step.result:
                lines.append(f"   结果: `{step.result[:100]}...`")

            if step.error:
                lines.append(f"   错误: `{step.error}`")

            lines.append("")

        stats = self.get_statistics()
        lines.append(f"\n## 统计\n")
        lines.append(f"- 待执行: {stats[PlanStatus.PENDING]}")
        lines.append(f"- 进行中: {stats[PlanStatus.IN_PROGRESS]}")
        lines.append(f"- 已完成: {stats[PlanStatus.COMPLETED]}")
        lines.append(f"- 失败: {stats[PlanStatus.FAILED]}")
        lines.append(f"- 跳过: {stats[PlanStatus.SKIPPED]}")

        return "\n".join(lines)

class PlanAndExecuteAgent:
    """Plan-and-Execute Agent"""

    def __init__(
        self,
        llm_client: Any,
        tools: List[Tool] = None,
        auto_adjust: bool = True
    ):
        """
        Args:
            llm_client: LLM客户端
            tools: 可用工具列表
            auto_adjust: 是否自动调整计划
        """
        self.llm_client = llm_client
        self.tools = {tool.name: tool for tool in (tools or [])}
        self.auto_adjust = auto_adjust

    def _build_planning_prompt(self, task: str) -> str:
        """构建计划生成提示词"""
        tools_desc = "\n".join([
            f"- {name}: {tool.description}"
            for name, tool in self.tools.items()
        ])

        return f"""你是一个任务规划专家。请将以下任务分解为可执行的步骤。

## 可用工具
{tools_desc}

## 任务
{task}

## 规划要求
1. 分析任务，识别需要执行的操作
2. 将任务分解为逻辑步骤
3. 确定每个步骤使用的工具
4. 识别步骤之间的依赖关系
5. 估计需要的步骤数量

## 输出格式
使用JSON格式输出计划：
{{
    "objective": "任务目标",
    "steps": [
        {{
            "step_id": 1,
            "description": "步骤描述",
            "tool": "工具名称",
            "parameters": {{"param": "value"}},
            "depends_on": []
        }},
        {{
            "step_id": 2,
            "description": "步骤描述",
            "tool": "工具名称",
            "parameters": {{"param": "value"}},
            "depends_on": [1]
        }}
    ]
}}

注意：
- step_id必须唯一且从1开始
- depends_on列出此步骤依赖的前置步骤ID
- 没有依赖的步骤depends_on为空数组"""

    async def create_plan(self, task: str) -> Optional[ExecutionPlan]:
        """
        创建执行计划

        Args:
            task: 任务描述

        Returns:
            Optional[ExecutionPlan]: 执行计划
        """
        planning_prompt = self._build_planning_prompt(task)

        response = await self.llm_client.chat(
            messages=[
                {"role": "user", "content": planning_prompt}
            ],
            model="gpt-4o",
            temperature=0.3
        )

        # 提取JSON
        json_match = re.search(r'\{[\s\S]*\}', response.content, re.DOTALL)
        if not json_match:
            return None

        try:
            plan_data = json.loads(json_match.group())

            steps = []
            for step_data in plan_data.get("steps", []):
                steps.append(PlanStep(
                    step_id=step_data.get("step_id"),
                    description=step_data.get("description", ""),
                    tool=step_data.get("tool", ""),
                    parameters=step_data.get("parameters", {}),
                    depends_on=step_data.get("depends_on", [])
                ))

            return ExecutionPlan(
                steps=steps,
                objective=plan_data.get("objective", task)
            )

        except json.JSONDecodeError:
            return None

    async def execute_plan(self, plan: ExecutionPlan) -> Dict[str, Any]:
        """
        执行计划

        Args:
            plan: 执行计划

        Returns:
            Dict: 执行结果
        """
        results = {
            "plan": plan,
            "executed_steps": [],
            "failed_steps": [],
            "adjusted": False
        }

        while True:
            # 获取下一个可执行的步骤
            next_step = plan.get_next_step()
            if not next_step:
                break

            # 标记为进行中
            next_step.status = PlanStatus.IN_PROGRESS

            # 检查工具是否存在
            if next_step.tool and next_step.tool not in self.tools:
                next_step.status = PlanStatus.FAILED
                next_step.error = f"工具 {next_step.tool} 不存在"
                results["failed_steps"].append(next_step.step_id)
                continue

            # 执行步骤
            try:
                if next_step.tool:
                    tool = self.tools[next_step.tool]
                    result = await tool.execute(**next_step.parameters)

                    next_step.status = PlanStatus.COMPLETED
                    next_step.result = result
                    results["executed_steps"].append(next_step.step_id)

                else:
                    # 无工具步骤，标记为完成
                    next_step.status = PlanStatus.COMPLETED
                    results["executed_steps"].append(next_step.step_id)

            except Exception as e:
                next_step.status = PlanStatus.FAILED
                next_step.error = str(e)
                results["failed_steps"].append(next_step.step_id)

                # 如果启用自动调整，尝试调整计划
                if self.auto_adjust:
                    adjust_result = await self._adjust_plan(plan, next_step)
                    if adjust_result:
                        results["adjusted"] = True

        return results

    async def _adjust_plan(
        self,
        plan: ExecutionPlan,
        failed_step: PlanStep
    ) -> bool:
        """
        调整计划

        Args:
            plan: 执行计划
            failed_step: 失败的步骤

        Returns:
            bool: 是否成功调整
        """
        # 构建调整提示词
        adjust_prompt = f"""计划执行过程中遇到错误，请调整计划。

## 当前计划状态
{plan.to_markdown()}

## 失败步骤
步骤ID: {failed_step.step_id}
错误: {failed_step.error}

## 调整要求
1. 分析失败原因
2. 修改或跳过失败步骤
3. 确保调整后的计划仍能达到目标
4. 保持已完成步骤不变

## 输出格式
使用相同的JSON格式返回调整后的计划步骤（仅包含需要调整的部分）。"""

        try:
            response = await self.llm_client.chat(
                messages=[{"role": "user", "content": adjust_prompt}],
                model="gpt-4o",
                temperature=0.3
            )

            # 解析调整后的步骤
            json_match = re.search(r'\{[\s\S]*\}', response.content, re.DOTALL)
            if not json_match:
                return False

            adjusted_data = json.loads(json_match.group())
            adjusted_steps = adjusted_data.get("steps", [])

            # 更新计划
            for step_data in adjusted_steps:
                for existing_step in plan.steps:
                    if existing_step.step_id == step_data.get("step_id"):
                        existing_step.description = step_data.get("description", existing_step.description)
                        existing_step.tool = step_data.get("tool", existing_step.tool)
                        existing_step.parameters = step_data.get("parameters", existing_step.parameters)
                        existing_step.status = PlanStatus.PENDING
                        existing_step.error = None
                        break

            return True

        except Exception:
            return False

    async def run(self, task: str) -> Dict[str, Any]:
        """
        运行Plan-and-Execute

        Args:
            task: 任务描述

        Returns:
            Dict: 完整结果
        """
        # 创建计划
        plan = await self.create_plan(task)
        if not plan:
            return {
                "success": False,
                "error": "未能创建执行计划"
            }

        # 执行计划
        execution_result = await self.execute_plan(plan)

        # 构建最终结果
        final_result = {
            "success": len(execution_result["failed_steps"]) == 0,
            "plan": plan,
            "execution": execution_result,
            "total_steps": plan.estimated_steps,
            "completed_steps": len(execution_result["executed_steps"]),
            "failed_steps": len(execution_result["failed_steps"])
        }

        return final_result

# 使用示例
async def example_plan_execute():
    """Plan-and-Execute示例"""
    # 创建Agent
    agent = PlanAndExecuteAgent(
        llm_client=MockLLMClient(),
        tools=[CalculatorTool(), SearchTool()],
        auto_adjust=True
    )

    # 运行任务
    task = "搜索Python语言的最新版本，然后计算2024年与发布年份的差值"
    result = await agent.run(task)

    # 输出结果
    print(f"任务: {task}\n")
    print(f"成功: {result['success']}\n")
    print(f"计划步骤数: {result['total_steps']}")
    print(f"完成步骤: {result['completed_steps']}")
    print(f"失败步骤: {result['failed_steps']}")
    print(f"计划调整: {'是' if result['execution']['adjusted'] else '否'}\n")

    print(result['plan'].to_markdown())

if __name__ == "__main__":
    import asyncio
    asyncio.run(example_plan_execute())
```

---

## 3. Reflexion模式（自我反思）

### 3.1 Reflexion原理

#### 方法论
Reflexion模式通过自我反思改进Agent决策：
- **执行（Act）**：执行任务或工具调用
- **观察（Observe）**：获取执行结果
- **反思（Reflect）**：分析结果，识别问题
- **修正（Refine）**：基于反思改进策略
- **迭代（Iterate）**：重复直到满足质量标准

**核心组件**：
1. 自我评估机制
2. 错误检测
3. 改进建议生成
4. 迭代停止条件

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import json

class ReflectionType(Enum):
    """反思类型"""
    ERROR_ANALYSIS = "error_analysis"       # 错误分析
    QUALITY_ASSESSMENT = "quality"         # 质量评估
    IMPROVEMENT_SUGGESTION = "improvement"  # 改进建议

@dataclass
class Reflection:
    """反思结果"""
    reflection_type: ReflectionType
    content: str
    score: float = 0.0  # 质量评分（0-1）
    suggestions: List[str] = field(default_factory=list)
    iteration: int = 1

@dataclass
class ReflexionResult:
    """Reflexion结果"""
    task: str
    iterations: List[Dict[str, Any]] = field(default_factory=list)
    final_output: Optional[str] = None
    success: bool = False
    total_iterations: int = field(init=False)
    best_iteration: int = 0

    def __post_init__(self):
        self.total_iterations = len(self.iterations)
        if self.iterations:
            best = max(self.iterations, key=lambda x: x.get("score", 0))
            self.best_iteration = self.iterations.index(best) + 1
            self.final_output = best.get("output")
            self.success = best.get("score", 0) >= 0.8

class ReflexionAgent:
    """Reflexion Agent"""

    def __init__(
        self,
        llm_client: Any,
        max_iterations: int = 3,
        quality_threshold: float = 0.8
    ):
        """
        Args:
            llm_client: LLM客户端
            max_iterations: 最大迭代次数
            quality_threshold: 质量阈值
        """
        self.llm_client = llm_client
        self.max_iterations = max_iterations
        self.quality_threshold = quality_threshold

    def _build_reflection_prompt(
        self,
        task: str,
        output: str,
        iteration: int,
        previous_reflections: List[Reflection] = None
    ) -> str:
        """构建反思提示词"""
        previous_str = ""
        if previous_reflections:
            previous_str = "\n".join([
                f"- {r.content}" for r in previous_reflections
            ])

        return f"""你是一个自我反思的AI助手。请分析之前的输出并提供改进建议。

## 任务
{task}

## 当前输出（迭代 {iteration}）
{output}

## 之前的反思（如果有）
{previous_str}

## 反思要求
1. 评估输出质量（准确性、完整性、相关性）
2. 识别任何错误、遗漏或问题
3. 提供具体的改进建议
4. 给出质量评分（0-1，1为完美）

## 输出格式
{{
    "reflection_type": "quality_assessment",
    "content": "详细的反思内容",
    "score": 0.85,
    "suggestions": ["建议1", "建议2"]
}}

如果发现错误，使用"error_analysis"类型并描述错误。"""

    async def reflect(
        self,
        task: str,
        output: str,
        iteration: int,
        previous_reflections: List[Reflection] = None
    ) -> Reflection:
        """
        执行反思

        Args:
            task: 任务描述
            output: 当前输出
            iteration: 当前迭代
            previous_reflections: 之前的反思列表

        Returns:
            Reflection: 反思结果
        """
        reflection_prompt = self._build_reflection_prompt(
            task, output, iteration, previous_reflections
        )

        response = await self.llm_client.chat(
            messages=[{"role": "user", "content": reflection_prompt}],
            model="gpt-4o",
            temperature=0.3
        )

        # 解析反思结果
        try:
            json_match = re.search(r'\{[\s\S]*\}', response.content, re.DOTALL)
            if json_match:
                ref_data = json.loads(json_match.group())

                suggestions = ref_data.get("suggestions", [])

                return Reflection(
                    reflection_type=ReflectionType.QUALITY_ASSESSMENT,
                    content=ref_data.get("content", ""),
                    score=ref_data.get("score", 0.0),
                    suggestions=suggestions,
                    iteration=iteration
                )
        except Exception as e:
            # 如果解析失败，返回基本反思
            return Reflection(
                reflection_type=ReflectionType.QUALITY_ASSESSMENT,
                content=f"解析错误: {str(e)}",
                score=0.0,
                iteration=iteration
            )

    def _build_improvement_prompt(
        self,
        task: str,
        previous_output: str,
        reflection: Reflection
    ) -> str:
        """构建改进提示词"""
        suggestions_str = "\n".join([
            f"- {s}" for s in reflection.suggestions
        ])

        return f"""基于之前的反思和改进建议，请改进输出。

## 任务
{task}

## 之前的输出
{previous_output}

## 反思
{reflection.content}

## 改进建议
{suggestions_str}

## 改进要求
1. 根据建议修正之前的问题
2. 提升整体质量和准确性
3. 确保完整性和相关性

请提供改进后的输出："""

    async def improve(
        self,
        task: str,
        previous_output: str,
        reflection: Reflection
    ) -> str:
        """
        改进输出

        Args:
            task: 任务描述
            previous_output: 之前的输出
            reflection: 反思结果

        Returns:
            str: 改进后的输出
        """
        improvement_prompt = self._build_improvement_prompt(
            task, previous_output, reflection
        )

        response = await self.llm_client.chat(
            messages=[{"role": "user", "content": improvement_prompt}],
            model="gpt-4o",
            temperature=0.7
        )

        return response.content

    async def run(self, task: str) -> ReflexionResult:
        """
        运行Reflexion循环

        Args:
            task: 任务描述

        Returns:
            ReflexionResult: 最终结果
        """
        result = ReflexionResult(task=task)

        current_output = ""
        reflections = []

        for iteration in range(1, self.max_iterations + 1):
            # 首次迭代，生成初始输出
            if iteration == 1:
                generation_prompt = f"{task}\n\n请完成此任务。"
                response = await self.llm_client.chat(
                    messages=[{"role": "user", "content": generation_prompt}],
                    model="gpt-4o"
                )
                current_output = response.content

            # 反思
            reflection = await self.reflect(
                task, current_output, iteration, reflections
            )

            # 记录迭代结果
            iteration_data = {
                "iteration": iteration,
                "output": current_output,
                "reflection": reflection.content,
                "score": reflection.score,
                "suggestions": reflection.suggestions
            }
            result.iterations.append(iteration_data)
            reflections.append(reflection)

            # 检查是否达到质量阈值
            if reflection.score >= self.quality_threshold:
                break

            # 如果不是最后一次迭代，改进输出
            if iteration < self.max_iterations:
                current_output = await self.improve(
                    task, current_output, reflection
                )

        # 确定最终输出
        if result.iterations:
            best = max(result.iterations, key=lambda x: x.get("score", 0))
            result.final_output = best.get("output")
            result.success = best.get("score", 0) >= self.quality_threshold
            result.best_iteration = result.iterations.index(best) + 1

        return result

    def to_markdown(self, result: ReflexionResult) -> str:
        """转换为Markdown格式"""
        lines = [f"# Reflexion结果\n\n## 任务\n{result.task}\n"]

        for i, iteration in enumerate(result.iterations, 1):
            lines.append(f"\n## 迭代 {i}")
            lines.append(f"### 输出\n{iteration['output'][:500]}...")
            lines.append(f"\n### 反思\n{iteration['reflection']}")
            lines.append(f"\n### 质量评分\n{iteration['score']:.2f}")

            if iteration['suggestions']:
                lines.append(f"\n### 改进建议")
                for suggestion in iteration['suggestions']:
                    lines.append(f"- {suggestion}")

        lines.append(f"\n## 最终结果")
        lines.append(f"- 最佳迭代: 第{result.best_iteration}次")
        lines.append(f"- 总迭代次数: {result.total_iterations}")
        lines.append(f"- 成功: {'是' if result.success else '否'}")
        lines.append(f"\n### 最终输出\n{result.final_output}")

        return "\n".join(lines)

# 使用示例
async def example_reflexion():
    """Reflexion示例"""
    agent = ReflexionAgent(
        llm_client=MockLLMClient(),
        max_iterations=3,
        quality_threshold=0.8
    )

    task = "解释什么是量子纠缠，并说明其在量子计算中的应用"
    result = await agent.run(task)

    # 输出结果
    print(agent.to_markdown(result))

if __name__ == "__main__":
    import asyncio
    asyncio.run(example_reflexion())
```

---

## 4. Multi-Agent编排

### 4.1 Agent协作架构

#### 方法论
Multi-Agent系统通过多个专门Agent协作解决复杂问题：
- **角色分工**：每个Agent负责特定领域
- **消息传递**：Agent之间通过消息总线通信
- **任务路由**：将任务分配给最适合的Agent
- **冲突解决**：处理Agent之间的分歧

**架构模式**：
1. **层次式**：主Agent协调子Agent
2. **平铺式**：所有Agent平等协作
3. **流水线式**：Agent依次处理任务

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import asyncio
from datetime import datetime
import uuid

class AgentRole(Enum):
    """Agent角色"""
    COORDINATOR = "coordinator"    # 协调者
    RESEARCHER = "researcher"        # 研究者
    ANALYZER = "analyzer"          # 分析师
    WRITER = "writer"               # 写作者
    REVIEWER = "reviewer"           # 审核者

@dataclass
class AgentMessage:
    """Agent消息"""
    id: str = field(default_factory=lambda: str(uuid.uuid4()))
    from_agent: str
    to_agent: str
    content: str
    message_type: str = "task"
    timestamp: datetime = field(default_factory=datetime.now)
    metadata: Dict[str, Any] = field(default_factory=dict)

@dataclass
class AgentCapability:
    """Agent能力"""
    domain: str  # 领域
    skills: List[str]  # 技能列表
    tools: List[str]  # 可用工具

class BaseAgent:
    """Agent基类"""

    def __init__(
        self,
        name: str,
        role: AgentRole,
        capability: AgentCapability
    ):
        """
        Args:
            name: Agent名称
            role: Agent角色
            capability: Agent能力
        """
        self.name = name
        self.role = role
        self.capability = capability
        self.message_queue: asyncio.Queue = asyncio.Queue()
        self.active = True

    async def start(self):
        """启动Agent"""
        asyncio.create_task(self._process_messages())

    async def _process_messages(self):
        """处理消息"""
        while self.active:
            try:
                message = await self.message_queue.get()

                if message.to_agent == self.name:
                    await self.handle_message(message)

            except asyncio.CancelledError:
                break

    async def handle_message(self, message: AgentMessage):
        """处理消息（子类实现）"""
        pass

    async def send_message(self, message: AgentMessage, bus: 'MessageBus'):
        """发送消息到总线"""
        await bus.send(message)

    def stop(self):
        """停止Agent"""
        self.active = False

class ResearcherAgent(BaseAgent):
    """研究Agent"""

    async def handle_message(self, message: AgentMessage):
        """处理研究任务"""
        if message.message_type == "task":
            task = message.content

            # 模拟研究过程
            await asyncio.sleep(0.5)

            # 返回研究结果
            response = AgentMessage(
                from_agent=self.name,
                to_agent=message.from_agent,
                content=f"研究完成：{task}的相关信息...",
                message_type="result",
                metadata={"task_id": message.metadata.get("task_id")}
            )

            # 发送回消息总线
            return response

class AnalyzerAgent(BaseAgent):
    """分析Agent"""

    async def handle_message(self, message: AgentMessage):
        """处理分析任务"""
        if message.message_type == "data":
            data = message.content

            await asyncio.sleep(0.3)

            # 分析数据
            analysis = f"数据分析：从{data}中提取了关键点..."

            response = AgentMessage(
                from_agent=self.name,
                to_agent=message.from_agent,
                content=analysis,
                message_type="result",
                metadata={"analysis_id": str(uuid.uuid4())}
            )

            return response

class WriterAgent(BaseAgent):
    """写作Agent"""

    async def handle_message(self, message: AgentMessage):
        """处理写作任务"""
        if message.message_type == "result":
            info = message.content

            await asyncio.sleep(0.4)

            # 生成报告
            report = f"""# 分析报告

基于研究信息和分析结果，以下是完整报告：

{info}

## 结论

综合以上分析，得出结论..."""

            response = AgentMessage(
                from_agent=self.name,
                to_agent="coordinator",
                content=report,
                message_type="final",
                metadata={"report_id": str(uuid.uuid4())}
            )

            return response

class MessageBus:
    """消息总线"""

    def __init__(self):
        """初始化消息总线"""
        self.agents: Dict[str, BaseAgent] = {}
        self.subscriptions: Dict[str, List[str]] = {}
        self.message_history: List[AgentMessage] = []

    def register_agent(self, agent: BaseAgent):
        """
        注册Agent

        Args:
            agent: Agent实例
        """
        self.agents[agent.name] = agent

    def subscribe(self, agent_name: str, message_types: List[str]):
        """
        订阅消息类型

        Args:
            agent_name: Agent名称
            message_types: 消息类型列表
        """
        if agent_name not in self.subscriptions:
            self.subscriptions[agent_name] = []
        self.subscriptions[agent_name].extend(message_types)

    async def send(self, message: AgentMessage):
        """
        发送消息

        Args:
            message: 消息对象
        """
        self.message_history.append(message)

        # 找到目标Agent
        target_agent = self.agents.get(message.to_agent)
        if target_agent:
            await target_agent.message_queue.put(message)

    async def broadcast(
        self,
        from_agent: str,
        message_type: str,
        content: str,
        metadata: Dict[str, Any] = None
    ):
        """
        广播消息

        Args:
            from_agent: 发送者
            message_type: 消息类型
            content: 消息内容
            metadata: 元数据
        """
        for agent_name, agent in self.agents.items():
            if agent_name != from_agent:
                message = AgentMessage(
                    from_agent=from_agent,
                    to_agent=agent_name,
                    content=content,
                    message_type=message_type,
                    metadata=metadata or {}
                )
                await agent.message_queue.put(message)

class CoordinatorAgent(BaseAgent):
    """协调Agent"""

    def __init__(self, message_bus: MessageBus):
        """
        Args:
            message_bus: 消息总线
        """
        super().__init__(
            name="coordinator",
            role=AgentRole.COORDINATOR,
            capability=AgentCapability(
                domain="coordination",
                skills=["task_distribution", "aggregation", "conflict_resolution"],
                tools=[]
            )
        )
        self.bus = message_bus
        self.active_tasks: Dict[str, Dict] = {}

    async def handle_message(self, message: AgentMessage):
        """处理消息"""
        if message.message_type == "final":
            # 收集最终结果
            task_id = message.metadata.get("report_id")
            self.active_tasks[task_id] = {
                "status": "completed",
                "result": message.content,
                "completed_at": datetime.now()
            }

    async def coordinate_task(self, task: str) -> Dict[str, Any]:
        """
        协调任务执行

        Args:
            task: 任务描述

        Returns:
            Dict: 协调结果
        """
        task_id = str(uuid.uuid4())
        self.active_tasks[task_id] = {
            "task": task,
            "status": "in_progress",
            "started_at": datetime.now(),
            "steps": []
        }

        # 步骤1：指派给研究Agent
        research_msg = AgentMessage(
            from_agent=self.name,
            to_agent="researcher",
            content=task,
            message_type="task",
            metadata={"task_id": task_id}
        )
        await self.bus.send(research_msg)

        self.active_tasks[task_id]["steps"].append({
            "step": 1,
            "action": "assign_research",
            "agent": "researcher",
            "at": datetime.now()
        })

        # 等待研究结果（模拟）
        await asyncio.sleep(1.0)

        # 步骤2：指派给分析Agent
        analysis_msg = AgentMessage(
            from_agent=self.name,
            to_agent="analyzer",
            content="请分析研究结果",
            message_type="data",
            metadata={"task_id": task_id}
        )
        await self.bus.send(analysis_msg)

        self.active_tasks[task_id]["steps"].append({
            "step": 2,
            "action": "assign_analysis",
            "agent": "analyzer",
            "at": datetime.now()
        })

        # 等待分析完成（模拟）
        await asyncio.sleep(1.0)

        # 步骤3：指派给写作Agent
        write_msg = AgentMessage(
            from_agent=self.name,
            to_agent="writer",
            content="请生成最终报告",
            message_type="result",
            metadata={"task_id": task_id}
        )
        await self.bus.send(write_msg)

        self.active_tasks[task_id]["steps"].append({
            "step": 3,
            "action": "assign_writing",
            "agent": "writer",
            "at": datetime.now()
        })

        # 等待最终结果
        for _ in range(50):
            if task_id in self.active_tasks and self.active_tasks[task_id]["status"] == "completed":
                break
            await asyncio.sleep(0.1)

        return self.active_tasks.get(task_id, {})

async def setup_multi_agent_system():
    """设置多Agent系统"""
    # 创建消息总线
    bus = MessageBus()

    # 创建各个Agent
    coordinator = CoordinatorAgent(bus)
    researcher = ResearcherAgent(
        name="researcher",
        role=AgentRole.RESEARCHER,
        capability=AgentCapability(
            domain="research",
            skills=["search", "information_gathering"],
            tools=["search_api", "database_query"]
        )
    )
    analyzer = AnalyzerAgent(
        name="analyzer",
        role=AgentRole.ANALYZER,
        capability=AgentCapability(
            domain="analysis",
            skills=["data_analysis", "pattern_recognition"],
            tools=["statistics", "visualization"]
        )
    )
    writer = WriterAgent(
        name="writer",
        role=AgentRole.WRITER,
        capability=AgentCapability(
            domain="writing",
            skills=["report_generation", "summarization"],
            tools=["template_engine"]
        )
    )

    # 注册所有Agent
    for agent in [coordinator, researcher, analyzer, writer]:
        bus.register_agent(agent)

    # 启动所有Agent
    for agent in bus.agents.values():
        await agent.start()

    return bus, coordinator

async def example_multi_agent():
    """多Agent协作示例"""
    bus, coordinator = await setup_multi_agent_system()

    # 提交任务
    task = "研究人工智能在医疗领域的应用，分析关键技术和挑战，生成综合报告"
    print(f"提交任务: {task}\n")

    result = await coordinator.coordinate_task(task)

    # 输出结果
    print(f"任务状态: {result.get('status', 'unknown')}")
    print(f"开始时间: {result.get('started_at')}")
    print(f"完成时间: {result.get('completed_at')}")

    steps = result.get("steps", [])
    print(f"\n执行步骤:")
    for step in steps:
        print(f"  步骤{step['step']}: {step['action']} -> {step['agent']}")

    if "result" in result:
        print(f"\n最终报告:\n{result['result'][:500]}...")

    # 停止所有Agent
    for agent in bus.agents.values():
        agent.stop()

if __name__ == "__main__":
    asyncio.run(example_multi_agent())
```

---

## 5. 人机协作流程

### 5.1 Human-in-the-Loop架构

#### 方法论
Human-in-the-Loop（HITL）将人类决策融入AI流程：
- **AI执行**：AI执行常规任务
- **人类审核**：关键决策由人类确认
- **反馈学习**：人类反馈用于改进AI
- **渐进自动化**：随着信任建立，减少人工干预

**适用场景**：
1. 高风险决策（医疗、金融）
2. 需要创意和判断的任务
3. 新领域或低置信度场景
4. 合规和安全要求高的任务

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import asyncio
from datetime import datetime

class HumanInterventionLevel(Enum):
    """人工干预级别"""
    NONE = "none"              # 无需干预
    SUGGESTION = "suggestion"    # 建议（可选采纳）
    REQUIRED = "required"         # 必需干预
    CRITICAL = "critical"         # 关键干预

@dataclass
class InterventionRequest:
    """干预请求"""
    id: str
    agent_name: str
    level: HumanInterventionLevel
    reason: str
    question: str
    options: List[str] = field(default_factory=list)
    context: Dict[str, Any] = field(default_factory=dict)
    created_at: datetime = field(default_factory=datetime.now)
    timeout_seconds: float = 300.0  # 默认5分钟

@dataclass
class InterventionResponse:
    """干预响应"""
    request_id: str
    response_type: str  # approve/reject/modify
    content: str
    responder: str
    responded_at: datetime = field(default_factory=datetime.now)

@dataclass
class HITLResult:
    """HITL执行结果"""
    task: str
    interventions: List[InterventionRequest] = field(default_factory=list)
    responses: List[InterventionResponse] = field(default_factory=list)
    final_output: Optional[str] = None
    success: bool = False
    total_interventions: int = field(init=False)

    def __post_init__(self):
        self.total_interventions = len(self.interventions)

class HumanInterface:
    """人类交互接口"""

    def __init__(self):
        """初始化接口"""
        self.pending_requests: Dict[str, InterventionRequest] = {}
        self.responses: Dict[str, InterventionResponse] = {}

    async def request_intervention(
        self,
        request: InterventionRequest
    ) -> InterventionResponse:
        """
        请求人工干预

        Args:
            request: 干预请求

        Returns:
            InterventionResponse: 人类响应
        """
        # 模拟等待人类响应
        print(f"\n=== 人工干预请求 ===")
        print(f"Agent: {request.agent_name}")
        print(f"级别: {request.level.value}")
        print(f"原因: {request.reason}")
        print(f"\n问题: {request.question}")

        if request.options:
            print(f"\n选项:")
            for i, opt in enumerate(request.options, 1):
                print(f"  {i}. {opt}")

        # 等待响应（在实际应用中，这里会是UI输入或API调用）
        await asyncio.sleep(2.0)  # 模拟人类响应时间

        # 模拟人类响应
        response = InterventionResponse(
            request_id=request.id,
            response_type="approve",
            content="同意",
            responder="human_user"
        )

        self.responses[request.id] = response
        return response

class HITLAgent:
    """Human-in-the-Loop Agent"""

    def __init__(
        self,
        llm_client: Any,
        human_interface: HumanInterface = None
    ):
        """
        Args:
            llm_client: LLM客户端
            human_interface: 人类接口
        """
        self.llm_client = llm_client
        self.human = human_interface or HumanInterface()

    def _should_intervene(
        self,
        task: str,
        confidence: float,
        risk_level: str
    ) -> Tuple[bool, HumanInterventionLevel]:
        """
        判断是否需要人工干预

        Args:
            task: 任务描述
            confidence: AI置信度
            risk_level: 风险级别

        Returns:
            Tuple: (是否干预, 干预级别)
        """
        # 高风险任务必须干预
        if risk_level == "high":
            return True, HumanInterventionLevel.CRITICAL

        # 低置信度需要建议
        if confidence < 0.7:
            return True, HumanInterventionLevel.SUGGESTION

        # 中等风险需要审核
        if risk_level == "medium" and confidence < 0.9:
            return True, HumanInterventionLevel.REQUIRED

        return False, HumanInterventionLevel.NONE

    async def execute_with_human oversight(
        self,
        task: str,
        max_interventions: int = 5
    ) -> HITLResult:
        """
        带人工监督的执行

        Args:
            task: 任务描述
            max_interventions: 最大干预次数

        Returns:
            HITLResult: 执行结果
        """
        result = HITLResult(task=task)
        current_output = ""

        for iteration in range(max_interventions):
            # 调用LLM生成
            response = await self.llm_client.chat(
                messages=[
                    {"role": "user", "content": task}
                ],
                model="gpt-4o",
                temperature=0.7
            )

            current_output = response.content

            # 分析置信度和风险
            analysis = await self._analyze_output(task, current_output)
            confidence = analysis.get("confidence", 1.0)
            risk_level = analysis.get("risk_level", "low")

            # 判断是否需要干预
            should_intervene, level = self._should_intervene(
                task, confidence, risk_level
            )

            if not should_intervene:
                result.final_output = current_output
                result.success = True
                break

            # 创建干预请求
            intervention_request = InterventionRequest(
                id=f"intervention_{iteration}",
                agent_name="hitl_agent",
                level=level,
                reason=f"置信度{confidence:.2f}, 风险{risk_level}",
                question=f"AI的输出是否合适？",
                options=["批准", "修改", "拒绝"],
                context={
                    "iteration": iteration,
                    "output": current_output
                }
            )

            result.interventions.append(intervention_request)

            # 请求人类响应
            human_response = await self.human.request_intervention(intervention_request)
            result.responses.append(human_response)

            # 处理人类响应
            if human_response.response_type == "reject":
                result.success = False
                break
            elif human_response.response_type == "modify":
                # 人类修改了输出，使用修改后的版本
                current_output = human_response.content
            elif human_response.response_type == "approve":
                # 批准，继续使用当前输出
                result.final_output = current_output
                result.success = True
                break

        return result

    async def _analyze_output(
        self,
        task: str,
        output: str
    ) -> Dict[str, Any]:
        """
        分析输出

        Args:
            task: 任务
            output: 输出

        Returns:
            Dict: 分析结果
        """
        # 简化实现：基于长度和关键词判断
        analysis = {
            "confidence": 0.9,
            "risk_level": "low"
        }

        # 检测关键词判断风险
        high_risk_keywords = ["删除", "移除", "金钱", "支付", "批准"]
        medium_risk_keywords = ["修改", "更改", "配置"]

        if any(kw in task.lower() for kw in high_risk_keywords):
            analysis["risk_level"] = "high"
            analysis["confidence"] = 0.5
        elif any(kw in task.lower() for kw in medium_risk_keywords):
            analysis["risk_level"] = "medium"
            analysis["confidence"] = 0.7

        return analysis

async def example_hitl():
    """Human-in-the-Loop示例"""
    agent = HITLAgent(
        llm_client=MockLLMClient(),
        human_interface=HumanInterface()
    )

    # 示例任务
    task = "分析用户投诉并决定是否批准退款请求"
    print(f"任务: {task}\n")

    result = await agent.execute_with_human_oversight(task, max_interventions=3)

    # 输出结果
    print(f"\n=== 执行结果 ===")
    print(f"成功: {result.success}")
    print(f"总干预次数: {result.total_interventions}")

    if result.interventions:
        print(f"\n干预记录:")
        for i, intervention in enumerate(result.interventions, 1):
            print(f"  {i}. {intervention.level.value} - {intervention.reason}")

    if result.final_output:
        print(f"\n最终输出:\n{result.final_output}")

if __name__ == "__main__":
    asyncio.run(example_hitl())
```

---

## 6. 自我纠错机制

### 6.1 错误检测与恢复

#### 方法论
自我纠错机制让Agent能够：
- **检测错误**：识别输出中的错误和问题
- **分析原因**：理解错误产生的根本原因
- **制定策略**：制定纠正措施
- **执行修复**：应用修复方案
- **验证结果**：确认错误已解决

**关键能力**：
1. 输出验证
2. 错误分类
3. 自动修复
4. 学习机制

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable, Tuple
from dataclasses import dataclass, field
from enum import Enum
import re
import json

class ErrorType(Enum):
    """错误类型"""
    SYNTAX = "syntax"           # 语法错误
    LOGIC = "logic"             # 逻辑错误
    INCONSISTENCY = "inconsistency" # 不一致
    INCOMPLETE = "incomplete"       # 不完整
    FACTUAL = "factual"          # 事实错误
    SECURITY = "security"          # 安全问题

@dataclass
class ErrorDetection:
    """错误检测结果"""
    error_type: ErrorType
    description: str
    location: str = ""            # 错误位置
    severity: str = "medium"     # 严重程度
    confidence: float = 0.0        # 检测置信度
    suggested_fix: Optional[str] = None

@dataclass
class ErrorCorrection:
    """错误纠正"""
    original_output: str
    detected_errors: List[ErrorDetection]
    corrected_output: str
    correction_strategy: str
    success: bool = False
    attempts: int = field(init=False)

    def __post_init__(self):
        self.attempts = len([e for e in self.detected_errors if e.suggested_fix])

class SelfCorrectingAgent:
    """自我纠错Agent"""

    def __init__(
        self,
        llm_client: Any,
        max_correction_attempts: int = 3
    ):
        """
        Args:
            llm_client: LLM客户端
            max_correction_attempts: 最大纠正尝试次数
        """
        self.llm_client = llm_client
        self.max_attempts = max_correction_attempts

    async def _detect_errors(
        self,
        task: str,
        output: str
    ) -> List[ErrorDetection]:
        """
        检测输出中的错误

        Args:
            task: 任务描述
            output: 输出内容

        Returns:
            List[ErrorDetection]: 检测到的错误列表
        """
        errors = []

        # 1. 语法检查（代码相关）
        if any(keyword in task.lower() for keyword in ["代码", "程序", "函数"]):
            syntax_errors = self._check_syntax(output)
            errors.extend(syntax_errors)

        # 2. 逻辑一致性检查
        logic_errors = self._check_logic_consistency(task, output)
        errors.extend(logic_errors)

        # 3. 完整性检查
        incomplete_errors = self._check_completeness(task, output)
        errors.extend(incomplete_errors)

        # 4. 事实性检查（使用LLM）
        factual_errors = await self._check_factual(task, output)
        errors.extend(factual_errors)

        return errors

    def _check_syntax(self, output: str) -> List[ErrorDetection]:
        """检查语法错误"""
        errors = []

        # 检查未闭合的括号
        if output.count("(") != output.count(")"):
            errors.append(ErrorDetection(
                error_type=ErrorType.SYNTAX,
                description="括号不匹配",
                severity="high",
                confidence=1.0,
                suggested_fix="检查并修复括号"
            ))

        # 检查未闭合的引号
        if output.count('"') % 2 != 0:
            errors.append(ErrorDetection(
                error_type=ErrorType.SYNTAX,
                description="引号不匹配",
                severity="high",
                confidence=1.0,
                suggested_fix="确保所有引号成对"
            ))

        return errors

    def _check_logic_consistency(
        self,
        task: str,
        output: str
    ) -> List[ErrorDetection]:
        """检查逻辑一致性"""
        errors = []

        # 检查数值一致性
        task_numbers = re.findall(r'\d+', task)
        output_numbers = re.findall(r'\d+', output)

        # 如果任务中有数字，输出中应该包含
        if task_numbers and not output_numbers:
            errors.append(ErrorDetection(
                error_type=ErrorType.INCONSISTENCY,
                description="输出中缺少任务要求中的数字",
                severity="medium",
                confidence=0.8,
                suggested_fix="检查并包含所有要求的数字"
            ))

        return errors

    def _check_completeness(
        self,
        task: str,
        output: str
    ) -> List[ErrorDetection]:
        """检查完整性"""
        errors = []

        # 检查输出长度
        if len(output) < 50:
            errors.append(ErrorDetection(
                error_type=ErrorType.INCOMPLETE,
                description="输出过于简短",
                severity="low",
                confidence=0.6,
                suggested_fix="提供更详细的答案"
            ))

        return errors

    async def _check_factual(
        self,
        task: str,
        output: str
    ) -> List[ErrorDetection]:
        """检查事实性（使用LLM）"""
        check_prompt = f"""请检查以下输出是否存在事实错误。

任务: {task}
输出: {output}

检查要点：
1. 是否有事实错误
2. 是否有逻辑矛盾
3. 是否有虚假信息

输出JSON格式：
{{
    "has_error": true/false,
    "error_type": "error类型",
    "description": "错误描述"
}}"""

        response = await self.llm_client.chat(
            messages=[{"role": "user", "content": check_prompt}],
            model="gpt-4o",
            temperature=0.1
        )

        errors = []
        try:
            json_match = re.search(r'\{[\s\S]*\}', response.content, re.DOTALL)
            if json_match:
                result = json.loads(json_match.group())
                if result.get("has_error"):
                    errors.append(ErrorDetection(
                        error_type=ErrorType.FACTUAL,
                        description=result.get("description", "事实错误"),
                        severity="high",
                        confidence=0.85,
                        suggested_fix="纠正事实错误"
                    ))
        except Exception:
            pass

        return errors

    async def _correct_errors(
        self,
        task: str,
        output: str,
        errors: List[ErrorDetection]
    ) -> str:
        """
        纠正错误

        Args:
            task: 任务描述
            output: 原始输出
            errors: 错误列表

        Returns:
            str: 纠正后的输出
        """
        if not errors:
            return output

        # 构建纠正提示词
        error_desc = "\n".join([
            f"- {e.error_type.value}: {e.description}"
            for e in errors
        ])

        correction_prompt = f"""输出中存在以下错误，请纠正：

任务: {task}
原始输出: {output}

检测到的错误:
{error_desc}

请提供纠正后的输出："""

        response = await self.llm_client.chat(
            messages=[{"role": "user", "content": correction_prompt}],
            model="gpt-4o",
            temperature=0.3
        )

        return response.content

    async def run_with_self_correction(
        self,
        task: str
    ) -> ErrorCorrection:
        """
        带自我纠错的执行

        Args:
            task: 任务描述

        Returns:
            ErrorCorrection: 纠正结果
        """
        current_output = ""
        all_errors = []

        for attempt in range(self.max_attempts):
            # 首次尝试，生成输出
            if attempt == 0:
                response = await self.llm_client.chat(
                    messages=[{"role": "user", "content": task}],
                    model="gpt-4o"
                )
                current_output = response.content

            # 检测错误
            errors = await self._detect_errors(task, current_output)
            all_errors.extend(errors)

            # 如果没有错误，成功
            if not errors:
                return ErrorCorrection(
                    original_output=current_output,
                    detected_errors=[],
                    corrected_output=current_output,
                    correction_strategy="none_needed",
                    success=True
                )

            # 纠正错误
            current_output = await self._correct_errors(task, current_output, errors)

        # 达到最大尝试次数
        return ErrorCorrection(
            original_output=current_output,
            detected_errors=all_errors,
            corrected_output=current_output,
            correction_strategy="max_attempts_reached",
            success=len([e for e in all_errors if not e.suggested_fix]) == 0
        )

async def example_self_correction():
    """自我纠错示例"""
    agent = SelfCorrectingAgent(
        llm_client=MockLLMClient(),
        max_correction_attempts=3
    )

    # 示例任务
    task = "编写一个Python函数计算斐波那契数列的第n项"
    print(f"任务: {task}\n")

    result = await agent.run_with_self_correction(task)

    # 输出结果
    print(f"纠正策略: {result.correction_strategy}")
    print(f"成功: {result.success}")
    print(f"总尝试: {result.attempts}")

    if result.detected_errors:
        print(f"\n检测到的错误:")
        for i, error in enumerate(result.detected_errors, 1):
            print(f"  {i}. {error.error_type.value}: {error.description}")

    print(f"\n纠正后的输出:\n{result.corrected_output}")

if __name__ == "__main__":
    asyncio.run(example_self_correction())
```

---

## 本章总结

### 核心要点

1. **ReAct模式**
   - 显式推理和行动循环
   - 工具调用与观察结合
   - 逐步逼近答案

2. **Plan-and-Execute**
   - 先计划后执行
   - 支持计划调整
   - 更好的可追溯性

3. **Reflexion模式**
   - 自我反思和改进
   - 质量评分机制
   - 迭代优化

4. **Multi-Agent编排**
   - 专门Agent协作
   - 消息总线通信
   - 协调Agent路由任务

5. **Human-in-the-Loop**
   - 关键决策人工审核
   - 渐进式自动化
   - 反馈学习机制

6. **自我纠错**
   - 自动错误检测
   - 多类型错误识别
   - 自动修复能力

### 最佳实践清单

- [ ] 选择适合的任务模式（ReAct/Plan-Execute/Reflexion）
- [ ] 设计清晰的Agent角色和边界
- [ ] 实现可靠的消息传递机制
- [ ] 配置合理的人机交互点
- [ ] 建立错误检测和恢复流程
- [ ] 设置适当的迭代停止条件
- [ ] 记录详细的执行日志
- [ ] 监控各Agent的性能
- [ ] 实现冲突解决策略
- [ ] 建立学习机制

### 模式选择指南

| 场景 | 推荐模式 | 理由 |
|------|-----------|------|
| 简单工具调用 | ReAct | 直接的思考-行动循环 |
| 复杂任务分解 | Plan-and-Execute | 提前规划减少错误 |
| 需要质量保证 | Reflexion | 自我反思改进输出 |
| 多领域协作 | Multi-Agent | 专门化提高效率 |
| 高风险决策 | HITL | 人工审核确保安全 |
| 频繁错误场景 | Self-Correction | 自动检测和修复 |

---

## 延伸阅读

### ReAct模式

1. **ReAct: Synergizing Reasoning and Acting**
   - 🔬 论文：https://arxiv.org/abs/2210.03629
   - 🔬 内容：推理+行动循环模式
   - 🔬 应用：复杂任务分解、工具使用

2. **LangChain ReAct Agent**
   - 📚 文档：https://python.langchain.com/docs/modules/agents/agent_types/react
   - 📚 内容：ReAct Agent实现
   - 📚 使用：构建思考-行动循环

### Plan-Execute模式

3. **Tree of Thoughts (ToT)**
   - 🔬 论文：https://arxiv.org/abs/2305.10625
   - 🔬 内容：树状思维过程、深度优先搜索
   - 🔬 应用：复杂任务规划

4. **LangChain Plan-and-Execute**
   - 📚 文档：https://python.langchain.com/docs/modules/agents/agent_types/planning
   - 📚 内容：计划执行Agent
   - 📚 使用：提前规划再执行

### Reflexion模式

5. **Reflexion: Language Agents with Verbal Reinforcement Learning**
   - 🔬 论文：https://arxiv.org/abs/2303.11366
   - 🔬 内容：语言Agent反思学习
   - 🔬 应用：自动改进输出质量

6. **Self-Refinement with Critique**
   - 📚 文章：https://lilianweng.github.io/blog/2023/06/23/agents.html
   - 📚 内容：自我批评、迭代改进
   - 📚 使用：提升输出准确性

### Multi-Agent协作

7. **AutoGen Multi-Agent Conversation**
   - 📚 文档：https://microsoft.github.io/autogen/docs/topics/multi-agent
   - 📚 内容：多Agent对话框架
   - 📚 特点：角色定义、消息路由

8. **CrewAI Multi-Agent**
   - 📚 文档：https://docs.crewai.com/core-concepts/multi-agent
   - 📚 内容：Agent团队、任务分配
   - 📚 使用：构建专业Agent团队

9. **Swarm - Multi-Agent Orchestration**
   - 📚 文档：https://github.com/openai/swarm
   - 📚 内容：轻量级多Agent编排
   - 📚 设计：手over机制、状态管理

### 人机协作

10. **Human-in-the-Loop**
   - 📚 指南：https://platform.openai.com/docs/guides/human-in-the-loop
    - 📚 内容：人机协作最佳实践
    - 📚 应用：高风险任务、审核输出

11. **LangChain HumanInput**
    - 📚 文档：https://python.langchain.com/docs/modules/human/
    - 📚 内容：人工输入集成
    - 📚 使用：需要人工判断的场景

### 自我纠错

12. **Self-Correction Patterns**
    - 📚 文章：https://arxiv.org/abs/2310.10689
    - 📚 内容：LLM自我纠错机制
    - 📚 应用：自动检测和修复错误

13. **Automatic Error Detection**
    - 📚 指南：https://docs.anthropic.com/claude/docs/tool-use#error-handling
    - 📚 内容：工具调用错误处理
    - 📚 使用：提高任务完成率

### 规划与推理

14. **Chain-of-Thought Prompting**
   - 🔬 论文：https://arxiv.org/abs/2201.11903
   - 🔬 内容：思维链提示技巧
   - 🔬 应用：激发模型推理能力

15. **Least-to-Most Prompting**
   - 🔬 论文：https://arxiv.org/abs/2305.07261
   - 🔬 内容：最少到最多提示策略
   - 🔬 应用：处理多种任务

### 实战案例

16. **AutoGen Patterns Gallery**
    - 📚 代码：https://microsoft.github.io/autogen/notebooks/
    - 📚 内容：多种Agent模式实现
    - 📚 价值：学习和参考实现

17. **CrewAI Examples**
    - 📚 GitHub：https://github.com/crewAIInc/crewAI-examples
    - 📚 内容：真实场景示例
    - 📚 场景：博客生成、数据分析

18. **LangChain Agent Examples**
    - 📚 教程：https://python.langchain.com/docs/tutorials/agents/
    - 📚 内容：从简单到复杂的Agent
    - 📚 价值：循序渐进的学习路径

### 学术研究

19. **Communicative Agents for Software Development**
    - 🔬 论文：https://arxiv.org/abs/2307.07924
    - 🔬 内容：多Agent软件开发
    - 🔬 应用：协作代码生成

20. **Agent Hospital: A Benchmark for LLM Agents**
    - 🔬 论文：https://arxiv.org/abs/2310.01417
    - 🔬 内容：Agent系统基准测试
    - 🔬 应用：评估Agent性能

### 社区资源

21. **r/AutoGen**
    - 💬 Reddit：https://www.reddit.com/r/AutoGen/
    - 💬 内容：AutoGen讨论、最佳实践
    - 💬 价值：社区支持和经验分享

22. **Awesome Multi-Agent Systems**
    - 📚 GitHub：https://github.com/e2b-dev/awesome-multi-agent
    - 📚 内容：多Agent系统资源
    - 📚 范围：框架、论文、工具

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - Agent角色和思维链设计
- 📖 [04-协作设计最佳实践](./04-collaboration-design.md) - Multi-Agent协调
- 📖 [06-评估与测试](./06-evaluation-testing.md) - Agent模式评估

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
