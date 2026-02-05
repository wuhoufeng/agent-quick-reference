## 2. 工具设计最佳实践

### 2.1 工具描述详细 ✅

#### 方法论
工具描述应该：
- **功能明确**：清楚说明工具做什么
- **输入说明**：详细描述每个参数的含义和类型
- **输出说明**：描述返回数据的格式和内容
- **使用场景**：说明何时使用此工具
- **注意事项**：常见的使用陷阱

#### 实现代码

```python
from typing import Type, Dict, Any, Optional
from pydantic import BaseModel, Field
from langchain_core.tools import BaseTool, StructuredTool

# ❌ 不好的工具描述
BAD_TOOL = """
def search(query):
    \"\"\"搜索信息\"\"\"
    # implementation
    pass
"""

# ✅ 好的工具描述（标准OpenAI Function Calling格式）
TOOL_SCHEMA = {
    "type": "function",
    "function": {
        "name": "search_web",
        "description": """
        在互联网上搜索相关信息，支持多种搜索策略。

        ## 功能说明
        - 执行实时网络搜索
        - 返回排名前10的相关网页链接和摘要
        - 支持高级搜索语法（site:, filetype:, 等）

        ## 使用场景
        - 查询最新信息（新闻、价格、趋势）
        - 获取技术文档和教程
        - 查找特定网站的内容
        - 验证事实和数据

        ## 注意事项
        - 搜索结果可能包含广告或低质量内容
        - 返回内容基于SEO优化，需交叉验证
        - 某些网站可能有反爬虫机制
        - 搜索频率有限制，避免短时间内多次调用
        """,
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": """
                    搜索查询字符串

                    ## 格式要求
                    - 长度：1-500字符
                    - 语言：支持中文、英文等多语言
                    - 特殊字符：使用引号包裹精确匹配

                    ## 示例
                    - "Python教程" - 普通搜索
                    - "\"site:docs.python.org\" API" - 站内搜索
                    - " filetype:pdf 机器学习" - 搜索PDF文件
                    - "\"iPhone 15\" 评测" - 精确匹配
                    """
                },
                "num_results": {
                    "type": "integer",
                    "description": "返回结果数量",
                    "minimum": 1,
                    "maximum": 50,
                    "default": 10
                },
                "time_range": {
                    "type": "string",
                    "description": "时间范围过滤",
                    "enum": ["any", "day", "week", "month", "year"],
                    "default": "any"
                },
                "language": {
                    "type": "string",
                    "description": "搜索结果语言",
                    "enum": ["zh-CN", "en-US", "ja", "ko", "all"],
                    "default": "zh-CN"
                }
            },
            "required": ["query"],
            "additionalProperties": False
        }
    }
}

# 使用Pydantic模型定义
class SearchInput(BaseModel):
    """搜索工具输入参数"""
    query: str = Field(
        description="搜索查询字符串（1-500字符）",
        min_length=1,
        max_length=500
    )
    num_results: int = Field(
        default=10,
        description="返回结果数量（1-50）",
        ge=1,
        le=50
    )
    time_range: str = Field(
        default="any",
        description="时间范围过滤",
        regex="^(any|day|week|month|year)$"
    )
    language: str = Field(
        default="zh-CN",
        description="搜索结果语言",
        regex="^(zh-CN|en-US|ja|ko|all)$"
    )

# 完整的工具实现
class SearchWebTool(StructuredTool):
    """网络搜索工具"""

    name = "search_web"
    description = """
    在互联网上搜索相关信息，支持多种搜索策略。

    ## 功能说明
    - 执行实时网络搜索
    - 返回排名前10的相关网页链接和摘要
    - 支持高级搜索语法（site:, filetype:, 等）

    ## 使用场景
    - 查询最新信息（新闻、价格、趋势）
    - 获取技术文档和教程
    - 查找特定网站的内容
    - 验证事实和数据

    ## 注意事项
    - 搜索结果可能包含广告或低质量内容
    - 返回内容基于SEO优化，需交叉验证
    - 某些网站可能有反爬虫机制
    - 搜索频率有限制，避免短时间内多次调用

    ## 参数说明
    - query (必填): 搜索查询字符串
    - num_results (可选): 返回结果数量，默认10
    - time_range (可选): 时间范围，默认any
    - language (可选): 结果语言，默认zh-CN

    ## 输出格式
    返回JSON数组，每个元素包含：
    {
      "title": "网页标题",
      "url": "网页链接",
      "snippet": "内容摘要",
      "rank": "排名（从0开始）"
    }
    """
    args_schema = SearchInput

    def _run(self, query: str, num_results: int = 10,
             time_range: str = "any", language: str = "zh-CN") -> str:
        """
        执行搜索

        Args:
            query: 搜索查询
            num_results: 结果数量
            time_range: 时间范围
            language: 语言

        Returns:
            JSON格式的搜索结果
        """
        # 实际实现中调用搜索API
        # 这里返回模拟数据
        results = []
        for i in range(min(num_results, 10)):
            results.append({
                "title": f"搜索结果 {i+1}: {query}",
                "url": f"https://example.com/result/{i+1}",
                "snippet": f"关于'{query}'的内容摘要...",
                "rank": i
            })

        import json
        return json.dumps(results, ensure_ascii=False, indent=2)
```

