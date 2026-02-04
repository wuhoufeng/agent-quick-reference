# Agent可观测性与调试最佳实践

## 目录

- [x] 1. Trace追踪系统
- [x] 2. LangSmith集成
- [x] 3. 调试技巧
- [x] 4. 日志分析
- [x] 5. 异常诊断
- [x] 6. 性能分析

---

## 1. Trace追踪系统

### 1.1 分布式追踪架构

#### 方法论
Trace追踪提供完整的执行链路可视化：
- **Span记录**：每个操作的开始和结束时间
- **父子关系**：建立操作之间的依赖关系
- **标签注解**：添加上下文信息（模型、参数、Token）
- **日志关联**：将所有日志与Trace关联
- **跨服务追踪**：支持分布式系统的端到端追踪

**核心组件**：
1. Tracer：Trace生成器
2. Span：单个操作单元
3. SpanContext：上下文传递
4. Exporter：数据导出

#### 实现代码

```python
from typing import Dict, List, Any, Optional, Callable, ContextManager
from dataclasses import dataclass, field
from enum import Enum
from contextlib import contextmanager
import time
import uuid
from datetime import datetime
import json
import threading

class SpanKind(Enum):
    """Span类型"""
    INTERNAL = "internal"  # 内部操作
    LLM_CALL = "llm_call"  # LLM调用
    TOOL_CALL = "tool_call"  # 工具调用
    AGENT_STEP = "agent_step"  # Agent步骤
    HTTP_REQUEST = "http_request"  # HTTP请求

@dataclass
class Span:
    """操作单元（Span）"""
    trace_id: str
    span_id: str
    parent_span_id: Optional[str] = None
    kind: SpanKind = SpanKind.INTERNAL
    name: str
    start_time: float
    end_time: Optional[float] = None
    status: str = "ok"  # ok/error/timeout
    tags: Dict[str, str] = field(default_factory=dict)
    logs: List[Dict[str, Any]] = field(default_factory=list)
    metadata: Dict[str, Any] = field(default_factory=dict)

    @property
    def duration_ms(self) -> float:
        """持续时间（毫秒）"""
        if self.end_time is None:
            return 0.0
        return (self.end_time - self.start_time) * 1000

    @property
    def is_finished(self) -> bool:
        """是否完成"""
        return self.end_time is not None

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "trace_id": self.trace_id,
            "span_id": self.span_id,
            "parent_span_id": self.parent_span_id,
            "kind": self.kind.value,
            "name": self.name,
            "start_time": self.start_time,
            "end_time": self.end_time,
            "duration_ms": self.duration_ms,
            "status": self.status,
            "tags": self.tags,
            "logs": self.logs,
            "metadata": self.metadata
        }

@dataclass
class Trace:
    """Trace对象"""
    trace_id: str
    root_span_id: str
    start_time: float
    end_time: Optional[float] = None
    spans: List[Span] = field(default_factory=list)
    tags: Dict[str, str] = field(default_factory=dict)

    @property
    def duration_ms(self) -> float:
        """总持续时间"""
        if self.end_time is None:
            return 0.0
        return (self.end_time - self.start_time) * 1000

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "trace_id": self.trace_id,
            "root_span_id": self.root_span_id,
            "start_time": self.start_time,
            "end_time": self.end_time,
            "duration_ms": self.duration_ms,
            "tags": self.tags,
            "spans": [s.to_dict() for s in self.spans]
        }

class Tracer:
    """追踪器"""

    def __init__(
        self,
        service_name: str,
        exporter: Any = None
    ):
        """
        Args:
            service_name: 服务名称
            exporter: 数据导出器
        """
        self.service_name = service_name
        self.exporter = exporter
        self.active_traces: Dict[str, Trace] = {}
        self.active_spans: Dict[str, Span] = {}

    def start_trace(
        self,
        name: str,
        tags: Dict[str, str] = None
    ) -> Tuple[str, Span]:
        """
        开始一个Trace

        Args:
            name: Trace名称
            tags: 标签

        Returns:
            Tuple: (trace_id, root_span)
        """
        trace_id = str(uuid.uuid4())
        span_id = str(uuid.uuid4())

        trace = Trace(
            trace_id=trace_id,
            root_span_id=span_id,
            start_time=time.time(),
            tags=tags or {}
        )

        span = Span(
            trace_id=trace_id,
            span_id=span_id,
            kind=SpanKind.INTERNAL,
            name=name,
            start_time=time.time()
        )

        self.active_traces[trace_id] = trace
        self.active_spans[span_id] = span

        return trace_id, span

    def start_span(
        self,
        name: str,
        kind: SpanKind = SpanKind.INTERNAL,
        parent_span_id: Optional[str] = None,
        tags: Dict[str, str] = None
    ) -> Span:
        """
        开始一个Span

        Args:
            name: Span名称
            kind: Span类型
            parent_span_id: 父Span ID
            tags: 标签

        Returns:
            Span: 创建的Span
        """
        span_id = str(uuid.uuid4())

        # 如果指定了parent，使用parent的trace_id
        if parent_span_id and parent_span_id in self.active_spans:
            parent = self.active_spans[parent_span_id]
            trace_id = parent.trace_id
        else:
            # 找到或创建新trace
            trace_id = None
            for trace in self.active_traces.values():
                if any(span.span_id == parent_span_id for span in trace.spans):
                    trace_id = trace.trace_id
                    break

            if not trace_id:
                trace_id, root_span = self.start_trace(name)
                return root_span

        span = Span(
            trace_id=trace_id,
            span_id=span_id,
            parent_span_id=parent_span_id,
            kind=kind,
            name=name,
            start_time=time.time(),
            tags=tags or {}
        )

        self.active_spans[span_id] = span

        # 添加到trace
        if trace_id and trace_id in self.active_traces:
            self.active_traces[trace_id].spans.append(span)

        return span

    def end_span(
        self,
        span_id: str,
        status: str = "ok",
        logs: List[Dict] = None,
        metadata: Dict[str, Any] = None
    ):
        """
        结束Span

        Args:
            span_id: Span ID
            status: 状态（ok/error/timeout）
            logs: 日志列表
            metadata: 元数据
        """
        if span_id not in self.active_spans:
            return

        span = self.active_spans[span_id]
        span.end_time = time.time()
        span.status = status

        if logs:
            span.logs.extend(logs)

        if metadata:
            span.metadata.update(metadata)

        # 如果这是root span，结束整个trace
        if not span.parent_span_id:
            trace_id = span.trace_id
            if trace_id in self.active_traces:
                trace = self.active_traces[trace_id]
                trace.end_time = span.end_time

                # 导出trace
                if self.exporter:
                    self.exporter.export(trace.to_dict())

                # 从活动集合移除
                del self.active_traces[trace_id]

        del self.active_spans[span_id]

    @contextmanager
    def span(
        self,
        name: str,
        kind: SpanKind = SpanKind.INTERNAL,
        parent_span_id: Optional[str] = None,
        tags: Dict[str, str] = None
    ):
        """
        Span上下文管理器

        Args:
            name: Span名称
            kind: Span类型
            parent_span_id: 父Span ID
            tags: 标签

        Yields:
            Span: 活动的Span
        """
        span = self.start_span(name, kind, parent_span_id, tags)
        try:
            yield span
        except Exception as e:
            self.end_span(span.span_id, status="error", logs=[{"error": str(e)}])
            raise
        finally:
            if span.span_id in self.active_spans:
                self.end_span(span.span_id)

    def get_active_trace(self, trace_id: str) -> Optional[Trace]:
        """获取活动Trace"""
        return self.active_traces.get(trace_id)

    def get_all_active_traces(self) -> List[Trace]:
        """获取所有活动Trace"""
        return list(self.active_traces.values())

class ConsoleTraceExporter:
    """控制台Trace导出器（用于调试）"""

    def __init__(self, verbose: bool = False):
        """
        Args:
            verbose: 是否详细输出
        """
        self.verbose = verbose

    def export(self, trace_data: Dict[str, Any]):
        """
        导出Trace数据

        Args:
            trace_data: Trace数据字典
        """
        if self.verbose:
            print(f"\n{'='*60}")
            print(f"Trace: {trace_data['trace_id'][:8]}...")
            print(f"Service: {trace_data.get('service_name', 'unknown')}")
            print(f"Duration: {trace_data['duration_ms']:.2f}ms")
            print(f"Spans: {len(trace_data['spans'])}")
            print(f"{'='*60}\n")

            for span in trace_data['spans']:
                indent = "  " * (span.get('parent_span_id', '') != "")
                print(f"{indent}→ {span['name']} ({span['kind']})")
                print(f"{indent}  Duration: {span['duration_ms']:.2f}ms")
                print(f"{indent}  Status: {span['status']}")

                if span.get('tags'):
                    for key, value in span['tags'].items():
                        print(f"{indent}    {key}: {value}")

                if span.get('logs'):
                    for log in span['logs']:
                        print(f"{indent}    LOG: {log}")

        else:
            # 简化输出
            trace_id_short = trace_data['trace_id'][:8]
            duration = trace_data['duration_ms']
            print(f"[Trace {trace_id_short}] {duration:.0f}ms - {len(trace_data['spans'])} spans")

class FileTraceExporter:
    """文件Trace导出器"""

    def __init__(self, filepath: str):
        """
        Args:
            filepath: 输出文件路径
        """
        self.filepath = filepath
        self.traces: List[Dict] = []

    def export(self, trace_data: Dict[str, Any]):
        """导出Trace数据到文件"""
        self.traces.append(trace_data)

    def save(self):
        """保存所有Trace到文件"""
        with open(self.filepath, 'w', encoding='utf-8') as f:
            json.dump(self.traces, f, indent=2, ensure_ascii=False)

class ObservabilityConfig:
    """可观测性配置"""
    enable_tracing: bool = True
    enable_logging: bool = True
    enable_metrics: bool = True
    sample_rate: float = 1.0  # 采样率（0-1）
    max_spans_per_trace: int = 100
    log_level: str = "INFO"

# 使用示例
def example_tracing():
    """追踪示例"""
    # 创建追踪器
    tracer = Tracer(
        service_name="agent-service",
        exporter=ConsoleTraceExporter(verbose=True)
    )

    # 示例1：简单操作追踪
    print("=== 示例1：简单操作 ===")
    with tracer.span("user_request", tags={"operation": "chat"}):
        time.sleep(0.1)

        with tracer.span("llm_call", kind=SpanKind.LLM_CALL, tags={"model": "gpt-4o"}):
            # 模拟LLM调用
            time.sleep(0.2)

            # 添加日志
            active_spans = tracer.active_spans
            current_span = next(iter(active_spans.values()), None)
            if current_span:
                current_span.logs.append({
                    "level": "info",
                    "message": "LLM response received",
                    "tokens": {"input": 100, "output": 50}
                })

    # 示例2：嵌套操作追踪
    print("\n=== 示例2：嵌套操作 ===")
    with tracer.span("agent_execution", tags={"agent": "researcher"}):
        time.sleep(0.05)

        # 子操作1
        span1 = tracer.start_span("tool_search", kind=SpanKind.TOOL_CALL)
        time.sleep(0.1)
        tracer.end_span(span1.span_id, status="ok", logs=[
            {"level": "info", "message": "Search completed", "results": 5}
        ])

        # 子操作2
        span2 = tracer.start_span("tool_analyze", kind=SpanKind.TOOL_CALL, parent_span_id=None)
        time.sleep(0.15)
        tracer.end_span(span2.span_id, status="ok", logs=[
            {"level": "info", "message": "Analysis completed", "insights": 3}
        ])

        # 子操作3 - LLM调用
        with tracer.span("llm_generate", kind=SpanKind.LLM_CALL, tags={"temperature": 0.7}):
            time.sleep(0.3)

    print(f"\n活动Trace数量: {len(tracer.active_traces)}")

if __name__ == "__main__":
    example_tracing()
```

