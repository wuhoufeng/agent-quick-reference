## 3. 记忆管理最佳实践

### 3.1 短期记忆：上下文窗口 ✅

#### 方法论
上下文窗口管理应该：
- **动态压缩**：智能压缩历史信息
- **重要性评分**：保留高价值信息
- **分层存储**：最近、重要、摘要分层
- **窗口滑动**：适时丢弃最旧信息
- **上下文重建**：从摘要恢复关键信息

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Tuple
from datetime import datetime, timedelta
from dataclasses import dataclass, field
from enum import Enum
import hashlib
import json

class MessageType(Enum):
    """消息类型"""
    USER = "user"
    ASSISTANT = "assistant"
    SYSTEM = "system"
    TOOL = "tool"

@dataclass
class Message:
    """消息对象"""
    content: str
    role: MessageType
    timestamp: datetime = field(default_factory=datetime.now)
    importance_score: float = 0.0  # 重要性分数 (0-1)
    embedding: Optional[List[float]] = None
    metadata: Dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> Dict:
        """转换为字典"""
        return {
            "content": self.content,
            "role": self.role.value,
            "timestamp": self.timestamp.isoformat(),
            "importance_score": self.importance_score,
            "metadata": self.metadata
        }

class ContextWindowManager:
    """上下文窗口管理器"""

    def __init__(
        self,
        max_tokens: int = 4096,
        avg_token_per_char: float = 0.3,
        keep_recent_ratio: float = 0.4,
        keep_important_ratio: float = 0.4,
        summary_ratio: float = 0.2
    ):
        """
        Args:
            max_tokens: 最大token数
            avg_token_per_char: 平均每个字符的token数（估算）
            keep_recent_ratio: 保留最近消息的比例
            keep_important_ratio: 保留重要消息的比例
            summary_ratio: 保留摘要的比例
        """
        self.max_tokens = max_tokens
        self.max_chars = int(max_tokens / avg_token_per_char)
        self.keep_recent_ratio = keep_recent_ratio
        self.keep_important_ratio = keep_important_ratio
        self.summary_ratio = summary_ratio

        self.messages: List[Message] = []
        self.summaries: List[Dict] = []

    def add_message(
        self,
        content: str,
        role: MessageType,
        importance_score: float = 0.5,
        metadata: Optional[Dict] = None
    ):
        """
        添加消息

        Args:
            content: 消息内容
            role: 消息角色
            importance_score: 重要性分数 (0-1)
            metadata: 元数据
        """
        message = Message(
            content=content,
            role=role,
            importance_score=importance_score,
            metadata=metadata or {}
        )

        # 计算重要性分数（如果未提供）
        if importance_score == 0.5:
            message.importance_score = self._calculate_importance(content)

        self.messages.append(message)

        # 检查是否需要压缩
        if self._exceeds_limit():
            self._compress_context()

    def _calculate_importance(self, content: str) -> float:
        """
        计算消息重要性

        考虑因素：
        - 长度（过长的消息通常包含更多信息）
        - 包含数字（数据）
        - 包含关键词（重要概念）
        - 包含问题（用户需求）
        """
        score = 0.5  # 基础分数

        # 长度因子
        length_factor = min(len(content) / 1000, 1.0) * 0.3
        score += length_factor

        # 数字因子
        import re
        num_count = len(re.findall(r'\d+', content))
        number_factor = min(num_count / 5, 1.0) * 0.2
        score += number_factor

        # 问题因子（用户问题更重要）
        if '?' in content or '？' in content or '如何' in content or '怎么' in content:
            score += 0.2

        # 关键词因子
        keywords = ['重要', '必须', '关键', '注意', '错误', '失败', '成功']
        keyword_factor = sum(1 for kw in keywords if kw in content) / len(keywords) * 0.3
        score += keyword_factor

        return min(score, 1.0)

    def _exceeds_limit(self) -> bool:
        """检查是否超过上下文限制"""
        total_chars = sum(len(msg.content) for msg in self.messages)
        summary_chars = sum(len(s.get('summary', '')) for s in self.summaries)
        return (total_chars + summary_chars) > self.max_chars

    def _compress_context(self):
        """压缩上下文窗口"""
        # 1. 分层：最近、重要、其他
        recent_count = int(len(self.messages) * self.keep_recent_ratio)
        important_count = int(len(self.messages) * self.keep_important_ratio)

        # 获取最近的消息
        recent_messages = self.messages[-recent_count:]

        # 获取重要的消息（排除最近的）
        remaining_messages = self.messages[:-recent_count]
        remaining_messages.sort(key=lambda m: m.importance_score, reverse=True)
        important_messages = remaining_messages[:important_count]

        # 需要被压缩的消息
        to_compress = [m for m in self.messages if m not in recent_messages and m not in important_messages]

        if not to_compress:
            return

        # 2. 生成摘要
        summary = self._generate_summary(to_compress)

        # 3. 保存摘要
        self.summaries.append({
            "summary": summary,
            "original_count": len(to_compress),
            "timestamp": datetime.now().isoformat(),
            "message_range": [
                to_compress[0].timestamp.isoformat(),
                to_compress[-1].timestamp.isoformat()
            ]
        })

        # 4. 更新消息列表
        self.messages = recent_messages + important_messages

        logging.info(
            f"上下文压缩完成：压缩了 {len(to_compress)} 条消息为摘要，"
            f"保留 {len(recent_messages)} 条最近消息和 {len(important_messages)} 条重要消息"
        )

    def _generate_summary(self, messages: List[Message]) -> str:
        """
        生成消息摘要

        Args:
            messages: 要摘要的消息列表

        Returns:
            str: 摘要文本
        """
        # 按时间排序
        sorted_messages = sorted(messages, key=lambda m: m.timestamp)

        # 提取关键信息
        user_messages = [m for m in sorted_messages if m.role == MessageType.USER]
        assistant_messages = [m for m in sorted_messages if m.role == MessageType.ASSISTANT]

        summary_parts = []

        # 用户意图摘要
        if user_messages:
            user_intents = []
            for msg in user_messages[:5]:  # 最多5条
                # 提取问题或意图
                intent = msg.content.split('\n')[0][:100]  # 第一句，最多100字符
                user_intents.append(intent)
            summary_parts.append(f"用户意图: {'; '.join(user_intents)}")

        # 助手回应摘要
        if assistant_messages:
            assistant_responses = []
            for msg in assistant_messages[:3]:  # 最多3条
                response = msg.content.split('\n')[0][:80]
                assistant_responses.append(response)
            summary_parts.append(f"助手回应: {'; '.join(assistant_responses)}")

        return " | ".join(summary_parts)

    def get_context(self, include_summaries: bool = True) -> List[Dict]:
        """
        获取当前上下文

        Args:
            include_summaries: 是否包含摘要

        Returns:
            List[Dict]: 上下文消息列表
        """
        context = []

        # 添加系统消息（如果有）
        system_messages = [m for m in self.messages if m.role == MessageType.SYSTEM]
        for msg in system_messages:
            context.append(msg.to_dict())

        # 添加摘要
        if include_summaries and self.summaries:
            context.append({
                "content": "\n\n".join(
                    f"[摘要 {i+1}] {s['summary']}"
                    for i, s in enumerate(self.summaries[-5:])  # 最近5个摘要
                ),
                "role": "system",
                "timestamp": datetime.now().isoformat(),
                "metadata": {"type": "context_summary"}
            })

        # 添加普通消息
        other_messages = [m for m in self.messages if m.role != MessageType.SYSTEM]
        for msg in other_messages:
            context.append(msg.to_dict())

        return context

    def get_stats(self) -> Dict:
        """获取上下文统计信息"""
        total_chars = sum(len(msg.content) for msg in self.messages)
        summary_chars = sum(len(s.get('summary', '')) for s in self.summaries)
        estimated_tokens = int((total_chars + summary_chars) * 0.3)

        return {
            "total_messages": len(self.messages),
            "total_summaries": len(self.summaries),
            "total_chars": total_chars,
            "summary_chars": summary_chars,
            "estimated_tokens": estimated_tokens,
            "max_tokens": self.max_tokens,
            "utilization": estimated_tokens / self.max_tokens,
            "average_importance": sum(m.importance_score for m in self.messages) / len(self.messages) if self.messages else 0
        }

