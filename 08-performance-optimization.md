# Agent性能优化最佳实践

## 目录

- [x] 1. Token优化策略
- [x] 2. 延迟优化
- [x] 3. 批处理技术
- [x] 4. 缓存策略
- [x] 5. 并发控制
- [x] 6. 流式响应优化

---

## 1. Token优化策略

### 1.1 Token计数与预估

#### 方法论
Token优化是降低成本和提高性能的核心策略：
- **精确计数**：准确计算输入/输出的Token数量
- **提前预估**：在调用API前预估成本
- **动态调整**：根据预算动态调整模型和参数
- **分层使用**：简单任务用小模型，复杂任务用大模型
- **上下文压缩**：保留关键信息，移除冗余内容

#### 实现代码

```python
from typing import Dict, List, Optional, Tuple, Any
from dataclasses import dataclass, field
from enum import Enum
import tiktoken
import json
import re
from datetime import datetime

class ModelProvider(Enum):
    """模型提供商"""
    OPENAI = "openai"
    ANTHROPIC = "anthropic"
    GOOGLE = "google"

class ModelTier(Enum):
    """模型层级"""
    MINI = "mini"      # 最小模型，最便宜
    STANDARD = "standard"  # 标准模型
    PRO = "pro"        # 专业模型，质量最高

@dataclass
class ModelConfig:
    """模型配置"""
    provider: ModelProvider
    model_name: str
    tier: ModelTier
    max_tokens: int
    input_cost_per_1k: float  # 每1K输入Token成本（美元）
    output_cost_per_1k: float  # 每1K输出Token成本（美元）
    context_window: int
    supports_streaming: bool = True
    supports_function_calling: bool = True

    @property
    def cost_factor(self) -> float:
        """成本因子（用于模型选择）"""
        return (self.input_cost_per_1k + self.output_cost_per_1k)

# 预定义模型配置
MODEL_CONFIGS = {
    "gpt-4o-mini": ModelConfig(
        provider=ModelProvider.OPENAI,
        model_name="gpt-4o-mini",
        tier=ModelTier.MINI,
        max_tokens=128000,
        input_cost_per_1k=0.00015,
        output_cost_per_1k=0.0006,
        context_window=128000
    ),
    "gpt-4o": ModelConfig(
        provider=ModelProvider.OPENAI,
        model_name="gpt-4o",
        tier=ModelTier.STANDARD,
        max_tokens=128000,
        input_cost_per_1k=0.005,
        output_cost_per_1k=0.015,
        context_window=128000
    ),
    "gpt-4-turbo": ModelConfig(
        provider=ModelProvider.OPENAI,
        model_name="gpt-4-turbo",
        tier=ModelTier.PRO,
        max_tokens=128000,
        input_cost_per_1k=0.01,
        output_cost_per_1k=0.03,
        context_window=128000
    ),
    "claude-3-5-haiku": ModelConfig(
        provider=ModelProvider.ANTHROPIC,
        model_name="claude-3-5-haiku",
        tier=ModelTier.MINI,
        max_tokens=200000,
        input_cost_per_1k=0.00025,
        output_cost_per_1k=0.00125,
        context_window=200000
    ),
    "claude-3-5-sonnet": ModelConfig(
        provider=ModelProvider.ANTHROPIC,
        model_name="claude-3-5-sonnet",
        tier=ModelTier.STANDARD,
        max_tokens=200000,
        input_cost_per_1k=0.003,
        output_cost_per_1k=0.015,
        context_window=200000
    ),
    "claude-3-5-opus": ModelConfig(
        provider=ModelProvider.ANTHROPIC,
        model_name="claude-3-5-opus",
        tier=ModelTier.PRO,
        max_tokens=200000,
        input_cost_per_1k=0.015,
        output_cost_per_1k=0.075,
        context_window=200000
    )
}

@dataclass
class TokenCount:
    """Token计数结果"""
    input_tokens: int
    output_tokens: int = 0
    total_tokens: int = field(init=False)

    def __post_init__(self):
        self.total_tokens = self.input_tokens + self.output_tokens

    @property
    def estimated_cost(self, model_config: ModelConfig) -> float:
        """预估成本（美元）"""
        input_cost = (self.input_tokens / 1000) * model_config.input_cost_per_1k
        output_cost = (self.output_tokens / 1000) * model_config.output_cost_per_1k
        return input_cost + output_cost

class TokenCounter:
    """Token计数器"""

    def __init__(self, default_model: str = "gpt-4o"):
        """
        Args:
            default_model: 默认模型名称
        """
        self.default_model = default_model
        self.encoders = {}

    def _get_encoder(self, model_name: str):
        """获取tokenizer"""
        if model_name not in self.encoders:
            # OpenAI模型使用tiktoken
            if model_name.startswith("gpt"):
                self.encoders[model_name] = tiktoken.encoding_for_model(model_name)
            else:
                # 其他模型使用cl100k_base作为近似
                self.encoders[model_name] = tiktoken.get_encoding("cl100k_base")
        return self.encoders[model_name]

    def count_tokens(self, text: str, model: str = None) -> int:
        """
        计算文本的Token数量

        Args:
            text: 待计数的文本
            model: 模型名称（用于选择tokenizer）

        Returns:
            int: Token数量
        """
        model = model or self.default_model
        encoder = self._get_encoder(model)
        return len(encoder.encode(text))

    def count_messages_tokens(
        self,
        messages: List[Dict[str, str]],
        model: str = None
    ) -> int:
        """
        计算消息列表的Token数量

        Args:
            messages: 消息列表
            model: 模型名称

        Returns:
            int: Token数量
        """
        model = model or self.default_model
        encoder = self._get_encoder(model)

        # 计算每条消息的Token数
        total = 0
        for message in messages:
            # 每条消息有一定的overhead（角色标记等）
            total += 4  # 消息格式开销
            total += len(encoder.encode(message.get("role", "")))
            total += len(encoder.encode(message.get("content", "")))

        # 整个对话的回复overhead
        total += 3  # 对话结束标记

        return total

    def estimate_completion_cost(
        self,
        prompt: str,
        expected_output_length: int = 0,
        model: str = None
    ) -> Dict[str, Any]:
        """
        预估完成成本

        Args:
            prompt: 输入提示词
            expected_output_length: 期望的输出Token长度（0表示保守估计）
            model: 模型名称

        Returns:
            Dict: 包含token数和成本信息
        """
        model = model or self.default_model
        config = MODEL_CONFIGS.get(model)

        if not config:
            raise ValueError(f"Unknown model: {model}")

        input_tokens = self.count_tokens(prompt, model)

        # 如果没有指定输出长度，使用保守估计（输入的1/3）
        if expected_output_length == 0:
            expected_output_length = input_tokens // 3

        token_count = TokenCount(
            input_tokens=input_tokens,
            output_tokens=expected_output_length
        )

        cost = token_count.estimated_cost(config)

        return {
            "model": model,
            "input_tokens": input_tokens,
            "estimated_output_tokens": expected_output_length,
            "total_tokens": token_count.total_tokens,
            "estimated_cost": cost,
            "cost_breakdown": {
                "input_cost": (input_tokens / 1000) * config.input_cost_per_1k,
                "output_cost": (expected_output_length / 1000) * config.output_cost_per_1k
            }
        }

# 使用示例
def example_token_counting():
    """Token计数示例"""
    counter = TokenCounter()

    # 简单文本计数
    text = "你好，世界！这是一个测试。"
    tokens = counter.count_tokens(text, "gpt-4o")
    print(f"文本: {text}")
    print(f"Token数: {tokens}")

    # 消息计数
    messages = [
        {"role": "system", "content": "你是一个有用的助手。"},
        {"role": "user", "content": "解释什么是人工智能。"}
    ]
    msg_tokens = counter.count_messages_tokens(messages, "gpt-4o")
    print(f"\n消息Token数: {msg_tokens}")

    # 成本预估
    prompt = "请详细解释机器学习的基本概念，包括监督学习、无监督学习和强化学习的区别。"
    cost_estimate = counter.estimate_completion_cost(prompt, expected_output_length=500)
    print(f"\n成本预估:")
    print(f"  模型: {cost_estimate['model']}")
    print(f"  输入Tokens: {cost_estimate['input_tokens']}")
    print(f"  预估输出Tokens: {cost_estimate['estimated_output_tokens']}")
    print(f"  总Tokens: {cost_estimate['total_tokens']}")
    print(f"  预估成本: ${cost_estimate['estimated_cost']:.6f}")

if __name__ == "__main__":
    example_token_counting()
```

### 1.2 Prompt压缩与优化