### 1.2 LLM调用追踪

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
import json

@dataclass
class LLMCallTrace:
    """LLM调用追踪"""
    call_id: str
    model: str
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int
    latency_ms: float
    success: bool
    error: Optional[str] = None
    prompt_hash: Optional[str] = None
    response_hash: Optional[str] = None
    metadata: Dict[str, Any] = field(default_factory=dict)
    timestamp: float = field(default_factory=time.time)

    @property
    def cost_estimate(self) -> Optional[float]:
        """预估成本（需要配置模型价格）"""
        # 简化实现：需要实际的模型价格配置
        return None

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "call_id": self.call_id,
            "model": self.model,
            "prompt_tokens": self.prompt_tokens,
            "completion_tokens": self.completion_tokens,
            "total_tokens": self.total_tokens,
            "latency_ms": self.latency_ms,
            "success": self.success,
            "error": self.error,
            "prompt_hash": self.prompt_hash,
            "response_hash": self.response_hash,
            "metadata": self.metadata,
            "timestamp": self.timestamp
        }

class LLMTraceCollector:
    """LLM调用收集器"""

    def __init__(self, tracer: Tracer):
        """
        Args:
            tracer: Tracer实例
        """
        self.tracer = tracer
        self.calls: List[LLMCallTrace] = []
        self.active_calls: Dict[str, LLMCallTrace] = {}

    def record_call(
        self,
        call_id: str,
        model: str,
        prompt: str,
        response: str,
        success: bool,
        error: str = None,
        metadata: Dict[str, Any] = None
    ):
        """
        记录LLM调用

        Args:
            call_id: 调用ID
            model: 模型名称
            prompt: 输入提示词
            response: 响应内容
            success: 是否成功
            error: 错误信息
            metadata: 元数据
        """
        start_time = time.time()

        # 计算Token数（简化）
        prompt_tokens = len(prompt.split())
        completion_tokens = len(response.split())

        # 计算哈希（用于去重）
        import hashlib
        prompt_hash = hashlib.sha256(prompt.encode()).hexdigest()[:16]
        response_hash = hashlib.sha256(response.encode()).hexdigest()[:16]

        trace = LLMCallTrace(
            call_id=call_id,
            model=model,
            prompt_tokens=prompt_tokens,
            completion_tokens=completion_tokens,
            total_tokens=prompt_tokens + completion_tokens,
            latency_ms=0.0,  # 将在结束时更新
            success=success,
            error=error,
            prompt_hash=prompt_hash,
            response_hash=response_hash,
            metadata=metadata or {}
        )

        self.active_calls[call_id] = trace
        self.calls.append(trace)

        # 开始追踪span
        span = self.tracer.start_span(
            f"llm_call_{model}",
            kind=SpanKind.LLM_CALL,
            tags={
                "model": model,
                "call_id": call_id,
                "prompt_tokens": str(prompt_tokens)
            }
        )

        return span

    def complete_call(
        self,
        call_id: str,
        response: str,
        success: bool = True,
        error: str = None
    ):
        """
        完成LLM调用

        Args:
            call_id: 调用ID
            response: 响应内容
            success: 是否成功
            error: 错误信息
        """
        if call_id not in self.active_calls:
            return

        trace = self.active_calls[call_id]
        trace.success = success
        trace.error = error

        # 更新延迟
        trace.latency_ms = (time.time() - trace.timestamp) * 1000

        # 添加响应哈希
        import hashlib
        trace.response_hash = hashlib.sha256(response.encode()).hexdigest()[:16]

        self.active_calls.pop(call_id)

    def get_statistics(self) -> Dict[str, Any]:
        """获取统计信息"""
        if not self.calls:
            return {}

        successful = [c for c in self.calls if c.success]
        failed = [c for c in self.calls if not c.success]

        total_tokens = sum(c.total_tokens for c in self.calls)
        total_latency = sum(c.latency_ms for c in self.calls)

        # Token分布
        prompt_tokens = [c.prompt_tokens for c in self.calls]
        completion_tokens = [c.completion_tokens for c in self.calls]

        return {
            "total_calls": len(self.calls),
            "successful_calls": len(successful),
            "failed_calls": len(failed),
            "success_rate": len(successful) / len(self.calls) if self.calls else 0,
            "total_tokens": total_tokens,
            "avg_tokens_per_call": total_tokens / len(self.calls),
            "total_latency_ms": total_latency,
            "avg_latency_ms": total_latency / len(self.calls),
            "p50_latency_ms": self._percentile([c.latency_ms for c in self.calls], 50),
            "p95_latency_ms": self._percentile([c.latency_ms for c in self.calls], 95),
            "p99_latency_ms": self._percentile([c.latency_ms for c in self.calls], 99),
            "model_distribution": self._get_model_distribution(),
            "token_distribution": {
                "prompt_tokens": {
                    "min": min(prompt_tokens) if prompt_tokens else 0,
                    "max": max(prompt_tokens) if prompt_tokens else 0,
                    "avg": sum(prompt_tokens) / len(prompt_tokens) if prompt_tokens else 0
                },
                "completion_tokens": {
                    "min": min(completion_tokens) if completion_tokens else 0,
                    "max": max(completion_tokens) if completion_tokens else 0,
                    "avg": sum(completion_tokens) / len(completion_tokens) if completion_tokens else 0
                }
            }
        }

    def _percentile(self, data: List[float], p: int) -> float:
        """计算百分位数"""
        if not data:
            return 0.0
        sorted_data = sorted(data)
        index = int(len(sorted_data) * p / 100)
        return sorted_data[index]

    def _get_model_distribution(self) -> Dict[str, int]:
        """获取模型使用分布"""
        distribution = {}
        for call in self.calls:
            model = call.model
            distribution[model] = distribution.get(model, 0) + 1
        return distribution

