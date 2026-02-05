# Agent成本管理最佳实践

## 目录

- [x] 1. Token监控
- [x] 2. 成本预测模型
- [x] 3. 模型选择策略
- [x] 4. 预算控制
- [x] 5. 优化建议
- [x] 6. ROI分析

---

## 1. Token监控

### 1.1 实时Token统计

#### 方法论
实时Token监控是成本管理的基础：
- **精确追踪**：记录每次API调用的Token使用
- **多维度统计**：按模型、用户、时间段分组
- **趋势分析**：识别使用模式和异常
- **告警机制**：超阈值时发出告警
- **报告生成**：定期生成成本报告

#### 实现代码

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
import time
from collections import defaultdict
from datetime import datetime, timedelta
import json

class TimeGranularity(Enum):
    """时间粒度"""
    HOURLY = "hourly"
    DAILY = "daily"
    WEEKLY = "weekly"
    MONTHLY = "monthly"

@dataclass
class TokenUsage:
    """Token使用记录"""
    user_id: str
    session_id: str
    model: str
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int = field(init=False)
    cost: float = 0.0
    timestamp: datetime = field(default_factory=datetime.now)
    metadata: Dict[str, Any] = field(default_factory=dict)

    def __post_init__(self):
        self.total_tokens = self.prompt_tokens + self.completion_tokens

@dataclass
class UsageStatistics:
    """使用统计"""
    total_tokens: int = 0
    total_cost: float = 0.0
    total_requests: int = 0
    avg_tokens_per_request: float = 0.0
    avg_cost_per_request: float = 0.0
    model_distribution: Dict[str, int] = field(default_factory=dict)

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "total_tokens": self.total_tokens,
            "total_cost": self.total_cost,
            "total_requests": self.total_requests,
            "avg_tokens_per_request": self.avg_tokens_per_request,
            "avg_cost_per_request": self.avg_cost_per_request,
            "model_distribution": self.model_distribution
        }

class TokenMonitor:
    """Token监控器"""

    def __init__(
        self,
        model_pricing: Dict[str, Dict[str, float]] = None
    ):
        """
        Args:
            model_pricing: 模型价格配置
                格式: {model: {"input_per_1k": 0.005, "output_per_1k": 0.015}}
        """
        # 默认价格配置
        self.pricing = model_pricing or {
            "gpt-4o-mini": {
                "input_per_1k": 0.00015,
                "output_per_1k": 0.0006
            },
            "gpt-4o": {
                "input_per_1k": 0.005,
                "output_per_1k": 0.015
            },
            "gpt-4-turbo": {
                "input_per_1k": 0.01,
                "output_per_1k": 0.03
            },
            "claude-3-5-haiku": {
                "input_per_1k": 0.00025,
                "output_per_1k": 0.00125
            },
            "claude-3-5-sonnet": {
                "input_per_1k": 0.003,
                "output_per_1k": 0.015
            }
        }

        self.usage_records: List[TokenUsage] = []
        self.hourly_usage: Dict[str, List[TokenUsage]] = defaultdict(list)
        self.daily_usage: Dict[str, List[TokenUsage]] = defaultdict(list)

        self.alert_thresholds = {
            "daily_tokens": 100000,      # 每日Token限制
            "hourly_cost": 10.0,         # 每小时成本限制
            "request_cost": 1.0           # 单次请求成本限制
        }

    def record_usage(
        self,
        user_id: str,
        session_id: str,
        model: str,
        prompt_tokens: int,
        completion_tokens: int,
        metadata: Dict[str, Any] = None
    ) -> TokenUsage:
        """
        记录Token使用

        Args:
            user_id: 用户ID
            session_id: 会话ID
            model: 模型名称
            prompt_tokens: 输入Token数
            completion_tokens: 输出Token数
            metadata: 元数据

        Returns:
            TokenUsage: 使用记录
        """
        # 计算成本
        cost = self._calculate_cost(model, prompt_tokens, completion_tokens)

        usage = TokenUsage(
            user_id=user_id,
            session_id=session_id,
            model=model,
            prompt_tokens=prompt_tokens,
            completion_tokens=completion_tokens,
            cost=cost,
            metadata=metadata or {}
        )

        self.usage_records.append(usage)

        # 添加到小时和天维度
        hour_key = usage.timestamp.strftime("%Y-%m-%d %H")
        day_key = usage.timestamp.strftime("%Y-%m-%d")

        self.hourly_usage[hour_key].append(usage)
        self.daily_usage[day_key].append(usage)

        return usage

    def _calculate_cost(
        self,
        model: str,
        prompt_tokens: int,
        completion_tokens: int
    ) -> float:
        """
        计算成本

        Args:
            model: 模型名称
            prompt_tokens: 输入Token数
            completion_tokens: 输出Token数

        Returns:
            float: 成本（美元）
        """
        if model not in self.pricing:
            return 0.0

        pricing = self.pricing[model]
        input_cost = (prompt_tokens / 1000) * pricing["input_per_1k"]
        output_cost = (completion_tokens / 1000) * pricing["output_per_1k"]

        return input_cost + output_cost

    def get_statistics(
        self,
        time_range: Optional[str] = None,
        granularity: TimeGranularity = TimeGranularity.DAILY
    ) -> UsageStatistics:
        """
        获取使用统计

        Args:
            time_range: 时间范围（ISO格式）
            granularity: 统计粒度

        Returns:
            UsageStatistics: 统计结果
        """
        # 过滤记录
        records = self.usage_records

        if time_range:
            start_time = datetime.fromisoformat(time_range)
            records = [
                r for r in records
                if r.timestamp >= start_time
            ]

        if not records:
            return UsageStatistics()

        # 按粒度分组
        if granularity == TimeGranularity.HOURLY:
            groups = self._group_by_hour(records)
        elif granularity == TimeGranularity.DAILY:
            groups = self._group_by_day(records)
        elif granularity == TimeGranularity.WEEKLY:
            groups = self._group_by_week(records)
        else:
            groups = self._group_by_month(records)

        # 聚合统计
        stats = UsageStatistics()

        for group_records in groups.values():
            for record in group_records:
                stats.total_tokens += record.total_tokens
                stats.total_cost += record.cost
                stats.total_requests += 1

                # 模型分布
                model_key = record.model
                stats.model_distribution[model_key] = (
                    stats.model_distribution.get(model_key, 0) +
                    record.total_tokens
                )

        # 计算平均值
        if stats.total_requests > 0:
            stats.avg_tokens_per_request = (
                stats.total_tokens / stats.total_requests
            )
            stats.avg_cost_per_request = (
                stats.total_cost / stats.total_requests
            )

        return stats

    def _group_by_hour(self, records: List[TokenUsage]) -> Dict[str, List[TokenUsage]]:
        """按小时分组"""
        groups = defaultdict(list)
        for record in records:
            hour_key = record.timestamp.strftime("%Y-%m-%d %H")
            groups[hour_key].append(record)
        return dict(groups)

    def _group_by_day(self, records: List[TokenUsage]) -> Dict[str, List[TokenUsage]]:
        """按天分组"""
        groups = defaultdict(list)
        for record in records:
            day_key = record.timestamp.strftime("%Y-%m-%d")
            groups[day_key].append(record)
        return dict(groups)

    def _group_by_week(self, records: List[TokenUsage]) -> Dict[str, List[TokenUsage]]:
        """按周分组"""
        groups = defaultdict(list)
        for record in records:
            week_key = record.timestamp.strftime("%Y-W%W")
            groups[week_key].append(record)
        return dict(groups)

    def _group_by_month(self, records: List[TokenUsage]) -> Dict[str, List[TokenUsage]]:
        """按月分组"""
        groups = defaultdict(list)
        for record in records:
            month_key = record.timestamp.strftime("%Y-%m")
            groups[month_key].append(record)
        return dict(groups)

    def check_thresholds(
        self,
        user_id: str
    ) -> List[Dict[str, Any]]:
        """
        检查告警阈值

        Args:
            user_id: 用户ID

        Returns:
            List[Dict]: 告警列表
        """
        alerts = []

        # 计算今日统计
        today = datetime.now().strftime("%Y-%m-%d")
        today_records = self.daily_usage.get(today, [])

        if today_records:
            daily_stats = self._sum_usage(today_records)

            # 日Token限制
            if daily_stats["tokens"] > self.alert_thresholds["daily_tokens"]:
                alerts.append({
                    "type": "daily_token_exceeded",
                    "severity": "high",
                    "user_id": user_id,
                    "current": daily_stats["tokens"],
                    "threshold": self.alert_thresholds["daily_tokens"],
                    "excess_percent": (
                        (daily_stats["tokens"] -
                         self.alert_thresholds["daily_tokens"]
                        ) / self.alert_thresholds["daily_tokens"] * 100
                    ),
                    "timestamp": datetime.now().isoformat()
                })

            # 每小时成本限制
            current_hour = datetime.now().strftime("%Y-%m-%d %H")
            hour_records = self.hourly_usage.get(current_hour, [])
            hour_stats = self._sum_usage(hour_records)

            if hour_stats["cost"] > self.alert_thresholds["hourly_cost"]:
                alerts.append({
                    "type": "hourly_cost_exceeded",
                    "severity": "medium",
                    "user_id": user_id,
                    "current": hour_stats["cost"],
                    "threshold": self.alert_thresholds["hourly_cost"],
                    "excess_percent": (
                        (hour_stats["cost"] -
                         self.alert_thresholds["hourly_cost"]
                        ) / self.alert_thresholds["hourly_cost"] * 100
                    ),
                    "timestamp": datetime.now().isoformat()
                })

        return alerts

    def _sum_usage(self, records: List[TokenUsage]) -> Dict[str, float]:
        """汇总使用量"""
        return {
            "tokens": sum(r.total_tokens for r in records),
            "cost": sum(r.cost for r in records),
            "requests": len(records)
        }

    def get_cost_prediction(
        self,
        days: int = 30
    ) -> Dict[str, Any]:
        """
        成本预测

        Args:
            days: 预测天数

        Returns:
            Dict: 预测结果
        """
        if not self.usage_records:
            return {"error": "No usage data available"}

        # 使用最近7天数据预测未来30天
        recent_days = 7
        cutoff_date = datetime.now() - timedelta(days=recent_days)

        recent_records = [
            r for r in self.usage_records
            if r.timestamp >= cutoff_date
        ]

        # 按天聚合
        daily_totals = defaultdict(lambda: {"tokens": 0, "cost": 0.0})
        for record in recent_records:
            day_key = record.timestamp.strftime("%Y-%m-%d")
            daily_totals[day_key]["tokens"] += record.total_tokens
            daily_totals[day_key]["cost"] += record.cost

        daily_data = list(daily_totals.values())

        if len(daily_data) < 3:
            return {"error": "Insufficient data for prediction"}

        # 计算平均和趋势
        avg_daily_tokens = sum(d["tokens"] for d in daily_data) / len(daily_data)
        avg_daily_cost = sum(d["cost"] for d in daily_data) / len(daily_data)

        # 简化趋势预测
        last_3 = daily_data[-3:]
        if len(last_3) >= 2:
            growth_rate = (last_3[-1]["tokens"] - last_3[0]["tokens"]) / last_3[0]["tokens"]
        else:
            growth_rate = 0.0

        # 生成预测
        predictions = []
        for i in range(1, days + 1):
            # 应用趋势
            predicted_tokens = avg_daily_tokens * (1 + growth_rate) ** i
            predicted_cost = avg_daily_cost * (1 + growth_rate) ** i

            predictions.append({
                "day": i,
                "predicted_tokens": predicted_tokens,
                "predicted_cost": predicted_cost
            })

        return {
            "based_on_days": recent_days,
            "avg_daily_tokens": avg_daily_tokens,
            "avg_daily_cost": avg_daily_cost,
            "growth_rate": growth_rate * 100,
            "predictions": predictions,
            "total_predicted_cost": sum(p["predicted_cost"] for p in predictions)
        }

