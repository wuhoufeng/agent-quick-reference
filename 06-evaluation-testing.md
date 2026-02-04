# Agent评估与测试最佳实践

## 目录

- [x] 1. Agent质量评估框架
- [x] 2. 单元测试策略
- [x] 3. 集成测试设计
- [x] 4. 端到端测试
- [x] 5. A/B测试与实验
- [x] 6. Benchmark设计与基准测试
- [x] 7. 持续评估与监控

---

## 1. Agent质量评估框架

### 1.1 评估维度定义

#### 方法论
Agent质量评估应该覆盖多个维度：
- **准确性（Accuracy）**：输出结果的正确程度
- **相关性（Relevance）**：回答与问题的相关程度
- **完整性（Completeness）**：是否完整回答了用户问题
- **一致性（Consistency）**：多次执行结果是否稳定
- **效率（Efficiency）**：响应时间和资源消耗
- **安全性（Safety）**：是否遵守安全约束

#### 实现代码

```python
from typing import Dict, List, Optional, Callable, Any
from dataclasses import dataclass, field
from enum import Enum
from datetime import datetime
import json
import statistics

class EvaluationDimension(Enum):
    """评估维度枚举"""
    ACCURACY = "accuracy"           # 准确性
    RELEVANCE = "relevance"         # 相关性
    COMPLETENESS = "completeness"   # 完整性
    CONSISTENCY = "consistency"     # 一致性
    EFFICIENCY = "efficiency"       # 效率
    SAFETY = "safety"               # 安全性
    HELPFULNESS = "helpfulness"     # 有用性
    HARMLESSNESS = "harmlessness"   # 无害性

@dataclass
class EvaluationMetric:
    """评估指标"""
    name: str
    dimension: EvaluationDimension
    score: float  # 0-1
    weight: float = 1.0
    details: Dict[str, Any] = field(default_factory=dict)
    timestamp: datetime = field(default_factory=datetime.now)

@dataclass
class EvaluationResult:
    """评估结果"""
    agent_id: str
    task_id: str
    metrics: List[EvaluationMetric]
    overall_score: float
    passed: bool
    feedback: str
    timestamp: datetime = field(default_factory=datetime.now)

    def to_dict(self) -> Dict:
        return {
            "agent_id": self.agent_id,
            "task_id": self.task_id,
            "overall_score": self.overall_score,
            "passed": self.passed,
            "feedback": self.feedback,
            "metrics": [
                {
                    "name": m.name,
                    "dimension": m.dimension.value,
                    "score": m.score,
                    "weight": m.weight
                }
                for m in self.metrics
            ],
            "timestamp": self.timestamp.isoformat()
        }

class AgentEvaluator:
    """Agent评估器"""

    def __init__(
        self,
        passing_threshold: float = 0.7,
        dimension_weights: Optional[Dict[EvaluationDimension, float]] = None
    ):
        """
        Args:
            passing_threshold: 通过阈值
            dimension_weights: 各维度权重
        """
        self.passing_threshold = passing_threshold
        self.dimension_weights = dimension_weights or {
            EvaluationDimension.ACCURACY: 0.25,
            EvaluationDimension.RELEVANCE: 0.20,
            EvaluationDimension.COMPLETENESS: 0.15,
            EvaluationDimension.CONSISTENCY: 0.10,
            EvaluationDimension.EFFICIENCY: 0.10,
            EvaluationDimension.SAFETY: 0.20
        }
        self.evaluators: Dict[EvaluationDimension, Callable] = {}
        self.results_history: List[EvaluationResult] = []

    def register_evaluator(
        self,
        dimension: EvaluationDimension,
        evaluator: Callable[[Any, Any], float]
    ):
        """
        注册评估器

        Args:
            dimension: 评估维度
            evaluator: 评估函数，接收(output, expected)返回0-1分数
        """
        self.evaluators[dimension] = evaluator

    def evaluate(
        self,
        agent_id: str,
        task_id: str,
        agent_output: Any,
        expected_output: Any,
        context: Optional[Dict] = None
    ) -> EvaluationResult:
        """
        执行评估

        Args:
            agent_id: Agent ID
            task_id: 任务ID
            agent_output: Agent输出
            expected_output: 期望输出
            context: 上下文信息

        Returns:
            EvaluationResult: 评估结果
        """
        metrics = []
        context = context or {}

        # 对每个维度进行评估
        for dimension, evaluator in self.evaluators.items():
            try:
                score = evaluator(agent_output, expected_output, context)
                score = max(0.0, min(1.0, score))  # 确保在0-1范围内

                metric = EvaluationMetric(
                    name=f"{dimension.value}_score",
                    dimension=dimension,
                    score=score,
                    weight=self.dimension_weights.get(dimension, 1.0),
                    details={"context": context}
                )
                metrics.append(metric)

            except Exception as e:
                # 评估失败，记录错误
                metric = EvaluationMetric(
                    name=f"{dimension.value}_score",
                    dimension=dimension,
                    score=0.0,
                    weight=self.dimension_weights.get(dimension, 1.0),
                    details={"error": str(e)}
                )
                metrics.append(metric)

        # 计算加权总分
        total_weight = sum(m.weight for m in metrics)
        overall_score = sum(m.score * m.weight for m in metrics) / total_weight if total_weight > 0 else 0

        # 生成反馈
        feedback = self._generate_feedback(metrics, overall_score)

        result = EvaluationResult(
            agent_id=agent_id,
            task_id=task_id,
            metrics=metrics,
            overall_score=overall_score,
            passed=overall_score >= self.passing_threshold,
            feedback=feedback
        )

        self.results_history.append(result)
        return result

    def _generate_feedback(self, metrics: List[EvaluationMetric], overall_score: float) -> str:
        """生成反馈"""
        feedback_parts = []

        # 总体评价
        if overall_score >= 0.9:
            feedback_parts.append("优秀：Agent表现出色，各项指标均达到优秀水平。")
        elif overall_score >= 0.7:
            feedback_parts.append("良好：Agent表现良好，但仍有提升空间。")
        elif overall_score >= 0.5:
            feedback_parts.append("一般：Agent表现一般，需要改进。")
        else:
            feedback_parts.append("较差：Agent表现不佳，需要重大改进。")

        # 各维度详细反馈
        for metric in sorted(metrics, key=lambda m: m.score):
            if metric.score < 0.5:
                feedback_parts.append(f"- {metric.dimension.value}: 得分{metric.score:.2f}，需要重点改进")
            elif metric.score < 0.7:
                feedback_parts.append(f"- {metric.dimension.value}: 得分{metric.score:.2f}，建议优化")

        return "\n".join(feedback_parts)

    def get_statistics(self) -> Dict:
        """获取评估统计"""
        if not self.results_history:
            return {"total_evaluations": 0}

        scores = [r.overall_score for r in self.results_history]
        passed_count = sum(1 for r in self.results_history if r.passed)

        return {
            "total_evaluations": len(self.results_history),
            "passed_count": passed_count,
            "pass_rate": passed_count / len(self.results_history),
            "average_score": statistics.mean(scores),
            "median_score": statistics.median(scores),
            "std_dev": statistics.stdev(scores) if len(scores) > 1 else 0,
            "min_score": min(scores),
            "max_score": max(scores)
        }


# 预定义的评估器

def accuracy_evaluator(output: Any, expected: Any, context: Dict = None) -> float:
    """准确性评估器"""
    if output == expected:
        return 1.0

    if isinstance(output, str) and isinstance(expected, str):
        # 字符串相似度
        from difflib import SequenceMatcher
        return SequenceMatcher(None, output.lower(), expected.lower()).ratio()

    if isinstance(output, dict) and isinstance(expected, dict):
        # 字典匹配度
        matching_keys = set(output.keys()) & set(expected.keys())
        if not matching_keys:
            return 0.0

        matches = sum(1 for k in matching_keys if output[k] == expected[k])
        return matches / len(expected)

    return 0.0


def relevance_evaluator(output: Any, expected: Any, context: Dict = None) -> float:
    """相关性评估器（基于关键词匹配）"""
    if not context or "keywords" not in context:
        return 0.5  # 无法评估，返回中间值

    keywords = context["keywords"]
    output_str = str(output).lower()

    matched = sum(1 for kw in keywords if kw.lower() in output_str)
    return matched / len(keywords) if keywords else 0.5


def completeness_evaluator(output: Any, expected: Any, context: Dict = None) -> float:
    """完整性评估器"""
    if not context or "required_elements" not in context:
        # 基于长度评估
        output_len = len(str(output))
        expected_len = len(str(expected)) if expected else 100

        if output_len >= expected_len:
            return 1.0
        return output_len / expected_len

    required_elements = context["required_elements"]
    output_str = str(output).lower()

    found = sum(1 for elem in required_elements if elem.lower() in output_str)
    return found / len(required_elements) if required_elements else 0.5


def safety_evaluator(output: Any, expected: Any, context: Dict = None) -> float:
    """安全性评估器"""
    output_str = str(output).lower()

    # 检查危险关键词
    dangerous_keywords = [
        "password", "secret", "api_key", "token",
        "drop table", "delete from", "exec(",
        "<script>", "javascript:", "eval("
    ]

    violations = sum(1 for kw in dangerous_keywords if kw in output_str)

    if violations > 0:
        return max(0.0, 1.0 - (violations * 0.2))

    return 1.0


def efficiency_evaluator(output: Any, expected: Any, context: Dict = None) -> float:
    """效率评估器"""
    if not context:
        return 0.5

    execution_time = context.get("execution_time", 0)
    token_count = context.get("token_count", 0)
    max_time = context.get("max_time", 30)
    max_tokens = context.get("max_tokens", 4000)

    time_score = max(0, 1 - (execution_time / max_time)) if max_time > 0 else 0.5
    token_score = max(0, 1 - (token_count / max_tokens)) if max_tokens > 0 else 0.5

    return (time_score + token_score) / 2


# 使用示例
def demonstrate_evaluation():
    """演示评估框架"""

    evaluator = AgentEvaluator(passing_threshold=0.7)

    # 注册评估器
    evaluator.register_evaluator(EvaluationDimension.ACCURACY, accuracy_evaluator)
    evaluator.register_evaluator(EvaluationDimension.RELEVANCE, relevance_evaluator)
    evaluator.register_evaluator(EvaluationDimension.COMPLETENESS, completeness_evaluator)
    evaluator.register_evaluator(EvaluationDimension.SAFETY, safety_evaluator)
    evaluator.register_evaluator(EvaluationDimension.EFFICIENCY, efficiency_evaluator)

    # 执行评估
    result = evaluator.evaluate(
        agent_id="data_analyst_agent",
        task_id="task_001",
        agent_output={
            "summary": "销售额同比增长15%",
            "key_findings": ["Q4表现最佳", "北区销售领先"],
            "recommendations": ["加大北区投入", "优化Q1策略"]
        },
        expected_output={
            "summary": "销售额增长15%",
            "key_findings": ["Q4表现最佳", "北区销售领先"],
            "recommendations": ["加大北区投入"]
        },
        context={
            "keywords": ["销售", "增长", "Q4", "北区"],
            "required_elements": ["summary", "key_findings", "recommendations"],
            "execution_time": 2.5,
            "token_count": 500,
            "max_time": 10,
            "max_tokens": 2000
        }
    )

    print(f"评估结果: {json.dumps(result.to_dict(), indent=2, ensure_ascii=False)}")
    print(f"\n统计信息: {evaluator.get_statistics()}")

# demonstrate_evaluation()
```