# 使用示例
def example_llm_tracing():
    """LLM追踪示例"""
    tracer = Tracer(
        service_name="agent-service",
        exporter=ConsoleTraceExporter(verbose=False)
    )

    collector = LLMTraceCollector(tracer)

    # 模拟LLM调用
    call_id = "call_001"

    # 记录调用开始
    span = collector.record_call(
        call_id=call_id,
        model="gpt-4o",
        prompt="解释什么是量子计算",
        response="",  # 响应将在完成时设置
        metadata={"user_id": "user123"}
    )

    # 模拟处理
    time.sleep(0.2)

    # 完成调用
    response = "量子计算是一种利用量子力学原理..."
    collector.complete_call(call_id, response, success=True)

    # 结束span
    tracer.end_span(span.span_id, status="ok")

    # 打印统计
    stats = collector.get_statistics()
    print(f"\nLLM调用统计:")
    print(json.dumps(stats, indent=2, ensure_ascii=False))

if __name__ == "__main__":
    example_llm_tracing()
```

---

## 2. LangSmith集成

### 2.1 LangSmith SDK集成

#### 方法论
LangSmith提供完整的LLM应用可观测性：
- **追踪**：自动记录所有LLM调用
- **数据集管理**：创建和管理测试数据集
- **评估**：自动评估模型性能
- **对比分析**：比较不同版本/模型
- **调试工具**：可视化和分析调用链路

#### 实现代码

```python
from typing import List, Dict, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
import os
import uuid
from datetime import datetime
import json

# LangSmith SDK模拟（实际应用中应使用真实的langsmith包）
class LangSmithClient:
    """LangSmith客户端（模拟实现）"""

    def __init__(
        self,
        api_key: str = None,
        project_name: str = "default-project",
        tracing_enabled: bool = True
    ):
        """
        Args:
            api_key: LangSmith API密钥
            project_name: 项目名称
            tracing_enabled: 是否启用追踪
        """
        self.api_key = api_key or os.getenv("LANGSMITH_API_KEY")
        self.project_name = project_name
        self.tracing_enabled = tracing_enabled
        self.runs: List[Dict] = []

    def create_run(
        self,
        name: str,
        inputs: Dict[str, Any],
        tags: List[str] = None,
        metadata: Dict[str, Any] = None
    ) -> str:
        """
        创建运行记录

        Args:
            name: 运行名称
            inputs: 输入数据
            tags: 标签列表
            metadata: 元数据

        Returns:
            str: Run ID
        """
        run_id = str(uuid.uuid4())

        run = {
            "id": run_id,
            "name": name,
            "project_name": self.project_name,
            "start_time": datetime.now().isoformat(),
            "inputs": inputs,
            "tags": tags or [],
            "metadata": metadata or {},
            "traces": []
        }

        self.runs.append(run)

        return run_id

    def end_run(
        self,
        run_id: str,
        outputs: Dict[str, Any] = None,
        error: str = None,
        end_time: datetime = None
    ):
        """
        结束运行记录

        Args:
            run_id: Run ID
            outputs: 输出数据
            error: 错误信息
            end_time: 结束时间
        """
        for run in self.runs:
            if run["id"] == run_id:
                run["end_time"] = (end_time or datetime.now()).isoformat()
                run["outputs"] = outputs
                run["error"] = error
                run["status"] = "error" if error else "success"
                break

    def add_trace(
        self,
        run_id: str,
        trace_type: str,
        data: Dict[str, Any]
    ):
        """
        添加trace到运行记录

        Args:
            run_id: Run ID
            trace_type: Trace类型
            data: Trace数据
        """
        for run in self.runs:
            if run["id"] == run_id:
                run["traces"].append({
                    "type": trace_type,
                    "data": data,
                    "timestamp": datetime.now().isoformat()
                })
                break

    def get_runs(
        self,
        filters: Dict[str, Any] = None
    ) -> List[Dict]:
        """
        获取运行记录

        Args:
            filters: 过滤条件

        Returns:
            List[Dict]: 运行记录列表
        """
        if not filters:
            return self.runs.copy()

        filtered = self.runs

        if filters.get("tag"):
            filtered = [
                run for run in filtered
                if filters["tag"] in run.get("tags", [])
            ]

        if filters.get("status"):
            filtered = [
                run for run in filtered
                if run.get("status") == filters["status"]
            ]

        return filtered

class LangSmithTracer:
    """LangSmith集成追踪器"""

    def __init__(
        self,
        langsmith_client: LangSmithClient,
        tracer: Tracer
    ):
        """
        Args:
            langsmith_client: LangSmith客户端
            tracer: Tracer实例
        """
        self.ls_client = langsmith_client
        self.tracer = tracer
        self.run_spans: Dict[str, str] = {}  # run_id -> span_id

    @contextmanager
    def trace_llm_call(
        self,
        run_name: str,
        model: str,
        prompt: str,
        parameters: Dict[str, Any] = None
    ):
        """
        追踪LLM调用上下文管理器

        Args:
            run_name: 运行名称
            model: 模型名称
            prompt: 提示词
            parameters: 模型参数

        Yields:
            None
        """
        # 在LangSmith中创建运行记录
        run_id = self.ls_client.create_run(
            name=run_name,
            inputs={
                "prompt": prompt,
                "model": model,
                "parameters": parameters or {}
            },
            tags=[model, "llm_call"]
        )

        # 在本地追踪器中创建span
        span = self.tracer.start_span(
            f"{run_name}_llm_call",
            kind=SpanKind.LLM_CALL,
            tags={
                "model": model,
                "langsmith_run_id": run_id
            }
        )

        self.run_spans[run_id] = span.span_id

        try:
            yield

        finally:
            # 记录响应
            self.ls_client.add_trace(
                run_id=run_id,
                trace_type="llm_response",
                data={"completed": True}
            )

            # 结束span
            self.tracer.end_span(span.span_id)

            # 结束LangSmith运行
            self.ls_client.end_run(run_id)

    @contextmanager
    def trace_tool_call(
        self,
        run_id: str,
        tool_name: str,
        tool_input: Dict[str, Any]
    ):
        """
        追踪工具调用上下文管理器

        Args:
            run_id: LangSmith Run ID
            tool_name: 工具名称
            tool_input: 工具输入

        Yields:
            None
        """
        # 创建span
        span = self.tracer.start_span(
            f"tool_{tool_name}",
            kind=SpanKind.TOOL_CALL,
            tags={
                "tool_name": tool_name,
                "langsmith_run_id": run_id
            }
        )

        try:
            yield span

        finally:
            # 记录工具调用trace
            self.ls_client.add_trace(
                run_id=run_id,
                trace_type="tool_call",
                data={
                    "tool_name": tool_name,
                    "input": tool_input
                }
            )

            # 结束span
            self.tracer.end_span(span.span_id)

# 使用示例
def example_langsmith_integration():
    """LangSmith集成示例"""
    # 创建客户端
    langsmith_client = LangSmithClient(
        project_name="agent-demo",
        tracing_enabled=True
    )

    tracer = Tracer(
        service_name="agent-service",
        exporter=ConsoleTraceExporter(verbose=False)
    )

    ls_tracer = LangSmithTracer(langsmith_client, tracer)

    # 追踪LLM调用
    with ls_tracer.trace_llm_call(
        run_name="generate_response",
        model="gpt-4o",
        prompt="解释什么是机器学习",
        parameters={"temperature": 0.7}
    ):
        # 模拟LLM调用
        time.sleep(0.2)

    # 获取运行记录
    runs = langsmith_client.get_runs()
    print(f"LangSmith运行记录: {len(runs)}")

    for run in runs[-3:]:  # 显示最近3次
        print(f"\nRun ID: {run['id'][:8]}")
        print(f"  名称: {run['name']}")
        print(f"  状态: {run['status']}")
        print(f"  开始时间: {run['start_time']}")
        if 'end_time' in run:
            print(f"  结束时间: {run['end_time']}")
        print(f"  Trace数量: {len(run['traces'])}")

if __name__ == "__main__":
    example_langsmith_integration()