```python
from typing import Dict, List, Optional, Callable, Any
from dataclasses import dataclass, field
import re
import json
from difflib import SequenceMatcher

@dataclass
class CompressionResult:
    """压缩结果"""
    original_tokens: int
    compressed_tokens: int
    compressed_text: str
    compression_ratio: float = field(init=False)
    preserved_meaning: float = 0.0  # 语义保留度评分

    def __post_init__(self):
        if self.original_tokens > 0:
            self.compression_ratio = 1 - (self.compressed_tokens / self.original_tokens)

class PromptCompressor:
    """Prompt压缩器"""

    def __init__(self, model: str = "gpt-4o"):
        """
        Args:
            model: 默认模型
        """
        self.model = model
        self.token_counter = TokenCounter(model)
        self.compression_rules = self._build_compression_rules()

    def _build_compression_rules(self) -> List[Dict[str, Any]]:
        """构建压缩规则"""
        return [
            {
                "name": "remove_explanation",
                "pattern": r"## 这里的?解释?是?[：:]?\s*\n+(.*?)(?=\n##|\Z)",
                "replacement": "",  # 移除解释部分
                "description": "移除详细的解释段落"
            },
            {
                "name": "compress_whitespace",
                "pattern": r"\n{3,}",  # 3个以上连续换行
                "replacement": "\n\n",
                "description": "压缩多余空行"
            },
            {
                "name": "remove_redundant_prefix",
                "pattern": r"^(请注意|请记住|需要注意的是)[：:，]\s*",
                "replacement": "",
                "description": "移除冗余的前缀"
            },
            {
                "name": "shorten_examples",
                "pattern": r"(例子|示例)\d+[:：]\s*\n+([\s\S]{100,}?)(?=\n|$)",
                "replacement": self._shorten_example,
                "description": "缩短过长的例子"
            }
        ]

    def _shorten_example(self, match):
        """缩短示例内容"""
        example = match.group(2)
        if len(example) > 200:
            # 保留前50和后50字符
            return f"示例: {example[:50]}...{example[-50:]}\n"
        return match.group(0)

    def apply_rule_compression(self, prompt: str) -> CompressionResult:
        """
        应用规则压缩

        Args:
            prompt: 原始Prompt

        Returns:
            CompressionResult: 压缩结果
        """
        original_tokens = self.token_counter.count_tokens(prompt, self.model)
        compressed = prompt

        for rule in self.compression_rules:
            pattern = rule["pattern"]
            replacement = rule["replacement"]

            if callable(replacement):
                compressed = re.sub(pattern, replacement, compressed, flags=re.MULTILINE | re.DOTALL)
            else:
                compressed = re.sub(pattern, replacement, compressed, flags=re.MULTILINE)

        compressed_tokens = self.token_counter.count_tokens(compressed, self.model)

        # 计算语义相似度
        preserved_meaning = self._calculate_similarity(prompt, compressed)

        return CompressionResult(
            original_tokens=original_tokens,
            compressed_tokens=compressed_tokens,
            compressed_text=compressed,
            preserved_meaning=preserved_meaning
        )

    def semantic_compression(
        self,
        prompt: str,
        target_ratio: float = 0.5,
        llm_client: Any = None
    ) -> CompressionResult:
        """
        语义压缩（使用LLM重写）

        Args:
            prompt: 原始Prompt
            target_ratio: 目标压缩比例（0.5表示压缩到50%）
            llm_client: LLM客户端（需要实现）

        Returns:
            CompressionResult: 压缩结果
        """
        original_tokens = self.token_counter.count_tokens(prompt, self.model)

        if llm_client is None:
            raise ValueError("LLM client is required for semantic compression")

        # 构建压缩指令
        compression_prompt = f"""请压缩以下指令，保持所有关键要求和约束，使用更简洁的语言表达。

要求：
1. 保留所有必要的约束条件
2. 保留所有输出格式要求
3. 移除冗余的说明和示例
4. 目标长度约为原文的{int(target_ratio * 100)}%

原始指令：
{prompt}

压缩后的指令："""

        # 调用LLM进行压缩
        response = llm_client.chat(
            model="gpt-4o-mini",  # 使用小模型压缩
            messages=[{"role": "user", "content": compression_prompt}],
            max_tokens=int(original_tokens * target_ratio * 1.5)  # 给予一定余量
        )

        compressed = response.content
        compressed_tokens = self.token_counter.count_tokens(compressed, self.model)
        preserved_meaning = self._calculate_similarity(prompt, compressed)

        return CompressionResult(
            original_tokens=original_tokens,
            compressed_tokens=compressed_tokens,
            compressed_text=compressed,
            preserved_meaning=preserved_meaning
        )

    def _calculate_similarity(self, text1: str, text2: str) -> float:
        """计算文本相似度（0-1）"""
        # 使用简单的字符相似度作为近似
        matcher = SequenceMatcher(None, text1, text2)
        return matcher.ratio()

    def compress(self, prompt: str, method: str = "rule") -> CompressionResult:
        """
        压缩Prompt

        Args:
            prompt: 原始Prompt
            method: 压缩方法（rule/semantic/hybrid）

        Returns:
            CompressionResult: 压缩结果
        """
        if method == "rule":
            return self.apply_rule_compression(prompt)
        elif method == "semantic":
            return self.semantic_compression(prompt)
        elif method == "hybrid":
            # 先应用规则压缩，再语义压缩
            rule_result = self.apply_rule_compression(prompt)
            if rule_result.compressed_tokens < rule_result.original_tokens * 0.8:
                # 如果规则压缩已经达到20%以上，直接返回
                return rule_result
            else:
                # 否则进行语义压缩
                return self.semantic_compression(rule_result.compressed_text)
        else:
            raise ValueError(f"Unknown compression method: {method}")

# 使用示例
def example_prompt_compression():
    """Prompt压缩示例"""
    compressor = PromptCompressor()

    long_prompt = """# 用户画像

你是一个专业的数据分析助手。请注意，你是为一家电子商务公司服务的，公司名称叫TechMart。

## 你的身份
- 你有5年数据分析经验，精通Python、SQL和机器学习
- 你专注于业务洞察和数据驱动的决策支持
- 你擅长将复杂的数据结果转化为可理解的商业建议

## 你的专业领域
- 数据清洗和预处理
- 探索性数据分析（EDA）
- 统计分析和假设检验
- 数据可视化和报告生成
- 预测建模和A/B测试

## 你的沟通风格
- 优先使用中文回答
- 对于技术术语提供简短解释
- 使用图表和可视化辅助说明
- 提供可执行的行动建议

## 约束条件
- 必须基于数据得出结论，不能编造
- 数据不足时，明确告知需要哪些额外信息
- 建议的数据处理方案必须可执行
- 对于不确定的结论，标注置信度

现在，请分析以下销售数据..."""

    print("=== 规则压缩 ===")
    rule_result = compressor.apply_rule_compression(long_prompt)
    print(f"原始Tokens: {rule_result.original_tokens}")
    print(f"压缩后Tokens: {rule_result.compressed_tokens}")
    print(f"压缩比例: {rule_result.compression_ratio * 100:.1f}%")
    print(f"语义保留度: {rule_result.preserved_meaning * 100:.1f}%")
    print(f"\n压缩后的Prompt:\n{rule_result.compressed_text[:300]}...")

if __name__ == "__main__":
    example_prompt_compression()
```

### 1.3 动态模型选择