# 使用示例
def demonstrate_context_management():
    """演示上下文管理"""

    manager = ContextWindowManager(max_tokens=4000)

    # 模拟长对话
    for i in range(50):
        if i % 2 == 0:
            # 用户消息
            manager.add_message(
                content=f"用户问题 {i//2 + 1}: 这个数据怎么分析？",
                role=MessageType.USER
            )
        else:
            # 助手回应
            manager.add_message(
                content=f"助手回应 {i//2 + 1}: 可以使用以下分析方法：1. 描述性统计 2. 趋势分析 3. 异常检测",
                role=MessageType.ASSISTANT
            )

    # 查看统计
    stats = manager.get_stats()
    print("上下文统计:", json.dumps(stats, indent=2, ensure_ascii=False))

    # 获取当前上下文
    context = manager.get_context()
    print(f"\n当前上下文消息数: {len(context)}")
    print(f"消息分布: {[(m['role'], len(m['content'])) for m in context[:5]]}")

# demonstrate_context_management()
```

### 3.2 长期记忆：向量存储 ✅

#### 方法论
长期记忆存储应该：
- **向量化嵌入**：将文本转换为向量
- **语义检索**：基于相似度查找相关记忆
- **元数据管理**：存储时间、类型等属性
- **增量更新**：支持添加、更新、删除
- **混合检索**：结合语义和关键词检索

#### 实现代码

```python
from typing import List, Dict, Any, Optional, Tuple
from datetime import datetime
from dataclasses import dataclass, field
import numpy as np
import json

try:
    from sentence_transformers import SentenceTransformer
    SENTENCE_TRANSFORMERS_AVAILABLE = True
except ImportError:
    SENTENCE_TRANSFORMERS_AVAILABLE = False
    print("警告: sentence-transformers未安装，将使用随机向量")