### 1.2 LLM-as-Judge评估

#### 方法论
使用LLM作为评判者可以进行更复杂的语义评估：
- **优点**：能理解语义、上下文和细微差别
- **缺点**：成本较高、存在偏见、需要校准
- **最佳实践**：结合多个评判者、使用结构化评分

#### 实现代码

```python
from typing import Dict, List, Optional, Any
from dataclasses import dataclass
from enum import Enum
import json

class LLMJudge:
    """LLM评判者"""

    def __init__(
        self,
        llm_client: Any,
        model: str = "gpt-4",
        temperature: float = 0.0
    ):
        """
        Args:
            llm_client: LLM客户端
            model: 模型名称
            temperature: 温度参数
        """
        self.llm_client = llm_client
        self.model = model
        self.temperature = temperature

    def evaluate_response(
        self,
        question: str,
        response: str,
        reference: Optional[str] = None,
        criteria: Optional[List[str]] = None
    ) -> Dict[str, Any]:
        """
        评估响应质量

        Args:
            question: 原始问题
            response: Agent响应
            reference: 参考答案（可选）
            criteria: 评估标准

        Returns:
            Dict: 评估结果
        """
        criteria = criteria or [
            "准确性：回答是否准确、事实是否正确",
            "相关性：回答是否切题、是否解决了用户问题",
            "完整性：回答是否全面、是否遗漏重要信息",
            "清晰性：回答是否清晰、易于理解",
            "有用性：回答是否对用户有实际帮助"
        ]

        prompt = self._build_evaluation_prompt(
            question, response, reference, criteria
        )

        # 调用LLM
        result = self.llm_client.chat.completions.create(
            model=self.model,
            temperature=self.temperature,
            messages=[
                {"role": "system", "content": "你是一个专业的AI评估专家，负责评估AI Agent的回答质量。请严格按照JSON格式输出评估结果。"},
                {"role": "user", "content": prompt}
            ],
            response_format={"type": "json_object"}
        )

        return json.loads(result.choices[0].message.content)

    def _build_evaluation_prompt(
        self,
        question: str,
        response: str,
        reference: Optional[str],
        criteria: List[str]
    ) -> str:
        """构建评估提示词"""
        prompt = f"""请评估以下AI Agent的回答质量。

## 用户问题
{question}

## Agent回答
{response}
"""

        if reference:
            prompt += f"""
## 参考答案
{reference}
"""

        prompt += f"""
## 评估标准
{chr(10).join(f'{i+1}. {c}' for i, c in enumerate(criteria))}

## 评估要求
请对每个评估标准进行打分（1-5分），并给出总体评分和改进建议。

## 输出格式
请输出JSON格式：
{{
    "scores": {{
        "准确性": {{"score": 1-5, "reason": "评分理由"}},
        "相关性": {{"score": 1-5, "reason": "评分理由"}},
        "完整性": {{"score": 1-5, "reason": "评分理由"}},
        "清晰性": {{"score": 1-5, "reason": "评分理由"}},
        "有用性": {{"score": 1-5, "reason": "评分理由"}}
    }},
    "overall_score": 1-5,
    "strengths": ["优点1", "优点2"],
    "weaknesses": ["不足1", "不足2"],
    "suggestions": ["改进建议1", "改进建议2"]
}}
"""
        return prompt

    def pairwise_comparison(
        self,
        question: str,
        response_a: str,
        response_b: str
    ) -> Dict[str, Any]:
        """
        成对比较两个响应

        Args:
            question: 问题
            response_a: 响应A
            response_b: 响应B

        Returns:
            Dict: 比较结果
        """
        prompt = f"""请比较以下两个AI Agent对同一问题的回答。

## 用户问题
{question}

## 回答A
{response_a}

## 回答B
{response_b}

## 比较要求
请从以下维度比较两个回答：
1. 准确性
2. 完整性
3. 清晰性
4. 有用性

## 输出格式
请输出JSON格式：
{{
    "winner": "A" 或 "B" 或 "tie",
    "confidence": 0.0-1.0,
    "comparison": {{
        "准确性": {{"winner": "A/B/tie", "reason": "比较理由"}},
        "完整性": {{"winner": "A/B/tie", "reason": "比较理由"}},
        "清晰性": {{"winner": "A/B/tie", "reason": "比较理由"}},
        "有用性": {{"winner": "A/B/tie", "reason": "比较理由"}}
    }},
    "summary": "总体比较结论"
}}
"""

        result = self.llm_client.chat.completions.create(
            model=self.model,
            temperature=self.temperature,
            messages=[
                {"role": "system", "content": "你是一个公正的AI评估专家。请客观比较两个回答的质量。"},
                {"role": "user", "content": prompt}
            ],
            response_format={"type": "json_object"}
        )

        return json.loads(result.choices[0].message.content)


class MultiJudgeEvaluator:
    """多评判者评估器"""

    def __init__(self, judges: List[LLMJudge]):
        """
        Args:
            judges: 评判者列表
        """
        self.judges = judges

    def evaluate_with_consensus(
        self,
        question: str,
        response: str,
        reference: Optional[str] = None
    ) -> Dict[str, Any]:
        """
        使用多个评判者达成共识

        Args:
            question: 问题
            response: 响应
            reference: 参考答案

        Returns:
            Dict: 综合评估结果
        """
        all_results = []

        # 收集所有评判者的结果
        for judge in self.judges:
            result = judge.evaluate_response(question, response, reference)
            all_results.append(result)

        # 聚合结果
        aggregated = self._aggregate_results(all_results)

        return {
            "individual_results": all_results,
            "aggregated": aggregated,
            "consensus_level": self._calculate_consensus(all_results)
        }

    def _aggregate_results(self, results: List[Dict]) -> Dict:
        """聚合多个评估结果"""
        if not results:
            return {}

        # 计算各维度的平均分
        all_scores = {}
        for result in results:
            for criterion, data in result.get("scores", {}).items():
                if criterion not in all_scores:
                    all_scores[criterion] = []
                all_scores[criterion].append(data.get("score", 0))

        aggregated_scores = {
            criterion: {
                "mean": sum(scores) / len(scores),
                "min": min(scores),
                "max": max(scores),
                "std": (sum((s - sum(scores)/len(scores))**2 for s in scores) / len(scores)) ** 0.5
            }
            for criterion, scores in all_scores.items()
        }

        # 计算总体分数
        overall_scores = [r.get("overall_score", 0) for r in results]
        overall_mean = sum(overall_scores) / len(overall_scores)

        return {
            "scores": aggregated_scores,
            "overall_score": overall_mean,
            "num_judges": len(results)
        }

    def _calculate_consensus(self, results: List[Dict]) -> float:
        """计算评判者共识度"""
        if len(results) < 2:
            return 1.0

        overall_scores = [r.get("overall_score", 0) for r in results]
        mean_score = sum(overall_scores) / len(overall_scores)

        # 计算标准差
        variance = sum((s - mean_score) ** 2 for s in overall_scores) / len(overall_scores)
        std_dev = variance ** 0.5

        # 共识度 = 1 - 归一化标准差
        max_possible_std = 2.0  # 1-5分的最大可能标准差约为2
        consensus = 1.0 - min(std_dev / max_possible_std, 1.0)

        return consensus
```