```python
from typing import Dict, List, Optional, Tuple, Any
from dataclasses import dataclass, field
from enum import Enum
import time

class TaskComplexity(Enum):
    """任务复杂度"""
    LOW = "low"          # 简单任务（问答、分类）
    MEDIUM = "medium"      # 中等任务（解释、总结）
    HIGH = "high"         # 复杂任务（推理、代码生成）
    CRITICAL = "critical"  # 关键任务（重要决策、复杂分析）

@dataclass
class TaskRequirement:
    """任务需求"""
    complexity: TaskComplexity
    requires_reasoning: bool = False
    requires_code_generation: bool = False
    requires_function_calling: bool = False
    requires_large_context: bool = False
    quality_preference: str = "balanced"  # speed/cost/quality
    max_latency_ms: Optional[int] = None
    budget_limit_cents: Optional[float] = None

@dataclass
class ModelSelectionResult:
    """模型选择结果"""
    selected_model: str
    reason: str
    estimated_cost: float
    estimated_latency_ms: int
    confidence: float  # 选择此模型的置信度

class DynamicModelSelector:
    """动态模型选择器"""

    def __init__(self, budget_per_task_cents: float = 1.0):
        """
        Args:
            budget_per_task_cents: 每个任务的预算（美分）
        """
        self.budget = budget_per_task_cents
        self.model_configs = MODEL_CONFIGS

        # 预估各模型的延迟（毫秒）
        self.latency_estimates = {
            "gpt-4o-mini": 500,     # 最快
            "gpt-4o": 1500,
            "gpt-4-turbo": 2000,
            "claude-3-5-haiku": 600,
            "claude-3-5-sonnet": 1800,
            "claude-3-5-opus": 3000    # 最慢但质量最高
        }

        # 各模型的能力评分
        self.capability_scores = {
            "gpt-4o-mini": {"reasoning": 0.6, "code": 0.7, "context": 0.8},
            "gpt-4o": {"reasoning": 0.8, "code": 0.8, "context": 0.9},
            "gpt-4-turbo": {"reasoning": 0.9, "code": 0.9, "context": 0.9},
            "claude-3-5-haiku": {"reasoning": 0.6, "code": 0.6, "context": 0.9},
            "claude-3-5-sonnet": {"reasoning": 0.85, "code": 0.85, "context": 0.95},
            "claude-3-5-opus": {"reasoning": 0.95, "code": 0.95, "context": 0.95}
        }

    def analyze_task(
        self,
        task_description: str,
        token_count: int
    ) -> TaskRequirement:
        """
        分析任务复杂度

        Args:
            task_description: 任务描述
            token_count: 预估Token数量

        Returns:
            TaskRequirement: 任务需求
        """
        # 基于关键词分析
        keywords = {
            TaskComplexity.LOW: ["问答", "翻译", "分类", "简单", "问答"],
            TaskComplexity.MEDIUM: ["解释", "总结", "分析", "提取", "概述"],
            TaskComplexity.HIGH: ["推理", "推理", "代码", "生成", "设计", "实现"],
            TaskComplexity.CRITICAL: ["决策", "战略", "复杂", "系统", "架构"]
        }

        complexity = TaskComplexity.MEDIUM
        max_matches = 0

        for comp, words in keywords.items():
            matches = sum(1 for word in words if word in task_description)
            if matches > max_matches:
                max_matches = matches
                complexity = comp

        # 基于Token数量调整
        if token_count > 10000:
            complexity = max(complexity, TaskComplexity.HIGH)

        requires_reasoning = any(word in task_description for word in ["推理", "逻辑", "推导"])
        requires_code = any(word in task_description for word in ["代码", "程序", "实现", "函数"])
        requires_function = any(word in task_description for word in ["工具", "API", "调用"])
        requires_context = token_count > 8000

        return TaskRequirement(
            complexity=complexity,
            requires_reasoning=requires_reasoning,
            requires_code_generation=requires_code,
            requires_function_calling=requires_function,
            requires_large_context=requires_context
        )

    def score_models(
        self,
        requirement: TaskRequirement,
        input_tokens: int
    ) -> Dict[str, float]:
        """
        为各模型评分

        Args:
            requirement: 任务需求
            input_tokens: 输入Token数

        Returns:
            Dict: 模型名称到评分的映射
        """
        scores = {}

        for model_name, config in self.model_configs.items():
            score = 0.0
            reasons = []

            # 1. 能力匹配度（40%权重）
            capability = self.capability_scores[model_name]
            capability_score = 0.0

            if requirement.requires_reasoning:
                capability_score += capability["reasoning"] * 0.4
                reasons.append(f"推理能力: {capability['reasoning']}")
            if requirement.requires_code_generation:
                capability_score += capability["code"] * 0.4
                reasons.append(f"代码能力: {capability['code']}")
            if requirement.requires_large_context:
                capability_score += capability["context"] * 0.2

            score += capability_score

            # 2. 成本考虑（30%权重）
            cost = (input_tokens / 1000) * config.input_cost_per_1k
            if self.budget and cost > self.budget:
                score *= 0.3  # 超出预算大幅降低评分
                reasons.append(f"超出预算")
            else:
                # 成本越低越好
                cost_score = max(0, 1 - (cost / (self.budget or 1.0)))
                score += cost_score * 0.3
                reasons.append(f"成本分数: {cost_score:.2f}")

            # 3. 延迟考虑（20%权重）
            latency = self.latency_estimates[model_name]
            if requirement.max_latency_ms and latency > requirement.max_latency_ms:
                score *= 0.5  # 延迟超限降低评分
                reasons.append(f"延迟超限")
            else:
                latency_score = 1 - (latency / 5000)  # 5000ms为基准
                score += latency_score * 0.2
                reasons.append(f"延迟分数: {latency_score:.2f}")

            # 4. 层级偏好（10%权重）
            tier_bonus = {
                ModelTier.MINI: 1.0,
                ModelTier.STANDARD: 0.8,
                ModelTier.PRO: 0.6
            }
            if requirement.quality_preference == "cost":
                tier_multiplier = tier_bonus[config.tier]
            elif requirement.quality_preference == "quality":
                tier_multiplier = 1.0 / tier_bonus[config.tier]
            else:  # balanced
                tier_multiplier = 1.0

            score += tier_multiplier * 0.1

            scores[model_name] = score

        return scores

    def select_model(
        self,
        task_description: str,
        input_tokens: int,
        preference: str = "balanced"
    ) -> ModelSelectionResult:
        """
        选择最佳模型

        Args:
            task_description: 任务描述
            input_tokens: 输入Token数量
            preference: 偏好（speed/cost/quality/balanced）

        Returns:
            ModelSelectionResult: 选择结果
        """
        # 分析任务需求
        requirement = self.analyze_task(task_description, input_tokens)
        requirement.quality_preference = preference

        # 为各模型评分
        scores = self.score_models(requirement, input_tokens)

        # 选择最高分模型
        best_model = max(scores.items(), key=lambda x: x[1])
        model_name = best_model[0]
        score = best_model[1]

        config = self.model_configs[model_name]
        estimated_cost = (input_tokens / 1000) * config.input_cost_per_1k
        estimated_latency = self.latency_estimates[model_name]

        # 生成选择理由
        reasons = []
        if config.tier == ModelTier.MINI:
            reasons.append("选择Mini模型以优化成本和速度")
        elif config.tier == ModelTier.PRO:
            reasons.append("选择Pro模型以确保最高质量")

        if preference == "cost":
            reasons.append("优先考虑成本优化")
        elif preference == "quality":
            reasons.append("优先考虑输出质量")
        elif preference == "speed":
            reasons.append("优先考虑响应速度")

        return ModelSelectionResult(
            selected_model=model_name,
            reason="; ".join(reasons),
            estimated_cost=estimated_cost,
            estimated_latency_ms=estimated_latency,
            confidence=score
        )

# 使用示例
def example_model_selection():
    """模型选择示例"""
    selector = DynamicModelSelector(budget_per_task_cents=0.5)

    # 示例1：简单问答
    print("=== 示例1：简单问答 ===")
    result1 = selector.select_model(
        task_description="翻译以下句子成英文",
        input_tokens=100,
        preference="cost"
    )
    print(f"选择模型: {result1.selected_model}")
    print(f"理由: {result1.reason}")
    print(f"预估成本: ${result1.estimated_cost:.4f}")
    print(f"预估延迟: {result1.estimated_latency_ms}ms")

    # 示例2：代码生成
    print("\n=== 示例2：代码生成 ===")
    result2 = selector.select_model(
        task_description="生成一个Python函数实现快速排序算法，包含详细注释",
        input_tokens=50,
        preference="quality"
    )
    print(f"选择模型: {result2.selected_model}")
    print(f"理由: {result2.reason}")
    print(f"预估成本: ${result2.estimated_cost:.4f}")
    print(f"预估延迟: {result2.estimated_latency_ms}ms")

    # 示例3：复杂推理
    print("\n=== 示例3：复杂推理 ===")
    result3 = selector.select_model(
        task_description="分析以下商业场景，制定战略建议，包括风险评估和ROI分析",
        input_tokens=2000,
        preference="balanced"
    )
    print(f"选择模型: {result3.selected_model}")
    print(f"理由: {result3.reason}")
    print(f"预估成本: ${result3.estimated_cost:.4f}")
    print(f"预估延迟: {result3.estimated_latency_ms}ms")

if __name__ == "__main__":
    example_model_selection()
```

---

## 2. 延迟优化

### 2.1 并行请求处理

#### 方法论
延迟优化的关键策略：
- **并行执行**：多个独立请求同时处理
- **异步I/O**：使用异步API调用
- **批量处理**：合并多个请求
- **本地缓存**：避免重复请求
- **连接复用**：保持HTTP连接

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable, Awaitable
from dataclasses import dataclass, field
from enum import Enum
import asyncio
import time
from concurrent.futures import ThreadPoolExecutor, as_completed
import aiohttp
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class RequestPriority(Enum):
    """请求优先级"""
    LOW = 1
    MEDIUM = 2
    HIGH = 3
    CRITICAL = 4

@dataclass
class LLMRequest:
    """LLM请求"""
    id: str
    messages: List[Dict[str, str]]
    model: str = "gpt-4o-mini"
    priority: RequestPriority = RequestPriority.MEDIUM
    max_tokens: int = 1000
    temperature: float = 0.7
    metadata: Dict[str, Any] = field(default_factory=dict)
    timeout: float = 30.0