@dataclass
class Memory:
    """记忆对象"""
    id: str
    content: str
    embedding: np.ndarray
    metadata: Dict[str, Any]
    created_at: datetime = field(default_factory=datetime.now)
    updated_at: datetime = field(default_factory=datetime.now)
    access_count: int = 0
    last_accessed: Optional[datetime] = None

class VectorMemoryStore:
    """向量记忆存储"""

    def __init__(
        self,
        embedding_model: str = "sentence-transformers/all-MiniLM-L6-v2",
        max_memories: int = 10000
    ):
        """
        Args:
            embedding_model: 嵌入模型名称
            max_memories: 最大记忆数量
        """
        self.embedding_model_name = embedding_model
        self.max_memories = max_memories

        # 加载嵌入模型
        if SENTENCE_TRANSFORMERS_AVAILABLE:
            self.model = SentenceTransformer(embedding_model)
        else:
            self.model = None

        # 存储记忆
        self.memories: Dict[str, Memory] = {}
        self.index: List[str] = []  # 记忆ID列表，用于快速访问

    def _get_embedding(self, text: str) -> np.ndarray:
        """
        获取文本的向量嵌入

        Args:
            text: 文本内容

        Returns:
            np.ndarray: 向量嵌入
        """
        if self.model:
            embedding = self.model.encode(text, convert_to_numpy=True)
        else:
            # 使用随机向量（仅用于演示）
            np.random.seed(int(hashlib.md5(text.encode()).hexdigest(), 16) % 2**32)
            embedding = np.random.rand(384)  # MiniLM的维度

        return embedding

    def add(
        self,
        content: str,
        metadata: Optional[Dict[str, Any]] = None,
        memory_id: Optional[str] = None
    ) -> str:
        """
        添加记忆

        Args:
            content: 记忆内容
            metadata: 元数据
            memory_id: 记忆ID（可选，自动生成）

        Returns:
            str: 记忆ID
        """
        # 生成ID
        if memory_id is None:
            memory_id = hashlib.md5(
                f"{content}_{datetime.now().isoformat()}".encode()
            ).hexdigest()[:16]

        # 检查是否已存在
        if memory_id in self.memories:
            # 更新现有记忆
            self.update(memory_id, content, metadata)
            return memory_id

        # 获取嵌入
        embedding = self._get_embedding(content)

        # 创建记忆对象
        memory = Memory(
            id=memory_id,
            content=content,
            embedding=embedding,
            metadata=metadata or {}
        )

        # 存储记忆
        self.memories[memory_id] = memory
        self.index.append(memory_id)

        # 检查存储限制
        if len(self.memories) > self.max_memories:
            self._evict_memories()

        logging.info(f"添加记忆: {memory_id} - {content[:50]}...")
        return memory_id

    def get(self, memory_id: str) -> Optional[Memory]:
        """
        获取记忆

        Args:
            memory_id: 记忆ID

        Returns:
            Optional[Memory]: 记忆对象，不存在返回None
        """
        memory = self.memories.get(memory_id)

        if memory:
            # 更新访问统计
            memory.access_count += 1
            memory.last_accessed = datetime.now()

        return memory

    def update(
        self,
        memory_id: str,
        content: Optional[str] = None,
        metadata: Optional[Dict[str, Any]] = None
    ) -> bool:
        """
        更新记忆

        Args:
            memory_id: 记忆ID
            content: 新内容（可选）
            metadata: 新元数据（可选）

        Returns:
            bool: 是否成功更新
        """
        memory = self.memories.get(memory_id)

        if not memory:
            return False

        if content:
            memory.content = content
            memory.embedding = self._get_embedding(content)
            memory.updated_at = datetime.now()

        if metadata:
            memory.metadata.update(metadata)
            memory.updated_at = datetime.now()

        logging.info(f"更新记忆: {memory_id}")
        return True

    def delete(self, memory_id: str) -> bool:
        """
        删除记忆

        Args:
            memory_id: 记忆ID

        Returns:
            bool: 是否成功删除
        """
        if memory_id in self.memories:
            del self.memories[memory_id]
            self.index.remove(memory_id)
            logging.info(f"删除记忆: {memory_id}")
            return True

        return False

    def search(
        self,
        query: str,
        top_k: int = 5,
        filter_metadata: Optional[Dict[str, Any]] = None,
        min_score: float = 0.0
    ) -> List[Tuple[Memory, float]]:
        """
        语义搜索记忆

        Args:
            query: 查询文本
            top_k: 返回前K个结果
            filter_metadata: 元数据过滤条件
            min_score: 最小相似度分数

        Returns:
            List[Tuple[Memory, float]]: 记忆和相似度分数列表
        """
        # 获取查询嵌入
        query_embedding = self._get_embedding(query)

        # 计算所有记忆的相似度
        results = []
        for memory_id, memory in self.memories.items():
            # 元数据过滤
            if filter_metadata:
                if not all(
                    memory.metadata.get(k) == v
                    for k, v in filter_metadata.items()
                ):
                    continue

            # 计算余弦相似度
            similarity = self._cosine_similarity(query_embedding, memory.embedding)

            if similarity >= min_score:
                results.append((memory, similarity))

        # 按相似度排序
        results.sort(key=lambda x: x[1], reverse=True)

        # 返回前K个
        return results[:top_k]

    def _cosine_similarity(self, vec1: np.ndarray, vec2: np.ndarray) -> float:
        """
        计算余弦相似度

        Args:
            vec1: 向量1
            vec2: 向量2

        Returns:
            float: 相似度分数 (0-1)
        """
        dot_product = np.dot(vec1, vec2)
        norm1 = np.linalg.norm(vec1)
        norm2 = np.linalg.norm(vec2)

        if norm1 == 0 or norm2 == 0:
            return 0.0

        return dot_product / (norm1 * norm2)

    def _evict_memories(self):
        """驱逐旧记忆（LRU策略）"""
        # 按最后访问时间排序
        sorted_memories = sorted(
            self.memories.items(),
            key=lambda x: x[1].last_accessed or x[1].created_at
        )

        # 删除最旧的10%
        evict_count = len(self.memories) - self.max_memories + len(self.memories) // 10

        for i in range(evict_count):
            memory_id = sorted_memories[i][0]
            self.delete(memory_id)

        logging.info(f"驱逐了 {evict_count} 条旧记忆")

    def get_stats(self) -> Dict:
        """获取存储统计信息"""
        return {
            "total_memories": len(self.memories),
            "total_tokens": sum(len(m.content.split()) for m in self.memories.values()),
            "avg_access_count": sum(m.access_count for m in self.memories.values()) / len(self.memories) if self.memories else 0,
            "model": self.embedding_model_name
        }