# 使用示例
def example_token_monitoring():
    """Token监控示例"""
    monitor = TokenMonitor()

    # 模拟记录使用
    records = [
        {
            "user_id": "user1",
            "session_id": "sess1",
            "model": "gpt-4o-mini",
            "prompt_tokens": 500,
            "completion_tokens": 300,
            "metadata": {"operation": "chat"}
        },
        {
            "user_id": "user1",
            "session_id": "sess1",
            "model": "gpt-4o",
            "prompt_tokens": 1000,
            "completion_tokens": 500,
            "metadata": {"operation": "code_gen"}
        },
        {
            "user_id": "user2",
            "session_id": "sess2",
            "model": "claude-3-5-haiku",
            "prompt_tokens": 200,
            "completion_tokens": 100,
            "metadata": {"operation": "summarize"}
        }
    ]

    for record_data in records:
        monitor.record_usage(**record_data)

    # 获取统计
    stats = monitor.get_statistics()
    print("=== 使用统计 ===")
    print(json.dumps(stats.to_dict(), indent=2, ensure_ascii=False))

    # 检查告警
    alerts = monitor.check_thresholds("user1")
    if alerts:
        print("\n=== 告警 ===")
        for alert in alerts:
            print(f"{alert['type'].upper()}:")
            print(f"  严重程度: {alert['severity']}")
            print(f"  当前值: {alert['current']}")
            print(f"  阈值: {alert['threshold']}")
            print(f"  超出: {alert['excess_percent']:.1f}%")

    # 成本预测
    print("\n=== 成本预测 ===")
    prediction = monitor.get_cost_prediction(days=30)
    if "error" not in prediction:
        print(f"基于最近 {prediction['based_on_days']} 天数据:")
        print(f"  平均日使用: {prediction['avg_daily_tokens']:.0f} tokens")
        print(f"  平均日成本: ${prediction['avg_daily_cost']:.4f}")
        print(f"  增长率: {prediction['growth_rate']:.1f}%")
        print(f"  未来30天预测总成本: ${prediction['total_predicted_cost']:.2f}")

if __name__ == "__main__":
    example_token_monitoring()