@dataclass
class LLMResponse:
    """LLM响应"""
    request_id: str
    content: str
    tokens_used: Dict[str, int]
    model: str
    latency_ms: float
    metadata: Dict[str, Any] = field(default_factory=dict)
    error: Optional[str] = None

class ParallelLLMClient:
    """并行LLM客户端"""

    def __init__(
        self,
        api_key: str,
        base_url: str = "https://api.openai.com/v1",
        max_concurrent: int = 10,
        timeout: float = 30.0
    ):
        """
        Args:
            api_key: API密钥
            base_url: API基础URL
            max_concurrent: 最大并发数
            timeout: 请求超时时间（秒）
        """
        self.api_key = api_key
        self.base_url = base_url
        self.max_concurrent = max_concurrent
        self.timeout = timeout
        self.semaphore = asyncio.Semaphore(max_concurrent)

        # 统计信息
        self.stats = {
            "total_requests": 0,
            "successful_requests": 0,
            "failed_requests": 0,
            "total_latency_ms": 0
        }

    async def _make_request(
        self,
        session: aiohttp.ClientSession,
        request: LLMRequest
    ) -> LLMResponse:
        """
        发送单个请求

        Args:
            session: aiohttp会话
            request: LLM请求

        Returns:
            LLMResponse: 响应结果
        """
        async with self.semaphore:  # 控制并发
            start_time = time.time()

            try:
                headers = {
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json"
                }

                payload = {
                    "model": request.model,
                    "messages": request.messages,
                    "max_tokens": request.max_tokens,
                    "temperature": request.temperature
                }

                async with session.post(
                    f"{self.base_url}/chat/completions",
                    headers=headers,
                    json=payload,
                    timeout=aiohttp.ClientTimeout(total=self.timeout)
                ) as response:
                    if response.status == 200:
                        data = await response.json()
                        choice = data["choices"][0]
                        latency_ms = (time.time() - start_time) * 1000

                        return LLMResponse(
                            request_id=request.id,
                            content=choice["message"]["content"],
                            tokens_used=data.get("usage", {}),
                            model=data["model"],
                            latency_ms=latency_ms,
                            metadata=request.metadata
                        )
                    else:
                        error_text = await response.text()
                        latency_ms = (time.time() - start_time) * 1000

                        return LLMResponse(
                            request_id=request.id,
                            content="",
                            tokens_used={},
                            model=request.model,
                            latency_ms=latency_ms,
                            error=f"HTTP {response.status}: {error_text}",
                            metadata=request.metadata
                        )

            except asyncio.TimeoutError:
                latency_ms = (time.time() - start_time) * 1000
                return LLMResponse(
                    request_id=request.id,
                    content="",
                    tokens_used={},
                    model=request.model,
                    latency_ms=latency_ms,
                    error="Request timeout",
                    metadata=request.metadata
                )
            except Exception as e:
                latency_ms = (time.time() - start_time) * 1000
                return LLMResponse(
                    request_id=request.id,
                    content="",
                    tokens_used={},
                    model=request.model,
                    latency_ms=latency_ms,
                    error=str(e),
                    metadata=request.metadata
                )

    async def execute_batch_async(
        self,
        requests: List[LLMRequest]
    ) -> List[LLMResponse]:
        """
        异步执行批量请求

        Args:
            requests: 请求列表

        Returns:
            List[LLMResponse]: 响应列表
        """
        self.stats["total_requests"] += len(requests)

        # 按优先级排序
        sorted_requests = sorted(
            requests,
            key=lambda r: r.priority.value,
            reverse=True
        )

        async with aiohttp.ClientSession() as session:
            tasks = [
                self._make_request(session, req)
                for req in sorted_requests
            ]

            responses = await asyncio.gather(*tasks, return_exceptions=True)

            # 处理结果
            results = []
            for resp in responses:
                if isinstance(resp, Exception):
                    logger.error(f"Request failed: {resp}")
                else:
                    results.append(resp)

                    # 更新统计
                    if resp.error:
                        self.stats["failed_requests"] += 1
                    else:
                        self.stats["successful_requests"] += 1
                        self.stats["total_latency_ms"] += resp.latency_ms

            return results

    def execute_batch_sync(
        self,
        requests: List[LLMRequest]
    ) -> List[LLMResponse]:
        """
        同步执行批量请求（使用线程池）

        Args:
            requests: 请求列表

        Returns:
            List[LLMResponse]: 响应列表
        """
        self.stats["total_requests"] += len(requests)

        results = []

        with ThreadPoolExecutor(max_workers=self.max_concurrent) as executor:
            # 提交所有任务
            future_to_request = {
                executor.submit(
                    self._make_sync_request,
                    req
                ): req
                for req in requests
            }

            # 收集完成的任务
            for future in as_completed(future_to_request):
                try:
                    resp = future.result()
                    results.append(resp)

                    if resp.error:
                        self.stats["failed_requests"] += 1
                    else:
                        self.stats["successful_requests"] += 1
                        self.stats["total_latency_ms"] += resp.latency_ms

                except Exception as e:
                    logger.error(f"Execution error: {e}")
                    self.stats["failed_requests"] += 1

        # 按请求ID排序返回结果
        request_ids = [r.id for r in requests]
        results_dict = {r.request_id: r for r in results}
        return [results_dict[rid] for rid in request_ids if rid in results_dict]

    def _make_sync_request(self, request: LLMRequest) -> LLMResponse:
        """同步发送请求（在线程中运行）"""
        # 这里简化实现，实际应调用真正的API
        start_time = time.time()
        time.sleep(0.1 + len(request.messages) * 0.05)  # 模拟延迟

        return LLMResponse(
            request_id=request.id,
            content=f"Response for {request.id}",
            tokens_used={"prompt_tokens": 100, "completion_tokens": 50},
            model=request.model,
            latency_ms=(time.time() - start_time) * 1000
        )

    def get_stats(self) -> Dict[str, Any]:
        """获取统计信息"""
        stats = self.stats.copy()
        if stats["successful_requests"] > 0:
            stats["avg_latency_ms"] = (
                stats["total_latency_ms"] / stats["successful_requests"]
            )
        stats["success_rate"] = (
            stats["successful_requests"] / stats["total_requests"]
            if stats["total_requests"] > 0
            else 0
        )
        return stats

# 使用示例
async def example_parallel_requests():
    """并行请求示例"""
    client = ParallelLLMClient(
        api_key="demo-key",
        max_concurrent=5
    )

    # 创建10个请求
    requests = [
        LLMRequest(
            id=f"req-{i}",
            messages=[
                {"role": "user", "content": f"请解释第{i}个概念"}
            ],
            model="gpt-4o-mini",
            priority=RequestPriority.HIGH if i < 3 else RequestPriority.MEDIUM
        )
        for i in range(10)
    ]

    # 异步执行
    print("执行并行请求...")
    responses = await client.execute_batch_async(requests)

    # 分析结果
    successful = [r for r in responses if not r.error]
    failed = [r for r in responses if r.error]

    print(f"\n总请求数: {len(responses)}")
    print(f"成功: {len(successful)}")
    print(f"失败: {len(failed)}")

    if successful:
        latencies = [r.latency_ms for r in successful]
        print(f"平均延迟: {sum(latencies) / len(latencies):.2f}ms")
        print(f"最小延迟: {min(latencies):.2f}ms")
        print(f"最大延迟: {max(latencies):.2f}ms")

    if failed:
        print(f"\n失败请求:")
        for f in failed:
            print(f"  {f.request_id}: {f.error}")

    # 打印统计信息
    print(f"\n客户端统计:")
    stats = client.get_stats()
    print(json.dumps(stats, indent=2))

if __name__ == "__main__":
    asyncio.run(example_parallel_requests())