```

---

## 3. 调试技巧

### 3.1 常见调试模式

#### 方法论
LLM应用调试的特殊技巧：
- **Prompt调试**：逐步添加约束和指令
- **输出验证**：检查JSON、代码格式
- **中间输出**：打印推理过程
- **对比测试**：使用不同模型/参数对比结果
- **A/B测试**：同时测试多个变体

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import json

class DebugTechnique(Enum):
    """调试技巧"""
    INCREMENTAL_PROMPTING = "incremental"  # 增量提示词
    OUTPUT_VALIDATION = "validation"          # 输出验证
    INTERMEDIATE_PRINTING = "printing"        # 中间打印
    COMPARATIVE_TESTING = "comparative"      # 对比测试
    A_B_TESTING = "a_b_testing"                # A/B测试

@dataclass
class DebugSession:
    """调试会话"""
    session_id: str
    technique: DebugTechnique
    original_task: str
    iterations: List[Dict[str, Any]] = field(default_factory=list)
    final_result: Optional[str] = None
    success: bool = False
    insights: List[str] = field(default_factory=list)

    @property
    def total_iterations(self) -> int:
        return len(self.iterations)

class PromptDebugger:
    """Prompt调试器"""

    def __init__(self, llm_client: Any, max_iterations: int = 5):
        """
        Args:
            llm_client: LLM客户端
            max_iterations: 最大迭代次数
        """
        self.llm_client = llm_client
        self.max_iterations = max_iterations

    async def debug_incremental(
        self,
        task: str,
        base_prompt: str
    ) -> DebugSession:
        """
        增量调试

        Args:
            task: 任务描述
            base_prompt: 基础Prompt

        Returns:
            DebugSession: 调试会话
        """
        session = DebugSession(
            session_id=str(uuid.uuid4()),
            technique=DebugTechnique.INCREMENTAL_PROMPTING,
            original_task=task
        )

        current_prompt = base_prompt

        for iteration in range(1, self.max_iterations + 1):
            # 添加迭代约束
            iteration_prompt = f"""{current_prompt}

## 迭代约束
- 当前是第{iteration}次迭代
- 基于之前的结果改进输出
- 如果发现问题，明确描述

任务：{task}"""

            response = await self.llm_client.chat(
                messages=[{"role": "user", "content": iteration_prompt}],
                model="gpt-4o"
            )

            session.iterations.append({
                "iteration": iteration,
                "prompt": iteration_prompt,
                "response": response.content,
                "token_count": len(response.content.split())
            })

            # 检查是否满意
            if await self._check_quality(task, response.content):
                session.final_result = response.content
                session.success = True
                session.insights.append(
                    f"第{iteration}次迭代达到质量要求"
                )
                break

            # 更新提示词
            current_prompt = f"""{base_prompt}

## 之前的反馈
{response.content}

请基于以上反馈改进输出。"""

        return session

    async def debug_with_validation(
        self,
        task: str,
        output_format: str = "json"
    ) -> DebugSession:
        """
        带验证的调试

        Args:
            task: 任务描述
            output_format: 期望的输出格式

        Returns:
            DebugSession: 调试会话
        """
        session = DebugSession(
            session_id=str(uuid.uuid4()),
            technique=DebugTechnique.OUTPUT_VALIDATION,
            original_task=task
        )

        validation_prompt = f"""{task}

## 输出要求
- 必须返回有效的{output_format}格式
- 所有字段必须完整
- 不要包含解释性文本

请严格按照以下{output_format.upper()}格式输出："""

        for iteration in range(1, self.max_iterations + 1):
            response = await self.llm_client.chat(
                messages=[{"role": "user", "content": validation_prompt}],
                model="gpt-4o",
                temperature=0.3  # 低温度提高一致性
            )

            # 验证输出
            validation_result = self._validate_output(response.content, output_format)

            session.iterations.append({
                "iteration": iteration,
                "response": response.content,
                "valid": validation_result["valid"],
                "errors": validation_result.get("errors", [])
            })

            if validation_result["valid"]:
                session.final_result = response.content
                session.success = True
                session.insights.append(
                    f"第{iteration}次迭代输出有效"
                )
                break

            # 如果无效，添加错误到提示词
            error_str = "\n".join([
                f"- {err}" for err in validation_result.get("errors", [])
            ])

            validation_prompt = f"""{task}

## 输出要求
- 必须返回有效的{output_format}格式
- 所有字段必须完整
- 不要包含解释性文本

## 之前的错误
{error_str}

请修正以上错误并重新输出："""

        return session

    async def debug_a_b_testing(
        self,
        task: str,
        variant_prompts: List[str]
    ) -> DebugSession:
        """
        A/B测试调试

        Args:
            task: 任务描述
            variant_prompts: 变体Prompt列表

        Returns:
            DebugSession: 调试会话
        """
        session = DebugSession(
            session_id=str(uuid.uuid4()),
            technique=DebugTechnique.A_B_TESTING,
            original_task=task
        )

        results = []

        for i, variant_prompt in enumerate(variant_prompts, 1):
            response = await self.llm_client.chat(
                messages=[{"role": "user", "content": variant_prompt}],
                model="gpt-4o"
            )

            results.append({
                "variant": i,
                "prompt": variant_prompt,
                "response": response.content,
                "tokens": len(response.content.split())
            })

            session.iterations.append({
                "iteration": i,
                "variant": f"variant_{i}",
                "response": response.content
            })

        # 评估结果
        best = max(results, key=lambda x: self._score_response(task, x["response"]))

        session.final_result = best["response"]
        session.success = True
        session.insights.append(f"最佳变体: variant_{best['variant']}")

        return session

    async def _check_quality(self, task: str, response: str) -> bool:
        """检查响应质量"""
        # 简化实现
        if len(response) < 50:
            return False
        if "?" in task and "?" in response:
            return False
        return True

    def _validate_output(self, output: str, format_type: str) -> Dict[str, Any]:
        """验证输出格式"""
        if format_type.lower() == "json":
            try:
                json.loads(output)
                return {"valid": True, "errors": []}
            except json.JSONDecodeError as e:
                return {
                    "valid": False,
                    "errors": [f"JSON解析错误: {str(e)}"]
                }
        elif format_type.lower() == "code":
            if not output.strip():
                return {
                    "valid": False,
                    "errors": ["输出为空"]
                }
            return {"valid": True, "errors": []}
        else:
            return {"valid": True, "errors": []}

    def _score_response(self, task: str, response: str) -> float:
        """评分响应"""
        score = 0.0

        # 长度评分
        if 100 <= len(response) <= 500:
            score += 0.3

        # 完整性评分
        task_keywords = task.lower().split()
        response_lower = response.lower()

        keyword_coverage = sum(1 for kw in task_keywords if kw in response_lower)
        if keyword_coverage / len(task_keywords) > 0.5:
            score += 0.4

        # 结构评分
        if any(marker in response for marker in ["1.", "2.", "3.", "首先", "其次"]):
            score += 0.3

        return score

# 使用示例
async def example_debugging():
    """调试示例"""
    debugger = PromptDebugger(MockLLMClient(), max_iterations=3)

    # 示例1：增量调试
    print("=== 增量调试 ===")
    task = "生成一个Python快速排序函数"
    base_prompt = "请编写代码。"

    session = await debugger.debug_incremental(task, base_prompt)
    print(f"迭代次数: {session.total_iterations}")
    print(f"成功: {session.success}")
    if session.success:
        print(f"最终结果:\n{session.final_result[:200]}...")
    print(f"洞察:")
    for insight in session.insights:
        print(f"  - {insight}")

    # 示例2：带验证的调试
    print("\n=== 验证调试 ===")
    task2 = "生成一个用户信息JSON对象"
    session2 = await debugger.debug_with_validation(task2, "json")

    print(f"迭代次数: {session2.total_iterations}")
    for i, iteration in enumerate(session2.iterations, 1):
        print(f"  迭代{i}: {'有效' if iteration['valid'] else '无效'}")
        if not iteration['valid']:
            for err in iteration['errors']:
                print(f"    错误: {err}")

if __name__ == "__main__":
    import asyncio
    asyncio.run(example_debugging())
```

---

## 4. 日志分析

### 4.1 结构化日志

#### 方法论
结构化日志提供更好的分析和搜索能力：
- **JSON格式**：机器可解析的日志格式
- **统一Schema**：所有日志遵循相同结构
- **上下文包含**：每个日志包含Trace ID、用户ID等
- **分级记录**：DEBUG/INFO/WARNING/ERROR/FATAL
- **性能指标**：包含延迟、吞吐量等指标

#### 实现代码