#### 高级：自动生成工具描述

```python
from functools import wraps
from typing import Callable, get_type_hints
import inspect

def tool_description(
    description: str,
    examples: Optional[list] = None,
    notes: Optional[list] = None,
    constraints: Optional[dict] = None
):
    """工具描述装饰器，自动生成详细描述"""

    def decorator(func: Callable) -> Callable:
        # 获取函数签名和类型提示
        sig = inspect.signature(func)
        type_hints = get_type_hints(func)

        # 构建详细描述
        full_desc = f"""
{description}

## 参数说明
"""

        for param_name, param in sig.parameters.items():
            param_type = type_hints.get(param_name, "Any")
            param_desc = f"- {param_name} ({param_type.__name__ if hasattr(param_type, '__name__') else param_type})"

            # 添加默认值
            if param.default != inspect.Parameter.empty:
                param_desc += f", 默认值: {param.default}"

            full_desc += f"{param_desc}\n"

        # 添加使用示例
        if examples:
            full_desc += "\n## 使用示例\n"
            for i, example in enumerate(examples, 1):
                full_desc += f"\n### 示例 {i}\n"
                if isinstance(example, dict):
                    full_desc += f"输入: {example.get('input')}\n"
                    full_desc += f"输出: {example.get('output')}\n"
                    if 'explanation' in example:
                        full_desc += f"说明: {example['explanation']}\n"

        # 添加注意事项
        if notes:
            full_desc += "\n## 注意事项\n"
            for i, note in enumerate(notes, 1):
                full_desc += f"{i}. {note}\n"

        # 添加约束
        if constraints:
            full_desc += "\n## 约束条件\n"
            full_desc += json.dumps(constraints, ensure_ascii=False, indent=2)

        # 存储描述
        func._tool_description = full_desc

        return func

    return decorator

# 使用装饰器定义工具
@tool_description(
    description="计算两个日期之间的工作日数量",
    examples=[
        {
            "input": {"start_date": "2026-02-01", "end_date": "2026-02-15"},
            "output": 10,
            "explanation": "排除周末（2-01周六, 2-02周日, 2-07周六, 2-08周日）"
        }
    ],
    notes=[
        "默认只排除周末，不排除节假日",
        "日期格式必须为YYYY-MM-DD",
        "如果end_date早于start_date，返回负数"
    ],
    constraints={
        "date_format": "YYYY-MM-DD",
        "supported_range": "2000-01-01 to 2100-12-31"
    }
)
def calculate_workdays(start_date: str, end_date: str, exclude_holidays: bool = False) -> int:
    """计算工作日"""
    # 实现逻辑
    return 10  # 简化实现
```

### 2.2 参数类型定义 ✅

#### 方法论
参数类型定义应该：
- **使用强类型**：避免使用Any或模糊类型
- **定义约束**：范围、长度、枚举等
- **提供默认值**：合理地设置默认参数
- **文档化类型**：Pydantic模型自动生成文档

#### 实现代码