```

---

## 2. 成本预测模型

### 2.1 基于使用模式的预测

#### 方法论
成本预测帮助规划资源和控制支出：
- **历史分析**：基于历史使用数据预测
- **趋势识别**：识别增长、下降、周期性模式
- **场景预测**：针对不同场景预测（增长、稳定、下降）
- **置信区间**：提供预测的不确定性范围
- **异常检测**：识别异常使用模式

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Tuple
from dataclasses import dataclass, field
from enum import Enum
import statistics
from datetime import datetime, timedelta
import numpy as np

class PredictionModel(Enum):
    """预测模型"""
    LINEAR = "linear"           # 线性回归
    MOVING_AVERAGE = "moving_avg"  # 移动平均
    EXPONENTIAL_SMOOTHING = "exp_smooth"  # 指数平滑
    ARIMA = "arima"            # ARIMA模型
    ML_BASED = "ml"             # 基于机器学习

@dataclass
class CostPrediction:
    """成本预测"""
    model_type: PredictionModel
    prediction_days: int
    predictions: List[float]
    confidence_interval: Tuple[float, float]  # (下限, 上限）
    accuracy_score: float
    training_data_points: int
    generated_at: datetime = field(default_factory=datetime.now)

    def get_daily_breakdown(self) -> List[Dict[str, float]]:
        """获取每日分解"""
        return [
            {
                "day": i + 1,
                "predicted_cost": cost,
                "lower_bound": self.confidence_interval[0],
                "upper_bound": self.confidence_interval[1]
            }
            for i, cost in enumerate(self.predictions)
        ]

@dataclass
class UsagePattern:
    """使用模式"""
    daily_avg: float
    weekly_trend: str  # increasing/decreasing/stable
    volatility: float  # 波动性
    seasonality: Optional[str] = None  # 周期性模式

class CostPredictor:
    """成本预测器"""

    def __init__(
        self,
        historical_data: List[Dict[str, Any]] = None
    ):
        """
        Args:
            historical_data: 历史数据列表，每个元素包含date和cost
        """
        self.historical_data = historical_data or []

    def analyze_pattern(self) -> UsagePattern:
        """
        分析使用模式

        Returns:
            UsagePattern: 使用模式
        """
        if len(self.historical_data) < 7:
            return UsagePattern(
                daily_avg=0.0,
                weekly_trend="unknown",
                volatility=0.0
            )

        # 提取成本数据
        costs = [d["cost"] for d in self.historical_data[-30:]]  # 最近30天

        # 计算平均
        daily_avg = sum(costs) / len(costs)

        # 计算趋势（比较最后7天和前7天）
        recent_7 = costs[-7:]
        previous_7 = costs[-14:-7]

        recent_avg = sum(recent_7) / len(recent_7)
        previous_avg = sum(previous_7) / len(previous_7)

        if recent_avg > previous_avg * 1.05:
            trend = "increasing"
        elif recent_avg < previous_avg * 0.95:
            trend = "decreasing"
        else:
            trend = "stable"

        # 计算波动性（标准差/均值）
        if daily_avg > 0:
            volatility = statistics.stdev(costs) / daily_avg
        else:
            volatility = 0.0

        # 检查周期性（星期模式）
        if len(costs) >= 28:
            weekday_avgs = []
            for weekday in range(7):
                weekday_costs = [
                    costs[i] for i in range(len(costs))
                    if datetime.fromisoformat(self.historical_data[i]["date"]).weekday() == weekday
                ]
                if weekday_costs:
                    weekday_avgs.append(sum(weekday_costs) / len(weekday_costs))

            if len(weekday_avgs) == 7:
                max_weekday = max(weekday_avgs)
                min_weekday = min(weekday_avgs)
                if max_weekday > min_weekday * 1.3:
                    seasonality = "weekly_peak"  # 周期性峰值
                else:
                    seasonality = None

        return UsagePattern(
            daily_avg=daily_avg,
            weekly_trend=trend,
            volatility=volatility,
            seasonality=seasonality
        )

    def predict_linear(
        self,
        days: int,
        confidence_level: float = 0.95
    ) -> CostPrediction:
        """
        线性回归预测

        Args:
            days: 预测天数
            confidence_level: 置信水平（0-1）

        Returns:
            CostPrediction: 预测结果
        """
        if len(self.historical_data) < 10:
            raise ValueError("Insufficient data for linear prediction")

        # 准备数据
        x = list(range(1, len(self.historical_data) + 1))
        y = [d["cost"] for d in self.historical_data]

        # 简化线性回归（最小二乘法）
        n = len(x)
        sum_x = sum(x)
        sum_y = sum(y)
        sum_xy = sum(xi * yi for xi, yi in zip(x, y))
        sum_x2 = sum(xi ** 2 for xi in x)

        slope = (n * sum_xy - sum_x * sum_y) / (n * sum_x2 - sum_x ** 2)
        intercept = (sum_y - slope * sum_x) / n

        # 生成预测
        predictions = []
        for i in range(1, days + 1):
            day_value = len(self.historical_data) + i
            predicted = slope * day_value + intercept
            predictions.append(predicted)

        # 计算置信区间（基于残差）
        residuals = [y[i] - (slope * x[i] + intercept) for i in range(len(y))]
        mse = sum(r ** 2 for r in residuals) / len(residuals)
        std_error = mse ** 0.5

        # 简化置信区间
        z_score = 1.96  # 95%置信度
        lower_bounds = [p - z_score * std_error for p in predictions]
        upper_bounds = [p + z_score * std_error for p in predictions]

        return CostPrediction(
            model_type=PredictionModel.LINEAR,
            prediction_days=days,
            predictions=predictions,
            confidence_interval=(lower_bounds[-1], upper_bounds[-1]),
            accuracy_score=1.0 / (1 + volatility),
            training_data_points=len(self.historical_data)
        )

    def predict_moving_average(
        self,
        days: int,
        window_size: int = 7
    ) -> CostPrediction:
        """
        移动平均预测

        Args:
            days: 预测天数
            window_size: 移动窗口大小

        Returns:
            CostPrediction: 预测结果
        """
        if len(self.historical_data) < window_size:
            raise ValueError(f"Insufficient data (need {window_size} days)")

        predictions = []
        costs = [d["cost"] for d in self.historical_data]

        for i in range(1, days + 1):
            # 计算最近window_size天的平均值
            if len(costs) >= window_size + i - 1:
                window = costs[-(window_size + i):-(i - 1)]
                avg = sum(window) / window_size
            else:
                # 使用所有可用数据
                avg = sum(costs) / len(costs)

            predictions.append(avg)

        return CostPrediction(
            model_type=PredictionModel.MOVING_AVERAGE,
            prediction_days=days,
            predictions=predictions,
            confidence_interval=(predictions[-1], predictions[-1]),  # 无置信区间
            accuracy_score=0.8,  # 固定准确度
            training_data_points=len(self.historical_data)
        )

    def predict_exponential_smoothing(
        self,
        days: int,
        alpha: float = 0.3
    ) -> CostPrediction:
        """
        指数平滑预测

        Args:
            days: 预测天数
            alpha: 平滑系数（0-1）

        Returns:
            CostPrediction: 预测结果
        """
        if not self.historical_data:
            raise ValueError("No historical data available")

        costs = [d["cost"] for d in self.historical_data]
        predictions = []

        # 简化指数平滑
        smoothed = costs[0]  # 初始值为第一个值
        predictions.append(smoothed)

        for i in range(1, days + 1):
            if i < len(costs):
                # 使用历史值
                smoothed = alpha * costs[i] + (1 - alpha) * smoothed
            else:
                # 预测未来，使用平滑值作为输入
                smoothed = smoothed  # 保持不变

            predictions.append(smoothed)

        return CostPrediction(
            model_type=PredictionModel.EXPONENTIAL_SMOOTHING,
            prediction_days=days,
            predictions=predictions,
            confidence_interval=(predictions[-1] * 0.9, predictions[-1] * 1.1),
            accuracy_score=0.75,
            training_data_points=len(self.historical_data)
        )

    def ensemble_prediction(
        self,
        days: int
    ) -> CostPrediction:
        """
        集成预测（结合多个模型）

        Args:
            days: 预测天数

        Returns:
            CostPrediction: 集成预测结果
        """
        # 获取多个预测
        linear_pred = self.predict_linear(days)
        ma_pred = self.predict_moving_average(days)
        exp_pred = self.predict_exponential_smoothing(days)

        # 加权平均（基于准确性）
        predictions = []
        for i in range(days):
            weights = [linear_pred.accuracy_score, ma_pred.accuracy_score, exp_pred.accuracy_score]
            values = [
                linear_pred.predictions[i],
                ma_pred.predictions[i],
                exp_pred.predictions[i]
            ]

            # 加权平均
            weighted_avg = sum(w * v for w, v in zip(weights, values)) / sum(weights)
            predictions.append(weighted_avg)

        # 使用最保守的置信区间
        all_lower = [p.confidence_interval[0] for p in [linear_pred, ma_pred, exp_pred]]
        all_upper = [p.confidence_interval[1] for p in [linear_pred, ma_pred, exp_pred]]

        return CostPrediction(
            model_type=PredictionModel.ML_BASED,  # 标记为ML/集成
            prediction_days=days,
            predictions=predictions,
            confidence_interval=(min(all_lower), max(all_upper)),
            accuracy_score=0.85,  # 集成通常更准确
            training_data_points=len(self.historical_data)
        )

# 使用示例
def example_cost_prediction():
    """成本预测示例"""
    # 生成模拟历史数据
    import random
    historical_data = []
    base_cost = 10.0

    for i in range(60):
        # 添加一些随机波动和趋势
        daily_cost = base_cost + i * 0.1 + random.uniform(-2, 2)
        historical_data.append({
            "date": (datetime.now() - timedelta(days=60 - i)).strftime("%Y-%m-%d"),
            "cost": max(0, daily_cost)
        })

    predictor = CostPredictor(historical_data)

    # 分析模式
    print("=== 使用模式分析 ===")
    pattern = predictor.analyze_pattern()
    print(f"平均日成本: ${pattern.daily_avg:.2f}")
    print(f"周趋势: {pattern.weekly_trend}")
    print(f"波动性: {pattern.volatility:.3f}")
    print(f"周期性: {pattern.seasonality or 'None'}")

    # 不同模型预测
    print("\n=== 线性回归预测（30天）===")
    linear_pred = predictor.predict_linear(days=30)
    print(f"预测总成本: ${sum(linear_pred.predictions):.2f}")
    print(f"置信区间: [${linear_pred.confidence_interval[0]:.2f}, "
          f"${linear_pred.confidence_interval[1]:.2f}]")
    print(f"准确度评分: {linear_pred.accuracy_score:.2f}")

    print("\n=== 移动平均预测（30天）===")
    ma_pred = predictor.predict_moving_average(days=30)
    print(f"预测总成本: ${sum(ma_pred.predictions):.2f}")

    print("\n=== 指数平滑预测（30天）===")
    exp_pred = predictor.predict_exponential_smoothing(days=30)
    print(f"预测总成本: ${sum(exp_pred.predictions):.2f}")

    print("\n=== 集成预测（30天）===")
    ensemble_pred = predictor.ensemble_prediction(days=30)
    print(f"预测总成本: ${sum(ensemble_pred.predictions):.2f}")
    print(f"置信区间: [${ensemble_pred.confidence_interval[0]:.2f}, "
          f"${ensemble_pred.confidence_interval[1]:.2f}]")

if __name__ == "__main__":
    example_cost_prediction()
```

---

## 3. 模型选择策略

### 3.1 成本感知的模型路由

#### 方法论
智能模型选择平衡质量和成本：
- **成本分层**：根据任务类型选择合适价位的模型
- **性能预算**：基于成本预算选择模型
- **质量要求**：根据质量要求最低选择合适的模型
- **动态调整**：基于使用模式动态调整策略
- **A/B测试**：测试不同模型的实际效果

#### 实现代码