```python
from typing import Dict, Any, Optional, List
from dataclasses import dataclass, field, asdict
from enum import Enum
import json
import logging
from datetime import datetime
import sys
import traceback

class LogLevel(Enum):
    """日志级别"""
    DEBUG = "DEBUG"
    INFO = "INFO"
    WARNING = "WARNING"
    ERROR = "ERROR"
    FATAL = "FATAL"

    @property
    def priority(self) -> int:
        """优先级（用于排序）"""
        priorities = {
            LogLevel.DEBUG: 10,
            LogLevel.INFO: 20,
            LogLevel.WARNING: 30,
            LogLevel.ERROR: 40,
            LogLevel.FATAL: 50
        }
        return priorities[self]

@dataclass
class LogContext:
    """日志上下文"""
    trace_id: Optional[str] = None
    user_id: Optional[str] = None
    session_id: Optional[str] = None
    agent_id: Optional[str] = None
    request_id: Optional[str] = None

@dataclass
class LogEntry:
    """日志条目"""
    timestamp: datetime = field(default_factory=datetime.now)
    level: LogLevel = LogLevel.INFO
    message: str
    context: Optional[LogContext] = None
    metadata: Dict[str, Any] = field(default_factory=dict)
    exception: Optional[str] = None
    stack_trace: Optional[str] = None

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "timestamp": self.timestamp.isoformat(),
            "level": self.level.value,
            "message": self.message,
            "context": asdict(self.context) if self.context else None,
            "metadata": self.metadata,
            "exception": self.exception,
            "stack_trace": self.stack_trace
        }

    def to_json(self) -> str:
        """转换为JSON"""
        return json.dumps(self.to_dict(), ensure_ascii=False, indent=None)

class StructuredLogger:
    """结构化日志记录器"""

    def __init__(
        self,
        name: str,
        level: LogLevel = LogLevel.INFO,
        output: str = None
    ):
        """
        Args:
            name: Logger名称
            level: 日志级别
            output: 输出位置（stdout/file）
        """
        self.name = name
        self.min_level = level
        self.output = output or sys.stdout
        self.entries: List[LogEntry] = []

    def log(
        self,
        level: LogLevel,
        message: str,
        context: LogContext = None,
        metadata: Dict[str, Any] = None,
        exception: Exception = None
    ):
        """
        记录日志

        Args:
            level: 日志级别
            message: 日志消息
            context: 上下文信息
            metadata: 元数据
            exception: 异常对象
        """
        if level.priority < self.min_level.priority:
            return

        entry = LogEntry(
            level=level,
            message=message,
            context=context,
            metadata=metadata or {}
        )

        if exception:
            entry.exception = str(type(exception).__name__)
            entry.stack_trace = traceback.format_exc()

        self.entries.append(entry)

        # 输出JSON日志
        json_line = entry.to_json()
        print(json_line, file=self.output)

    def debug(
        self,
        message: str,
        context: LogContext = None,
        **kwargs
    ):
        """记录DEBUG级别日志"""
        self.log(LogLevel.DEBUG, message, context, kwargs)

    def info(
        self,
        message: str,
        context: LogContext = None,
        **kwargs
    ):
        """记录INFO级别日志"""
        self.log(LogLevel.INFO, message, context, kwargs)

    def warning(
        self,
        message: str,
        context: LogContext = None,
        **kwargs
    ):
        """记录WARNING级别日志"""
        self.log(LogLevel.WARNING, message, context, kwargs)

    def error(
        self,
        message: str,
        exception: Exception = None,
        context: LogContext = None,
        **kwargs
    ):
        """记录ERROR级别日志"""
        self.log(LogLevel.ERROR, message, context, kwargs, exception)

    def fatal(
        self,
        message: str,
        exception: Exception = None,
        context: LogContext = None,
        **kwargs
    ):
        """记录FATAL级别日志"""
        self.log(LogLevel.FATAL, message, context, kwargs, exception)

class LogAnalyzer:
    """日志分析器"""

    def __init__(self, logger: StructuredLogger):
        """
        Args:
            logger: 日志记录器
        """
        self.logger = logger
        self.analysis_cache: Dict[str, Any] = {}

    def analyze_errors(
        self,
        time_range: Optional[float] = None  # 时间范围（秒）
    ) -> Dict[str, Any]:
        """
        分析错误日志

        Args:
            time_range: 时间范围（None表示全部）

        Returns:
            Dict: 分析结果
        """
        entries = self.logger.entries

        # 过滤时间范围
        if time_range:
            cutoff = datetime.now().timestamp() - time_range
            entries = [
                e for e in entries
                if e.timestamp.timestamp() > cutoff
            ]

        # 提取错误
        error_entries = [
            e for e in entries
            if e.level in [LogLevel.ERROR, LogLevel.FATAL]
        ]

        if not error_entries:
            return {"total_errors": 0}

        # 按类型分组
        error_types: Dict[str, List[LogEntry]] = {}
        for entry in error_entries:
            exc_type = entry.exception or "unknown"
            if exc_type not in error_types:
                error_types[exc_type] = []
            error_types[exc_type].append(entry)

        # 分析
        analysis = {
            "total_errors": len(error_entries),
            "error_types": {
                exc_type: len(entries)
                for exc_type, entries in error_types.items()
            },
            "most_common_error": max(
                error_types.items(),
                key=lambda x: len(x[1])
            )[0],
            "recent_errors": [
                e.to_dict() for e in error_entries[-10:]
            ]
        }

        return analysis

    def analyze_performance(
        self,
        time_range: Optional[float] = None
    ) -> Dict[str, Any]:
        """
        分析性能指标

        Args:
            time_range: 时间范围

        Returns:
            Dict: 性能分析结果
        """
        entries = self.logger.entries

        if time_range:
            cutoff = datetime.now().timestamp() - time_range
            entries = [
                e for e in entries
                if e.timestamp.timestamp() > cutoff
            ]

        # 提取性能指标
        performance_data = []
        for entry in entries:
            if "latency_ms" in entry.metadata:
                performance_data.append(entry.metadata["latency_ms"])

        if not performance_data:
            return {"data_points": 0}

        # 统计分析
        performance_data.sort()

        return {
            "data_points": len(performance_data),
            "min_latency_ms": min(performance_data),
            "max_latency_ms": max(performance_data),
            "avg_latency_ms": sum(performance_data) / len(performance_data),
            "p50_latency_ms": performance_data[len(performance_data) // 2],
            "p95_latency_ms": performance_data[int(len(performance_data) * 0.95)],
            "p99_latency_ms": performance_data[int(len(performance_data) * 0.99)]
        }

# 使用示例
def example_logging():
    """日志示例"""
    logger = StructuredLogger(
        name="agent-service",
        level=LogLevel.DEBUG
    )

    # 创建上下文
    context = LogContext(
        trace_id="trace-123",
        user_id="user-456",
        session_id="session-789",
        request_id="req-001"
    )

    # 记录不同级别的日志
    logger.debug("初始化Agent组件", context=context, metadata={"component": "agent"})
    logger.info("开始处理用户请求", context=context, metadata={"action": "process"})
    logger.warning("检测到潜在的性能问题", context=context, metadata={
        "latency_ms": 2500,
        "threshold": 2000
    })

    try:
        # 模拟错误
        raise ValueError("模型响应格式错误")
    except Exception as e:
        logger.error(
            "处理请求失败",
            exception=e,
            context=context,
            metadata={"request_id": "req-001"}
        )

    # 分析日志
    analyzer = LogAnalyzer(logger)

    print("\n=== 错误分析 ===")
    error_analysis = analyzer.analyze_errors(time_range=3600)  # 最近1小时
    print(f"总错误数: {error_analysis['total_errors']}")
    print(f"错误类型分布: {error_analysis['error_types']}")

    print("\n=== 性能分析 ===")
    perf_analysis = analyzer.analyze_performance()
    print(f"数据点数: {perf_analysis['data_points']}")
    print(f"平均延迟: {perf_analysis['avg_latency_ms']:.2f}ms")
    print(f"P95延迟: {perf_analysis['p95_latency_ms']:.2f}ms")
    print(f"P99延迟: {perf_analysis['p99_latency_ms']:.2f}ms")

if __name__ == "__main__":
    example_logging()
```

---

## 5. 异常诊断

### 5.1 异常分类与处理

#### 方法论
异常诊断帮助快速定位和解决问题：
- **分类诊断**：将异常分类到特定类别
- **根因分析**：识别异常的根本原因
- **自动恢复**：针对已知异常模式的自动恢复
- **上报策略**：区分可忽略和需要处理的异常
- **学习机制**：从异常中学习改进系统