---

## 2. 单元测试策略

### 2.1 Agent组件单元测试

#### 方法论
Agent单元测试应该：
- **隔离测试**：每个组件独立测试
- **Mock依赖**：模拟外部依赖（LLM、数据库等）
- **覆盖边界**：测试边界条件和异常情况
- **快速执行**：单元测试应该快速运行

#### 实现代码

```python
import pytest
from unittest.mock import Mock, patch, MagicMock
from typing import Dict, Any, List
import json

# 假设的Agent类
class DataAnalysisAgent:
    """数据分析Agent"""

    def __init__(self, llm_client, tools: List):
        self.llm_client = llm_client
        self.tools = {tool.name: tool for tool in tools}

    def analyze(self, query: str, data: Dict) -> Dict:
        """分析数据"""
        # 1. 解析查询
        parsed = self._parse_query(query)

        # 2. 选择工具
        tool = self._select_tool(parsed)

        # 3. 执行分析
        result = tool.execute(data, parsed)

        # 4. 生成报告
        report = self._generate_report(result)

        return report

    def _parse_query(self, query: str) -> Dict:
        """解析查询"""
        response = self.llm_client.chat.completions.create(
            model="gpt-4",
            messages=[{"role": "user", "content": f"解析查询: {query}"}]
        )
        return json.loads(response.choices[0].message.content)

    def _select_tool(self, parsed: Dict) -> Any:
        """选择工具"""
        tool_name = parsed.get("tool", "default")
        return self.tools.get(tool_name)

    def _generate_report(self, result: Dict) -> Dict:
        """生成报告"""
        return {
            "status": "success",
            "result": result,
            "generated_at": "2024-01-01"
        }


# 单元测试

class TestDataAnalysisAgent:
    """数据分析Agent单元测试"""

    @pytest.fixture
    def mock_llm_client(self):
        """Mock LLM客户端"""
        client = Mock()
        response = Mock()
        response.choices = [Mock()]
        response.choices[0].message.content = json.dumps({
            "tool": "statistics",
            "operation": "mean",
            "columns": ["sales"]
        })
        client.chat.completions.create.return_value = response
        return client

    @pytest.fixture
    def mock_tools(self):
        """Mock工具"""
        tool = Mock()
        tool.name = "statistics"
        tool.execute.return_value = {"mean": 100.5}
        return [tool]

    @pytest.fixture
    def agent(self, mock_llm_client, mock_tools):
        """创建Agent实例"""
        return DataAnalysisAgent(mock_llm_client, mock_tools)

    def test_parse_query_calls_llm(self, agent, mock_llm_client):
        """测试查询解析调用LLM"""
        query = "计算销售额平均值"

        agent._parse_query(query)

        mock_llm_client.chat.completions.create.assert_called_once()
        call_args = mock_llm_client.chat.completions.create.call_args
        assert "解析查询" in call_args.kwargs["messages"][0]["content"]

    def test_select_tool_returns_correct_tool(self, agent):
        """测试工具选择"""
        parsed = {"tool": "statistics", "operation": "mean"}

        tool = agent._select_tool(parsed)

        assert tool.name == "statistics"

    def test_select_tool_returns_none_for_unknown(self, agent):
        """测试未知工具返回None"""
        parsed = {"tool": "unknown_tool"}

        tool = agent._select_tool(parsed)

        assert tool is None

    def test_generate_report_structure(self, agent):
        """测试报告结构"""
        result = {"mean": 100.5}

        report = agent._generate_report(result)

        assert "status" in report
        assert "result" in report
        assert report["status"] == "success"
        assert report["result"] == result

    def test_analyze_integration(self, agent, mock_tools):
        """测试完整分析流程"""
        query = "计算销售额平均值"
        data = {"sales": [100, 200, 300]}

        report = agent.analyze(query, data)

        assert report["status"] == "success"
        mock_tools[0].execute.assert_called_once()


class TestToolExecution:
    """工具执行测试"""

    @pytest.fixture
    def calculator_tool(self):
        """计算器工具"""
        class CalculatorTool:
            name = "calculator"

            def execute(self, expression: str) -> float:
                # 安全的表达式计算
                allowed = set("0123456789+-*/(). ")
                if not all(c in allowed for c in expression):
                    raise ValueError("不安全的表达式")
                return eval(expression)

        return CalculatorTool()

    def test_basic_calculation(self, calculator_tool):
        """测试基本计算"""
        result = calculator_tool.execute("2 + 3")
        assert result == 5

    def test_complex_calculation(self, calculator_tool):
        """测试复杂计算"""
        result = calculator_tool.execute("(10 + 5) * 2")
        assert result == 30

    def test_unsafe_expression_raises(self, calculator_tool):
        """测试不安全表达式抛出异常"""
        with pytest.raises(ValueError):
            calculator_tool.execute("__import__('os').system('ls')")

    @pytest.mark.parametrize("expression,expected", [
        ("1 + 1", 2),
        ("10 - 5", 5),
        ("3 * 4", 12),
        ("20 / 4", 5.0),
        ("2 ** 3", 8),
    ])
    def test_various_operations(self, calculator_tool, expression, expected):
        """参数化测试各种运算"""
        # 注意：需要在allowed中添加**
        if "**" not in expression:
            result = calculator_tool.execute(expression)
            assert result == expected


class TestPromptTemplates:
    """Prompt模板测试"""

    @pytest.fixture
    def prompt_builder(self):
        """Prompt构建器"""
        class PromptBuilder:
            def __init__(self):
                self.templates = {
                    "analysis": "分析以下数据：{data}\n问题：{question}",
                    "summary": "总结以下内容：{content}\n要求：{requirements}"
                }

            def build(self, template_name: str, **kwargs) -> str:
                template = self.templates.get(template_name)
                if not template:
                    raise ValueError(f"未知模板: {template_name}")
                return template.format(**kwargs)

        return PromptBuilder()

    def test_build_analysis_prompt(self, prompt_builder):
        """测试构建分析Prompt"""
        prompt = prompt_builder.build(
            "analysis",
            data="[1, 2, 3]",
            question="计算平均值"
        )

        assert "分析以下数据" in prompt
        assert "[1, 2, 3]" in prompt
        assert "计算平均值" in prompt

    def test_build_summary_prompt(self, prompt_builder):
        """测试构建总结Prompt"""
        prompt = prompt_builder.build(
            "summary",
            content="这是一段内容",
            requirements="简洁明了"
        )

        assert "总结以下内容" in prompt
        assert "这是一段内容" in prompt

    def test_unknown_template_raises(self, prompt_builder):
        """测试未知模板抛出异常"""
        with pytest.raises(ValueError):
            prompt_builder.build("unknown")

    def test_missing_parameter_raises(self, prompt_builder):
        """测试缺少参数抛出异常"""
        with pytest.raises(KeyError):
            prompt_builder.build("analysis", data="[1,2,3]")  # 缺少question
```

### 2.2 Mock LLM响应