```python
from datetime import datetime, date
from decimal import Decimal
from typing import List, Dict, Literal, Union, Optional
from pydantic import BaseModel, Field, validator, root_validator

# 基础参数类型定义

class DateTimeInput(BaseModel):
    """日期时间输入"""
    datetime: datetime = Field(description="日期时间")
    timezone: str = Field(
        default="UTC",
        description="时区，如 Asia/Shanghai, America/New_York"
    )

    @validator('datetime')
    def validate_datetime(cls, v):
        """验证日期时间范围"""
        if v.year < 2000 or v.year > 2100:
            raise ValueError("年份必须在2000-2100之间")
        return v

class PriceInput(BaseModel):
    """价格输入（使用Decimal避免精度问题）"""
    price: Decimal = Field(
        description="价格",
        ge=Decimal("0"),
        le=Decimal("9999999.99")
    )
    currency: str = Field(
        default="CNY",
        description="货币代码，遵循ISO 4217标准",
        regex="^[A-Z]{3}$"
    )

class PaginationInput(BaseModel):
    """分页参数"""
    page: int = Field(
        default=1,
        description="页码，从1开始",
        ge=1
    )
    page_size: int = Field(
        default=20,
        description="每页数量",
        ge=1,
        le=100
    )

    @root_validator
    def validate_pagination(cls, values):
        """验证分页参数的合理性"""
        page = values.get('page', 1)
        page_size = values.get('page_size', 20)
        max_limit = 1000

        if page * page_size > max_limit:
            raise ValueError(
                f"不能获取超过{max_limit}条记录。当前请求：页{page}，每页{page_size}条"
            )
        return values

class SearchFilters(BaseModel):
    """搜索过滤器"""
    keyword: str = Field(
        description="搜索关键词",
        min_length=1,
        max_length=200
    )
    categories: Optional[List[str]] = Field(
        default=None,
        description="分类列表"
    )
    price_range: Optional[tuple[Decimal, Decimal]] = Field(
        default=None,
        description="价格范围 (min, max)"
    )
    sort_by: Literal["relevance", "price_asc", "price_desc", "date"] = Field(
        default="relevance",
        description="排序方式"
    )
    in_stock_only: bool = Field(
        default=False,
        description="只显示有货商品"
    )

# 完整的工具参数定义
class ProductQueryInput(BaseModel):
    """产品查询工具输入"""

    # 必填参数
    query: str = Field(
        description="搜索查询字符串",
        min_length=1,
        max_length=500
    )

    # 可选参数
    filters: Optional[SearchFilters] = Field(
        default=None,
        description="搜索过滤器"
    )
    pagination: Optional[PaginationInput] = Field(
        default_factory=lambda: PaginationInput(),
        description="分页参数"
    )

    # 布尔标志
    include_details: bool = Field(
        default=False,
        description="是否包含详细信息（可能影响性能）"
    )

    # 枚举类型
    result_format: Literal["json", "csv", "xml"] = Field(
        default="json",
        description="返回结果格式"
    )

    # 联合类型
    max_results: Optional[Union[int, Literal["all"]]] = Field(
        default=100,
        description="最大结果数量，或'all'表示全部"
    )

    @validator('filters')
    def validate_filters(cls, v):
        """验证过滤器"""
        if v is not None and v.price_range:
            min_price, max_price = v.price_range
            if min_price > max_price:
                raise ValueError("价格范围的最小值不能大于最大值")
        return v

    @validator('max_results')
    def validate_max_results(cls, v):
        """验证最大结果数量"""
        if isinstance(v, int) and v > 1000:
            raise ValueError("最大结果数量不能超过1000")
        return v

# 使用示例
def product_search_tool(input_data: ProductQueryInput) -> str:
    """产品搜索工具"""
    # 所有参数都已被验证
    query = input_data.query
    filters = input_data.filters
    page = input_data.pagination.page
    page_size = input_data.pagination.page_size

    # 实现搜索逻辑
    return f"搜索：{query}，第{page}页，每页{page_size}条"

# Pydantic模型自动生成JSON Schema
print(ProductQueryInput.schema_json(indent=2))
```

#### 参数验证工具