#### 实现代码

```python
from typing import Dict, List, Any, Optional, Callable
from dataclasses import dataclass, field
from enum import Enum
import json
from datetime import datetime

class ExceptionCategory(Enum):
    """异常类别"""
    NETWORK = "network"            # 网络异常
    RATE_LIMIT = "rate_limit"      # 速率限制
    TIMEOUT = "timeout"             # 超时异常
    INVALID_INPUT = "invalid_input" # 无效输入
    API_ERROR = "api_error"         # API错误
    MODEL_ERROR = "model_error"       # 模型错误
    SYSTEM_ERROR = "system_error"     # 系统错误

class ExceptionSeverity(Enum):
    """异常严重程度"""
    LOW = "low"           # 低：可忽略
    MEDIUM = "medium"     # 中：需要关注
    HIGH = "high"         # 高：需要立即处理
    CRITICAL = "critical" # 关键：系统不可用

@dataclass
class ExceptionInfo:
    """异常信息"""
    exception_id: str
    category: ExceptionCategory
    severity: ExceptionSeverity
    message: str
    stack_trace: Optional[str] = None
    context: Dict[str, Any] = field(default_factory=dict)
    recovery_suggested: Optional[str] = None
    should_retry: bool = False
    retry_after_seconds: Optional[float] = None
    timestamp: datetime = field(default_factory=datetime.now)

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "exception_id": self.exception_id,
            "category": self.category.value,
            "severity": self.severity.value,
            "message": self.message,
            "stack_trace": self.stack_trace,
            "context": self.context,
            "recovery_suggested": self.recovery_suggested,
            "should_retry": self.should_retry,
            "retry_after_seconds": self.retry_after_seconds,
            "timestamp": self.timestamp.isoformat()
        }

class ExceptionDiagnostics:
    """异常诊断器"""

    def __init__(self):
        """初始化诊断器"""
        self.exception_patterns = self._build_patterns()
        self.recovery_strategies = self._build_strategies()

    def _build_patterns(self) -> Dict[ExceptionCategory, Dict]:
        """构建异常模式"""
        return {
            ExceptionCategory.NETWORK: {
                "patterns": [
                    r"Connection.*timeout",
                    r"Network.*unreachable",
                    r"DNS.*failed"
                ],
                "default_severity": ExceptionSeverity.HIGH,
                "should_retry": True
            },
            ExceptionCategory.RATE_LIMIT: {
                "patterns": [
                    r"429.*Too Many Requests",
                    r"Rate limit exceeded",
                    r"Quota exceeded"
                ],
                "default_severity": ExceptionSeverity.MEDIUM,
                "should_retry": True,
                "retry_after": 60
            },
            ExceptionCategory.TIMEOUT: {
                "patterns": [
                    r"Read.*timeout",
                    r"Request.*timeout",
                    r"Operation.*timed out"
                ],
                "default_severity": ExceptionSeverity.MEDIUM,
                "should_retry": True,
                "retry_after": 5
            },
            ExceptionCategory.INVALID_INPUT: {
                "patterns": [
                    r"Invalid.*parameter",
                    r"Malformed.*request",
                    r"Missing.*required.*field"
                ],
                "default_severity": ExceptionSeverity.LOW,
                "should_retry": False
            },
            ExceptionCategory.API_ERROR: {
                "patterns": [
                    r"50[0-9].*Error",
                    r"Server.*error"
                ],
                "default_severity": ExceptionSeverity.HIGH,
                "should_retry": True,
                "retry_after": 10
            },
            ExceptionCategory.MODEL_ERROR: {
                "patterns": [
                    r"Model.*not.*available",
                    r"Invalid.*model.*name",
                    r"Context.*length.*exceeded"
                ],
                "default_severity": ExceptionSeverity.HIGH,
                "should_retry": False
            }
        }

    def _build_strategies(self) -> Dict[ExceptionCategory, str]:
        """构建恢复策略"""
        return {
            ExceptionCategory.NETWORK: "检查网络连接，使用备用端点",
            ExceptionCategory.RATE_LIMIT: "实施指数退避重试，降低请求频率",
            ExceptionCategory.TIMEOUT: "增加超时时间，使用更高效的实现",
            ExceptionCategory.INVALID_INPUT: "验证并修正输入参数",
            ExceptionCategory.API_ERROR: "等待服务恢复，检查服务状态页",
            ExceptionCategory.MODEL_ERROR: "切换到备用模型，检查配额",
            ExceptionCategory.SYSTEM_ERROR: "重启相关组件，检查系统资源"
        }

    def diagnose(
        self,
        exception: Exception,
        context: Dict[str, Any] = None
    ) -> ExceptionInfo:
        """
        诊断异常

        Args:
            exception: 异常对象
            context: 上下文信息

        Returns:
            ExceptionInfo: 异常信息
        """
        exception_str = str(exception) + str(exception.__traceback__)

        # 尝试匹配类别
        category = None
        matched_pattern = None

        for cat, config in self.exception_patterns.items():
            for pattern in config["patterns"]:
                if re.search(pattern, exception_str, re.IGNORECASE):
                    category = cat
                    matched_pattern = pattern
                    break

            if category:
                break

        # 如果没有匹配，使用通用类别
        if not category:
            category = ExceptionCategory.SYSTEM_ERROR

        # 确定严重程度
        config = self.exception_patterns[category]
        severity = config.get("default_severity", ExceptionSeverity.MEDIUM)

        # 基于上下文调整严重程度
        if context:
            if context.get("user_facing", False):
                severity = max(severity, ExceptionSeverity.HIGH)

        # 获取恢复建议
        recovery = self.recovery_strategies.get(category)

        # 确定是否应该重试
        should_retry = config.get("should_retry", False)
        retry_after = config.get("retry_after")

        return ExceptionInfo(
            exception_id=str(uuid.uuid4()),
            category=category,
            severity=severity,
            message=str(exception),
            stack_trace=exception.__traceback__,
            context=context or {},
            recovery_suggested=recovery,
            should_retry=should_retry,
            retry_after_seconds=retry_after
        )

class ExceptionHandler:
    """异常处理器"""

    def __init__(self, diagnostics: ExceptionDiagnostics):
        """
        Args:
            diagnostics: 异常诊断器
        """
        self.diagnostics = diagnostics
        self.exception_history: List[ExceptionInfo] = []
        self.recovery_actions: Dict[ExceptionCategory, Callable] = {}

    def register_recovery(
        self,
        category: ExceptionCategory,
        action: Callable
    ):
        """
        注册恢复操作

        Args:
            category: 异常类别
            action: 恢复函数
        """
        self.recovery_actions[category] = action

    async def handle(
        self,
        exception: Exception,
        context: Dict[str, Any] = None
    ) -> ExceptionInfo:
        """
        处理异常

        Args:
            exception: 异常对象
            context: 上下文

        Returns:
            ExceptionInfo: 处理结果
        """
        # 诊断异常
        info = self.diagnostics.diagnose(exception, context)

        # 记录到历史
        self.exception_history.append(info)

        # 执行注册的恢复操作
        if info.category in self.recovery_actions:
            try:
                recovery_result = await self.recovery_actions[info.category](info, context)

                if recovery_result:
                    info.recovery_suggested = f"执行恢复操作: {recovery_result}"
            except Exception as recovery_exception:
                info.recovery_suggested = f"恢复操作失败: {str(recovery_exception)}"

        return info

    def get_statistics(self) -> Dict[str, Any]:
        """获取异常统计"""
        if not self.exception_history:
            return {}

        # 按类别统计
        category_counts: Dict[ExceptionCategory, int] = {}
        severity_counts: Dict[ExceptionSeverity, int] = {}

        for info in self.exception_history:
            cat = info.category
            category_counts[cat] = category_counts.get(cat, 0) + 1

            sev = info.severity
            severity_counts[sev] = severity_counts.get(sev, 0) + 1

        return {
            "total_exceptions": len(self.exception_history),
            "by_category": {cat.value: count for cat, count in category_counts.items()},
            "by_severity": {sev.value: count for sev, count in severity_counts.items()},
            "most_common_category": max(
                category_counts.items(),
                key=lambda x: x[1]
            )[0][0].value,
            "highest_severity": max(
                severity_counts.items(),
                key=lambda x: x[1]
            )[0][0].value
        }

# 使用示例
async def example_exception_handling():
    """异常处理示例"""
    diagnostics = ExceptionDiagnostics()
    handler = ExceptionHandler(diagnostics)

    # 注册恢复操作
    async def recover_from_rate_limit(info: ExceptionInfo, context):
        return f"等待{info.retry_after_seconds}秒后重试"

    handler.register_recovery(ExceptionCategory.RATE_LIMIT, recover_from_rate_limit)

    # 模拟异常场景
    exceptions_to_test = [
        Exception("Connection timeout"),
        Exception("Rate limit exceeded (429)"),
        Exception("Invalid parameter: model"),
        ValueError("Malformed JSON")
    ]

    for i, exc in enumerate(exceptions_to_test, 1):
        print(f"\n=== 异常场景 {i} ===")
        print(f"异常: {exc}")

        # 处理异常
        info = await handler.handle(exc, context={"test_scenario": i})

        # 输出诊断结果
        print(f"类别: {info.category.value}")
        print(f"严重程度: {info.severity.value}")
        print(f"是否应该重试: {info.should_retry}")
        print(f"恢复建议: {info.recovery_suggested}")

    # 输出统计
    stats = handler.get_statistics()
    print(f"\n=== 异常统计 ===")
    print(json.dumps(stats, indent=2, ensure_ascii=False))

if __name__ == "__main__":
    import asyncio
    asyncio.run(example_exception_handling())
```