```

---

## 3. 批处理技术

### 3.1 请求批处理

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import time
from collections import defaultdict
import asyncio

class BatchStrategy(Enum):
    """批处理策略"""
    TIME_BASED = "time"        # 基于时间间隔
    SIZE_BASED = "size"        # 基于批大小
    HYBRID = "hybrid"          # 混合策略

@dataclass
class BatchConfig:
    """批处理配置"""
    max_batch_size: int = 20      # 最大批次大小
    max_wait_time: float = 2.0    # 最大等待时间（秒）
    min_batch_size: int = 5       # 最小批次大小
    strategy: BatchStrategy = BatchStrategy.HYBRID

@dataclass
class BatchResult:
    """批处理结果"""
    total_requests: int
    total_batches: int
    total_latency_ms: float
    avg_batch_size: float
    results: List[Any]

class BatchingLLMClient:
    """批处理LLM客户端"""

    def __init__(
        self,
        api_key: str,
        batch_config: BatchConfig = None
    ):
        """
        Args:
            api_key: API密钥
            batch_config: 批处理配置
        """
        self.api_key = api_key
        self.batch_config = batch_config or BatchConfig()
        self.pending_requests: List[LLMRequest] = []
        self.results: Dict[str, Any] = {}
        self.batches_created = 0
        self.total_requests_processed = 0
        self.total_latency = 0.0

    async def add_request(self, request: LLMRequest) -> Optional[List[LLMResponse]]:
        """
        添加请求到批处理队列

        Args:
            request: LLM请求

        Returns:
            Optional[List[LLMResponse]]: 如果批次满了，返回结果
        """
        self.pending_requests.append(request)

        # 检查是否需要处理批次
        if len(self.pending_requests) >= self.batch_config.max_batch_size:
            return await self._process_batch()

        return None

    async def flush(self) -> List[LLMResponse]:
        """
        刷新所有待处理的请求

        Returns:
            List[LLMResponse]: 所有结果
        """
        if not self.pending_requests:
            return []

        return await self._process_batch()

    async def _process_batch(self) -> List[LLMResponse]:
        """
        处理一个批次

        Returns:
            List[LLMResponse]: 批次结果
        """
        start_time = time.time()

        # 取出批次中的请求
        batch = self.pending_requests[:]
        self.pending_requests = []
        self.batches_created += 1

        # 执行请求
        # 这里简化实现，实际应该使用并行请求
        responses = []
        for req in batch:
            # 模拟API调用
            await asyncio.sleep(0.05)
            resp = LLMResponse(
                request_id=req.id,
                content=f"Batch response for {req.id}",
                tokens_used={"prompt_tokens": 50},
                model=req.model,
                latency_ms=50
            )
            responses.append(resp)
            self.results[req.id] = resp

        latency_ms = (time.time() - start_time) * 1000
        self.total_latency += latency_ms
        self.total_requests_processed += len(batch)

        logger.info(
            f"Processed batch {self.batches_created}: "
            f"{len(batch)} requests, {latency_ms:.2f}ms"
        )

        return responses

    async def auto_batch(
        self,
        requests: List[LLMRequest]
    ) -> BatchResult:
        """
        自动批处理

        Args:
            requests: 请求列表

        Returns:
            BatchResult: 批处理结果
        """
        start_time = time.time()
        all_results = []
        batch_sizes = []

        if self.batch_config.strategy == BatchStrategy.SIZE_BASED:
            # 基于大小批处理
            for i in range(0, len(requests), self.batch_config.max_batch_size):
                batch = requests[i:i + self.batch_config.max_batch_size]
                self.pending_requests = batch
                results = await self._process_batch()
                all_results.extend(results)
                batch_sizes.append(len(batch))

        elif self.batch_config.strategy == BatchStrategy.TIME_BASED:
            # 基于时间批处理
            self.pending_requests = []
            for req in requests:
                self.pending_requests.append(req)

                # 等待达到最大等待时间
                await asyncio.sleep(self.batch_config.max_wait_time / 10)

                if len(self.pending_requests) >= self.batch_config.min_batch_size:
                    results = await self._process_batch()
                    all_results.extend(results)
                    batch_sizes.append(len(results))

            # 处理剩余请求
            if self.pending_requests:
                results = await self._process_batch()
                all_results.extend(results)
                batch_sizes.append(len(results))

        else:  # HYBRID
            # 混合策略
            batch_start_time = time.time()

            for req in requests:
                self.pending_requests.append(req)

                elapsed = time.time() - batch_start_time
                if (elapsed >= self.batch_config.max_wait_time and
                    len(self.pending_requests) >= self.batch_config.min_batch_size):
                    results = await self._process_batch()
                    all_results.extend(results)
                    batch_sizes.append(len(results))
                    batch_start_time = time.time()
                elif len(self.pending_requests) >= self.batch_config.max_batch_size:
                    results = await self._process_batch()
                    all_results.extend(results)
                    batch_sizes.append(len(results))
                    batch_start_time = time.time()

            # 处理剩余请求
            if self.pending_requests:
                results = await self._process_batch()
                all_results.extend(results)
                batch_sizes.append(len(results))

        total_latency = (time.time() - start_time) * 1000

        return BatchResult(
            total_requests=len(requests),
            total_batches=self.batches_created,
            total_latency_ms=total_latency,
            avg_batch_size=sum(batch_sizes) / len(batch_sizes) if batch_sizes else 0,
            results=all_results
        )

# 使用示例
async def example_batching():
    """批处理示例"""
    client = BatchingLLMClient(
        api_key="demo-key",
        batch_config=BatchConfig(
            max_batch_size=10,
            max_wait_time=1.0,
            min_batch_size=3,
            strategy=BatchStrategy.HYBRID
        )
    )

    # 创建50个请求
    requests = [
        LLMRequest(
            id=f"req-{i}",
            messages=[{"role": "user", "content": f"任务 {i}"}]
        )
        for i in range(50)
    ]

    print("执行自动批处理...")
    result = await client.auto_batch(requests)

    print(f"\n批处理结果:")
    print(f"  总请求数: {result.total_requests}")
    print(f"  总批次数: {result.total_batches}")
    print(f"  平均批次大小: {result.avg_batch_size:.1f}")
    print(f"  总延迟: {result.total_latency_ms:.2f}ms")
    print(f"  平均延迟/请求: {result.total_latency_ms / result.total_requests:.2f}ms")

if __name__ == "__main__":
    asyncio.run(example_batching())
```

---

## 4. 缓存策略

### 4.1 响应缓存