```python
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import json
import asyncio
from datetime import datetime

class ModelTier(Enum):
    """模型层级"""
    MINI = "mini"        # 最便宜，基础能力
    STANDARD = "standard"    # 标准，良好能力
    PRO = "pro"            # 最贵，最高能力

class TaskCategory(Enum):
    """任务类别"""
    SIMPLE_QA = "simple_qa"           # 简单问答
    COMPLEX_REASONING = "complex_reasoning"  # 复杂推理
    CODE_GENERATION = "code_gen"         # 代码生成
    DATA_ANALYSIS = "data_analysis"        # 数据分析
    CREATIVE_WRITING = "creative"         # 创意写作

@dataclass
class ModelSelection:
    """模型选择结果"""
    selected_model: str
    alternative_models: List[str]
    estimated_cost: float
    estimated_quality: float
    reasoning: str
    selection_criteria: Dict[str, Any]

@dataclass
class ModelPerformance:
    """模型性能指标"""
    model_name: str
    avg_latency_ms: float
    avg_cost_per_1k_tokens: float
    success_rate: float
    user_satisfaction_score: float
    sample_size: int

class CostAwareModelSelector:
    """成本感知模型选择器"""

    def __init__(
        self,
        model_configs: Dict[str, Dict[str, float]] = None,
        performance_data: List[ModelPerformance] = None
    ):
        """
        Args:
            model_configs: 模型配置 {model: {cost_per_1k: price}}
            performance_data: 历史性能数据
        """
        self.model_configs = model_configs or {
            "gpt-4o-mini": {"cost_per_1k": 0.00075, "tier": ModelTier.MINI},
            "gpt-4o": {"cost_per_1k": 0.02, "tier": ModelTier.STANDARD},
            "gpt-4-turbo": {"cost_per_1k": 0.04, "tier": ModelTier.PRO},
            "claude-3-5-haiku": {"cost_per_1k": 0.0015, "tier": ModelTier.MINI},
            "claude-3-5-sonnet": {"cost_per_1k": 0.018, "tier": ModelTier.STANDARD},
            "claude-3-5-opus": {"cost_per_1k": 0.09, "tier": ModelTier.PRO}
        }

        self.performance_data = performance_data or []

    def classify_task(self, task_description: str, estimated_tokens: int) -> TaskCategory:
        """
        任务分类

        Args:
            task_description: 任务描述
            estimated_tokens: 预估Token数

        Returns:
            TaskCategory: 任务类别
        """
        # 基于关键词和Token数分类
        keywords = {
            TaskCategory.SIMPLE_QA: ["问", "答", "解释", "什么是"],
            TaskCategory.CODE_GENERATION: ["代码", "程序", "函数", "编写", "implement"],
            TaskCategory.DATA_ANALYSIS: ["分析", "数据", "统计", "报告"],
            TaskCategory.COMPLEX_REASONING: ["推理", "逻辑", "策略", "规划", "决策"],
            TaskCategory.CREATIVE_WRITING: ["写作", "创作", "文案", "故事"]
        }

        # 关键词匹配
        for category, words in keywords.items():
            if any(word in task_description for word in words):
                return category

        # 基于Token数判断复杂度
        if estimated_tokens > 8000:
            return TaskCategory.COMPLEX_REASONING
        elif estimated_tokens > 3000:
            return TaskCategory.CODE_GENERATION

        return TaskCategory.SIMPLE_QA

    def select_by_cost(
        self,
        task_category: TaskCategory,
        max_cost_budget: float = 0.1,
        min_tier: ModelTier = ModelTier.MINI
    ) -> ModelSelection:
        """
        基于成本选择模型

        Args:
            task_category: 任务类别
            max_cost_budget: 最大成本预算
            min_tier: 最低层级

        Returns:
            ModelSelection: 选择结果
        """
        # 筛选符合预算的模型
        affordable_models = []
        for model, config in self.model_configs.items():
            config["name"] = model
            if config["tier"].value >= min_tier.value:
                affordable_models.append(config)

        if not affordable_models:
            raise ValueError("No models within budget")

        # 按成本排序
        affordable_models.sort(key=lambda m: m["cost_per_1k"])

        # 选择最便宜的模型
        selected = affordable_models[0]

        return ModelSelection(
            selected_model=selected["name"],
            alternative_models=[m["name"] for m in affordable_models[1:4]],
            estimated_cost=max_cost_budget,
            estimated_quality=0.7,  # 便宜模型质量分数
            reasoning=f"选择最便宜的模型 {selected['name']} 在预算 ${max_cost_budget} 内",
            selection_criteria={
                "max_budget": max_cost_budget,
                "min_tier": min_tier.value,
                "strategy": "cost_minimization"
            }
        )

    def select_by_quality(
        self,
        task_category: TaskCategory,
        min_quality_score: float = 0.8
    ) -> ModelSelection:
        """
        基于质量选择模型

        Args:
            task_category: 任务类别
            min_quality_score: 最低质量分数

        Returns:
            ModelSelection: 选择结果
        """
        # 根据任务类别和模型层级映射质量要求
        quality_requirements = {
            TaskCategory.SIMPLE_QA: {ModelTier.MINI: 0.7, ModelTier.STANDARD: 0.85},
            TaskCategory.CODE_GENERATION: {ModelTier.MINI: 0.6, ModelTier.STANDARD: 0.8, ModelTier.PRO: 0.95},
            TaskCategory.DATA_ANALYSIS: {ModelTier.MINI: 0.65, ModelTier.STANDARD: 0.85, ModelTier.PRO: 0.95},
            TaskCategory.COMPLEX_REASONING: {ModelTier.STANDARD: 0.85, ModelTier.PRO: 0.95},
            TaskCategory.CREATIVE_WRITING: {ModelTier.STANDARD: 0.8, ModelTier.PRO: 0.9}
        }

        # 获取此任务类别的质量要求
        req = quality_requirements.get(task_category, {})
        selected_tier = ModelTier.STANDARD

        # 找到满足最低质量要求的最高层级
        for tier in [ModelTier.PRO, ModelTier.STANDARD, ModelTier.MINI]:
            if tier.value in req and req[tier.value] >= min_quality_score:
                selected_tier = tier
                break

        # 筛选该层级的模型
        candidates = [
            {**config, "name": model}
            for model, config in self.model_configs.items()
            if config["tier"] == selected_tier
        ]

        if not candidates:
            # 如果没有候选，选择标准层级的第一个模型
            candidates = [
                {**config, "name": model}
                for model, config in self.model_configs.items()
                if config["tier"] == ModelTier.STANDARD
            ]

        selected = candidates[0]
        quality_score = req.get(selected_tier, selected_tier.value, 0.8)

        return ModelSelection(
            selected_model=selected["name"],
            alternative_models=[m["name"] for m in candidates[1:3]],
            estimated_cost=selected["cost_per_1k"] * 100,  # 假设100K tokens
            estimated_quality=quality_score,
            reasoning=f"任务{task_category.value}需要质量分数{quality_score}，选择{selected_tier.value}层级",
            selection_criteria={
                "task_category": task_category.value,
                "min_quality": min_quality_score,
                "selected_tier": selected_tier.value,
                "strategy": "quality_optimization"
            }
        )

    def select_with_ab_testing(
        self,
        task_description: str,
        candidate_models: List[str],
        test_samples: int = 3
    ) -> ModelSelection:
        """
        A/B测试选择模型

        Args:
            task_description: 任务描述
            candidate_models: 候选模型列表
            test_samples: 测试样本数

        Returns:
            ModelSelection: 选择结果
        """
        # 模拟A/B测试结果
        test_results = []

        for model in candidate_models:
            config = self.model_configs.get(model)
            if not config:
                continue

            # 模拟性能和质量评估
            # 实际应用中，这里会调用真实API进行测试
            avg_latency = {
                ModelTier.MINI: 800,
                ModelTier.STANDARD: 1500,
                ModelTier.PRO: 3000
            }.get(config["tier"], 1500)

            quality_score = {
                ModelTier.MINI: 0.7,
                ModelTier.STANDARD: 0.85,
                ModelTier.PRO: 0.95
            }.get(config["tier"], 0.8)

            # 计算综合分数（成本权重0.4，速度权重0.3，质量权重0.3）
            cost_per_1k = config["cost_per_1k"]
            normalized_cost = 1 / (cost_per_1k / 0.00015)  # 归一化
            normalized_latency = 1 / (avg_latency / 3000)  # 归一化

            overall_score = (
                normalized_cost * 0.4 +
                normalized_latency * 0.3 +
                quality_score * 0.3
            )

            test_results.append({
                "model": model,
                "avg_latency_ms": avg_latency,
                "quality_score": quality_score,
                "overall_score": overall_score
            })

        # 选择最佳模型
        best = max(test_results, key=lambda x: x["overall_score"])
        selected_model = best["model"]

        return ModelSelection(
            selected_model=selected_model,
            alternative_models=[r["model"] for r in test_results if r["model"] != selected_model],
            estimated_cost=self.model_configs[selected_model]["cost_per_1k"] * 100,
            estimated_quality=best["quality_score"],
            reasoning=f"A/B测试{test_samples}个样本后，{selected_model}综合得分最高",
            selection_criteria={
                "strategy": "ab_testing",
                "test_samples": test_samples,
                "candidates_tested": candidate_models,
                "test_results": test_results
            }
        )

    def dynamic_model_selection(
        self,
        user_id: str,
        task_description: str,
        estimated_tokens: int
    ) -> ModelSelection:
        """
        动态模型选择

        Args:
            user_id: 用户ID
            task_description: 任务描述
            estimated_tokens: 预估Token数

        Returns:
            ModelSelection: 动态选择结果
        """
        # 获取用户历史性能数据
        user_performance = [
            p for p in self.performance_data
            if hasattr(p, 'user_id') and p.user_id == user_id
        ]

        if user_performance:
            # 计算用户平均成本和满意度
            avg_cost = sum(p.avg_cost_per_1k for p in user_performance) / len(user_performance)
            avg_satisfaction = sum(p.user_satisfaction_score for p in user_performance) / len(user_performance)

            # 基于用户历史调整策略
            if avg_satisfaction >= 0.9:
                # 用户对质量满意，可以优先成本
                return self.select_by_cost(
                    self.classify_task(task_description, estimated_tokens),
                    max_cost_budget=avg_cost * 1.5,  # 允许增加50%预算
                    min_tier=ModelTier.MINI
                )
            elif avg_cost > 0.02:  # 用户习惯用昂贵模型
                return self.select_by_cost(
                    self.classify_task(task_description, estimated_tokens),
                    max_cost_budget=avg_cost * 0.8,  # 降低20%预算
                    min_tier=ModelTier.MINI
                )
            else:
                # 标准平衡
                return self.select_by_quality(
                    self.classify_task(task_description, estimated_tokens),
                    min_quality_score=0.8
                )

        # 没有历史数据，使用默认策略
        return self.select_by_quality(
            self.classify_task(task_description, estimated_tokens),
            min_quality_score=0.8
        )

# 使用示例
def example_model_selection():
    """模型选择示例"""
    selector = CostAwareModelSelector()

    # 示例1：简单问答任务
    print("=== 示例1：简单问答 ===")
    task1 = "解释什么是Python"
    selection1 = selector.select_by_cost(
        TaskCategory.SIMPLE_QA,
        max_cost_budget=0.01  # 1美分
    )
    print(f"任务: {task1}")
    print(f"选择模型: {selection1.selected_model}")
    print(f"预估成本: ${selection1.estimated_cost:.4f}")
    print(f"理由: {selection1.reasoning}")

    # 示例2：代码生成任务
    print("\n=== 示例2：代码生成 ===")
    task2 = "生成一个快速排序算法"
    selection2 = selector.select_by_quality(
        TaskCategory.CODE_GENERATION,
        min_quality_score=0.85
    )
    print(f"任务: {task2}")
    print(f"选择模型: {selection2.selected_model}")
    print(f"预估质量: {selection2.estimated_quality:.2f}")
    print(f"理由: {selection2.reasoning}")

    # 示例3：A/B测试
    print("\n=== 示例3：A/B测试 ===")
    task3 = "分析以下数据并生成报告"
    candidates = ["gpt-4o-mini", "gpt-4o", "claude-3-5-sonnet"]
    selection3 = selector.select_with_ab_testing(task3, candidates)
    print(f"任务: {task3}")
    print(f"选择模型: {selection3.selected_model}")
    print(f"测试候选: {', '.join(candidates[:3])}")
    print(f"理由: {selection3.reasoning}")

if __name__ == "__main__":
    example_model_selection()
```

---

## 4. 预算控制

### 4.1 配额与限制管理

#### 方法论
有效的预算控制防止成本失控：
- **配额设置**：为用户或组织设置Token或成本配额
- **分级限制**：按小时、天、周、月设置限制
- **提前告警**：接近配额时发出告警
- **强制限制**：达到硬限制时阻止请求
- **灵活调整**：支持动态调整配额

#### 实现代码

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
from datetime import datetime, timedelta
import json

class QuotaPeriod(Enum):
    """配额周期"""
    HOURLY = "hourly"
    DAILY = "daily"
    WEEKLY = "weekly"
    MONTHLY = "monthly"