---

## 6. 性能分析

### 6.1 性能指标收集

#### 方法论
全面的性能分析需要：
- **延迟指标**：P50/P95/P99延迟、平均延迟
- **吞吐量指标**：QPS、并发数、成功率
- **资源指标**：CPU、内存、网络使用
- **成本指标**：Token使用量、API成本
- **趋势分析**：性能随时间的变化趋势
- **基线对比**：与历史基线对比

#### 实现代码

```python
from typing import Dict, List, Any, Optional
from dataclasses import dataclass, field
from enum import Enum
import time
from collections import deque
from datetime import datetime, timedelta
import statistics

class MetricType(Enum):
    """指标类型"""
    LATENCY = "latency"      # 延迟
    THROUGHPUT = "throughput"  # 吞吐量
    ERROR_RATE = "error_rate"   # 错误率
    TOKEN_USAGE = "token_usage"  # Token使用
    COST = "cost"            # 成本

@dataclass
class MetricPoint:
    """指标数据点"""
    timestamp: float = field(default_factory=time.time)
    metric_type: MetricType
    value: float
    tags: Dict[str, str] = field(default_factory=dict)
    metadata: Dict[str, Any] = field(default_factory=dict)

class PerformanceMonitor:
    """性能监控器"""

    def __init__(
        self,
        window_size: int = 1000,
        alert_thresholds: Dict[str, float] = None
    ):
        """
        Args:
            window_size: 滑动窗口大小
            alert_thresholds: 告警阈值
        """
        self.window_size = window_size
        self.metrics: Dict[MetricType, deque] = {
            mt: deque(maxlen=window_size) for mt in MetricType
        }
        self.alert_thresholds = alert_thresholds or {
            "p99_latency_ms": 5000,
            "error_rate": 0.01,
            "throughput_drop": 0.8
        }

    def record_metric(
        self,
        metric_type: MetricType,
        value: float,
        tags: Dict[str, str] = None,
        metadata: Dict[str, Any] = None
    ):
        """
        记录指标

        Args:
            metric_type: 指标类型
            value: 指标值
            tags: 标签
            metadata: 元数据
        """
        point = MetricPoint(
            metric_type=metric_type,
            value=value,
            tags=tags or {},
            metadata=metadata or {}
        )

        self.metrics[metric_type].append(point)

    def calculate_percentile(self, metric_type: MetricType, percentile: float = 95.0) -> float:
        """
        计算百分位数

        Args:
            metric_type: 指标类型
            percentile: 百分位数（0-100）

        Returns:
            float: 百分位数值
        """
        data = list(self.metrics.get(metric_type, []))
        if not data:
            return 0.0

        values = [p.value for p in data]
        if not values:
            return 0.0

        index = int(len(values) * percentile / 100)
        return sorted(values)[index]

    def calculate_statistics(self, metric_type: MetricType) -> Dict[str, float]:
        """
        计算统计指标

        Args:
            metric_type: 指标类型

        Returns:
            Dict: 统计指标
        """
        data = list(self.metrics.get(metric_type, []))
        values = [p.value for p in data]

        if not values:
            return {}

        return {
            "count": len(values),
            "min": min(values),
            "max": max(values),
            "mean": statistics.mean(values),
            "median": statistics.median(values),
            "p50": self.calculate_percentile(metric_type, 50.0),
            "p95": self.calculate_percentile(metric_type, 95.0),
            "p99": self.calculate_percentile(metric_type, 99.0),
            "stddev": statistics.stdev(values) if len(values) > 1 else 0.0
        }

    def check_alerts(self) -> List[Dict[str, Any]]:
        """
        检查告警条件

        Returns:
            List: 告警列表
        """
        alerts = []

        # P99延迟告警
        p99_latency = self.calculate_percentile(MetricType.LATENCY, 99.0)
        if "p99_latency_ms" in self.alert_thresholds:
            if p99_latency > self.alert_thresholds["p99_latency_ms"]:
                alerts.append({
                    "metric": "p99_latency",
                    "value": p99_latency,
                    "threshold": self.alert_thresholds["p99_latency_ms"],
                    "severity": "high",
                    "message": f"P99延迟 {p99_latency:.0f}ms 超过阈值 {self.alert_thresholds['p99_latency_ms']}ms"
                })

        # 错误率告警
        error_stats = self.calculate_statistics(MetricType.ERROR_RATE)
        if "error_rate" in self.alert_thresholds:
            mean_error_rate = error_stats.get("mean", 0.0)
            if mean_error_rate > self.alert_thresholds["error_rate"]:
                alerts.append({
                    "metric": "error_rate",
                    "value": mean_error_rate,
                    "threshold": self.alert_thresholds["error_rate"],
                    "severity": "medium",
                    "message": f"错误率 {mean_error_rate*100:.2f}% 超过阈值 {self.alert_thresholds['error_rate']*100:.2f}%"
                })

        return alerts

    def get_window_statistics(self) -> Dict[str, Any]:
        """获取窗口统计"""
        return {
            metric_type.value: self.calculate_statistics(metric_type)
            for metric_type in MetricType
        }

class TrendAnalyzer:
    """趋势分析器"""

    def __init__(self, window_minutes: int = 60):
        """
        Args:
            window_minutes: 分析窗口（分钟）
        """
        self.window_minutes = window_minutes
        self.historical_data: Dict[MetricType, List[MetricPoint]] = {}

    def add_point(self, point: MetricPoint):
        """添加数据点"""
        metric_type = point.metric_type

        if metric_type not in self.historical_data:
            self.historical_data[metric_type] = []

        self.historical_data[metric_type].append(point)

        def analyze_trend(
        self,
        metric_type: MetricType,
        periods: int = 6
        ) -> Dict[str, Any]:
        """
        分析趋势

        Args:
            metric_type: 指标类型
            periods: 比较周期数

        Returns:
            Dict: 趋势分析结果
        """
        data = self.historical_data.get(metric_type, [])

        if len(data) < periods:
            return {"data_points": len(data)}

        # 计算各周期的平均值
        values = [p.value for p in data]
        current_avg = statistics.mean(values[-min(100, len(values)):])

        # 分段计算历史平均值
        period_size = min(100, len(data) // periods)
        historical_avgs = []

        for i in range(periods):
            start_idx = len(data) - (i + 1) * period_size
            end_idx = len(data) - i * period_size
            if start_idx >= 0:
                period_data = values[start_idx:end_idx]
                historical_avgs.append(statistics.mean(period_data))

        if len(historical_avgs) < 2:
            return {"current_avg": current_avg}

        # 计算趋势方向
        recent_avg = historical_avgs[-1]
        older_avg = statistics.mean(historical_avgs[:-1])

        trend_direction = "stable"
        if recent_avg > older_avg * 1.1:
            trend_direction = "increasing"
        elif recent_avg < older_avg * 0.9:
            trend_direction = "decreasing"

        # 计算变化率
        change_rate = (recent_avg - older_avg) / older_avg * 100 if older_avg > 0 else 0

        return {
            "current_avg": current_avg,
            "historical_avg": older_avg,
            "trend_direction": trend_direction,
            "change_rate_percent": change_rate,
            "data_points": len(data),
            "periods_analyzed": len(historical_avgs)
        }

# 使用示例
def example_performance_monitoring():
    """性能监控示例"""
    monitor = PerformanceMonitor(window_size=100)

    # 记录延迟指标
    latencies = [150, 200, 180, 2500, 190, 210, 175, 185, 195]
    for i, latency in enumerate(latencies, 1):
        monitor.record_metric(
            MetricType.LATENCY,
            latency,
            tags={"operation": f"request_{i}"}
        )

    # 计算统计
    latency_stats = monitor.calculate_statistics(MetricType.LATENCY)
    print("=== 延迟统计 ===")
    print(f"  样本数: {latency_stats['count']}")
    print(f"  平均值: {latency_stats['mean']:.2f}ms")
    print(f"  中位数: {latency_stats['median']:.2f}ms")
    print(f"  P95: {latency_stats['p95']:.2f}ms")
    print(f"  P99: {latency_stats['p99']:.2f}ms")

    # 检查告警
    alerts = monitor.check_alerts()
    if alerts:
        print(f"\n=== 告警 ===")
        for alert in alerts:
            print(f"  {alert['severity'].upper()}: {alert['message']}")

    # 趋势分析
    print("\n=== 趋势分析 ===")
    analyzer = TrendAnalyzer(window_minutes=60)

    # 添加历史数据点
    now = time.time()
    for i in range(50):
        analyzer.add_point(MetricPoint(
            metric_type=MetricType.LATENCY,
            value=150 + i * 2,
            timestamp=now - (50 - i) * 60
        ))

    trend = analyzer.analyze_trend(MetricType.LATENCY, periods=6)
    print(f"当前平均值: {trend['current_avg']:.2f}ms")
    print(f"历史平均值: {trend['historical_avg']:.2f}ms")
    print(f"趋势方向: {trend['trend_direction']}")
    print(f"变化率: {trend['change_rate_percent']:.2f}%")

if __name__ == "__main__":
    example_performance_monitoring()
```