```python
from typing import Dict, List, Any, Optional, Tuple
from dataclasses import dataclass, field
from enum import Enum
import hashlib
import json
import time
from abc import ABC, abstractmethod

class CacheLevel(Enum):
    """缓存级别"""
    L1 = "l1"      # 内存缓存
    L2 = "l2"      # Redis缓存
    L3 = "l3"      # 数据库缓存

@dataclass
class CacheEntry:
    """缓存条目"""
    key: str
    value: Any
    tokens_used: int
    model: str
    created_at: float = field(default_factory=time.time)
    ttl: float = 3600.0  # 默认1小时
    hit_count: int = 0

    @property
    def is_expired(self) -> bool:
        """是否过期"""
        return time.time() - self.created_at > self.ttl

class CachePolicy:
    """缓存策略"""

    def __init__(
        self,
        default_ttl: float = 3600.0,
        max_size: int = 10000
    ):
        """
        Args:
            default_ttl: 默认TTL（秒）
            max_size: 最大缓存大小
        """
        self.default_ttl = default_ttl
        self.max_size = max_size

    def should_cache(self, request: LLMRequest) -> bool:
        """决定是否缓存此请求"""
        # 简单请求应该缓存
        if len(request.messages) <= 2:
            return True

        # 低温度值（确定性输出）适合缓存
        if request.temperature <= 0.3:
            return True

        # 高温度值（创造性输出）不适合缓存
        return False

    def generate_key(self, request: LLMRequest) -> str:
        """生成缓存键"""
        # 将请求序列化为字符串
        normalized = {
            "model": request.model,
            "messages": request.messages,
            "temperature": request.temperature,
            "max_tokens": request.max_tokens
        }
        json_str = json.dumps(normalized, sort_keys=True)

        # 生成哈希
        return hashlib.sha256(json_str.encode()).hexdigest()

class BaseCache(ABC):
    """缓存基类"""

    @abstractmethod
    def get(self, key: str) -> Optional[CacheEntry]:
        """获取缓存"""
        pass

    @abstractmethod
    def set(self, key: str, entry: CacheEntry) -> bool:
        """设置缓存"""
        pass

    @abstractmethod
    def delete(self, key: str) -> bool:
        """删除缓存"""
        pass

    @abstractmethod
    def clear(self) -> bool:
        """清空缓存"""
        pass

class MemoryCache(BaseCache):
    """内存缓存"""

    def __init__(self, policy: CachePolicy = None):
        """
        Args:
            policy: 缓存策略
        """
        self.policy = policy or CachePolicy()
        self.cache: Dict[str, CacheEntry] = {}
        self.stats = {
            "hits": 0,
            "misses": 0,
            "evictions": 0
        }

    def get(self, key: str) -> Optional[CacheEntry]:
        """获取缓存"""
        entry = self.cache.get(key)

        if entry is None:
            self.stats["misses"] += 1
            return None

        if entry.is_expired:
            self.delete(key)
            self.stats["misses"] += 1
            return None

        entry.hit_count += 1
        self.stats["hits"] += 1
        return entry

    def set(self, key: str, entry: CacheEntry) -> bool:
        """设置缓存"""
        # 检查缓存大小限制
        if len(self.cache) >= self.policy.max_size:
            # LRU淘汰：删除最老的条目
            oldest_key = min(
                self.cache.keys(),
                key=lambda k: self.cache[k].created_at
            )
            self.delete(oldest_key)

        self.cache[key] = entry
        return True

    def delete(self, key: str) -> bool:
        """删除缓存"""
        if key in self.cache:
            del self.cache[key]
            return True
        return False

    def clear(self) -> bool:
        """清空缓存"""
        self.cache.clear()
        self.stats["hits"] = 0
        self.stats["misses"] = 0
        return True

    def get_stats(self) -> Dict[str, Any]:
        """获取统计信息"""
        total = self.stats["hits"] + self.stats["misses"]
        hit_rate = self.stats["hits"] / total if total > 0 else 0

        return {
            "size": len(self.cache),
            "hits": self.stats["hits"],
            "misses": self.stats["misses"],
            "hit_rate": hit_rate,
            "evictions": self.stats["evictions"]
        }

class CachedLLMClient:
    """带缓存的LLM客户端"""

    def __init__(
        self,
        underlying_client: Any,
        cache: BaseCache = None,
        policy: CachePolicy = None
    ):
        """
        Args:
            underlying_client: 底层LLM客户端
            cache: 缓存实例
            policy: 缓存策略
        """
        self.client = underlying_client
        self.cache = cache or MemoryCache(policy or CachePolicy())
        self.policy = policy or CachePolicy()

    async def chat(self, request: LLMRequest) -> LLMResponse:
        """
        聊天（带缓存）

        Args:
            request: LLM请求

        Returns:
            LLMResponse: 响应结果
        """
        # 检查是否应该缓存
        if not self.policy.should_cache(request):
            return await self.client.chat(request)

        # 生成缓存键
        cache_key = self.policy.generate_key(request)

        # 尝试从缓存获取
        cached = self.cache.get(cache_key)
        if cached:
            logger.info(f"Cache hit for request {request.id}")
            return LLMResponse(
                request_id=request.id,
                content=cached.value,
                tokens_used=cached.tokens_used,
                model=cached.model,
                latency_ms=0,  # 缓存命中，延迟为0
                metadata={"from_cache": True}
            )

        # 缓存未命中，调用API
        logger.info(f"Cache miss for request {request.id}")
        response = await self.client.chat(request)

        # 将响应存入缓存
        if not response.error:
            entry = CacheEntry(
                key=cache_key,
                value=response.content,
                tokens_used=response.tokens_used.get("total_tokens", 0),
                model=response.model,
                ttl=self.policy.default_ttl
            )
            self.cache.set(cache_key, entry)

        return response

    def get_cache_stats(self) -> Dict[str, Any]:
        """获取缓存统计"""
        return self.cache.get_stats()

# 使用示例
async def example_caching():
    """缓存示例"""
    # 创建模拟的底层客户端
    class MockLLMClient:
        async def chat(self, request: LLMRequest) -> LLMResponse:
            await asyncio.sleep(0.1)  # 模拟API延迟
            return LLMResponse(
                request_id=request.id,
                content=f"Response to: {request.messages[-1]['content'][:30]}",
                tokens_used={"total_tokens": 100},
                model=request.model,
                latency_ms=100
            )

    # 创建带缓存的客户端
    cached_client = CachedLLMClient(
        underlying_client=MockLLMClient(),
        cache=MemoryCache(CachePolicy(default_ttl=300))  # 5分钟TTL
    )

    # 发送10个请求（其中5个重复）
    print("发送请求...")
    for i in range(10):
        request = LLMRequest(
            id=f"req-{i}",
            messages=[
                {"role": "user", "content": f"问题: {i % 5}"}  # 重复的请求
            ],
            temperature=0.0  # 确定性输出
        )
        response = await cached_client.chat(request)
        print(f"  请求 {i}: 延迟 {response.latency_ms:.0f}ms "
              f"({'缓存命中' if 'from_cache' in response.metadata else 'API调用'})")

    # 打印缓存统计
    stats = cached_client.get_cache_stats()
    print(f"\n缓存统计:")
    print(f"  缓存大小: {stats['size']}")
    print(f"  命中次数: {stats['hits']}")
    print(f"  未命中次数: {stats['misses']}")
    print(f"  命中率: {stats['hit_rate'] * 100:.1f}%")

if __name__ == "__main__":
    asyncio.run(example_caching())
```

### 4.2 语义缓存

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.feature_extraction.text import TfidfVectorizer

@dataclass
class SemanticCacheEntry:
    """语义缓存条目"""
    key: str
    value: str
    embedding: np.ndarray
    similarity_threshold: float = 0.95

class SemanticCache:
    """语义缓存（基于相似度）"""

    def __init__(
        self,
        max_entries: int = 1000,
        similarity_threshold: float = 0.95
    ):
        """
        Args:
            max_entries: 最大条目数
            similarity_threshold: 相似度阈值
        """
        self.max_entries = max_entries
        self.similarity_threshold = similarity_threshold
        self.entries: List[SemanticCacheEntry] = []
        self.vectorizer = TfidfVectorizer(max_features=1000)
        self.fitted = False

        self.stats = {
            "exact_hits": 0,
            "semantic_hits": 0,
            "misses": 0
        }

    def _compute_embedding(self, text: str) -> np.ndarray:
        """计算文本嵌入（使用TF-IDF）"""
        if not self.fitted:
            # 首次调用，拟合vectorizer
            corpus = [text]
            self.vectorizer.fit(corpus)
            self.fitted = True
            embedding = self.vectorizer.transform([text]).toarray()[0]
        else:
            # 后续调用，直接transform
            embedding = self.vectorizer.transform([text]).toarray()[0]

        return embedding

    def _find_similar(
        self,
        query: str,
        embedding: np.ndarray
    ) -> Optional[SemanticCacheEntry]:
        """查找相似条目"""
        if not self.entries:
            return None

        # 计算相似度
        similarities = cosine_similarity(
            [embedding],
            [e.embedding for e in self.entries]
        )[0]

        # 找到最相似的
        max_idx = int(np.argmax(similarities))
        max_similarity = similarities[max_idx]

        if max_similarity >= self.similarity_threshold:
            return self.entries[max_idx]

        return None

    def get(self, key: str, query: str = None) -> Optional[Dict[str, Any]]:
        """
        获取缓存

        Args:
            key: 精确键
            query: 查询文本（用于语义搜索）

        Returns:
            Optional[Dict]: 缓存结果
        """
        # 精确匹配
        for entry in self.entries:
            if entry.key == key:
                self.stats["exact_hits"] += 1
                return {
                    "value": entry.value,
                    "type": "exact",
                    "similarity": 1.0
                }

        # 语义匹配
        if query is not None:
            embedding = self._compute_embedding(query)
            similar = self._find_similar(query, embedding)

            if similar:
                self.stats["semantic_hits"] += 1
                return {
                    "value": similar.value,
                    "type": "semantic",
                    "similarity": self.similarity_threshold
                }

        self.stats["misses"] += 1
        return None

    def set(self, key: str, value: str, query: str = None) -> bool:
        """设置缓存"""
        # 检查容量限制
        if len(self.entries) >= self.max_entries:
            # FIFO淘汰：删除最早的条目
            self.entries.pop(0)

        # 计算嵌入
        embedding = self._compute_embedding(query or key)

        entry = SemanticCacheEntry(
            key=key,
            value=value,
            embedding=embedding,
            similarity_threshold=self.similarity_threshold
        )

        self.entries.append(entry)
        return True

    def get_stats(self) -> Dict[str, Any]:
        """获取统计信息"""
        total = (self.stats["exact_hits"] +
                 self.stats["semantic_hits"] +
                 self.stats["misses"])

        return {
            "size": len(self.entries),
            "exact_hits": self.stats["exact_hits"],
            "semantic_hits": self.stats["semantic_hits"],
            "misses": self.stats["misses"],
            "hit_rate": (self.stats["exact_hits"] +
                        self.stats["semantic_hits"]) / total if total > 0 else 0
        }
```

---

## 5. 并发控制

### 5.1 速率限制

```python
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
import time
import asyncio
from collections import deque
import threading

@dataclass
class RateLimitConfig:
    """速率限制配置"""
    requests_per_minute: int = 60
    requests_per_hour: int = 1000
    burst_size: int = 10

@dataclass
class RateLimitResult:
    """速率限制结果"""
    allowed: bool
    wait_time_seconds: float = 0.0
    remaining_requests: int = 0