class QuotaAction(Enum):
    """超出配额时的操作"""
    BLOCK = "block"           # 阻止请求
    WARN = "warn"           # 警告但允许
    THROTTLE = "throttle"     # 限流
    UPGRADE = "upgrade"      # 建议升级

@dataclass
class QuotaConfig:
    """配额配置"""
    user_id: str
    max_tokens_per_hour: Optional[int] = None
    max_tokens_per_day: Optional[int] = None
    max_cost_per_day: Optional[float] = None
    max_cost_per_month: Optional[float] = None
    warning_threshold: float = 0.8  # 警告阈值（80%）
    action: QuotaAction = QuotaAction.WARN

@dataclass
class QuotaStatus:
    """配额状态"""
    user_id: str
    period: QuotaPeriod
    limit: float
    used: float
    remaining: float
    usage_percent: float
    status: str  # ok/warning/exceeded
    warning_sent: bool = False
    timestamp: datetime = field(default_factory=datetime.now)

@dataclass
class QuotaEnforcement:
    """配额执行结果"""
    allowed: bool
    action_taken: QuotaAction
    reason: str
    wait_seconds: Optional[float] = None
    upgrade_required: bool = False

class BudgetController:
    """预算控制器"""

    def __init__(self):
        """初始化预算控制器"""
        self.quotas: Dict[str, QuotaConfig] = {}
        self.usage_history: Dict[str, List[Dict]] = defaultdict(list)
        self.alerts_sent: Dict[str, Dict] = {}

    def set_quota(self, quota: QuotaConfig):
        """
        设置配额

        Args:
            quota: 配额配置
        """
        self.quotas[quota.user_id] = quota
        print(f"配额设置: {quota.user_id}")
        print(f"  每小时Token: {quota.max_tokens_per_hour}")
        print(f"  每日Token: {quota.max_tokens_per_day}")
        print(f"  每日成本: ${quota.max_cost_per_day:.2f}")
        print(f"  警告阈值: {quota.warning_threshold * 100}%")

    def check_quota(
        self,
        user_id: str,
        request_tokens: int,
        request_cost: float,
        action: QuotaAction = None
    ) -> QuotaEnforcement:
        """
        检查配额

        Args:
            user_id: 用户ID
            request_tokens: 请求Token数
            request_cost: 请求成本
            action: 指定操作（None表示使用配置的操作）

        Returns:
            QuotaEnforcement: 执行结果
        """
        quota = self.quotas.get(user_id)
        if not quota:
            return QuotaEnforcement(
                allowed=True,
                action_taken=QuotaAction.WARN,
                reason="No quota configured"
            )

        effective_action = action or quota.action

        # 检查小时限制
        if quota.max_tokens_per_hour:
            hour_status = self._check_period_quota(
                user_id, QuotaPeriod.HOURLY,
                quota.max_tokens_per_hour,
                request_tokens
            )

            if not hour_status["allowed"]:
                return QuotaEnforcement(
                    allowed=False,
                    action_taken=effective_action,
                    reason=f"Hourly token limit exceeded: {hour_status['reason']}"
                )

        # 检查日成本限制
        if quota.max_cost_per_day:
            day_status = self._check_period_quota(
                user_id, QuotaPeriod.DAILY,
                quota.max_cost_per_day,
                request_cost
            )

            if not day_status["allowed"]:
                return QuotaEnforcement(
                    allowed=False,
                    action_taken=effective_action,
                    reason=f"Daily cost limit exceeded: {day_status['reason']}",
                    upgrade_required=day_status.get("upgrade_required", False)
                )

        # 检查日Token限制
        if quota.max_tokens_per_day:
            day_token_status = self._check_period_quota(
                user_id, QuotaPeriod.DAILY,
                quota.max_tokens_per_day,
                request_tokens
            )

            if not day_token_status["allowed"]:
                return QuotaEnforcement(
                    allowed=False,
                    action_taken=effective_action,
                    reason=f"Daily token limit exceeded: {day_token_status['reason']}"
                )

        return QuotaEnforcement(
            allowed=True,
            action_taken=QuotaAction.WARN,
            reason="All quotas within limits"
        )

    def _check_period_quota(
        self,
        user_id: str,
        period: QuotaPeriod,
        limit: float,
        request_value: float
    ) -> Dict[str, Any]:
        """
        检查周期性配额

        Args:
            user_id: 用户ID
            period: 周期
            limit: 限制值
            request_value: 请求值

        Returns:
            Dict: 检查结果
        """
        now = datetime.now()

        # 计算当前周期的使用量
        if period == QuotaPeriod.HOURLY:
            period_key = now.strftime("%Y-%m-%d %H")
            window = 3600  # 1小时
        elif period == QuotaPeriod.DAILY:
            period_key = now.strftime("%Y-%m-%d")
            window = 86400  # 1天
        else:
            # 简化：只支持小时和日
            return {"allowed": True, "reason": "Period not supported"}

        # 获取历史记录（模拟）
        history = self.usage_history.get(user_id, [])
        period_history = [
            h for h in history
            if "period_key" in h and h["period_key"] == period_key
        ]

        # 计算已用量
        used = sum(h.get("value", 0) for h in period_history)

        # 检查是否超限
        remaining = max(0, limit - (used + request_value))
        usage_percent = (used + request_value) / limit if limit > 0 else 1.0

        if usage_percent >= 1.0:
            return {
                "allowed": False,
                "reason": "Quota exceeded",
                "upgrade_required": True
            }

        return {
            "allowed": True,
            "used": used,
            "remaining": remaining,
            "usage_percent": usage_percent
        }

    def send_quota_alert(
        self,
        user_id: str,
        status: QuotaStatus
    ):
        """
        发送配额告警

        Args:
            user_id: 用户ID
            status: 配额状态
        """
        alert_key = f"{user_id}_{status.period.value}"

        if alert_key in self.alerts_sent:
            return

        # 模拟发送告警
        print(f"\n=== 配额告警 ===")
        print(f"用户: {user_id}")
        print(f"周期: {status.period.value}")
        print(f"已用: {status.used:.0f}/{status.limit:.0f}")
        print(f"使用率: {status.usage_percent * 100:.1f}%")
        print(f"状态: {status.status.upper()}")

        if status.usage_percent >= 1.0:
            print("⚠️  配额已用尽！请升级或等待下个周期。")
        elif status.usage_percent >= status.warning_threshold:
            print(f"⚠️  接近配额限制（{status.usage_percent * 100:.1f}%）")

        self.alerts_sent[alert_key] = True

    def get_quota_status(
        self,
        user_id: str,
        period: QuotaPeriod
    ) -> Optional[QuotaStatus]:
        """
        获取配额状态

        Args:
            user_id: 用户ID
            period: 配额周期

        Returns:
            Optional[QuotaStatus]: 配额状态
        """
        quota = self.quotas.get(user_id)
        if not quota:
            return None

        now = datetime.now()

        if period == QuotaPeriod.HOURLY:
            limit = quota.max_tokens_per_hour
        elif period == QuotaPeriod.DAILY:
            limit = quota.max_cost_per_day
        else:
            return None

        if not limit:
            return None

        # 计算使用量（简化实现）
        history = self.usage_history.get(user_id, [])
        used = sum(h.get("value", 0) for h in history)

        status = QuotaStatus(
            user_id=user_id,
            period=period,
            limit=limit,
            used=used,
            remaining=max(0, limit - used),
            usage_percent=used / limit if limit > 0 else 0.0
        )

        # 判断状态
        if status.usage_percent >= 1.0:
            status.status = "exceeded"
        elif status.usage_percent >= quota.warning_threshold:
            status.status = "warning"
        else:
            status.status = "ok"

        return status

# 使用示例
def example_budget_control():
    """预算控制示例"""
    controller = BudgetController()

    # 设置配额
    quota = QuotaConfig(
        user_id="user123",
        max_tokens_per_hour=10000,    # 10K tokens/hour
        max_tokens_per_day=50000,    # 50K tokens/day
        max_cost_per_day=5.0,          # $5/day
        warning_threshold=0.8,            # 80%时警告
        action=QuotaAction.WARN
    )

    controller.set_quota(quota)

    # 模拟请求
    requests = [
        {"user_id": "user123", "request_tokens": 5000, "request_cost": 0.05},
        {"user_id": "user123", "request_tokens": 8000, "request_cost": 0.12},
        {"user_id": "user123", "request_tokens": 12000, "request_cost": 0.2},
        {"user_id": "user123", "request_tokens": 15000, "request_cost": 0.3},
        {"user_id": "user123", "request_tokens": 20000, "request_cost": 0.5}
    ]

    for i, req in enumerate(requests, 1):
        print(f"\n=== 请求 {i} ===")
        print(f"请求Token: {req['request_tokens']}")
        print(f"预估成本: ${req['request_cost']:.4f}")

        result = controller.check_quota(
            req["user_id"],
            req["request_tokens"],
            req["request_cost"]
        )

        print(f"允许: {result['allowed']}")
        print(f"操作: {result['action_taken'].value}")
        if result["allowed"]:
            print("✅ 请求通过")
        else:
            print(f"❌  请求被拒绝: {result['reason']}")

            if result.get("upgrade_required"):
                print("💡 建议: 升级到更高配额的套餐")

        # 记录使用（模拟）
        now = datetime.now()
        controller.usage_history["user123"].append({
            "timestamp": now.strftime("%Y-%m-%d %H:%M:%S"),
            "value": req["request_tokens"],
            "cost": req["request_cost"]
        })

        # 检查并发送告警
        day_status = controller.get_quota_status("user123", QuotaPeriod.DAILY)
        if day_status:
            controller.send_quota_alert("user123", day_status)

if __name__ == "__main__":
    example_budget_control()