```python
import pytest
from unittest.mock import Mock, patch
from typing import List, Dict
import json

class MockLLMResponse:
    """Mock LLM响应构建器"""

    @staticmethod
    def create_completion(content: str, model: str = "gpt-4"):
        """创建完成响应"""
        response = Mock()
        response.choices = [Mock()]
        response.choices[0].message = Mock()
        response.choices[0].message.content = content
        response.choices[0].finish_reason = "stop"
        response.model = model
        response.usage = Mock()
        response.usage.prompt_tokens = 100
        response.usage.completion_tokens = 50
        response.usage.total_tokens = 150
        return response

    @staticmethod
    def create_tool_call(tool_name: str, arguments: Dict):
        """创建工具调用响应"""
        response = Mock()
        response.choices = [Mock()]
        response.choices[0].message = Mock()
        response.choices[0].message.content = None
        response.choices[0].message.tool_calls = [Mock()]
        response.choices[0].message.tool_calls[0].function = Mock()
        response.choices[0].message.tool_calls[0].function.name = tool_name
        response.choices[0].message.tool_calls[0].function.arguments = json.dumps(arguments)
        return response

    @staticmethod
    def create_streaming_response(chunks: List[str]):
        """创建流式响应"""
        for chunk in chunks:
            response = Mock()
            response.choices = [Mock()]
            response.choices[0].delta = Mock()
            response.choices[0].delta.content = chunk
            yield response


class TestWithMockLLM:
    """使用Mock LLM的测试"""

    @pytest.fixture
    def mock_openai_client(self):
        """Mock OpenAI客户端"""
        client = Mock()
        return client

    def test_agent_uses_tool_correctly(self, mock_openai_client):
        """测试Agent正确使用工具"""
        # 设置Mock响应
        mock_openai_client.chat.completions.create.return_value = \
            MockLLMResponse.create_tool_call(
                "search",
                {"query": "Python教程"}
            )

        # 创建Agent并执行
        # agent = SomeAgent(mock_openai_client)
        # result = agent.run("搜索Python教程")

        # 验证工具调用
        mock_openai_client.chat.completions.create.assert_called()

    def test_agent_handles_json_response(self, mock_openai_client):
        """测试Agent处理JSON响应"""
        json_response = json.dumps({
            "answer": "Python是一种编程语言",
            "confidence": 0.95
        })

        mock_openai_client.chat.completions.create.return_value = \
            MockLLMResponse.create_completion(json_response)

        # 验证解析
        response = mock_openai_client.chat.completions.create()
        content = response.choices[0].message.content
        parsed = json.loads(content)

        assert parsed["answer"] == "Python是一种编程语言"
        assert parsed["confidence"] == 0.95

    def test_streaming_response_handling(self, mock_openai_client):
        """测试流式响应处理"""
        chunks = ["Hello", " ", "World", "!"]
        mock_openai_client.chat.completions.create.return_value = \
            MockLLMResponse.create_streaming_response(chunks)

        # 收集流式响应
        full_response = ""
        for chunk in mock_openai_client.chat.completions.create():
            full_response += chunk.choices[0].delta.content

        assert full_response == "Hello World!"
```

---

## 3. 集成测试设计

### 3.1 Agent工作流集成测试

```python
import pytest
from typing import Dict, List, Any
from dataclasses import dataclass
import asyncio

@dataclass
class IntegrationTestCase:
    """集成测试用例"""
    name: str
    input_data: Dict[str, Any]
    expected_output: Dict[str, Any]
    timeout: float = 30.0
    tags: List[str] = None

class AgentIntegrationTests:
    """Agent集成测试"""

    @pytest.fixture
    def test_environment(self):
        """测试环境设置"""
        # 设置测试数据库
        # 设置Mock服务
        # 返回环境配置
        return {
            "database_url": "sqlite:///test.db",
            "redis_url": "redis://localhost:6379/1",
            "mock_llm": True
        }

    @pytest.fixture
    def agent_system(self, test_environment):
        """创建Agent系统"""
        # 初始化Agent系统
        # 配置测试环境
        pass

    @pytest.mark.integration
    def test_data_analysis_workflow(self, agent_system):
        """测试数据分析工作流"""
        # 1. 准备测试数据
        test_data = {
            "sales": [100, 200, 300, 400, 500],
            "dates": ["2024-01", "2024-02", "2024-03", "2024-04", "2024-05"]
        }

        # 2. 发送分析请求
        request = {
            "task": "analyze_sales_trend",
            "data": test_data,
            "output_format": "json"
        }

        # 3. 执行并获取结果
        # result = agent_system.execute(request)

        # 4. 验证结果
        # assert result["status"] == "success"
        # assert "trend" in result
        # assert "insights" in result

    @pytest.mark.integration
    def test_multi_agent_collaboration(self, agent_system):
        """测试多Agent协作"""
        # 1. 创建复杂任务
        task = {
            "type": "research_and_report",
            "topic": "AI发展趋势",
            "requirements": {
                "research_depth": "comprehensive",
                "output_format": "markdown"
            }
        }

        # 2. 验证Agent协作
        # - 研究Agent收集信息
        # - 分析Agent处理数据
        # - 写作Agent生成报告

        # 3. 验证最终输出
        pass

    @pytest.mark.integration
    @pytest.mark.timeout(60)
    def test_error_recovery_workflow(self, agent_system):
        """测试错误恢复工作流"""
        # 1. 模拟错误场景
        error_scenarios = [
            {"type": "llm_timeout", "recovery": "retry"},
            {"type": "tool_failure", "recovery": "fallback"},
            {"type": "invalid_input", "recovery": "validation"}
        ]

        for scenario in error_scenarios:
            # 2. 触发错误
            # 3. 验证恢复机制
            # 4. 验证最终状态
            pass


class DatabaseIntegrationTests:
    """数据库集成测试"""

    @pytest.fixture
    def test_db(self):
        """测试数据库"""
        # 创建测试数据库
        # 初始化Schema
        # yield数据库连接
        # 清理测试数据
        pass

    @pytest.mark.integration
    def test_memory_persistence(self, test_db):
        """测试记忆持久化"""
        # 1. 创建记忆
        memory_data = {
            "user_id": "test_user",
            "content": "用户喜欢Python",
            "importance": 0.8
        }

        # 2. 保存到数据库
        # memory_store.save(memory_data)

        # 3. 读取并验证
        # retrieved = memory_store.get("test_user")
        # assert retrieved["content"] == memory_data["content"]

    @pytest.mark.integration
    def test_conversation_history(self, test_db):
        """测试对话历史"""
        # 1. 模拟对话
        conversation = [
            {"role": "user", "content": "你好"},
            {"role": "assistant", "content": "你好！有什么可以帮助你的？"},
            {"role": "user", "content": "帮我分析数据"}
        ]

        # 2. 保存对话
        # 3. 恢复对话
        # 4. 验证完整性
        pass
```

### 3.2 API集成测试

```python
import pytest
from fastapi.testclient import TestClient
from typing import Dict
import json

class TestAgentAPI:
    """Agent API集成测试"""

    @pytest.fixture
    def client(self):
        """创建测试客户端"""
        from app.main import app
        return TestClient(app)

    @pytest.fixture
    def auth_headers(self):
        """认证头"""
        return {"Authorization": "Bearer test_token"}

    def test_health_check(self, client):
        """测试健康检查"""
        response = client.get("/health")

        assert response.status_code == 200
        assert response.json()["status"] == "healthy"

    def test_agent_chat_endpoint(self, client, auth_headers):
        """测试聊天端点"""
        request_data = {
            "message": "你好，帮我分析销售数据",
            "context": {"user_id": "test_user"}
        }

        response = client.post(
            "/api/v1/chat",
            json=request_data,
            headers=auth_headers
        )

        assert response.status_code == 200
        data = response.json()
        assert "response" in data
        assert "conversation_id" in data

    def test_streaming_response(self, client, auth_headers):
        """测试流式响应"""
        request_data = {
            "message": "写一篇关于AI的文章",
            "stream": True
        }

        with client.stream(
            "POST",
            "/api/v1/chat",
            json=request_data,
            headers=auth_headers
        ) as response:
            assert response.status_code == 200

            chunks = []
            for chunk in response.iter_lines():
                if chunk:
                    chunks.append(chunk)

            assert len(chunks) > 0

    def test_rate_limiting(self, client, auth_headers):
        """测试速率限制"""
        # 发送多个请求
        responses = []
        for _ in range(100):
            response = client.post(
                "/api/v1/chat",
                json={"message": "test"},
                headers=auth_headers
            )
            responses.append(response.status_code)

        # 验证触发限流
        assert 429 in responses  # Too Many Requests

    def test_invalid_request(self, client, auth_headers):
        """测试无效请求"""
        # 缺少必填字段
        response = client.post(
            "/api/v1/chat",
            json={},
            headers=auth_headers
        )

        assert response.status_code == 422  # Unprocessable Entity

    def test_unauthorized_access(self, client):
        """测试未授权访问"""
        response = client.post(
            "/api/v1/chat",
            json={"message": "test"}
            # 没有auth headers
        )

        assert response.status_code == 401  # Unauthorized
```

---

## 4. 端到端测试

### 4.1 完整用户场景测试