class RateLimiter:
    """速率限制器（令牌桶算法）"""

    def __init__(
        self,
        config: RateLimitConfig = None
    ):
        """
        Args:
            config: 速率限制配置
        """
        self.config = config or RateLimitConfig()
        self.tokens = self.config.burst_size
        self.last_update = time.time()
        self.lock = threading.Lock()

        # 计算每秒的token补充速率
        self.refill_rate = self.config.requests_per_minute / 60.0

    def _refill_tokens(self):
        """补充令牌"""
        now = time.time()
        elapsed = now - self.last_update
        tokens_to_add = elapsed * self.refill_rate

        self.tokens = min(
            self.config.burst_size,
            self.tokens + tokens_to_add
        )
        self.last_update = now

    def acquire(
        self,
        tokens: int = 1,
        timeout: float = 60.0
    ) -> RateLimitResult:
        """
        获取令牌

        Args:
            tokens: 需要的令牌数
            timeout: 最大等待时间（秒）

        Returns:
            RateLimitResult: 速率限制结果
        """
        start_time = time.time()

        with self.lock:
            while True:
                self._refill_tokens()

                if self.tokens >= tokens:
                    self.tokens -= tokens
                    remaining = int(self.tokens)
                    return RateLimitResult(
                        allowed=True,
                        wait_time_seconds=0.0,
                        remaining_requests=remaining
                    )

                # 计算等待时间
                needed = tokens - self.tokens
                wait_seconds = needed / self.refill_rate

                if time.time() - start_time + wait_seconds > timeout:
                    # 超时
                    return RateLimitResult(
                        allowed=False,
                        wait_time_seconds=wait_seconds,
                        remaining_requests=int(self.tokens)
                    )

                # 等待
                time.sleep(min(wait_seconds, 0.1))

class AsyncRateLimiter:
    """异步速率限制器"""

    def __init__(
        self,
        config: RateLimitConfig = None
    ):
        """
        Args:
            config: 速率限制配置
        """
        self.config = config or RateLimitConfig()
        self.semaphore = asyncio.Semaphore(self.config.burst_size)
        self.tokens = self.config.burst_size
        self.last_update = time.time()
        self.refill_rate = self.config.requests_per_minute / 60.0
        self.lock = asyncio.Lock()

    async def acquire(self, tokens: int = 1) -> RateLimitResult:
        """
        获取令牌（异步）

        Args:
            tokens: 需要的令牌数

        Returns:
            RateLimitResult: 速率限制结果
        """
        async with self.lock:
            self._refill_tokens()

            if self.tokens >= tokens:
                self.tokens -= tokens
                return RateLimitResult(
                    allowed=True,
                    wait_time_seconds=0.0,
                    remaining_requests=int(self.tokens)
                )

            # 需要等待
            needed = tokens - self.tokens
            wait_seconds = needed / self.refill_rate

            # 等待令牌补充
            await asyncio.sleep(wait_seconds)

            # 再次检查
            self._refill_tokens()
            self.tokens -= tokens

            return RateLimitResult(
                allowed=True,
                wait_time_seconds=wait_seconds,
                remaining_requests=int(self.tokens)
            )

    def _refill_tokens(self):
        """补充令牌"""
        now = time.time()
        elapsed = now - self.last_update
        tokens_to_add = elapsed * self.refill_rate

        self.tokens = min(
            self.config.burst_size,
            self.tokens + tokens_to_add
        )
        self.last_update = now

# 使用示例
async def example_rate_limiting():
    """速率限制示例"""
    limiter = AsyncRateLimiter(
        RateLimitConfig(
            requests_per_minute=10,
            burst_size=5
        )
    )

    print("发送20个请求（限制为10/分钟，突发5）...")

    results = []
    for i in range(20):
        start = time.time()
        result = await limiter.acquire()
        elapsed = (time.time() - start) * 1000

        results.append({
            "request": i,
            "allowed": result.allowed,
            "wait_ms": elapsed,
            "remaining": result.remaining_requests
        })

        print(f"  请求 {i:2d}: 允许={result.allowed}, "
              f"等待={elapsed:.0f}ms, 剩余={result.remaining_requests}")

        # 模拟请求处理
        await asyncio.sleep(0.05)

    # 统计
    avg_wait = sum(r["wait_ms"] for r in results) / len(results)
    print(f"\n平均等待时间: {avg_wait:.2f}ms")

if __name__ == "__main__":
    asyncio.run(example_rate_limiting())
```

---

## 6. 流式响应优化

### 6.1 流式输出处理

```python
from typing import List, Dict, Any, Optional, AsyncGenerator, Callable
from dataclasses import dataclass, field
import asyncio
import time

@dataclass
class StreamingChunk:
    """流式响应块"""
    content: str
    delta: str
    finish_reason: Optional[str] = None
    tokens_generated: int = 0
    latency_ms: float = 0.0

@dataclass
class StreamConfig:
    """流式配置"""
    enable_streaming: bool = True
    chunk_callback: Optional[Callable[[StreamingChunk], None]] = None
    buffer_size: int = 50  # 累积多少个字符后触发回调
    show_thinking: bool = False  # 是否显示思考过程

class StreamingLLMClient:
    """流式LLM客户端"""

    def __init__(
        self,
        api_key: str,
        stream_config: StreamConfig = None
    ):
        """
        Args:
            api_key: API密钥
            stream_config: 流式配置
        """
        self.api_key = api_key
        self.stream_config = stream_config or StreamConfig()

    async def stream_chat(
        self,
        request: LLMRequest
    ) -> AsyncGenerator[StreamingChunk, None]:
        """
        流式聊天

        Args:
            request: LLM请求

        Yields:
            StreamingChunk: 响应块
        """
        start_time = time.time()
        buffer = ""
        total_tokens = 0

        # 模拟流式响应
        # 实际实现中应该连接到支持SSE的API

        # 模拟的完整响应
        full_response = f"""这是一个关于{request.messages[-1]['content'][:20]}...的详细回答。

首先，让我分析一下问题的关键点...

1. 第一部分的内容...
2. 第二部分的内容...
3. 第三部分的内容...

总结来说，这个问题的核心在于..."""

        # 分块发送
        words = full_response.split()
        for i, word in enumerate(words):
            chunk = StreamingChunk(
                content=buffer + word + " ",
                delta=word + " ",
                tokens_generated=i // 4,  # 估算token数
                latency_ms=(time.time() - start_time) * 1000
            )

            buffer = chunk.content

            # 触发回调
            if self.stream_config.chunk_callback:
                await asyncio.sleep(0.01)  # 模拟网络延迟
                self.stream_config.chunk_callback(chunk)

            yield chunk

        # 最终块
        final_chunk = StreamingChunk(
            content=buffer,
            delta="",
            finish_reason="stop",
            tokens_generated=total_tokens,
            latency_ms=(time.time() - start_time) * 1000
        )

        if self.stream_config.chunk_callback:
            self.stream_config.chunk_callback(final_chunk)

        yield final_chunk

    async def stream_with_accumulation(
        self,
        request: LLMRequest
    ) -> AsyncGenerator[Dict[str, Any], None]:
        """
        流式响应（带累积）

        Args:
            request: LLM请求

        Yields:
            Dict: 包含累积内容的字典
        """
        accumulated = ""
        chunks_received = 0

        async for chunk in self.stream_chat(request):
            accumulated = chunk.content
            chunks_received += 1

            # 计算进度
            progress = {
                "content": accumulated,
                "delta": chunk.delta,
                "chunks": chunks_received,
                "tokens": chunk.tokens_generated,
                "latency_ms": chunk.latency_ms,
                "finished": chunk.finish_reason is not None
            }

            yield progress

# 使用示例
async def example_streaming():
    """流式响应示例"""
    client = StreamingLLMClient(
        api_key="demo-key",
        stream_config=StreamConfig(
            enable_streaming=True,
            buffer_size=20
        )
    )

    request = LLMRequest(
        id="stream-req-1",
        messages=[
            {"role": "user", "content": "请详细解释什么是机器学习"}
        ]
    )

    print("流式响应:\n")

    async for chunk in client.stream_with_accumulation(request):
        # 实时显示增量
        if not chunk["finished"]:
            print(chunk["delta"], end="", flush=True)

        # 每隔一定次数显示进度
        if chunk["chunks"] % 10 == 0 or chunk["finished"]:
            print(f"\n\n[进度: {chunk['chunks']} 块, "
                  f"{chunk['tokens']} tokens, "
                  f"{chunk['latency_ms']:.0f}ms]")

    print("\n\n流式响应完成")

if __name__ == "__main__":
    asyncio.run(example_streaming())