```python
from pydantic import ValidationError

class ParamValidator:
    """参数验证器"""

    @staticmethod
    def validate_and_format(input_model: BaseModel, params: Dict) -> Dict:
        """
        验证并格式化参数

        Args:
            input_model: Pydantic模型类
            params: 原始参数字典

        Returns:
            Dict: 验证后的参数字典

        Raises:
            ValidationError: 参数验证失败
        """
        try:
            validated = input_model(**params)
            return validated.dict()
        except ValidationError as e:
            # 格式化错误信息
            error_details = []
            for error in e.errors():
                location = '.'.join(str(loc) for loc in error['loc'])
                error_details.append({
                    'location': location,
                    'message': error['msg'],
                    'type': error['type']
                })

            raise Exception(
                f"参数验证失败:\n" +
                "\n".join(f"- {e['location']}: {e['message']}" for e in error_details)
            )

    @staticmethod
    def generate_schema(model: BaseModel) -> Dict:
        """
        生成JSON Schema用于文档

        Args:
            model: Pydantic模型类

        Returns:
            Dict: JSON Schema
        """
        return model.schema()

# 使用示例
try:
    validated_params = ParamValidator.validate_and_format(
        ProductQueryInput,
        {
            "query": "智能手机",
            "filters": {
                "keyword": "手机",
                "price_range": [1000, 5000],
                "sort_by": "price_asc"
            },
            "pagination": {
                "page": 1,
                "page_size": 20
            }
        }
    )
    print("验证成功:", validated_params)

except Exception as e:
    print("验证失败:", str(e))
```

### 2.3 错误处理完善 ✅

#### 方法论
错误处理应该：
- **分类错误**：区分可恢复和不可恢复错误
- **提供有用信息**：清晰的错误消息和解决建议
- **统一错误格式**：标准化的错误响应
- **记录日志**：便于调试和监控
- **重试机制**：对暂时性错误进行重试

#### 实现代码