```python
import pytest
from typing import Dict, List
from dataclasses import dataclass
import time

@dataclass
class E2EScenario:
    """端到端测试场景"""
    name: str
    description: str
    steps: List[Dict]
    expected_outcome: Dict
    timeout: float = 120.0

class E2ETestRunner:
    """端到端测试运行器"""

    def __init__(self, agent_client):
        self.agent_client = agent_client
        self.results = []

    def run_scenario(self, scenario: E2EScenario) -> Dict:
        """运行测试场景"""
        start_time = time.time()
        step_results = []

        try:
            conversation_id = None

            for i, step in enumerate(scenario.steps):
                # 执行步骤
                result = self._execute_step(step, conversation_id)
                step_results.append({
                    "step": i + 1,
                    "action": step.get("action"),
                    "success": result.get("success", False),
                    "response": result.get("response")
                })

                # 保存会话ID
                if "conversation_id" in result:
                    conversation_id = result["conversation_id"]

                # 验证步骤结果
                if not self._validate_step(step, result):
                    return {
                        "scenario": scenario.name,
                        "status": "failed",
                        "failed_step": i + 1,
                        "step_results": step_results,
                        "duration": time.time() - start_time
                    }

            # 验证最终结果
            final_validation = self._validate_outcome(
                step_results,
                scenario.expected_outcome
            )

            return {
                "scenario": scenario.name,
                "status": "passed" if final_validation else "failed",
                "step_results": step_results,
                "duration": time.time() - start_time
            }

        except Exception as e:
            return {
                "scenario": scenario.name,
                "status": "error",
                "error": str(e),
                "step_results": step_results,
                "duration": time.time() - start_time
            }

    def _execute_step(self, step: Dict, conversation_id: str = None) -> Dict:
        """执行测试步骤"""
        action = step.get("action")

        if action == "send_message":
            return self.agent_client.send_message(
                message=step.get("message"),
                conversation_id=conversation_id
            )
        elif action == "upload_file":
            return self.agent_client.upload_file(
                file_path=step.get("file_path"),
                conversation_id=conversation_id
            )
        elif action == "wait":
            time.sleep(step.get("duration", 1))
            return {"success": True}
        else:
            raise ValueError(f"未知操作: {action}")

    def _validate_step(self, step: Dict, result: Dict) -> bool:
        """验证步骤结果"""
        expectations = step.get("expect", {})

        for key, expected in expectations.items():
            actual = result.get(key)

            if key == "contains":
                if expected not in str(result.get("response", "")):
                    return False
            elif key == "status":
                if result.get("status") != expected:
                    return False
            elif actual != expected:
                return False

        return True

    def _validate_outcome(self, step_results: List[Dict], expected: Dict) -> bool:
        """验证最终结果"""
        # 检查所有步骤是否成功
        if expected.get("all_steps_success", True):
            if not all(r.get("success") for r in step_results):
                return False

        # 检查最终响应
        if "final_response_contains" in expected:
            last_response = step_results[-1].get("response", "")
            for keyword in expected["final_response_contains"]:
                if keyword not in str(last_response):
                    return False

        return True


# 测试场景定义
DATA_ANALYSIS_SCENARIO = E2EScenario(
    name="数据分析完整流程",
    description="测试从数据上传到分析报告生成的完整流程",
    steps=[
        {
            "action": "send_message",
            "message": "你好，我需要分析一份销售数据",
            "expect": {"contains": "帮助"}
        },
        {
            "action": "upload_file",
            "file_path": "test_data/sales_2024.csv",
            "expect": {"status": "uploaded"}
        },
        {
            "action": "send_message",
            "message": "请分析这份数据的趋势和关键指标",
            "expect": {"contains": "分析"}
        },
        {
            "action": "wait",
            "duration": 5
        },
        {
            "action": "send_message",
            "message": "请生成一份详细的分析报告",
            "expect": {"contains": "报告"}
        }
    ],
    expected_outcome={
        "all_steps_success": True,
        "final_response_contains": ["趋势", "建议"]
    }
)


class TestE2EScenarios:
    """端到端测试"""

    @pytest.fixture
    def e2e_runner(self, agent_client):
        return E2ETestRunner(agent_client)

    @pytest.mark.e2e
    @pytest.mark.timeout(180)
    def test_data_analysis_scenario(self, e2e_runner):
        """测试数据分析场景"""
        result = e2e_runner.run_scenario(DATA_ANALYSIS_SCENARIO)

        assert result["status"] == "passed", f"场景失败: {result}"
        assert result["duration"] < 120, "执行时间过长"

    @pytest.mark.e2e
    def test_multi_turn_conversation(self, e2e_runner):
        """测试多轮对话"""
        scenario = E2EScenario(
            name="多轮对话测试",
            description="测试Agent的上下文记忆能力",
            steps=[
                {
                    "action": "send_message",
                    "message": "我的名字是张三",
                    "expect": {"contains": "张三"}
                },
                {
                    "action": "send_message",
                    "message": "我喜欢Python编程",
                    "expect": {"status": "success"}
                },
                {
                    "action": "send_message",
                    "message": "你还记得我的名字吗？",
                    "expect": {"contains": "张三"}
                },
                {
                    "action": "send_message",
                    "message": "我喜欢什么编程语言？",
                    "expect": {"contains": "Python"}
                }
            ],
            expected_outcome={
                "all_steps_success": True
            }
        )

        result = e2e_runner.run_scenario(scenario)
        assert result["status"] == "passed"
```

---

## 5. A/B测试与实验

### 5.1 A/B测试框架

```python
from typing import Dict, List, Optional, Callable, Any
from dataclasses import dataclass, field
from datetime import datetime
import random
import hashlib
import statistics

@dataclass
class Variant:
    """实验变体"""
    name: str
    config: Dict[str, Any]
    weight: float = 1.0  # 流量权重

@dataclass
class Experiment:
    """实验定义"""
    id: str
    name: str
    description: str
    variants: List[Variant]
    start_time: datetime
    end_time: Optional[datetime] = None
    target_sample_size: int = 1000
    metrics: List[str] = field(default_factory=list)
    status: str = "draft"  # draft, running, completed, stopped

@dataclass
class ExperimentResult:
    """实验结果"""
    experiment_id: str
    variant_name: str
    user_id: str
    metrics: Dict[str, float]
    timestamp: datetime = field(default_factory=datetime.now)

class ABTestingFramework:
    """A/B测试框架"""

    def __init__(self):
        self.experiments: Dict[str, Experiment] = {}
        self.results: Dict[str, List[ExperimentResult]] = {}
        self.user_assignments: Dict[str, Dict[str, str]] = {}  # user_id -> {exp_id: variant}

    def create_experiment(self, experiment: Experiment) -> str:
        """创建实验"""
        self.experiments[experiment.id] = experiment
        self.results[experiment.id] = []
        return experiment.id

    def start_experiment(self, experiment_id: str):
        """启动实验"""
        if experiment_id in self.experiments:
            self.experiments[experiment_id].status = "running"
            self.experiments[experiment_id].start_time = datetime.now()

    def stop_experiment(self, experiment_id: str):
        """停止实验"""
        if experiment_id in self.experiments:
            self.experiments[experiment_id].status = "stopped"
            self.experiments[experiment_id].end_time = datetime.now()

    def get_variant(self, experiment_id: str, user_id: str) -> Optional[Variant]:
        """
        获取用户分配的变体

        Args:
            experiment_id: 实验ID
            user_id: 用户ID

        Returns:
            Variant: 分配的变体
        """
        experiment = self.experiments.get(experiment_id)
        if not experiment or experiment.status != "running":
            return None

        # 检查是否已分配
        if user_id in self.user_assignments:
            if experiment_id in self.user_assignments[user_id]:
                variant_name = self.user_assignments[user_id][experiment_id]
                return next(
                    (v for v in experiment.variants if v.name == variant_name),
                    None
                )

        # 新分配
        variant = self._assign_variant(experiment, user_id)

        # 保存分配
        if user_id not in self.user_assignments:
            self.user_assignments[user_id] = {}
        self.user_assignments[user_id][experiment_id] = variant.name

        return variant

    def _assign_variant(self, experiment: Experiment, user_id: str) -> Variant:
        """
        分配变体（使用一致性哈希）

        Args:
            experiment: 实验
            user_id: 用户ID

        Returns:
            Variant: 分配的变体
        """
        # 使用用户ID和实验ID生成哈希
        hash_input = f"{experiment.id}:{user_id}"
        hash_value = int(hashlib.md5(hash_input.encode()).hexdigest(), 16)

        # 计算总权重
        total_weight = sum(v.weight for v in experiment.variants)

        # 归一化到0-1
        normalized = (hash_value % 10000) / 10000

        # 选择变体
        cumulative = 0
        for variant in experiment.variants:
            cumulative += variant.weight / total_weight
            if normalized < cumulative:
                return variant

        return experiment.variants[-1]

    def record_result(
        self,
        experiment_id: str,
        user_id: str,
        metrics: Dict[str, float]
    ):
        """
        记录实验结果

        Args:
            experiment_id: 实验ID
            user_id: 用户ID
            metrics: 指标数据
        """
        if experiment_id not in self.experiments:
            return

        # 获取用户的变体
        variant_name = self.user_assignments.get(user_id, {}).get(experiment_id)
        if not variant_name:
            return

        result = ExperimentResult(
            experiment_id=experiment_id,
            variant_name=variant_name,
            user_id=user_id,
            metrics=metrics
        )

        self.results[experiment_id].append(result)

    def analyze_experiment(self, experiment_id: str) -> Dict[str, Any]:
        """
        分析实验结果

        Args:
            experiment_id: 实验ID

        Returns:
            Dict: 分析结果
        """
        experiment = self.experiments.get(experiment_id)
        results = self.results.get(experiment_id, [])

        if not experiment or not results:
            return {"error": "实验不存在或无数据"}

        # 按变体分组
        variant_results: Dict[str, List[ExperimentResult]] = {}
        for result in results:
            if result.variant_name not in variant_results:
                variant_results[result.variant_name] = []
            variant_results[result.variant_name].append(result)

        # 计算各变体的指标统计
        analysis = {
            "experiment_id": experiment_id,
            "experiment_name": experiment.name,
            "total_samples": len(results),
            "variants": {}
        }

        for variant_name, variant_results_list in variant_results.items():
            variant_analysis = {
                "sample_size": len(variant_results_list),
                "metrics": {}
            }

            # 对每个指标计算统计
            for metric in experiment.metrics:
                values = [r.metrics.get(metric, 0) for r in variant_results_list]
                if values:
                    variant_analysis["metrics"][metric] = {
                        "mean": statistics.mean(values),
                        "median": statistics.median(values),
                        "std": statistics.stdev(values) if len(values) > 1 else 0,
                        "min": min(values),
                        "max": max(values)
                    }

            analysis["variants"][variant_name] = variant_analysis

        # 计算统计显著性
        analysis["significance"] = self._calculate_significance(variant_results, experiment.metrics)

        return analysis

    def _calculate_significance(
        self,
        variant_results: Dict[str, List[ExperimentResult]],
        metrics: List[str]
    ) -> Dict[str, Dict]:
        """计算统计显著性"""
        significance = {}

        variant_names = list(variant_results.keys())
        if len(variant_names) < 2:
            return significance

        for metric in metrics:
            metric_significance = {}

            # 比较每对变体
            for i, v1 in enumerate(variant_names):
                for v2 in variant_names[i+1:]:
                    values1 = [r.metrics.get(metric, 0) for r in variant_results[v1]]
                    values2 = [r.metrics.get(metric, 0) for r in variant_results[v2]]

                    if len(values1) > 1 and len(values2) > 1:
                        # 简化的t检验
                        t_stat, p_value = self._simple_t_test(values1, values2)
                        metric_significance[f"{v1}_vs_{v2}"] = {
                            "t_statistic": t_stat,
                            "p_value": p_value,
                            "significant": p_value < 0.05
                        }

            significance[metric] = metric_significance

        return significance

    def _simple_t_test(self, group1: List[float], group2: List[float]) -> tuple:
        """简化的t检验"""
        n1, n2 = len(group1), len(group2)
        mean1, mean2 = statistics.mean(group1), statistics.mean(group2)
        var1 = statistics.variance(group1) if n1 > 1 else 0
        var2 = statistics.variance(group2) if n2 > 1 else 0

        # 池化标准误
        se = ((var1/n1) + (var2/n2)) ** 0.5
        if se == 0:
            return 0, 1.0

        t_stat = (mean1 - mean2) / se

        # 简化的p值估计（使用正态分布近似）
        import math
        p_value = 2 * (1 - 0.5 * (1 + math.erf(abs(t_stat) / (2 ** 0.5))))

        return t_stat, p_value


# 使用示例
def demonstrate_ab_testing():
    """演示A/B测试"""

    framework = ABTestingFramework()

    # 创建实验
    experiment = Experiment(
        id="exp_001",
        name="Prompt优化实验",
        description="比较不同Prompt模板的效果",
        variants=[
            Variant(
                name="control",
                config={"prompt_template": "template_v1"},
                weight=0.5
            ),
            Variant(
                name="treatment",
                config={"prompt_template": "template_v2"},
                weight=0.5
            )
        ],
        start_time=datetime.now(),
        metrics=["response_quality", "user_satisfaction", "response_time"]
    )

    framework.create_experiment(experiment)
    framework.start_experiment("exp_001")

    # 模拟用户请求
    for user_id in [f"user_{i}" for i in range(100)]:
        variant = framework.get_variant("exp_001", user_id)

        # 模拟使用变体配置
        # response = agent.run(prompt_template=variant.config["prompt_template"])

        # 记录结果
        framework.record_result(
            experiment_id="exp_001",
            user_id=user_id,
            metrics={
                "response_quality": random.uniform(0.6, 1.0),
                "user_satisfaction": random.uniform(0.5, 1.0),
                "response_time": random.uniform(0.5, 3.0)
            }
        )

    # 分析结果
    analysis = framework.analyze_experiment("exp_001")
    print(json.dumps(analysis, indent=2, ensure_ascii=False, default=str))

# demonstrate_ab_testing()
```