```

---

## 5. 优化建议

### 5.1 智能成本优化

#### 方法论
主动的成本优化帮助持续降低支出：
- **模式识别**：识别高成本使用模式
- **替代建议**：推荐更便宜的替代方案
- **缓存建议**：建议缓存重复内容
- **批量优化**：建议合并请求以降低调用次数
- **提示词优化**：建议精简Prompt
- **模型降级**：建议在合适场景使用更便宜的模型

#### 实现代码

```python
from typing import List, Dict, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
import statistics
from datetime import datetime, timedelta

class OptimizationType(Enum):
    """优化类型"""
    CACHE = "cache"              # 缓存优化
    BATCH = "batch"              # 批处理优化
    MODEL_DOWNGRADE = "downgrade"  # 模型降级
    PROMPT_OPTIMIZATION = "prompt"   # Prompt优化
    REQUEST_REDUTION = "reduction"    # 请求减少

@dataclass
class OptimizationOpportunity:
    """优化机会"""
    optimization_type: OptimizationType
    description: str
    potential_savings: float  # 潜在节省（美元）
    effort: str  # 实施难度
    priority: int  # 优先级（1-10）
    estimated_impact: str  # 预估影响
    implementation_steps: List[str] = field(default_factory=list)

@dataclass
class CostOptimizationReport:
    """成本优化报告"""
    user_id: str
    period_start: datetime
    period_end: datetime
    total_cost: float
    optimization_opportunities: List[OptimizationOpportunity]
    total_potential_savings: float = field(init=False)
    top_recommendations: List[str] = field(default_factory=list)

    def __post_init__(self):
        self.total_potential_savings = sum(
            opp.potential_savings for opp in self.optimization_opportunities
        )

class CostOptimizer:
    """成本优化器"""

    def __init__(self, model_pricing: Dict[str, Dict[str, float]]):
        """
        Args:
            model_pricing: 模型价格配置
        """
        self.pricing = model_pricing

    def analyze_usage_patterns(
        self,
        usage_data: List[Dict[str, Any]]
    ) -> List[OptimizationOpportunity]:
        """
        分析使用模式并识别优化机会

        Args:
            usage_data: 使用数据列表

        Returns:
            List[OptimizationOpportunity]: 优化机会列表
        """
        opportunities = []

        if not usage_data:
            return opportunities

        # 1. 重复请求检测（缓存机会）
        cache_opps = self._detect_cache_opportunities(usage_data)
        opportunities.extend(cache_opps)

        # 2. 小请求检测（批处理机会）
        batch_opps = self._detect_batch_opportunities(usage_data)
        opportunities.extend(batch_opps)

        # 3. 高端模型检测（降级机会）
        downgrade_opps = self._detect_downgrade_opportunities(usage_data)
        opportunities.extend(downgrade_opps)

        # 4. 长Prompt检测（Prompt优化机会）
        prompt_opps = self._detect_prompt_optimizations(usage_data)
        opportunities.extend(prompt_opps)

        return opportunities

    def _detect_cache_opportunities(
        self,
        usage_data: List[Dict[str, Any]]
    ) -> List[OptimizationOpportunity]:
        """检测缓存机会"""
        opportunities = []
        seen_prompts = {}

        for record in usage_data:
            prompt_hash = self._hash_prompt(record.get("prompt", ""))

            if prompt_hash in seen_prompts:
                # 重复请求，建议缓存
                prev_record = seen_prompts[prompt_hash]
                times_used = prev_record.get("count", 0)
                cost = prev_record.get("total_cost", 0.0)

                opportunities.append(OptimizationOpportunity(
                    optimization_type=OptimizationType.CACHE,
                    description=f"重复的Prompt {times_used}次，成本${cost:.4f}",
                    potential_savings=cost * (times_used - 1),
                    effort="低",
                    priority=8,
                    estimated_impact=f"节省{cost * 0.9:.2f}美元",
                    implementation_steps=[
                        "1. 实现Prompt哈希缓存",
                        "2. 检查缓存后再调用API",
                        "3. 设置合理的TTL"
                    ]
                ))
            else:
                seen_prompts[prompt_hash] = {
                    "prompt": record.get("prompt", ""),
                    "count": seen_prompts.get(prompt_hash, {}).get("count", 0) + 1,
                    "total_cost": record.get("cost", 0.0) + seen_prompts.get(prompt_hash, {}).get("total_cost", 0.0)
                }

        return opportunities

    def _detect_batch_opportunities(
        self,
        usage_data: List[Dict[str, Any]]
    ) -> List[OptimizationOpportunity]:
        """检测批处理机会"""
        opportunities = []

        # 按时间分组（5分钟窗口）
        time_groups = defaultdict(list)
        for record in usage_data:
            minute = int(record.get("timestamp", datetime.now()).timestamp() / 60)
            window = minute // 5
            time_groups[window].append(record)

        for window, records in time_groups.items():
            if len(records) >= 10:  # 5分钟内超过10个请求
                total_cost = sum(r.get("cost", 0.0) for r in records)
                avg_cost = total_cost / len(records)

                # 假设批处理可以减少50%的调用
                opportunities.append(OptimizationOpportunity(
                    optimization_type=OptimizationType.BATCH,
                    description=f"5分钟内{len(records)}个小请求，可批处理",
                    potential_savings=total_cost * 0.5,  # 节省50%
                    effort="中",
                    priority=7,
                    estimated_impact=f"节省{total_cost * 0.5:.2f}美元",
                    implementation_steps=[
                        "1. 实现请求队列",
                        "2. 累积短时间窗口内的请求",
                        "3. 批量调用API",
                        "4. 考虑流式处理"
                    ]
                ))

        return opportunities

    def _detect_downgrade_opportunities(
        self,
        usage_data: List[Dict[str, Any]]
    ) -> List[OptimizationOpportunity]:
        """检测模型降级机会"""
        opportunities = []

        for record in usage_data:
            model = record.get("model", "")
            model_type = model.split("-")[0] if "-" in model else model

            # 如果使用了PRO模型但任务简单
            if model_type == "gpt-4-turbo" or model_type == "claude-3-5-opus":
                task_type = record.get("task_type", "")
                simple_tasks = ["qa", "translation", "summarization"]

                if any(task in task_type.lower() for task in simple_tasks):
                    # PRO模型用于简单任务
                    pro_cost = record.get("cost", 0.0)

                    # 计算使用标准模型的成本
                    standard_model = "gpt-4o" if "gpt" in model else "claude-3-5-sonnet"
                    standard_cost = pro_cost * 0.5  # 简化：标准模型是PRO的50%

                    opportunities.append(OptimizationOpportunity(
                        optimization_type=OptimizationType.MODEL_DOWNGRADE,
                        description=f"PRO模型用于{task_type}任务，可降级到标准模型",
                        potential_savings=pro_cost - standard_cost,
                        effort="低",
                        priority=9,
                        estimated_impact=f"节省{pro_cost - standard_cost:.2f}美元",
                        implementation_steps=[
                            f"1. 将{task_type}任务路由到{standard_model}",
                            f"2. 监控质量指标",
                            f"3. 如质量可接受，保持降级"
                        ]
                    ))

        return opportunities

    def _detect_prompt_optimizations(
        self,
        usage_data: List[Dict[str, Any]]
    ) -> List[OptimizationOpportunity]:
        """检测Prompt优化机会"""
        opportunities = []

        for record in usage_data:
            prompt = record.get("prompt", "")
            tokens = record.get("tokens", 0)
            cost = record.get("cost", 0.0)

            # 检查长Prompt
            if tokens > 2000 and "请" in prompt[:100]:
                # 长指令Prompt，可以精简
                potential_reduction = (tokens - 1000) / tokens  # 减少50%

                opportunities.append(OptimizationOpportunity(
                    optimization_type=OptimizationType.PROMPT_OPTIMIZATION,
                    description=f"长指令Prompt({tokens} tokens)可以精简",
                    potential_savings=cost * potential_reduction,
                    effort="低",
                    priority=8,
                    estimated_impact=f"节省{cost * potential_reduction:.2f}美元",
                    implementation_steps=[
                        "1. 移除冗余说明",
                        "2. 使用系统Prompt",
                        "3. 精简指令",
                        "4. 测试质量影响"
                    ]
                ))

            # 检查冗余上下文
            if tokens > 3000:
                # 可能传递了过多上下文
                potential_reduction = 0.3  # 减少30%

                opportunities.append(OptimizationOpportunity(
                    optimization_type=OptimizationType.REQUEST_REDUTION,
                    description=f"可能传递了过多上下文({tokens} tokens)",
                    potential_savings=cost * potential_reduction,
                    effort="中",
                    priority=7,
                    estimated_impact=f"节省{cost * potential_reduction:.2f}美元",
                    implementation_steps=[
                        "1. 审查上下文传递",
                        "2. 实施上下文窗口管理",
                        "3. 只传递必要信息",
                        "4. 使用语义检索"
                    ]
                ))

        return opportunities

    def _hash_prompt(self, prompt: str) -> str:
        """生成Prompt哈希"""
        import hashlib
        return hashlib.md5(prompt.encode()).hexdigest()[:16]

    def generate_report(
        self,
        user_id: str,
        usage_data: List[Dict[str, Any]]
    ) -> CostOptimizationReport:
        """
        生成成本优化报告

        Args:
            user_id: 用户ID
            usage_data: 使用数据

        Returns:
            CostOptimizationReport: 优化报告
        """
        if not usage_data:
            return CostOptimizationReport(
                user_id=user_id,
                period_start=datetime.now(),
                period_end=datetime.now(),
                total_cost=0.0,
                optimization_opportunities=[]
            )

        # 分析优化机会
        opportunities = self.analyze_usage_patterns(usage_data)

        # 计算总成本
        total_cost = sum(r.get("cost", 0.0) for r in usage_data)

        # 按优先级排序
        opportunities.sort(key=lambda x: -x.priority)

        # 生成顶级建议
        top_recommendations = [
            opp.description
            for opp in opportunities[:5]
        ]

        return CostOptimizationReport(
            user_id=user_id,
            period_start=min(
                (datetime.fromisoformat(r["timestamp"]) for r in usage_data)
            ),
            period_end=datetime.now(),
            total_cost=total_cost,
            optimization_opportunities=opportunities,
            top_recommendations=top_recommendations
        )