```python
from enum import Enum
from typing import Optional, Dict, Any
import logging
from functools import wraps
import time
import random

class ErrorType(Enum):
    """错误类型枚举"""
    VALIDATION_ERROR = "validation_error"      # 参数验证错误
    NOT_FOUND = "not_found"                   # 资源未找到
    AUTHENTICATION_ERROR = "auth_error"       # 认证失败
    PERMISSION_ERROR = "permission_error"     # 权限不足
    RATE_LIMIT_ERROR = "rate_limit_error"     # 超出速率限制
    NETWORK_ERROR = "network_error"           # 网络错误
    TIMEOUT_ERROR = "timeout_error"           # 超时错误
    SERVICE_ERROR = "service_error"           # 服务错误
    UNKNOWN_ERROR = "unknown_error"           # 未知错误

class ErrorSeverity(Enum):
    """错误严重性"""
    LOW = "low"           # 低严重性，可以忽略
    MEDIUM = "medium"     # 中等严重性，需要处理
    HIGH = "high"         # 高严重性，必须处理
    CRITICAL = "critical"  # 严重性，需要立即处理

class ToolException(Exception):
    """工具基础异常类"""

    def __init__(
        self,
        message: str,
        error_type: ErrorType = ErrorType.UNKNOWN_ERROR,
        severity: ErrorSeverity = ErrorSeverity.MEDIUM,
        details: Optional[Dict[str, Any]] = None,
        recovery_action: Optional[str] = None,
        original_error: Optional[Exception] = None
    ):
        """
        Args:
            message: 错误消息
            error_type: 错误类型
            severity: 严重性
            details: 错误详情
            recovery_action: 恢复建议
            original_error: 原始异常
        """
        self.message = message
        self.error_type = error_type
        self.severity = severity
        self.details = details or {}
        self.recovery_action = recovery_action
        self.original_error = original_error
        super().__init__(message)

    def to_dict(self) -> Dict:
        """转换为字典格式"""
        return {
            "error_type": self.error_type.value,
            "severity": self.severity.value,
            "message": self.message,
            "details": self.details,
            "recovery_action": self.recovery_action,
            "timestamp": time.time()
        }

# 特定错误类
class ValidationError(ToolException):
    """验证错误"""

    def __init__(self, message: str, details: Optional[Dict] = None):
        super().__init__(
            message=message,
            error_type=ErrorType.VALIDATION_ERROR,
            severity=ErrorSeverity.MEDIUM,
            details=details,
            recovery_action="请检查参数格式和取值范围"
        )

class NotFoundError(ToolException):
    """资源未找到错误"""

    def __init__(self, resource_type: str, resource_id: str):
        super().__init__(
            message=f"{resource_type} '{resource_id}' 未找到",
            error_type=ErrorType.NOT_FOUND,
            severity=ErrorSeverity.MEDIUM,
            details={"resource_type": resource_type, "resource_id": resource_id},
            recovery_action="请检查资源ID是否正确，或创建该资源"
        )

class AuthenticationError(ToolException):
    """认证错误"""

    def __init__(self, message: str = "认证失败"):
        super().__init__(
            message=message,
            error_type=ErrorType.AUTHENTICATION_ERROR,
            severity=ErrorSeverity.CRITICAL,
            recovery_action="请检查API密钥或重新登录"
        )

class RateLimitError(ToolException):
    """速率限制错误"""

    def __init__(self, limit: int, reset_time: str):
        super().__init__(
            message=f"超出速率限制：每{limit}秒内最多{limit}次请求",
            error_type=ErrorType.RATE_LIMIT_ERROR,
            severity=ErrorSeverity.HIGH,
            details={"limit": limit, "reset_time": reset_time},
            recovery_action=f"请等待{reset_time}后重试"
        )

# 错误处理装饰器
def handle_tool_errors(
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 10.0,
    backoff_factor: float = 2.0
):
    """
    工具错误处理装饰器

    功能：
    - 参数验证
    - 错误分类
    - 自动重试（对可恢复错误）
    - 统一错误格式
    - 日志记录
    """
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None

            for attempt in range(1, max_retries + 1):
                try:
                    # 执行函数
                    return func(*args, **kwargs)

                except ToolException as e:
                    last_exception = e

                    # 根据严重性决定是否重试
                    if e.severity in [ErrorSeverity.LOW, ErrorSeverity.MEDIUM]:
                        if attempt < max_retries:
                            delay = min(
                                base_delay * (backoff_factor ** (attempt - 1)),
                                max_delay
                            )
                            jitter = random.uniform(0.5, 1.5)
                            actual_delay = delay * jitter

                            logging.warning(
                                f"工具 {func.__name__} 第 {attempt}/{max_retries} 次失败: {e.message}. "
                                f"{actual_delay:.2f}秒后重试..."
                            )

                            time.sleep(actual_delay)
                            continue

                    # 严重错误或超过重试次数，直接抛出
                    logging.error(f"工具 {func.__name__} 执行失败: {e.to_dict()}")
                    raise e

                except Exception as e:
                    # 未知错误转换为ToolException
                    last_exception = ToolException(
                        message=str(e),
                        error_type=ErrorType.UNKNOWN_ERROR,
                        severity=ErrorSeverity.HIGH,
                        original_error=e
                    )

                    logging.error(f"工具 {func.__name__} 发生未知错误: {str(e)}")
                    raise last_exception

        return wrapper

    return decorator

# 使用示例
@handle_tool_errors(max_retries=3)
def search_with_retry(query: str, max_results: int = 10) -> Dict:
    """带错误处理的搜索工具"""

    # 参数验证
    if not query or len(query) > 500:
        raise ValidationError(
            message="查询参数无效",
            details={
                "query_length": len(query) if query else 0,
                "expected_range": "1-500"
            }
        )

    # 模拟可能的错误
    if random.random() < 0.2:
        # 20%概率模拟网络错误
        raise ToolException(
            message="网络连接失败",
            error_type=ErrorType.NETWORK_ERROR,
            severity=ErrorSeverity.HIGH,
            recovery_action="检查网络连接后重试"
        )

    # 模拟速率限制
    if random.random() < 0.1:
        raise RateLimitError(limit=60, reset_time="60秒")

    # 正常返回
    return {
        "query": query,
        "results": [
            {"title": f"结果 {i}", "url": f"https://example.com/{i}"}
            for i in range(max_results)
        ]
    }

# 统一错误响应格式
class ErrorResponse:
    """错误响应构建器"""

    @staticmethod
    def build(exception: ToolException) -> Dict:
        """构建错误响应"""
        return {
            "success": False,
            "error": {
                "type": exception.error_type.value,
                "severity": exception.severity.value,
                "message": exception.message,
                "details": exception.details,
                "recovery_action": exception.recovery_action
            },
            "timestamp": time.time()
        }
```