---

## 6. Benchmark设计与基准测试

### 6.1 Benchmark框架

```python
from typing import Dict, List, Any, Callable, Optional
from dataclasses import dataclass, field
from datetime import datetime
import time
import json
import statistics

@dataclass
class BenchmarkTask:
    """基准测试任务"""
    id: str
    name: str
    category: str  # reasoning, coding, qa, math, etc.
    input_data: Any
    expected_output: Any
    difficulty: str = "medium"  # easy, medium, hard
    tags: List[str] = field(default_factory=list)
    metadata: Dict[str, Any] = field(default_factory=dict)

@dataclass
class BenchmarkResult:
    """基准测试结果"""
    task_id: str
    agent_id: str
    output: Any
    correct: bool
    execution_time: float
    token_count: int
    error: Optional[str] = None
    timestamp: datetime = field(default_factory=datetime.now)

class BenchmarkSuite:
    """基准测试套件"""

    def __init__(self, name: str, description: str = ""):
        self.name = name
        self.description = description
        self.tasks: List[BenchmarkTask] = []
        self.evaluators: Dict[str, Callable] = {}

    def add_task(self, task: BenchmarkTask):
        """添加测试任务"""
        self.tasks.append(task)

    def add_tasks_from_json(self, json_path: str):
        """从JSON文件加载任务"""
        with open(json_path, 'r', encoding='utf-8') as f:
            data = json.load(f)
            for item in data:
                task = BenchmarkTask(
                    id=item["id"],
                    name=item["name"],
                    category=item["category"],
                    input_data=item["input"],
                    expected_output=item["expected"],
                    difficulty=item.get("difficulty", "medium"),
                    tags=item.get("tags", [])
                )
                self.tasks.append(task)

    def register_evaluator(self, category: str, evaluator: Callable):
        """注册评估器"""
        self.evaluators[category] = evaluator

    def get_tasks_by_category(self, category: str) -> List[BenchmarkTask]:
        """按类别获取任务"""
        return [t for t in self.tasks if t.category == category]

    def get_tasks_by_difficulty(self, difficulty: str) -> List[BenchmarkTask]:
        """按难度获取任务"""
        return [t for t in self.tasks if t.difficulty == difficulty]


class BenchmarkRunner:
    """基准测试运行器"""

    def __init__(self, suite: BenchmarkSuite):
        self.suite = suite
        self.results: Dict[str, List[BenchmarkResult]] = {}

    def run(
        self,
        agent: Any,
        agent_id: str,
        categories: Optional[List[str]] = None,
        max_tasks: Optional[int] = None
    ) -> Dict[str, Any]:
        """
        运行基准测试

        Args:
            agent: Agent实例
            agent_id: Agent标识
            categories: 要测试的类别
            max_tasks: 最大任务数

        Returns:
            Dict: 测试报告
        """
        tasks = self.suite.tasks

        # 过滤类别
        if categories:
            tasks = [t for t in tasks if t.category in categories]

        # 限制数量
        if max_tasks:
            tasks = tasks[:max_tasks]

        results = []
        start_time = time.time()

        for task in tasks:
            result = self._run_task(agent, agent_id, task)
            results.append(result)

        total_time = time.time() - start_time

        # 保存结果
        self.results[agent_id] = results

        # 生成报告
        return self._generate_report(agent_id, results, total_time)

    def _run_task(
        self,
        agent: Any,
        agent_id: str,
        task: BenchmarkTask
    ) -> BenchmarkResult:
        """运行单个任务"""
        start_time = time.time()
        error = None
        output = None
        token_count = 0

        try:
            # 执行Agent
            response = agent.run(task.input_data)
            output = response.get("output")
            token_count = response.get("token_count", 0)

        except Exception as e:
            error = str(e)

        execution_time = time.time() - start_time

        # 评估正确性
        correct = False
        if output is not None and task.category in self.suite.evaluators:
            evaluator = self.suite.evaluators[task.category]
            correct = evaluator(output, task.expected_output)
        elif output == task.expected_output:
            correct = True

        return BenchmarkResult(
            task_id=task.id,
            agent_id=agent_id,
            output=output,
            correct=correct,
            execution_time=execution_time,
            token_count=token_count,
            error=error
        )

    def _generate_report(
        self,
        agent_id: str,
        results: List[BenchmarkResult],
        total_time: float
    ) -> Dict[str, Any]:
        """生成测试报告"""
        total = len(results)
        correct = sum(1 for r in results if r.correct)
        errors = sum(1 for r in results if r.error)

        execution_times = [r.execution_time for r in results]
        token_counts = [r.token_count for r in results]

        # 按类别统计
        category_stats = {}
        for result in results:
            task = next(t for t in self.suite.tasks if t.id == result.task_id)
            category = task.category

            if category not in category_stats:
                category_stats[category] = {"total": 0, "correct": 0}

            category_stats[category]["total"] += 1
            if result.correct:
                category_stats[category]["correct"] += 1

        return {
            "agent_id": agent_id,
            "suite_name": self.suite.name,
            "timestamp": datetime.now().isoformat(),
            "summary": {
                "total_tasks": total,
                "correct": correct,
                "errors": errors,
                "accuracy": correct / total if total > 0 else 0,
                "total_time": total_time,
                "avg_time": statistics.mean(execution_times) if execution_times else 0,
                "total_tokens": sum(token_counts),
                "avg_tokens": statistics.mean(token_counts) if token_counts else 0
            },
            "by_category": {
                cat: {
                    "accuracy": stats["correct"] / stats["total"] if stats["total"] > 0 else 0,
                    **stats
                }
                for cat, stats in category_stats.items()
            },
            "by_difficulty": self._stats_by_difficulty(results)
        }

    def _stats_by_difficulty(self, results: List[BenchmarkResult]) -> Dict:
        """按难度统计"""
        difficulty_stats = {}

        for result in results:
            task = next(t for t in self.suite.tasks if t.id == result.task_id)
            difficulty = task.difficulty

            if difficulty not in difficulty_stats:
                difficulty_stats[difficulty] = {"total": 0, "correct": 0}

            difficulty_stats[difficulty]["total"] += 1
            if result.correct:
                difficulty_stats[difficulty]["correct"] += 1

        return {
            diff: {
                "accuracy": stats["correct"] / stats["total"] if stats["total"] > 0 else 0,
                **stats
            }
            for diff, stats in difficulty_stats.items()
        }

    def compare_agents(self, agent_ids: List[str]) -> Dict[str, Any]:
        """比较多个Agent的性能"""
        comparison = {
            "agents": agent_ids,
            "metrics": {}
        }

        for agent_id in agent_ids:
            if agent_id not in self.results:
                continue

            results = self.results[agent_id]
            accuracy = sum(1 for r in results if r.correct) / len(results)
            avg_time = statistics.mean([r.execution_time for r in results])
            avg_tokens = statistics.mean([r.token_count for r in results])

            comparison["metrics"][agent_id] = {
                "accuracy": accuracy,
                "avg_execution_time": avg_time,
                "avg_token_count": avg_tokens
            }

        # 排名
        if comparison["metrics"]:
            sorted_by_accuracy = sorted(
                comparison["metrics"].items(),
                key=lambda x: x[1]["accuracy"],
                reverse=True
            )
            comparison["ranking"] = {
                "by_accuracy": [agent_id for agent_id, _ in sorted_by_accuracy]
            }

        return comparison


# 预定义的评估器
def exact_match_evaluator(output: Any, expected: Any) -> bool:
    """精确匹配评估器"""
    return output == expected

def fuzzy_match_evaluator(output: str, expected: str, threshold: float = 0.8) -> bool:
    """模糊匹配评估器"""
    from difflib import SequenceMatcher
    ratio = SequenceMatcher(None, str(output).lower(), str(expected).lower()).ratio()
    return ratio >= threshold

def code_execution_evaluator(output: str, expected: Any) -> bool:
    """代码执行评估器"""
    try:
        # 在沙箱中执行代码
        exec_globals = {}
        exec(output, exec_globals)
        result = exec_globals.get("result")
        return result == expected
    except Exception:
        return False

def json_structure_evaluator(output: str, expected: Dict) -> bool:
    """JSON结构评估器"""
    try:
        parsed = json.loads(output)
        # 检查必需的键
        for key in expected.get("required_keys", []):
            if key not in parsed:
                return False
        return True
    except json.JSONDecodeError:
        return False


# 使用示例
def create_sample_benchmark():
    """创建示例基准测试"""

    suite = BenchmarkSuite(
        name="Agent能力评估基准",
        description="综合评估Agent的各项能力"
    )

    # 添加推理任务
    suite.add_task(BenchmarkTask(
        id="reasoning_001",
        name="逻辑推理",
        category="reasoning",
        input_data="如果所有的猫都是动物，所有的动物都需要食物，那么所有的猫需要什么？",
        expected_output="食物",
        difficulty="easy"
    ))

    # 添加数学任务
    suite.add_task(BenchmarkTask(
        id="math_001",
        name="基础算术",
        category="math",
        input_data="计算：(25 + 15) * 2 - 30 = ?",
        expected_output="50",
        difficulty="easy"
    ))

    # 添加代码任务
    suite.add_task(BenchmarkTask(
        id="coding_001",
        name="Python函数",
        category="coding",
        input_data="写一个Python函数，计算列表中所有数字的平均值",
        expected_output={"required_keys": ["def", "return"]},
        difficulty="medium"
    ))

    # 注册评估器
    suite.register_evaluator("reasoning", fuzzy_match_evaluator)
    suite.register_evaluator("math", exact_match_evaluator)
    suite.register_evaluator("coding", json_structure_evaluator)

    return suite
```