# 使用示例
def example_cost_optimization():
    """成本优化示例"""
    optimizer = CostOptimizer({
        "gpt-4o-mini": {"cost_per_1k": 0.00075},
        "gpt-4o": {"cost_per_1k": 0.02},
        "gpt-4-turbo": {"cost_per_1k": 0.04}
    })

    # 生成模拟使用数据
    import random
    usage_data = []
    base_prompt = "请解释以下概念"

    for i in range(100):
        task_type = random.choice(["qa", "translation", "summarization", "code_gen"])
        model = random.choice(["gpt-4o-mini", "gpt-4o", "gpt-4-turbo"])
        tokens = random.randint(100, 3000)

        # 计算成本
        cost_per_1k = {
            "gpt-4o-mini": 0.00075,
            "gpt-4o": 0.02,
            "gpt-4-turbo": 0.04
        }[model]

        cost = (tokens / 1000) * cost_per_1k

        usage_data.append({
            "timestamp": (datetime.now() - timedelta(hours=100 - i)).strftime("%Y-%m-%d %H:%M:%S"),
            "model": model,
            "task_type": task_type,
            "prompt": base_prompt,
            "tokens": tokens,
            "cost": cost
        })

    # 生成优化报告
    report = optimizer.generate_report("user123", usage_data)

    print("=== 成本优化报告 ===")
    print(f"用户: {report.user_id}")
    print(f"分析周期: {report.period_start} 至 {report.period_end}")
    print(f"总成本: ${report.total_cost:.2f}")
    print(f"潜在节省: ${report.total_potential_savings:.2f}")

    print(f"\n优化机会: {len(report.optimization_opportunities)}")
    print("-" * 60)

    for opp in report.optimization_opportunities[:10]:
        print(f"\n优先级 {opp.priority}/10: {opp.optimization_type.value.upper()}")
        print(f"  描述: {opp.description}")
        print(f"  潜在节省: ${opp.potential_savings:.2f}")
        print(f"  实施难度: {opp.effort}")
        print(f"  预估影响: {opp.estimated_impact}")

    print(f"\n顶级建议:")
    for i, rec in enumerate(report.top_recommendations, 1):
        print(f"{i}. {rec}")

if __name__ == "__main__":
    example_cost_optimization()
```

---

## 6. ROI分析

### 6.1 投资回报计算

#### 方法论
ROI分析评估Agent应用的价值：
- **成本效益分析**：对比成本和产生的价值
- **用户满意度**：衡量用户体验质量
- **效率提升**：量化自动化带来的效率提升
- **错误减少**：计算减少的人工错误成本
- **收入增长**：估算AI应用带来的收入增长

#### 实现代码

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
import statistics
from datetime import datetime, timedelta

class ROIValueType(Enum):
    """ROI值类型"""
    TIME_SAVINGS = "time_savings"      # 时间节省
    COST_SAVINGS = "cost_savings"      # 成本节省
    QUALITY_IMPROVEMENT = "quality"    # 质量提升
    ERROR_REDUTION = "error_reduction" # 错误减少
    REVENUE_INCREASE = "revenue_increase" # 收入增长

@dataclass
class ROIMetric:
    """ROI指标"""
    metric_type: ROIValueType
    description: str
    baseline_value: float
    current_value: float
    improvement_percent: float
    monetary_value: Optional[float] = None  # 货币价值（美元）

@dataclass
class ROIAnalysis:
    """ROI分析"""
    analysis_period: str  # 分析周期
    agent_name: str
    total_cost: float
    total_value: float
    roi_percent: float
    payback_period_days: int
    net_value: float
    metrics: List[ROIMetric]
    insights: List[str] = field(default_factory=list)
    recommendations: List[str] = field(default_factory=list)

class ROICalculator:
    """ROI计算器"""

    def __init__(
        self,
        hourly_labor_cost: float = 50.0,
        hourly_cost_per_error: float = 200.0
    ):
        """
        Args:
            hourly_labor_cost: 每小时人工成本（美元）
            hourly_cost_per_error: 每个错误的成本（美元）
        """
        self.labor_cost = hourly_labor_cost
        self.error_cost = hourly_cost_per_error

    def calculate(
        self,
        agent_data: Dict[str, Any]
    ) -> ROIAnalysis:
        """
        计算ROI

        Args:
            agent_data: Agent数据，包含：
                - cost: 总成本
                - metrics: 指标数据
                - baseline: 基线数据
                - current: 当前数据

        Returns:
            ROIAnalysis: ROI分析结果
        """
        total_cost = agent_data.get("cost", 0.0)
        metrics_data = agent_data.get("metrics", {})
        baseline_data = agent_data.get("baseline", {})
        current_data = agent_data.get("current", {})

        metrics = []

        # 1. 时间节省
        if "hours_worked" in metrics_data:
            baseline_hours = baseline_data.get("hours_worked", 0.0)
            current_hours = current_data.get("hours_worked", 0.0)

            time_savings = baseline_hours - current_hours
            if time_savings > 0:
                monetary_value = time_savings * self.labor_cost
                metrics.append(ROIMetric(
                    metric_type=ROIValueType.TIME_SAVINGS,
                    description="工作时间节省",
                    baseline_value=baseline_hours,
                    current_value=current_hours,
                    improvement_percent=(time_savings / baseline_hours * 100),
                    monetary_value=monetary_value
                ))

        # 2. 错误减少
        if "errors" in metrics_data:
            baseline_errors = baseline_data.get("errors", 0.0)
            current_errors = current_data.get("errors", 0.0)

            error_reduction = baseline_errors - current_errors
            if error_reduction > 0:
                monetary_value = error_reduction * self.error_cost
                metrics.append(ROIMetric(
                    metric_type=ROIValueType.ERROR_REDUTION,
                    description="错误数量减少",
                    baseline_value=baseline_errors,
                    current_value=current_errors,
                    improvement_percent=(error_reduction / baseline_errors * 100 if baseline_errors > 0 else 0),
                    monetary_value=monetary_value
                ))

        # 3. 成本节省
        if "manual_cost" in metrics_data:
            baseline_cost = baseline_data.get("manual_cost", 0.0)
            current_cost = current_data.get("manual_cost", 0.0)

            cost_savings = baseline_cost - current_cost
            if cost_savings > 0:
                metrics.append(ROIMetric(
                    metric_type=ROIValueType.COST_SAVINGS,
                    description="手动成本节省",
                    baseline_value=baseline_cost,
                    current_value=current_cost,
                    improvement_percent=(cost_savings / baseline_cost * 100 if baseline_cost > 0 else 0),
                    monetary_value=cost_savings
                ))

        # 4. 质量提升（通过用户满意度）
        if "satisfaction_score" in metrics_data:
            baseline_sat = baseline_data.get("satisfaction_score", 3.0)
            current_sat = current_data.get("satisfaction_score", 4.0)

            quality_improvement = current_sat - baseline_sat
            if quality_improvement > 0:
                # 估算质量提升的货币价值（每个0.5分 = $100/月）
                monthly_value = quality_improvement * 200
                metrics.append(ROIMetric(
                    metric_type=ROIValueType.QUALITY_IMPROVEMENT,
                    description="用户满意度提升",
                    baseline_value=baseline_sat,
                    current_value=current_sat,
                    improvement_percent=(quality_improvement / 5.0 * 100),  # 满分5分
                    monetary_value=monthly_value
                ))

        # 计算总价值
        total_value = sum(
            m.monetary_value or 0.0
            for m in metrics
            if m.monetary_value is not None
        )

        # 计算ROI
        if total_cost > 0:
            roi_percent = ((total_value - total_cost) / total_cost) * 100
            net_value = total_value - total_cost
        else:
            roi_percent = 0.0
            net_value = total_value

        # 计算投资回收期（月）
        monthly_net = net_value / 12 if net_value > 0 else 0
        payback_months = total_cost / monthly_net if monthly_net > 0 else 999

        # 生成洞察和建议
        insights = self._generate_insights(metrics, roi_percent)
        recommendations = self._generate_recommendations(metrics, roi_percent)

        return ROIAnalysis(
            analysis_period=agent_data.get("period", "30 days"),
            agent_name=agent_data.get("agent_name", "unknown"),
            total_cost=total_cost,
            total_value=total_value,
            roi_percent=roi_percent,
            payback_period_days=int(payback_months * 30),
            net_value=net_value,
            metrics=metrics,
            insights=insights,
            recommendations=recommendations
        )

    def _generate_insights(
        self,
        metrics: List[ROIMetric],
        roi_percent: float
    ) -> List[str]:
        """生成洞察"""
        insights = []

        if roi_percent > 50:
            insights.append("ROI超过50%，投资回报非常高")
        elif roi_percent > 20:
            insights.append("ROI在20-50%之间，投资回报良好")
        elif roi_percent > 0:
            insights.append("ROI在0-20%之间，投资回报尚可")
        else:
            insights.append("ROI为负值，需要优化以实现盈利")

        # 分析各指标贡献
        time_metrics = [m for m in metrics if m.metric_type == ROIValueType.TIME_SAVINGS]
        if time_metrics:
            avg_time_saving = statistics.mean(
                [m.improvement_percent for m in time_metrics]
            )
            insights.append(f"平均时间节省{avg_time_saving:.1f}%")

        return insights

    def _generate_recommendations(
        self,
        metrics: List[ROIMetric],
        roi_percent: float
    ) -> List[str]:
        """生成建议"""
        recommendations = []

        if roi_percent < 0:
            recommendations.append("考虑优化Agent配置以降低成本")
            recommendations.append("评估是否Agent的使用场景合适")
        elif roi_percent < 10:
            recommendations.append("ROI较低，建议扩大使用规模")
            recommendations.append("寻找更多高价值用例")
        else:
            recommendations.append("ROI表现良好，考虑投资更多资源")
            recommendations.append("探索将Agent集成到更多工作流")

        return recommendations

# 使用示例
def example_roi_analysis():
    """ROI分析示例"""
    calculator = ROICalculator(
        hourly_labor_cost=60.0,
        hourly_cost_per_error=300.0
    )

    # 模拟数据
    agent_data = {
        "period": "30 days",
        "agent_name": "Customer Support Bot",
        "cost": 2000.0,  # $2000 total cost

        "baseline": {
            "hours_worked": 800,  # 基线：800小时人工工作
            "errors": 200,  # 基线：200个错误
            "manual_cost": 5000.0,  # 基线：$5000手动成本
            "satisfaction_score": 3.0  # 基线：3/5满意度
        },

        "current": {
            "hours_worked": 600,  # 当前：600小时（节省200小时）
            "errors": 50,  # 当前：50个错误（减少150个）
            "manual_cost": 3000.0,  # 当前：$3000手动成本（节省$2000）
            "satisfaction_score": 4.0  # 当前：4/5满意度（提升1分）
        },

        "metrics": []  # 计算器将填充指标
    }

    # 计算ROI
    roi = calculator.calculate(agent_data)

    # 输出结果
    print("=== ROI分析 ===")
    print(f"Agent: {roi.agent_name}")
    print(f"分析周期: {roi.analysis_period}")
    print(f"\n财务指标:")
    print(f"  总成本: ${roi.total_cost:.2f}")
    print(f"  总价值: ${roi.total_value:.2f}")
    print(f"  净值: ${roi.net_value:.2f}")
    print(f"  ROI: {roi.roi_percent:.1f}%")
    print(f"  回收期: {roi.payback_period_days}天")

    print(f"\n详细指标:")
    for metric in roi.metrics:
        metric_name = {
            ROIValueType.TIME_SAVINGS: "时间节省",
            ROIValueType.ERROR_REDUTION: "错误减少",
            ROIValueType.COST_SAVINGS: "成本节省",
            ROIValueType.QUALITY_IMPROVEMENT: "质量提升"
        }[metric.metric_type]

        print(f"  {metric_name}:")
        print(f"    基线: {metric.baseline_value}")
        print(f"    当前: {metric.current_value}")
        print(f"    提升: {metric.improvement_percent:.1f}%")
        if metric.monetary_value:
            print(f"    货币价值: ${metric.monetary_value:.2f}/月")

    print(f"\n洞察:")
    for insight in roi.insights:
        print(f"  • {insight}")

    print(f"\n建议:")
    for rec in roi.recommendations:
        print(f"  • {rec}")

if __name__ == "__main__":
    example_roi_analysis()
```