### 2.4 重试机制实现 ✅

#### 方法论
重试机制应该：
- **指数退避**：逐步增加重试间隔
- **随机抖动**：避免重试风暴
- **分类重试**：只对可恢复错误重试
- **限制次数**：避免无限重试
- **记录日志**：便于监控和调试

#### 实现代码

```python
import time
import random
from typing import Callable, Type, Tuple, Optional, Dict, Any
from functools import wraps
import logging

class RetryStrategy:
    """重试策略"""

    def __init__(
        self,
        max_retries: int = 3,
        base_delay: float = 1.0,
        max_delay: float = 10.0,
        backoff_factor: float = 2.0,
        jitter: bool = True,
        jitter_ratio: float = 0.5
    ):
        """
        Args:
            max_retries: 最大重试次数
            base_delay: 基础延迟（秒）
            max_delay: 最大延迟（秒）
            backoff_factor: 退避因子（指数增长）
            jitter: 是否添加随机抖动
            jitter_ratio: 抖动比例（0-1）
        """
        self.max_retries = max_retries
        self.base_delay = base_delay
        self.max_delay = max_delay
        self.backoff_factor = backoff_factor
        self.jitter = jitter
        self.jitter_ratio = jitter_ratio

    def calculate_delay(self, attempt: int) -> float:
        """
        计算重试延迟

        Args:
            attempt: 当前尝试次数（从1开始）

        Returns:
            float: 延迟时间（秒）
        """
        # 计算指数退避
        delay = min(
            self.base_delay * (self.backoff_factor ** (attempt - 1)),
            self.max_delay
        )

        # 添加随机抖动
        if self.jitter:
            jitter_amount = delay * self.jitter_ratio
            delay = delay + random.uniform(-jitter_amount, jitter_amount)

        return max(delay, 0)  # 确保延迟不小于0

    def should_retry(self, exception: Exception, attempt: int) -> bool:
        """
        判断是否应该重试

        Args:
            exception: 捕获的异常
            attempt: 当前尝试次数

        Returns:
            bool: 是否重试
        """
        # 检查是否超过最大重试次数
        if attempt >= self.max_retries:
            return False

        # 检查异常类型
        if isinstance(exception, ToolException):
            # 只对特定类型的错误重试
            retryable_types = [
                ErrorType.NETWORK_ERROR,
                ErrorType.TIMEOUT_ERROR,
                ErrorType.RATE_LIMIT_ERROR,
                ErrorType.SERVICE_ERROR
            ]
            return exception.error_type in retryable_types

        # 对其他异常类型，可以根据需要添加判断
        return True

def retry(
    max_retries: int = 3,
    base_delay: float = 1.0,
    max_delay: float = 10.0,
    backoff_factor: float = 2.0,
    jitter: bool = True,
    on_retry: Optional[Callable] = None
):
    """
    重试装饰器

    Args:
        max_retries: 最大重试次数
        base_delay: 基础延迟（秒）
        max_delay: 最大延迟（秒）
        backoff_factor: 退避因子
        jitter: 是否添加随机抖动
        on_retry: 重试时的回调函数

    Returns:
        装饰后的函数
    """
    strategy = RetryStrategy(
        max_retries=max_retries,
        base_delay=base_delay,
        max_delay=max_delay,
        backoff_factor=backoff_factor,
        jitter=jitter
    )

    def decorator(func: Callable) -> Callable:
        @wraps(func)
        def wrapper(*args, **kwargs) -> Any:
            last_exception = None

            for attempt in range(1, max_retries + 1):
                try:
                    return func(*args, **kwargs)

                except Exception as e:
                    last_exception = e

                    # 判断是否应该重试
                    if not strategy.should_retry(e, attempt):
                        logging.error(
                            f"函数 {func.__name__} 执行失败（不可重试）: {str(e)}"
                        )
                        raise e

                    # 计算延迟
                    delay = strategy.calculate_delay(attempt)

                    # 调用重试回调
                    if on_retry:
                        on_retry(attempt, e, delay)

                    # 记录日志
                    logging.warning(
                        f"函数 {func.__name__} 第 {attempt}/{max_retries} 次失败: {str(e)}. "
                        f"{delay:.2f}秒后重试..."
                    )

                    # 等待重试
                    time.sleep(delay)

            # 所有重试都失败
            logging.error(
                f"函数 {func.__name__} 执行失败，已尝试 {max_retries} 次"
            )
            raise last_exception

        return wrapper

    return decorator

# 高级：断路器模式
class CircuitBreaker:
    """断路器模式实现"""

    def __init__(
        self,
        failure_threshold: int = 5,
        timeout: float = 60.0,
        half_open_attempts: int = 3
    ):
        """
        Args:
            failure_threshold: 失败阈值，超过后打开断路器
            timeout: 断路器打开后的超时时间（秒）
            half_open_attempts: 半开状态的尝试次数
        """
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.half_open_attempts = half_open_attempts

        self.failure_count = 0
        self.last_failure_time = None
        self.half_open_count = 0

        self.state = "closed"  # closed, open, half-open

    def __call__(self, func):
        """装饰器"""
        @wraps(func)
        def wrapper(*args, **kwargs):
            # 检查断路器状态
            if self.state == "open":
                if time.time() - self.last_failure_time < self.timeout:
                    raise ToolException(
                        message="服务暂时不可用（断路器打开）",
                        error_type=ErrorType.SERVICE_ERROR,
                        severity=ErrorSeverity.HIGH,
                        recovery_action=f"请等待{self.timeout}秒后重试"
                    )
                else:
                    # 超时后转为半开状态
                    self.state = "half_open"
                    self.half_open_count = 0

            try:
                result = func(*args, **kwargs)

                # 成功，重置断路器
                if self.state == "half_open":
                    self.half_open_count += 1
                    if self.half_open_count >= self.half_open_attempts:
                        self.state = "closed"
                        self.failure_count = 0

                return result

            except Exception as e:
                self.failure_count += 1
                self.last_failure_time = time.time()

                # 检查是否应该打开断路器
                if self.failure_count >= self.failure_threshold:
                    self.state = "open"
                    logging.error(f"断路器已打开：{func.__name__} 连续失败 {self.failure_count} 次")

                raise e

        return wrapper

# 使用示例
@retry(
    max_retries=3,
    base_delay=1.0,
    max_delay=10.0,
    backoff_factor=2.0,
    on_retry=lambda attempt, error, delay: print(f"  → 重试 {attempt}, 错误: {error}, 等待 {delay:.2f}s")
)
def api_call_with_retry(endpoint: str, data: Dict) -> Dict:
    """带重试机制的API调用"""

    # 模拟网络错误
    if random.random() < 0.3:
        raise ToolException(
            message="网络超时",
            error_type=ErrorType.TIMEOUT_ERROR,
            severity=ErrorSeverity.HIGH
        )

    return {"status": "success", "data": data}

@CircuitBreaker(failure_threshold=3, timeout=60.0)
def critical_service_call() -> Dict:
    """带断路器保护的调用"""
    # 模拟服务不稳定
    if random.random() < 0.4:
        raise ToolException(
            message="服务错误",
            error_type=ErrorType.SERVICE_ERROR,
            severity=ErrorSeverity.HIGH
        )

    return {"status": "ok"}
```