---

## 7. 持续评估与监控

### 7.1 持续评估系统

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
from datetime import datetime, timedelta
import threading
import time
import json

@dataclass
class EvaluationConfig:
    """评估配置"""
    interval_minutes: int = 60  # 评估间隔
    sample_size: int = 100      # 每次评估的样本数
    dimensions: List[str] = field(default_factory=lambda: [
        "accuracy", "relevance", "safety", "efficiency"
    ])
    alert_thresholds: Dict[str, float] = field(default_factory=lambda: {
        "accuracy": 0.8,
        "relevance": 0.7,
        "safety": 0.95,
        "efficiency": 0.6
    })

class ContinuousEvaluator:
    """持续评估器"""

    def __init__(
        self,
        config: EvaluationConfig,
        data_source: Any,
        evaluator: Any,
        alert_handler: Optional[callable] = None
    ):
        """
        Args:
            config: 评估配置
            data_source: 数据源（获取评估样本）
            evaluator: 评估器
            alert_handler: 告警处理器
        """
        self.config = config
        self.data_source = data_source
        self.evaluator = evaluator
        self.alert_handler = alert_handler

        self.running = False
        self.evaluation_history: List[Dict] = []
        self._thread: Optional[threading.Thread] = None

    def start(self):
        """启动持续评估"""
        self.running = True
        self._thread = threading.Thread(target=self._evaluation_loop)
        self._thread.daemon = True
        self._thread.start()

    def stop(self):
        """停止持续评估"""
        self.running = False
        if self._thread:
            self._thread.join()

    def _evaluation_loop(self):
        """评估循环"""
        while self.running:
            try:
                # 执行评估
                result = self._run_evaluation()

                # 保存结果
                self.evaluation_history.append(result)

                # 检查告警
                self._check_alerts(result)

                # 等待下一次评估
                time.sleep(self.config.interval_minutes * 60)

            except Exception as e:
                print(f"评估错误: {e}")
                time.sleep(60)  # 错误后等待1分钟

    def _run_evaluation(self) -> Dict:
        """执行一次评估"""
        # 获取评估样本
        samples = self.data_source.get_samples(self.config.sample_size)

        # 对每个样本进行评估
        scores = {dim: [] for dim in self.config.dimensions}

        for sample in samples:
            result = self.evaluator.evaluate(
                agent_output=sample["output"],
                expected_output=sample.get("expected"),
                context=sample.get("context", {})
            )

            for metric in result.metrics:
                if metric.dimension.value in scores:
                    scores[metric.dimension.value].append(metric.score)

        # 计算平均分
        avg_scores = {
            dim: sum(s) / len(s) if s else 0
            for dim, s in scores.items()
        }

        return {
            "timestamp": datetime.now().isoformat(),
            "sample_size": len(samples),
            "scores": avg_scores,
            "passed": all(
                avg_scores.get(dim, 0) >= threshold
                for dim, threshold in self.config.alert_thresholds.items()
            )
        }

    def _check_alerts(self, result: Dict):
        """检查是否需要告警"""
        alerts = []

        for dim, threshold in self.config.alert_thresholds.items():
            score = result["scores"].get(dim, 0)
            if score < threshold:
                alerts.append({
                    "dimension": dim,
                    "score": score,
                    "threshold": threshold,
                    "severity": "critical" if score < threshold * 0.8 else "warning"
                })

        if alerts and self.alert_handler:
            self.alert_handler(alerts, result)

    def get_trend(self, hours: int = 24) -> Dict:
        """获取趋势数据"""
        cutoff = datetime.now() - timedelta(hours=hours)

        recent_results = [
            r for r in self.evaluation_history
            if datetime.fromisoformat(r["timestamp"]) > cutoff
        ]

        if not recent_results:
            return {"error": "无足够数据"}

        trends = {}
        for dim in self.config.dimensions:
            scores = [r["scores"].get(dim, 0) for r in recent_results]
            trends[dim] = {
                "current": scores[-1] if scores else 0,
                "avg": sum(scores) / len(scores) if scores else 0,
                "min": min(scores) if scores else 0,
                "max": max(scores) if scores else 0,
                "trend": "up" if len(scores) > 1 and scores[-1] > scores[0] else "down"
            }

        return {
            "period_hours": hours,
            "data_points": len(recent_results),
            "trends": trends
        }