---

## 本章总结

### 核心要点

1. **Trace追踪**
   - 完整的执行链路可视化
   - Span父子关系和标签
   - 多种导出器支持
   - LLM调用专门追踪

2. **LangSmith集成**
   - 自动追踪LLM调用
   - 数据集和评估支持
   - 对比分析能力
   - 完整的调试工具链

3. **调试技巧**
   - 增量Prompt调试
   - 输出格式验证
   - A/B测试对比
   - 中间输出分析

4. **日志分析**
   - JSON结构化日志
   - 分级记录和上下文
   - 错误和性能分析
   - 时间范围过滤

5. **异常诊断**
   - 异常分类和严重程度
   - 根因分析和恢复策略
   - 自动重试机制
   - 统计和学习能力

6. **性能分析**
   - 多维度指标收集
   - P50/P95/P99统计
   - 告警阈值配置
   - 趋势分析能力

### 最佳实践清单

- [ ] 实现完整的Trace追踪系统
- [ ] 集成LangSmith进行LLM调用追踪
- [ ] 使用结构化JSON日志格式
- [ ] 配置日志上下文传递
- [ ] 实现异常分类和诊断
- [ ] 设置合理的告警阈值
- [ ] 定期分析性能趋势
- [ ] 建立基线对比
- [ ] 记录详细的错误上下文
- [ ] 实现自动恢复机制

### 可观测性检查表

| 检查项 | 状态 | 重要性 |
|---------|--------|--------|
| Trace ID关联 | ☐ | 高 |
| 结构化日志 | ☐ | 高 |
| 异常分类 | ☐ | 中 |
| 性能指标收集 | ☐ | 高 |
| 告警配置 | ☐ | 中 |
| 趋势分析 | ☐ | 低 |
| LangSmith集成 | ☐ | 高 |
| 错误上下文 | ☐ | 高 |
| 分布式追踪 | ☐ | 中 |

---

## 延伸阅读

### Trace追踪

1. **OpenTelemetry Documentation**
   - 📚 文档：https://opentelemetry.io/docs/
   - 📚 内容：可观测性标准、Tracing、Metrics、Logs
   - 📚 使用：构建标准化追踪系统

2. **Jaeger Distributed Tracing**
   - 🛠️ 文档：https://www.jaegertracing.io/docs/
   - 🛠️ 功能：分布式追踪、可视化、性能分析
   - 🛠️ 使用：微服务追踪

3. **LangSmith**
   - 📚 文档：https://smith.langchain.com/
   - 📚 内容：LLM应用追踪、调试工具
   - 📚 特点：自动LLM调用追踪

### 日志管理

4. **Structured Logging Best Practices**
   - 📚 指南：https://docs.python.org/3/howto/logging.html#logging-cookbook
   - 📚 内容：Python日志配置、格式化、结构化
   - 📚 应用：生产环境日志

5. **ELK Stack**
   - 📚 指南：https://www.elastic.co/guide/en/ELK-stack
   - 📚 内容：Elasticsearch、Logstash、Kibana集成
   - 📚 使用：集中式日志管理

6. **Loki - Log Aggregation**
   - 📚 文档：https://grafana.com/docs/loki/latest/
   - 📚 内容：高效日志聚合、标签查询
   - 📚 使用：成本优化的日志存储

### 调试工具

7. **LangSmith Debugger**
   - 🛠️ 工具：https://smith.langchain.com/o/debugger
   - 🛠️ 功能：交互式调试、单步执行
   - 🛠️ 使用：调试LangChain应用

8. **Chainlit - Python Apps**
   - 🛠️ 文档：https://docs.chainlit.io/
   - 🛠️ 功能：快速构建调试UI
   - 🛠️ 使用：可视化Agent状态

9. **LLM Observability Tools**
   - 📚 文章：https://www.lilianweng.com/blog-posts/llm-observability-tools/
    - 📚 内容：LLM可观测性工具对比
    - 📚 价值：选择合适工具

### 性能分析

10. **Prometheus Monitoring**
    - 📚 文档：https://prometheus.io/docs/
    - 📚 内容：指标收集、告警规则、PromQL
    - 📚 使用：应用性能监控

11. **Grafana Visualization**
    - 📚 文档：https://grafana.com/docs/grafana/latest/
    - 📚 内容：仪表板、数据可视化
    - 📚 使用：实时性能监控

12. **APM Tools Comparison**
    - 📚 文章：https://blog.postman.com/apm-tools-comparison
    - 📚 内容：APM工具对比
    - 📚 应用：选择监控解决方案

### 错误分析

13. **Sentry Error Tracking**
    - 📚 文档：https://docs.sentry.io/
    - 📚 内容：错误追踪、崩溃报告、性能监控
    - 📚 使用：生产环境错误监控

14. **Rollbar Error Monitoring**
    - 📚 文档：https://docs.rollbar.com/
    - 📚 内容：错误聚合、上下文收集
    - 📚 使用：快速定位问题

### 分布式追踪

15. **W3C Trace Context**
   - 📚 规范：https://www.w3.org/TR/trace-context/
    - 📚 内容：Trace Context标准
    - 📚 应用：跨服务追踪

16. **OpenTelemetry Python SDK**
    - 🛠️ 文档：https://opentelemetry.io/docs/instrumentation/python/
    - 🛠️ 功能：自动埋点、多种导出器
    - 🛠️ 使用：Python应用追踪

### 实战案例

17. **LangSmith Tracing Guide**
    - 📚 教程：https://python.langchain.com/docs/langsmith/quickstart/
    - 📚 内容：快速开始使用LangSmith
    - 📚 价值：LLM应用调试

18. **Observability in LLM Applications**
    - 📚 文章：https://www.lilianweng.com/blog-posts/llm-observability-tools/
    - 📚 内容：LLM可观测性工具对比
    - 📚 使用：选择合适工具

### 学术研究

19. **Observability in Large Language Model Applications**
    - 🔬 论文：https://arxiv.org/abs/2305.12663
    - 🔬 内容：LLM应用可观测性研究
    - 🔬 应用：设计监控系统

20. **Evaluating Large Language Model Applications**
    - 🔬 论文：https://arxiv.org/abs/2310.08619
    - 🔬 内容：LLM应用评估框架
    - 🔬 应用：质量评估体系

### 社区资源

21. **r/OpenTelemetry**
    - 💬 Reddit：https://www.reddit.com/r/opentelemetry/
    - 💬 内容：OpenTelemetry讨论
    - 💬 价值：社区支持

22. **Awesome Observability**
    - 📚 GitHub：https://github.com/yvrkshinde/awesome-observability
    - 📚 内容：可观测性工具、库、论文
    - 📚 范围：全面的资源集合

### 相关章节

- 📖 [06-评估与测试](./06-evaluation-testing.md) - 可观测性与评估的关系
- 📖 [08-性能优化](./08-performance-optimization.md) - 性能监控指标
- 📖 [11-成本管理](./11-cost-management.md) - 监控成本指标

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