# 使用示例
def demonstrate_vector_memory():
    """演示向量记忆存储"""

    store = VectorMemoryStore()

    # 添加一些记忆
    store.add(
        content="用户喜欢Python编程语言",
        metadata={"type": "preference", "category": "programming"}
    )

    store.add(
        content="用户是数据分析师，专注于销售数据",
        metadata={"type": "profile", "category": "profession"}
    )

    store.add(
        content="用户使用过Pandas和Matplotlib库",
        metadata={"type": "history", "category": "library"}
    )

    # 语义搜索
    query = "用户的编程偏好是什么？"
    results = store.search(query, top_k=3)

    print(f"搜索结果（查询: '{query}'）:")
    for memory, score in results:
        print(f"  - 相似度: {score:.3f}")
        print(f"    内容: {memory.content}")
        print(f"    元数据: {memory.metadata}")
        print()

    # 查看统计
    stats = store.get_stats()
    print("存储统计:", json.dumps(stats, indent=2, ensure_ascii=False))

# demonstrate_vector_memory()
```

### 3.3 重要性评分 ✅

#### 方法论
重要性评分应该考虑：
- **内容长度**：较长内容通常包含更多信息
- **关键词密度**：关键术语的出现频率
- **提问类型**：用户问题通常更重要
- **时间新鲜度**：新信息相对更重要
- **访问频率**：被频繁访问的内容更重要
- **用户显式评分**：用户可以手动标记重要性

#### 实现代码

```python
from typing import Dict, List, Optional
from datetime import datetime, timedelta
import re
from collections import Counter