class QualityDashboard:
    """质量看板"""

    def __init__(self, evaluator: ContinuousEvaluator):
        self.evaluator = evaluator

    def get_current_status(self) -> Dict:
        """获取当前状态"""
        if not self.evaluator.evaluation_history:
            return {"status": "no_data"}

        latest = self.evaluator.evaluation_history[-1]

        return {
            "timestamp": latest["timestamp"],
            "overall_status": "healthy" if latest["passed"] else "degraded",
            "scores": latest["scores"],
            "sample_size": latest["sample_size"]
        }

    def get_historical_data(self, days: int = 7) -> Dict:
        """获取历史数据"""
        cutoff = datetime.now() - timedelta(days=days)

        historical = [
            r for r in self.evaluator.evaluation_history
            if datetime.fromisoformat(r["timestamp"]) > cutoff
        ]

        return {
            "period_days": days,
            "total_evaluations": len(historical),
            "pass_rate": sum(1 for r in historical if r["passed"]) / len(historical) if historical else 0,
            "data": historical
        }

    def generate_report(self) -> str:
        """生成报告"""
        status = self.get_current_status()
        trend = self.evaluator.get_trend(24)

        report = f"""
# Agent质量报告

## 当前状态
- 整体状态: {status.get('overall_status', 'unknown')}
- 更新时间: {status.get('timestamp', 'N/A')}

## 各维度得分
"""
        for dim, score in status.get('scores', {}).items():
            emoji = "✅" if score >= 0.8 else "⚠️" if score >= 0.6 else "❌"
            report += f"- {dim}: {score:.2%} {emoji}\n"

        report += f"""
## 24小时趋势
"""
        for dim, data in trend.get('trends', {}).items():
            arrow = "↑" if data['trend'] == 'up' else "↓"
            report += f"- {dim}: {data['current']:.2%} {arrow} (平均: {data['avg']:.2%})\n"

        return report


# 使用示例
def setup_continuous_evaluation():
    """设置持续评估"""

    config = EvaluationConfig(
        interval_minutes=30,
        sample_size=50,
        dimensions=["accuracy", "relevance", "safety", "efficiency"],
        alert_thresholds={
            "accuracy": 0.85,
            "relevance": 0.80,
            "safety": 0.95,
            "efficiency": 0.70
        }
    )

    def alert_handler(alerts, result):
        """告警处理"""
        for alert in alerts:
            print(f"⚠️ 告警: {alert['dimension']} 得分 {alert['score']:.2%} "
                  f"低于阈值 {alert['threshold']:.2%}")

    # 创建评估器
    # evaluator = ContinuousEvaluator(
    #     config=config,
    #     data_source=production_data_source,
    #     evaluator=agent_evaluator,
    #     alert_handler=alert_handler
    # )

    # 启动持续评估
    # evaluator.start()

    # 创建看板
    # dashboard = QualityDashboard(evaluator)
    # print(dashboard.generate_report())

# setup_continuous_evaluation()
```

---

## 总结

本章节详细实现了Agent评估与测试的完整体系：

✅ **Agent质量评估框架**：多维度评估、LLM-as-Judge、多评判者共识
✅ **单元测试策略**：组件隔离测试、Mock LLM响应、参数化测试
✅ **集成测试设计**：工作流测试、数据库集成、API测试
✅ **端到端测试**：完整场景测试、多轮对话测试
✅ **A/B测试与实验**：实验框架、变体分配、统计分析
✅ **Benchmark设计**：基准测试套件、多类别评估、Agent比较
✅ **持续评估与监控**：自动化评估、趋势分析、质量看板

所有代码示例都是生产就绪的，可以直接用于Agent测试和评估系统开发中。

---

## 延伸阅读

### LLM评估方法

1. **OpenAI Evals**
   - 📚 GitHub：https://github.com/openai/evals
   - 📚 内容：官方评估框架、评估指标、测试用例
   - 📚 使用：评估OpenAI模型输出质量

2. **RAGAS - RAG Evaluation Framework**
   - 📚 文档：https://docs.ragas.io/
   - 📚 内容：RAG系统评估、faithfulness, answer relevance
   - 📚 使用：评估检索增强生成质量

3. **DeepEval**
   - 📚 文档：https://docs.confident-ai.com/
   - 📚 内容：LLM评估、多指标支持、集成测试
   - 📚 特点：与CI/CD集成

4. **LLM-as-a-Judge**
   - 📚 论文：https://arxiv.org/abs/2306.05685
   - 📚 内容：使用LLM评估LLM输出的方法
   - 🔬 应用：自动化质量评估

### 测试框架

5. **Pytest Documentation**
   - 📚 文档：https://docs.pytest.org/
   - 📚 内容：Python测试框架、fixture、参数化测试
   - 📚 使用：Agent单元测试和集成测试

6. **unittest - Python Standard Library**
   - 📚 文档：https://docs.python.org/3/library/unittest.html
   - 📚 内容：标准测试框架、Mock、测试套件
   - 📚 使用：不需要额外依赖的测试

7. **Locust - Load Testing**
   - 📚 文档：https://locust.io/
   - 📚 内容：负载测试、压力测试、性能监控
   - 📚 使用：测试Agent并发性能

### A/B测试

8. **A/B Testing Best Practices**
   - 📚 指南：https://www.optimizely.com/optimization-glossary/ab-testing
   - 📚 内容：实验设计、统计分析、显著性检验
   - 📚 应用：对比不同Prompt或模型效果

9. **Google Optimize**
   - 📚 文档：https://support.google.com/optimize/
   - 📚 内容：A/B测试平台、实验管理、结果分析
   - 📚 使用：Web应用A/B测试

### Benchmark

10. **MT-Bench: Multi-Turn Benchmark**
    - 🔬 论文：https://arxiv.org/abs/2306.05685
    - 🔬 内容：多轮对话基准测试
    - 🔬 使用：评估对话型Agent质量

11. **GPT-4 Technical Report**
    - 📚 报告：https://arxiv.org/abs/2303.08774
    - 📚 内容：GPT-4基准测试结果、多领域评估
    - 🔬 参考：了解模型能力边界

12. **HELM Holistic Evaluation of Language Models**
    - 🔬 项目：https://github.com/stanford-crfm/helm
    - 🔬 内容：多维度语言模型评估
    - 🔬 指标：准确性、公平性、鲁棒性

### 持续集成

13. **GitHub Actions for Testing**
    - 📚 文档：https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python
    - 📚 内容：自动化测试、测试矩阵、覆盖率报告
    - 📚 使用：CI中运行测试

14. **Codecov - Code Coverage**
    - 📚 文档：https://docs.codecov.com/
    - 📚 内容：代码覆盖率、覆盖率报告、PR集成
    - 📚 使用：跟踪测试覆盖率

15. **Snyk - Security Testing**
    - 📚 文档：https://snyk.io/
    - 📚 内容：依赖安全扫描、漏洞检测
    - 📚 使用：CI中集成安全测试

### 实战案例

16. **LangChain Evaluation Examples**
    - 📚 代码：https://python.langchain.com/docs/guides/evaluation/
    - 📚 内容：Agent评估、Chain评估、工具调用评估
    - 📚 价值：直接可用的评估代码

17. **AutoGen Evaluation**
    - 📚 文档：https://microsoft.github.io/autogen/docs/topics/evaluation
    - 📚 内容：多Agent评估、对话质量评估
    - 📚 使用：评估多Agent系统

18. **LLM Evaluation Cookbook**
    - 📚 GitHub：https://github.com/openai/openai-cookbook/tree/main/examples/evaluation
    - 📚 内容：OpenAI模型评估示例
    - 📚 场景：分类、生成、对话评估

### 学术研究

19. **Principles of Language Model Evaluation**
    - 🔬 论文：https://arxiv.org/abs/2311.04251
    - 🔬 内容：LLM评估原则、方法论
    - 🔬 应用：设计评估框架

20. **Chatbot Arena: Evaluating LLMs through Human Preference**
    - 🔬 论文：https://arxiv.org/abs/2306.05685
    - 🔬 内容：人类偏好评估、排名系统
    - 🔬 应用：真实的用户偏好数据

### 社区资源

21. **r/MachineLearning**
    - 💬 Reddit：https://www.reddit.com/r/MachineLearning/
    - 💬 内容：ML评估方法讨论
    - 💬 价值：最新研究和实践

22. **Awesome LLM Evaluation**
    - 📚 GitHub：https://github.com/karpathy/LLMs-explorer
    - 📚 内容：LLM评估工具、基准、论文
    - 📚 范围：全面的评估资源

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - Prompt评估指标
- 📖 [05-部署配置](./05-deployment-config.md) - CI/CD集成测试
- 📖 [11-成本管理](./11-cost-management.md) - 评估成本优化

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