```

### 6.2 流式响应聚合

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass
import re

@dataclass
class StreamAggregator:
    """流式响应聚合器"""

    def __init__(
        self,
        on_complete: Optional[Callable[[str], None]] = None,
        on_chunk: Optional[Callable[[str], None]] = None
    ):
        """
        Args:
            on_complete: 完成回调
            on_chunk: 块回调
        """
        self.on_complete = on_complete
        self.on_chunk = on_chunk
        self.accumulated = ""
        self.chunks = []

    def add_chunk(self, chunk: str):
        """
        添加块

        Args:
            chunk: 文本块
        """
        self.accumulated += chunk
        self.chunks.append(chunk)

        if self.on_chunk:
            self.on_chunk(chunk)

    def is_complete(self, finish_reason: Optional[str]) -> bool:
        """检查是否完成"""
        return finish_reason in ["stop", "length", "content_filter"]

    def finalize(self):
        """完成聚合"""
        # 移除可能的格式问题
        cleaned = self._clean_output(self.accumulated)

        if self.on_complete:
            self.on_complete(cleaned)

        return cleaned

    def _clean_output(self, text: str) -> str:
        """清理输出"""
        # 移除多余的空行
        text = re.sub(r"\n{3,}", "\n\n", text)

        # 移除末尾的标点
        text = text.rstrip(".,!?，。！？")

        return text.strip()

    def get_statistics(self) -> Dict[str, Any]:
        """获取统计信息"""
        return {
            "total_chunks": len(self.chunks),
            "total_length": len(self.accumulated),
            "avg_chunk_size": len(self.accumulated) / len(self.chunks) if self.chunks else 0
        }

# 使用示例
def example_stream_aggregation():
    """流式聚合示例"""
    def on_complete(text):
        print(f"\n\n最终输出:\n{text}")

    def on_chunk(chunk):
        print(chunk, end="", flush=True)

    aggregator = StreamAggregator(
        on_complete=on_complete,
        on_chunk=on_chunk
    )

    # 模拟接收流式块
    simulated_chunks = [
        "机器学习",
        "是",
        "人工",
        "智能",
        "的",
        "一个",
        "重要",
        "分支",
        "领域",
        "。"
    ]

    for chunk in simulated_chunks:
        aggregator.add_chunk(chunk)
        time.sleep(0.1)  # 模拟网络延迟

    aggregator.finalize()

    stats = aggregator.get_statistics()
    print(f"\n\n统计:")
    print(f"  总块数: {stats['total_chunks']}")
    print(f"  总长度: {stats['total_length']}")
    print(f"  平均块大小: {stats['avg_chunk_size']:.1f}")

if __name__ == "__main__":
    example_stream_aggregation()
```

---

## 本章总结

### 核心要点

1. **Token优化**
   - 使用准确的Token计数和成本预估
   - 应用Prompt压缩技术
   - 基于任务复杂度动态选择模型

2. **延迟优化**
   - 实现并行请求处理
   - 使用异步I/O
   - 实施批处理策略

3. **缓存策略**
   - 实现响应缓存（精确匹配）
   - 实现语义缓存（相似度匹配）
   - 基于请求特征制定缓存策略

4. **并发控制**
   - 实施速率限制（令牌桶算法）
   - 控制最大并发数
   - 优雅处理超时和重试

5. **流式响应**
   - 实现流式输出处理
   - 聚合流式响应
   - 提供实时进度反馈

### 最佳实践清单

- [ ] 实现Token计数和成本预估
- [ ] 应用Prompt压缩策略
- [ ] 基于任务复杂度选择模型
- [ ] 实施并行请求处理
- [ ] 实现批处理逻辑
- [ ] 配置多层缓存策略
- [ ] 实施速率限制
- [ ] 支持流式响应
- [ ] 监控性能指标
- [ ] 建立性能基准

### 性能优化检查表

| 优化项 | 状态 | 影响 |
|---------|--------|------|
| Token预估 | ☐ | 降低成本 |
| Prompt压缩 | ☐ | 减少Token使用 |
| 模型选择 | ☐ | 平衡成本/质量 |
| 并行处理 | ☐ | 降低延迟 |
| 批处理 | ☐ | 提高吞吐量 |
| 缓存策略 | ☐ | 减少重复调用 |
| 速率限制 | ☐ | 避免限流 |
| 流式响应 | ☐ | 改善用户体验 |

---

## 延伸阅读

### Token优化

1. **OpenAI Token Counting**
   - 📚 文档：https://platform.openai.com/docs/guides/production#estimate-tokens
   - 📚 内容：Token计数规则、成本估算
   - 📚 工具：tiktokenizer库

2. **Anthropic Token Limits**
   - 📚 文档：https://docs.anthropic.com/claude/docs/token-limits
   - 📚 内容：Claude模型Token限制、计费
   - 📚 模型：Claude系列

3. **Prompt Engineering for Token Efficiency**
   - 📚 指南：https://www.promptingguide.ai/
   - 📚 内容：高效Prompt设计技巧
   - 📚 应用：减少Token使用

### 缓存策略

4. **Redis Documentation**
   - 📚 文档：https://redis.io/documentation
   - 📚 内容：Redis数据结构、过期策略
   - 📚 使用：分布式缓存实现

5. **Caching Best Practices**
   - 📚 文章：https://aws.amazon.com/caching/
   - 📚 内容：缓存模式、失效策略
   - 📚 应用：设计高效缓存系统

6. **GPTCache**
   - 🛠️ GitHub：https://github.com/zilliztech/GPTCache
   - 🛠️ 功能：LLM语义缓存、自动失效
   - 🛠️ 使用：减少重复LLM调用

### 并发与批处理

7. **Python asyncio Guide**
   - 📚 文档：https://docs.python.org/3/library/asyncio.html
   - 📚 内容：异步编程、并发控制
   - 📚 应用：提高API调用效率

8. **Async HTTP Clients**
   - 📚 HTTPX：https://www.python-httpx.org/
   - 📚 AIOHTTP：https://docs.aiohttp.org/
   - 📚 内容：异步HTTP客户端、连接池
   - 📚 使用：高并发请求

9. **OpenAI Batch API**
   - 📚 文档：https://platform.openai.com/docs/guides/batch
   - 📚 内容：批量请求、降低成本
   - 📚 应用：批量处理大量请求

### 流式响应

10. **Server-Sent Events (SSE)**
    - 📚 MDN：https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events
    - 📚 内容：SSE协议、实时数据流
    - 📚 应用：实现流式LLM响应

11. **OpenAI Streaming**
    - 📚 文档：https://platform.openai.com/docs/api-reference/streaming
    - 📚 内容：流式API使用、chunk处理
    - 📚 应用：实时响应生成

12. **LangChain Streaming**
    - 📚 文档：https://python.langchain.com/docs/expression_language/streaming/
    - 📚 内容：LangChain流式处理
    - 📚 使用：Agent中的流式输出

### 性能监控

13. **OpenAI Dashboard**
    - 📚 仪表板：https://platform.openai.com/usage
    - 📚 内容：API使用统计、成本监控
    - 📚 应用：跟踪Token使用和成本

14. **Prometheus for Python**
    - 📚 文档：https://prometheus.io/docs/guides/python-application/
    - 📚 内容：Python应用监控、指标暴露
    - 📚 使用：集成性能监控

15. **Grafana Dashboards**
    - 📚 文档：https://grafana.com/docs/grafana/latest/dashboards/
    - 📚 内容：仪表板创建、可视化配置
    - 📚 应用：性能数据可视化

### 实战案例

16. **LangChain Caching**
    - 📚 教程：https://python.langchain.com/docs/modules/model_io/prompts/example_caching_prompts/
    - 📚 内容：Prompt和Chain缓存
    - 📚 使用：减少LLM调用成本

17. **Performance Optimization Guide**
    - 📚 指南：https://python.langchain.com/docs/guides/optimization/
    - 📚 内容：LangChain性能优化技巧
    - 📚 应用：提升Agent响应速度

18. **Rate Limiting Patterns**
    - 📚 文章：https://aws.amazon.com/Rate-limiting/
    - 📚 内容：限流模式、令牌桶
    - 📚 应用：API限流实现

### 学术研究

19. **Efficient Transformers: A Guide to Efficiently Using Large Language Models**
    - 🔬 论文：https://arxiv.org/abs/2311.03860
    - 🔬 内容：LLM使用效率、推理优化
    - 🔬 应用：降低延迟和成本

20. **Prompt Engineering for Efficiency**
    - 🔬 论文：https://arxiv.org/abs/2312.16171
    - 🔬 内容：高效Prompt设计方法
    - 🔬 应用：减少Token使用

### 社区资源

21. **r/LocalLLMMA**
    - 💬 Reddit：https://www.reddit.com/r/LocalLLMMA/
    - 💬 内容：本地LLM优化、性能讨论
    - 💬 价值：性能优化经验分享

22. **Awesome LLM Optimization**
    - 📚 GitHub：https://github.com/e2b-dev/awesome-llm-optimization
    - 📚 内容：LLM优化工具、库、研究
    - 📚 范围：全面的优化资源

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - 高效的Prompt设计
- 📖 [11-成本管理](./11-cost-management.md) - Token成本计算和优化
- 📖 [06-评估与测试](./06-evaluation-testing.md) - 性能评估和基准测试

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