---

## 本章总结

### 核心要点

1. **Token监控**
   - 实时追踪所有API调用
   - 多维度统计和分析
   - 智能告警机制
   - 基于历史的成本预测

2. **成本预测**
   - 使用多种预测模型
   - 趋势分析和模式识别
   - 置信区间提供
   - 集成预测提升准确度

3. **模型选择**
   - 成本感知的路由策略
   - 基于质量的模型选择
   - A/B测试优化
   - 动态策略调整
   - 历史性能考虑

4. **预算控制**
   - 多层级配额管理
   - 配置的执行策略
   - 提前告警通知
   - 自动限制机制
   - 灵活配额调整

5. **优化建议**
   - 识别重复请求
   - 批处理机会检测
   - 模型降级建议
   - Prompt优化推荐
   - 成本节省计算

6. **ROI分析**
   - 多维度价值量化
   - 投资回报计算
   - 回收期分析
   - 净值评估
   - 可执行建议

### 最佳实践清单

- [ ] 实现完整的Token监控系统
- [ ] 配置多层级预算控制
- [ ] 使用成本感知的模型选择
- [ ] 定期生成成本报告
- [ ] 实施智能告警机制
- [ ] 分析使用模式并优化
- [ ] 计算和监控ROI
- [ ] 提供成本优化建议
- [ ] 设置合理的配额阈值
- [ ] 实现自动成本控制

### 成本管理检查表

| 管理项 | 状态 | 影响 |
|---------|--------|------|
| 实时Token追踪 | ☐ | 成本透明 |
| 成本预测模型 | ☐ | 预算规划 |
| 多层级配额控制 | ☐ | 支出控制 |
| 智能模型选择 | ☐ | 成本优化 |
| 使用模式分析 | ☐ | 优化机会识别 |
| ROI计算 | ☐ | 价值评估 |
| 自动告警 | ☐ | 及时干预 |
| 优化建议 | ☐ | 持续改进 |
| 报告生成 | ☐ | 决策支持 |

---

## 延伸阅读

### Token计费

1. **OpenAI Pricing**
   - 📚 官方：https://openai.com/pricing
   - 📚 内容：模型定价、Token计费、批量折扣
   - 📚 使用：准确计算成本

2. **Anthropic Pricing**
   - 📚 官方：https://www.anthropic.com/pricing
   - 📚 内容：Claude模型定价、输入/输出Token
   - 📚 使用：Claude成本计算

3. **Tokenizers Comparison**
   - 📚 GitHub：https://github.com/openai/tiktoken
   - 📚 内容：多模型tokenizer对比
   - 📚 使用：精确Token计数

### 成本优化

4. **Prompt Engineering for Cost**
   - 📚 指南：https://www.promptinguide.ai/reduce-cost
   - 📚 内容：降低Token使用的Prompt技巧
   - 📚 应用：优化Prompt减少成本

5. **Model Selection Guide**
   - 📚 文章：https://platform.openai.com/docs/guides/model-selection
   - 📚 内容：模型选择策略、成本/质量权衡
   - 📚 应用：选择合适模型

6. **Caching for Cost Reduction**
   - 📚 文章：https://aws.amazon.com/blogs/architecture/implementing-caching/
   - 📚 内容：缓存策略、成本优化
   - 📚 使用：减少重复调用

### 预算管理

7. **Cost Budgeting Best Practices**
   - 📚 指南：https://aws.amazon.com/cost-management/
   - 📚 内容：预算规划、成本预测
   - 📚 应用：控制云服务成本

8. **LangChain Cost Tracking**
   - 📚 文档：https://python.langchain.com/docs/guides/production/cost_tracking/
   - 📚 内容：LangChain成本跟踪
   - 📚 使用：监控Agent应用成本

9. **Terraform Cost Management**
   - 📚 文档：https://www.terraform.io/docs/cloud/
   - 📚 内容：基础设施成本管理
   - 📚 使用：控制资源成本

### 成本监控

10. **AWS Cost Explorer**
    - 📚 文档：https://docs.aws.amazon.com/cost-management/
    - 📚 内容：成本分析、预算告警
    - 📚 使用：AWS成本监控

11. **Google Cloud Billing**
    - 📚 文档：https://cloud.google.com/billing/docs/howto/
    - 📚 内容：计费分析、成本控制
    - 📚 使用：GCP成本管理

12. **Azure Cost Management**
    - 📚 文档：https://learn.microsoft.com/azure/cost-management-billing/
    - 📚 内容：成本分析、预算设置
    - 📚 使用：Azure成本控制

### ROI分析

13. **LLM ROI Calculator**
    - 📚 工具：https://www.arize.com/llm-roi-calculator
    - 🛠️ 功能：LLM ROI计算
    - 🛠️ 使用：评估LLM投资回报

14. **Calculating LLM Value**
    - 📚 文章：https://www.anthropic.com/claude/docs/cost-optimization
    - 📚 内容：LLM价值计算方法
    - 📚 应用：证明AI投资价值

### 实战案例

15. **LangChain Cost Optimization**
    - 📚 教程：https://python.langchain.com/docs/use_cases/agents/agent_cost/
    - 📚 内容：Agent成本优化示例
    - 📚 使用：降低Agent应用成本

16. **Cost Optimization Examples**
    - 📚 GitHub：https://github.com/llm-cost-optimization/awesome-llm-cost-optimization
    - 📚 内容：成本优化技巧、工具、案例
    - 📚 价值：全面的优化资源

17. **LLM Cost Tracking**
    - 🛠️ GitHub：https://github.com/AgentaAi/llm-cost-tracker
    - 🛠️ 功能：Token使用跟踪、成本预测
    - 🛠️ 使用：监控LLM成本

### 社区资源

18. **r/LocalLLMMA**
    - 💬 Reddit：https://www.reddit.com/r/LocalLLMMA/
    - 💬 内容：本地LLM成本优化
    - 💬 价值：降低API调用成本

19. **Awesome LLM Cost Optimization**
    - 📚 GitHub：https://github.com/e2b-dev/awesome-llm-cost-optimization
    - 📚 内容：LLM成本优化资源
    - 📚 范围：工具、论文、指南

### 学术研究

20. **The Economics of Large Language Models**
    - 🔬 论文：https://arxiv.org/abs/2303.04424
    - 🔬 内容：LLM经济分析、成本模型
    - 🔬 应用：理解LLM成本结构

21. **Efficient Large Language Models**
    - 🔬 论文：https://arxiv.org/abs/2312.10985
    - 🔬 内容：高效LLM架构、推理优化
    - 🔬 应用：降低推理成本

### 相关章节

- 📖 [08-性能优化](./08-performance-optimization.md) - Token使用和缓存优化
- 📖 [06-评估与测试](./06-evaluation-testing.md) - 成本效益评估
- 📖 [05-部署配置](./05-deployment-config.md) - 基础设施成本控制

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