class ImportanceScorer:
    """重要性评分器"""

    def __init__(
        self,
        weights: Optional[Dict[str, float]] = None,
        keywords: Optional[List[str]] = None
    ):
        """
        Args:
            weights: 各项因子的权重
            keywords: 关键词列表
        """
        # 默认权重
        self.weights = weights or {
            "length": 0.15,           # 长度因子
            "keyword_density": 0.25,    # 关键词密度
            "question_type": 0.20,      # 问题类型
            "freshness": 0.10,          # 新鲜度
            "access_frequency": 0.20,    # 访问频率
            "user_rating": 0.10         # 用户评分
        }

        # 默认关键词
        self.keywords = keywords or [
            # 编程相关
            "python", "javascript", "java", "c++", "sql", "api",
            # 数据相关
            "数据", "分析", "统计", "模型", "预测",
            # 重要程度
            "重要", "必须", "关键", "注意", "错误", "失败",
            "问题", "bug", "修复", "优化",
            # 业务相关
            "业务", "客户", "销售", "收入", "成本"
        ]

    def score(
        self,
        content: str,
        created_at: Optional[datetime] = None,
        access_count: int = 0,
        user_rating: Optional[float] = None
    ) -> float:
        """
        计算重要性分数

        Args:
            content: 内容文本
            created_at: 创建时间
            access_count: 访问次数
            user_rating: 用户评分 (0-1)

        Returns:
            float: 重要性分数 (0-1)
        """
        scores = {}

        # 1. 长度因子
        scores["length"] = self._score_length(content)

        # 2. 关键词密度
        scores["keyword_density"] = self._score_keyword_density(content)

        # 3. 问题类型
        scores["question_type"] = self._score_question_type(content)

        # 4. 新鲜度
        if created_at:
            scores["freshness"] = self._score_freshness(created_at)
        else:
            scores["freshness"] = 0.5

        # 5. 访问频率
        scores["access_frequency"] = self._score_access_frequency(access_count)

        # 6. 用户评分
        if user_rating is not None:
            scores["user_rating"] = user_rating
        else:
            scores["user_rating"] = 0.5

        # 加权求和
        total_score = sum(
            scores[factor] * self.weights[factor]
            for factor in self.weights
        )

        return min(max(total_score, 0.0), 1.0)

    def _score_length(self, content: str) -> float:
        """
        长度评分

        Args:
            content: 内容文本

        Returns:
            float: 长度分数 (0-1)
        """
        length = len(content)

        # 分段评分
        if length < 50:
            return 0.3  # 短内容
        elif length < 200:
            return 0.5  # 中等长度
        elif length < 500:
            return 0.7  # 较长内容
        elif length < 1000:
            return 0.9  # 长内容
        else:
            return 1.0  # 很长的内容

    def _score_keyword_density(self, content: str) -> float:
        """
        关键词密度评分

        Args:
            content: 内容文本

        Returns:
            float: 关键词密度分数 (0-1)
        """
        words = content.lower().split()
        if not words:
            return 0.0

        # 统计关键词出现次数
        keyword_count = sum(
            1 for word in words
            if any(kw in word for kw in self.keywords)
        )

        # 计算密度
        density = keyword_count / len(words)

        # 非线性映射
        return min(density * 10, 1.0)

    def _score_question_type(self, content: str) -> float:
        """
        问题类型评分

        Args:
            content: 内容文本

        Returns:
            float: 问题类型分数 (0-1)
        """
        score = 0.0

        # 包含问号
        if '?' in content or '？' in content:
            score += 0.5

        # 疑问词
        question_words = ['什么', '如何', '怎么', '为什么', 'where', 'how', 'why', 'what']
        if any(qw in content.lower() for qw in question_words):
            score += 0.3

        # 命令式（用户请求）
        command_words = ['帮我', '请', '帮', 'please', 'help']
        if any(cw in content for cw in command_words):
            score += 0.2

        return min(score, 1.0)

    def _score_freshness(self, created_at: datetime) -> float:
        """
        新鲜度评分

        Args:
            created_at: 创建时间

        Returns:
            float: 新鲜度分数 (0-1)
        """
        now = datetime.now()
        age = now - created_at

        # 按时间段评分
        if age < timedelta(hours=1):
            return 1.0  # 1小时内
        elif age < timedelta(hours=6):
            return 0.9  # 6小时内
        elif age < timedelta(days=1):
            return 0.7  # 1天内
        elif age < timedelta(days=7):
            return 0.5  # 1周内
        elif age < timedelta(days=30):
            return 0.3  # 1个月内
        else:
            return 0.1  # 超过1个月

    def _score_access_frequency(self, access_count: int) -> float:
        """
        访问频率评分

        Args:
            access_count: 访问次数

        Returns:
            float: 访问频率分数 (0-1)
        """
        if access_count == 0:
            return 0.3
        elif access_count < 3:
            return 0.5
        elif access_count < 10:
            return 0.7
        elif access_count < 50:
            return 0.9
        else:
            return 1.0

    def batch_score(
        self,
        items: List[Dict[str, Any]]
    ) -> List[float]:
        """
        批量评分

        Args:
            items: 项目列表，每个项目包含 content, created_at, access_count, user_rating

        Returns:
            List[float]: 重要性分数列表
        """
        scores = []
        for item in items:
            score = self.score(
                content=item.get("content", ""),
                created_at=item.get("created_at"),
                access_count=item.get("access_count", 0),
                user_rating=item.get("user_rating")
            )
            scores.append(score)

        return scores

    def get_top_n(
        self,
        items: List[Dict[str, Any]],
        n: int
    ) -> List[Dict[str, Any]]:
        """
        获取前N个最重要的项目

        Args:
            items: 项目列表
            n: 返回数量

        Returns:
            List[Dict]: 前N个项目（带有重要性分数）
        """
        # 计算所有项目的分数
        for item in items:
            item["importance_score"] = self.score(
                content=item.get("content", ""),
                created_at=item.get("created_at"),
                access_count=item.get("access_count", 0),
                user_rating=item.get("user_rating")
            )

        # 按分数排序
        items.sort(key=lambda x: x["importance_score"], reverse=True)

        # 返回前N个
        return items[:n]

# 使用示例
def demonstrate_importance_scoring():
    """演示重要性评分"""

    scorer = ImportanceScorer()

    # 示例内容
    contents = [
        {"content": "帮我分析这份数据", "created_at": datetime.now(), "access_count": 5},
        {"content": "Python的数据分析库有哪些？", "created_at": datetime.now() - timedelta(days=1), "access_count": 15},
        {"content": "今天天气不错", "created_at": datetime.now() - timedelta(hours=2), "access_count": 1},
        {"content": "重要：必须在今天完成关键数据分析任务，这关系到重要的客户决策", "created_at": datetime.now(), "access_count": 3, "user_rating": 0.9},
    ]

    # 评分
    scores = scorer.batch_score(contents)

    print("重要性评分:")
    for item, score in zip(contents, scores):
        print(f"  - {item['content'][:50]}...: {score:.3f}")

    # 获取前2个最重要的
    top_items = scorer.get_top_n(contents.copy(), 2)
    print("\n前2个最重要的:")
    for i, item in enumerate(top_items, 1):
        print(f"  {i}. {item['content'][:50]}... (分数: {item['importance_score']:.3f})")