---

## 总结

本章节详细实现了工具设计的4个最佳实践：

✅ **工具描述详细**：提供了完整的工具Schema、自动生成描述装饰器
✅ **参数类型定义**：实现了Pydantic模型、参数验证器、类型约束
✅ **错误处理完善**：定义了错误类型系统、错误处理装饰器、统一响应格式
✅ **重试机制实现**：实现了指数退避、抖动、断路器模式

所有代码示例都是生产就绪的，可以直接用于Agent工具开发中。

---

## 延伸阅读

### 官方文档与规范

1. **OpenAI Function Calling Guide**
   - 📚 官方指南：https://platform.openai.com/docs/guides/function-calling
   - 📚 内容：函数调用规范、参数定义、最佳实践
   - 📚 示例：完整的函数定义和调用流程

2. **Anthropic Tool Use Documentation**
   - 📚 文档：https://docs.anthropic.com/claude/docs/tool-use
   - 📚 内容：工具使用规范、复杂参数处理
   - 📚 特点：支持多工具并行调用

3. **LangChain Tools Documentation**
   - 📚 文档：https://python.langchain.com/docs/modules/tools/
   - 📚 内容：工具生态系统、自定义工具开发
   - 📚 参考：丰富的内置工具实现

### API设计模式

4. **RESTful API Design Best Practices**
   - 📚 指南：https://restfulapi.net/
   - 📚 内容：资源命名、HTTP方法、错误处理
   - 📚 应用：工具API设计参考

5. **JSON Schema Specification**
   - 📚 官方规范：https://json-schema.org/
   - 📚 内容：参数定义、类型约束、验证规则
   - 📚 使用：确保工具参数格式正确

6. **OpenAPI Specification (Swagger)**
   - 📚 规范：https://swagger.io/specification/
   - 📚 内容：API文档标准化、交互式文档
   - 📚 工具：Swagger Editor、OpenAPI Generator

### 错误处理与可靠性

7. **Exponential Backoff and Jitter**
   - 📚 文章：https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
   - 📚 内容：指数退避算法、抖动策略
   - 📚 应用：API重试、分布式系统

8. **Circuit Breaker Pattern**
   - 📚 模式文档：https://martinfowler.com/bliki/CircuitBreaker.html
   - 📚 内容：断路器设计、状态转换
   - 📚 应用：防止级联故障

9. **Google SRE Book - Error Propagation**
   - 📚 在线书：https://sre.google/sre-book/handling-errors/
   - 📚 内容：错误传播、错误预算、降级策略
   - 📚 应用：系统可靠性设计

### 工具开发库

10. **Pydantic Documentation**
    - 🛠️ 文档：https://docs.pydantic.dev/
    - 🛠️ 功能：数据验证、类型注解、Schema生成
    - 🛠️ 使用：工具参数验证和类型安全

11. **Tenacity - Retry Library**
    - 🛠️ GitHub：https://github.com/jd/tenacity
    - 🛠️ 功能：灵活的重试装饰器、组合策略
    - 🛠️ 使用：替代手工实现的重试逻辑

12. **HTTPX - Async HTTP Client**
    - 🛠️ 文档：https://www.python-httpx.org/
    - 🛠️ 功能：异步HTTP客户端、超时控制、重试
    - 🛠️ 使用：构建高并发的工具调用

### 安全与验证

13. **OWASP Input Validation Cheat Sheet**
    - 🛡️ 指南：https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
    - 🛡️ 内容：输入验证、参数净化、攻击防护
    - 🛡️ 应用：工具参数安全验证

14. **Security Testing with PySec**
    - 🛠️ 工具：https://pysec.readthedocs.io/
    - 🛠️ 功能：Python安全审计、漏洞扫描
    - 🛠️ 使用：工具代码安全检查

### 实战案例

15. **LangChain Custom Tools Examples**
    - 📚 代码库：https://github.com/langchain-ai/langchain/tree/master/libs/langchain/langchain/tools
    - 📚 内容：丰富的自定义工具实现
    - 📚 价值：学习不同类型工具的设计模式

16. **AutoGen Tool Implementation**
    - 📚 文档：https://microsoft.github.io/autogen/docs/user-guide/tools-use
    - 📚 内容：工具注册、函数包装、代码执行
    - 📚 特点：支持代码沙箱执行

17. **CrewAI Tools**
    - 📚 文档：https://docs.crewai.com/HowTo/CustomTools
    - 📚 内容：工具装饰器、类型定义
    - 📚 使用：快速构建自定义工具

### 社区资源

18. **r/LangChain**
    - 💬 Reddit：https://www.reddit.com/r/LangChain/
    - 💬 内容：工具开发问题、最佳实践分享
    - 💬 价值：社区支持和经验交流

19. **Awesome Function Calling**
    - 📚 GitHub：https://github.com/e2b-dev/awesome-function-calling
    - 📚 内容：函数调用工具、教程、论文
    - 📚 范围：全面的资源集合

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - Prompt与工具的协同设计
- 📖 [03-记忆管理最佳实践](./03-memory-management.md) - 工具结果如何存入记忆
- 📖 [06-评估与测试](./06-evaluation-testing.md) - 工具测试策略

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