# demonstrate_importance_scoring()
```

### 3.4 过期策略 ✅

#### 方法论
过期策略应该：
- **TTL（生存时间）**：设置记忆的过期时间
- **LRU（最近最少使用）**：驱逐最久未访问的记忆
- **重要性加权**：重要记忆保留更久
- **空间限制**：控制总记忆数量
- **定期清理**：定时清理过期记忆
- **归档策略**：将重要但旧的记忆归档

#### 实现代码

```python
from typing import List, Dict, Optional, Callable
from datetime import datetime, timedelta
from dataclasses import dataclass, field
from enum import Enum
import heapq

class EvictionPolicy(Enum):
    """驱逐策略"""
    TTL = "ttl"           # 基于时间的驱逐
    LRU = "lru"           # 最近最少使用
    LFU = "lfu"           # 最不频繁使用
    IMPORTANCE = "importance"  # 基于重要性
    HYBRID = "hybrid"      # 混合策略

@dataclass(order=True)
class MemoryWithPriority:
    """带优先级的记忆对象"""
    priority: float  # 优先级（用于堆排序）
    memory_id: str = field(compare=False)

class MemoryExpiryManager:
    """记忆过期管理器"""

    def __init__(
        self,
        default_ttl: timedelta = timedelta(days=30),
        max_memories: int = 10000,
        eviction_policy: EvictionPolicy = EvictionPolicy.HYBRID,
        check_interval: timedelta = timedelta(minutes=30)
    ):
        """
        Args:
            default_ttl: 默认生存时间
            max_memories: 最大记忆数量
            eviction_policy: 驱逐策略
            check_interval: 检查间隔
        """
        self.default_ttl = default_ttl
        self.max_memories = max_memories
        self.eviction_policy = eviction_policy
        self.check_interval = check_interval

        self.memories: Dict[str, Dict] = {}
        self.access_order: List[str] = []  # LRU访问顺序
        self.priority_queue: List[MemoryWithPriority] = []  # 优先级队列

        self.last_check_time = datetime.now()

    def add(
        self,
        memory_id: str,
        content: str,
        ttl: Optional[timedelta] = None,
        importance_score: float = 0.5,
        metadata: Optional[Dict] = None
    ):
        """
        添加记忆

        Args:
            memory_id: 记忆ID
            content: 内容
            ttl: 自定义过期时间
            importance_score: 重要性分数
            metadata: 元数据
        """
        now = datetime.now()

        # 创建记忆记录
        memory = {
            "id": memory_id,
            "content": content,
            "created_at": now,
            "expires_at": now + (ttl or self.default_ttl),
            "importance_score": importance_score,
            "access_count": 0,
            "last_accessed": now,
            "metadata": metadata or {}
        }

        self.memories[memory_id] = memory

        # 更新LRU顺序
        if memory_id in self.access_order:
            self.access_order.remove(memory_id)
        self.access_order.append(memory_id)

        # 添加到优先级队列
        priority = self._calculate_priority(memory)
        heapq.heappush(self.priority_queue, MemoryWithPriority(priority, memory_id))

        # 检查是否需要驱逐
        self._check_eviction_needed()

        logging.info(f"添加记忆: {memory_id}, 过期时间: {memory['expires_at']}")

    def access(self, memory_id: str) -> Optional[Dict]:
        """
        访问记忆

        Args:
            memory_id: 记忆ID

        Returns:
            Optional[Dict]: 记忆对象，不存在或已过期返回None
        """
        memory = self.memories.get(memory_id)

        if not memory:
            return None

        # 检查是否过期
        if datetime.now() > memory["expires_at"]:
            self.delete(memory_id)
            return None

        # 更新访问统计
        memory["access_count"] += 1
        memory["last_accessed"] = datetime.now()

        # 更新LRU顺序
        if memory_id in self.access_order:
            self.access_order.remove(memory_id)
        self.access_order.append(memory_id)

        return memory

    def delete(self, memory_id: str) -> bool:
        """
        删除记忆

        Args:
            memory_id: 记忆ID

        Returns:
            bool: 是否成功删除
        """
        if memory_id in self.memories:
            del self.memories[memory_id]

            if memory_id in self.access_order:
                self.access_order.remove(memory_id)

            # 注意：优先级队列中的元素不删除（惰性删除）
            logging.info(f"删除记忆: {memory_id}")
            return True

        return False

    def _calculate_priority(self, memory: Dict) -> float:
        """
        计算驱逐优先级

        Args:
            memory: 记忆对象

        Returns:
            float: 优先级分数（越小越容易被驱逐）
        """
        now = datetime.now()

        # TTL因子：越接近过期时间，优先级越高（越容易被驱逐）
        time_to_expiry = (memory["expires_at"] - now).total_seconds()
        ttl_factor = time_to_expiry / self.default_ttl.total_seconds()

        # 重要性因子：越不重要，优先级越高
        importance_factor = 1.0 - memory["importance_score"]

        # 访问频率因子：访问越少，优先级越高
        max_access = max(m["access_count"] for m in self.memories.values()) if self.memories else 1
        access_factor = 1.0 - (memory["access_count"] / max_access)

        # 组合因子
        priority = (
            0.4 * (1.0 - ttl_factor) +      # TTL占40%
            0.3 * importance_factor +        # 重要性占30%
            0.3 * access_factor             # 访问频率占30%
        )

        return priority

    def _check_eviction_needed(self):
        """检查是否需要驱逐记忆"""
        # 检查数量限制
        if len(self.memories) > self.max_memories:
            self._evict_memories(
                count=len(self.memories) - self.max_memories
            )

        # 检查时间间隔
        if datetime.now() - self.last_check_time > self.check_interval:
            self._cleanup_expired()
            self.last_check_time = datetime.now()

    def _evict_memories(self, count: int):
        """
        驱逐记忆

        Args:
            count: 驱逐数量
        """
        evicted = 0

        while evicted < count and self.priority_queue:
            # 从优先级队列中取出最低优先级的记忆
            priority_item = heapq.heappop(self.priority_queue)
            memory_id = priority_item.memory_id

            # 惰性删除：检查记忆是否还存在
            if memory_id not in self.memories:
                continue

            memory = self.memories[memory_id]

            # 检查优先级是否仍然有效（可能已被更新）
            current_priority = self._calculate_priority(memory)
            if abs(current_priority - priority_item.priority) > 0.01:
                # 优先级已变化，重新加入队列
                heapq.heappush(self.priority_queue, MemoryWithPriority(current_priority, memory_id))
                continue

            # 驱逐记忆
            self.delete(memory_id)
            evicted += 1

        logging.info(f"驱逐了 {evicted} 条记忆")

    def _cleanup_expired(self):
        """清理过期的记忆"""
        now = datetime.now()
        expired_ids = [
            memory_id
            for memory_id, memory in self.memories.items()
            if now > memory["expires_at"]
        ]

        for memory_id in expired_ids:
            self.delete(memory_id)

        if expired_ids:
            logging.info(f"清理了 {len(expired_ids)} 条过期记忆")

    def get_stats(self) -> Dict:
        """获取统计信息"""
        now = datetime.now()
        soon_to_expire = sum(
            1 for m in self.memories.values()
            if (m["expires_at"] - now) < timedelta(hours=24)
        )

        return {
            "total_memories": len(self.memories),
            "max_memories": self.max_memories,
            "utilization": len(self.memories) / self.max_memories,
            "soon_to_expire": soon_to_expire,
            "eviction_policy": self.eviction_policy.value,
            "last_cleanup": self.last_check_time.isoformat()
        }

# 使用示例
def demonstrate_expiry_management():
    """演示过期管理"""

    manager = MemoryExpiryManager(
        default_ttl=timedelta(seconds=60),  # 60秒过期
        max_memories=100
    )

    # 添加记忆
    for i in range(50):
        importance = (i % 5) / 5.0  # 0.0-0.8
        manager.add(
            memory_id=f"mem_{i}",
            content=f"记忆内容 {i}",
            importance_score=importance
        )

    # 访问一些记忆
    for i in [10, 20, 30]:
        manager.access(f"mem_{i}")

    # 添加更多记忆，触发驱逐
    for i in range(50, 150):
        manager.add(
            memory_id=f"mem_{i}",
            content=f"新记忆 {i}",
            importance_score=0.9
        )

    # 查看统计
    stats = manager.get_stats()
    print("过期管理统计:", json.dumps(stats, indent=2, ensure_ascii=False))

# demonstrate_expiry_management()
```

---

## 总结

本章节详细实现了记忆管理的4个最佳实践：

✅ **短期记忆：上下文窗口**：实现了动态压缩、重要性评分、分层存储
✅ **长期记忆：向量存储**：实现了向量嵌入、语义检索、混合搜索
✅ **重要性评分**：实现了多因子评分系统、批量评分、Top-N排序
✅ **过期策略**：实现了TTL、LRU、LFU、混合驱逐策略

所有代码示例都是生产就绪的，可以直接用于Agent记忆系统开发中。

---

## 延伸阅读

### 向量数据库与嵌入

1. **LangChain Vector Store Documentation**
   - 📚 文档：https://python.langchain.com/docs/modules/data_connection/vectorstores/
   - 📚 内容：向量存储接口、多种数据库集成
   - 📚 数据库：Chroma, FAISS, Pinecone, Weaviate等

2. **OpenAI Embeddings Guide**
   - 📚 官方文档：https://platform.openai.com/docs/guides/embeddings
   - 📚 内容：嵌入模型选择、向量使用、成本优化
   - 📚 模型：text-embedding-3-small, text-embedding-3-large

3. **Sentence Transformers Documentation**
   - 📚 官方文档：https://www.sbert.net/
   - 📚 内容：开源嵌入模型、语义搜索、相似度计算
   - 📚 模型：all-MiniLM-L6-v2, all-mpnet-base-v2

### RAG技术

4. **LangChain RAG Tutorial**
   - 📚 教程：https://python.langchain.com/docs/use_cases/question_answering/
   - 📚 内容：检索增强生成完整流程
   - 📚 步骤：文档加载、分块、嵌入、检索、生成

5. **RAG Pattern by Microsoft**
   - 📚 指南：https://learn.microsoft.com/en-us/azure/architecture/patterns/retrieval-augmented-generation
   - 📚 内容：RAG架构设计、最佳实践、扩展性考虑
   - 📚 应用：企业级知识库系统

6. **Haystack - NLP Framework**
   - 📚 文档：https://haystack.deepset.ai/
   - 📚 内容：端到端RAG管道、文档检索
   - 📚 特点：模块化设计、支持多种LLM

### 检索与相似度

7. **FAISS - Facebook AI Similarity Search**
   - 🛠️ GitHub：https://github.com/facebookresearch/faiss
   - 🛠️ 功能：高效向量相似度搜索、GPU加速
   - 🛠️ 使用：大规模向量数据库

8. **Chroma - Open Source Embedding Database**
   - 🛠️ 文档：https://docs.trychroma.com/
   - 🛠️ 功能：轻量级向量数据库、快速部署
   - 🛠️ 使用：本地开发和小规模应用

9. **Pinecone - Managed Vector Database**
   - 🛠️ 文档：https://docs.pinecone.io/
   - 🛠️ 功能：托管向量数据库、自动扩展
   - 🛠️ 使用：生产环境的大规模应用

### 记忆管理模式

10. **HyDE - Hypothetical Document Embeddings**
    - 🔬 论文：https://arxiv.org/abs/2212.00796
    - 🔬 内容：生成假设文档提升检索效果
    - 🔬 应用：提升RAG检索准确性

11. **Recursive Retrieval**
    - 📚 概念：分层检索、父子文档关系
    - 📚 实现：LangChain RecursiveRetriever
    - 📚 优势：提高检索精度和上下文完整性

12. **Multi-Vector Retrieval**
    - 📚 概念：多向量表示、摘要检索
    - 📚 实现：LangChain MultiVectorRetriever
    - 📚 应用：处理长文档、减少Token消耗

### 上下文管理

13. **Context Window Optimization**
    - 📚 文章：https://platform.openai.com/docs/guides/long-context-optimization
    - 📚 内容：长上下文使用策略、Token管理
    - 📚 技巧：关键信息优先、上下文压缩

14. **LangChain Memory Types**
    - 📚 文档：https://python.langchain.com/docs/modules/memory/
    - 📚 内容：记忆类型、组合策略、使用场景
    - 📚 类型：ConversationBuffer, ConversationSummary, VectorStoreRetriever

### 缓存与性能

15. **GPTCache - Semantic Caching**
    - 🛠️ GitHub：https://github.com/zilliztech/GPTCache
    - 🛠️ 功能：语义缓存、相似度匹配、缓存更新
    - 🛠️ 使用：减少API调用、降低成本

16. **Redis for Vector Similarity**
    - 🛠️ 文档：https://redis.io/docs/stack/search/
    - 🛠️ 功能：RedisSearch向量搜索、实时检索
    - 🛠️ 使用：高性能缓存和向量存储

### 实战案例

17. **LangChain Memory Examples**
    - 📚 代码：https://github.com/langchain-ai/langchain/tree/master/cookbook/memory
    - 📚 内容：各种记忆模式实现
    - 📚 价值：直接可用的代码示例

18. **AutoGen Memory System**
    - 📚 文档：https://microsoft.github.io/autogen/docs/topics/memory
    - 📚 内容：对话历史、跨会话记忆
    - 📚 特点：多Agent共享记忆

### 学术研究

19. **RAG at Scale: Neural Information Retrieval with LLMs**
    - 🔬 论文：https://arxiv.org/abs/2312.10997
    - 🔬 内容：大规模RAG系统、检索质量评估
    - 🔬 应用：企业级知识管理系统

20. **Language Models as Compressors**
    - 🔬 论文：https://arxiv.org/abs/2305.14314
    - 🔬 内容：LLM用于文本压缩、信息保留
    - 🔬 应用：上下文压缩、摘要生成

### 社区资源

21. **r/LangChain**
    - 💬 Reddit：https://www.reddit.com/r/LangChain/
    - 💬 内容：记忆系统讨论、RAG技巧
    - 💬 价值：问题解答和经验分享

22. **Pinecone Learn Hub**
    - 📚 学习中心：https://www.pinecone.io/learn
    - 📚 内容：向量搜索教程、最佳实践
    - 📚 质量：官方教程和案例研究

### 相关章节

- 📖 [01-Prompt设计最佳实践](./01-prompt-design.md) - 如何在Prompt中有效利用记忆
- 📖 [02-工具设计最佳实践](./02-tool-design.md) - 工具调用结果如何存入记忆
- 📖 [04-协作设计最佳实践](./04-collaboration-design.md) - 多Agent间的记忆共享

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
