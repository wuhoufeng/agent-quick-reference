# 第15章 工程化开发与DevOps

## 本章导读

本章深入探讨Agent系统的工程化开发流程和DevOps实践。从Prompt版本管理、A/B测试到CI/CD管道、容器化部署,覆盖从开发到生产的完整生命周期。通过系统化的工程化实践,确保Agent系统的可维护性、可扩展性和生产稳定性。

## 学习目标

- 掌握Prompt版本管理和A/B测试方法论
- 学习本地调试技术,包括Mock工具和LLM Stubs
- 理解环境隔离和多环境配置管理
- 掌握单元测试、集成测试和E2E测试策略
- 构建完整的CI/CD管道(GitHub Actions, GitLab CI)
- 实现容器化部署(Docker, Kubernetes)
- 建立监控、日志和可观测性体系

---

## 15.1 Prompt版本管理

### 15.1.1 Prompt版本控制系统

```python
"""
Prompt版本管理系统
核心功能: 版本控制、差异对比、回滚、A/B测试集成
"""

import json
from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field, asdict
from datetime import datetime
import hashlib
import difflib
from enum import Enum


class PromptType(Enum):
    """Prompt类型枚举"""
    SYSTEM = "system"
    USER = "user"
    ASSISTANT = "assistant"
    FEW_SHOT = "few_shot"
    CHAIN_OF_THOUGHT = "chain_of_thought"


@dataclass
class PromptVersion:
    """Prompt版本"""
    version_id: str
    name: str
    type: PromptType
    content: str
    created_at: datetime
    created_by: str
    metadata: Dict[str, Any] = field(default_factory=dict)
    tags: List[str] = field(default_factory=list)
    parameters: Dict[str, Any] = field(default_factory=dict)

    def get_hash(self) -> str:
        """获取内容哈希"""
        content_str = f"{self.content}|{json.dumps(self.parameters, sort_keys=True)}"
        return hashlib.sha256(content_str.encode()).hexdigest()

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        data = asdict(self)
        data["type"] = self.type.value
        data["created_at"] = self.created_at.isoformat()
        return data

    @classmethod
    def from_dict(cls, data: Dict[str, Any]) -> "PromptVersion":
        """从字典创建"""
        data["type"] = PromptType(data["type"])
        data["created_at"] = datetime.fromisoformat(data["created_at"])
        return cls(**data)


class PromptVersionControl:
    """Prompt版本控制系统"""

    def __init__(self, storage_path: str = "prompt_versions"):
        self.storage_path = storage_path
        self.versions: Dict[str, PromptVersion] = {}
        self.active_versions: Dict[str, str] = {}  # name -> version_id
        self._load_versions()

    def create_version(
        self,
        name: str,
        prompt_type: PromptType,
        content: str,
        created_by: str,
        metadata: Optional[Dict[str, Any]] = None,
        tags: Optional[List[str]] = None,
        parameters: Optional[Dict[str, Any]] = None
    ) -> PromptVersion:
        """创建新版本"""
        version_id = self._generate_version_id(name)

        version = PromptVersion(
            version_id=version_id,
            name=name,
            type=prompt_type,
            content=content,
            created_at=datetime.now(),
            created_by=created_by,
            metadata=metadata or {},
            tags=tags or [],
            parameters=parameters or {}
        )

        self.versions[version_id] = version
        self._save_version(version)

        return version

    def get_active_version(self, name: str) -> Optional[PromptVersion]:
        """获取激活版本"""
        version_id = self.active_versions.get(name)
        if version_id:
            return self.versions.get(version_id)
        return None

    def set_active_version(self, name: str, version_id: str):
        """设置激活版本"""
        if version_id not in self.versions:
            raise ValueError(f"Version {version_id} not found")

        self.active_versions[name] = version_id
        self._save_active_versions()

    def get_version_history(self, name: str) -> List[PromptVersion]:
        """获取版本历史"""
        versions = [
            v for v in self.versions.values()
            if v.name == name
        ]
        versions.sort(key=lambda x: x.created_at)
        return versions

    def compare_versions(
        self,
        version_id1: str,
        version_id2: str
    ) -> Dict[str, Any]:
        """对比两个版本"""
        version1 = self.versions.get(version_id1)
        version2 = self.versions.get(version_id2)

        if not version1 or not version2:
            raise ValueError("Version not found")

        diff = difflib.unified_diff(
            version1.content.splitlines(keepends=True),
            version2.content.splitlines(keepends=True),
            fromfile=f"{version1.name}@{version1.version_id[:8]}",
            tofile=f"{version2.name}@{version2.version_id[:8]}"
        )

        return {
            "version1": version1.to_dict(),
            "version2": version2.to_dict(),
            "content_diff": "".join(diff),
            "parameter_changes": self._compare_parameters(
                version1.parameters,
                version2.parameters
            )
        }

    def rollback_version(self, name: str, version_id: str):
        """回滚到指定版本"""
        if version_id not in self.versions:
            raise ValueError(f"Version {version_id} not found")

        self.active_versions[name] = version_id
        self._save_active_versions()

    def list_versions(
        self,
        name: Optional[str] = None,
        tags: Optional[List[str]] = None,
        prompt_type: Optional[PromptType] = None
    ) -> List[PromptVersion]:
        """列出版本"""
        versions = list(self.versions.values())

        if name:
            versions = [v for v in versions if v.name == name]

        if tags:
            versions = [
                v for v in versions
                if all(tag in v.tags for tag in tags)
            ]

        if prompt_type:
            versions = [v for v in versions if v.type == prompt_type]

        versions.sort(key=lambda x: x.created_at, reverse=True)

        return versions

    def search_versions(self, query: str) -> List[PromptVersion]:
        """搜索版本"""
        query = query.lower()
        return [
            v for v in self.versions.values()
            if query in v.name.lower()
            or query in v.content.lower()
            or any(query in tag.lower() for tag in v.tags)
        ]

    def delete_version(self, version_id: str):
        """删除版本"""
        if version_id not in self.versions:
            raise ValueError(f"Version {version_id} not found")

        version = self.versions[version_id]

        # 从激活列表中移除
        if version.name in self.active_versions:
            if self.active_versions[version.name] == version_id:
                del self.active_versions[version.name]

        del self.versions[version_id]

    def export_version(self, version_id: str) -> str:
        """导出版本为JSON"""
        version = self.versions.get(version_id)
        if not version:
            raise ValueError(f"Version {version_id} not found")

        return json.dumps(version.to_dict(), indent=2, ensure_ascii=False)

    def import_version(self, version_data: str) -> PromptVersion:
        """导入版本从JSON"""
        data = json.loads(version_data)
        version = PromptVersion.from_dict(data)

        # 检查ID冲突
        if version.version_id in self.versions:
            # 生成新ID
            version.version_id = self._generate_version_id(version.name)

        self.versions[version.version_id] = version
        self._save_version(version)

        return version

    def _generate_version_id(self, name: str) -> str:
        """生成版本ID"""
        timestamp = datetime.now().timestamp()
        hash_input = f"{name}_{timestamp}"
        return hashlib.sha256(hash_input.encode()).hexdigest()

    def _save_version(self, version: PromptVersion):
        """保存版本到文件"""
        import os

        if not os.path.exists(self.storage_path):
            os.makedirs(self.storage_path)

        file_path = os.path.join(
            self.storage_path,
            f"{version.name}_{version.version_id}.json"
        )

        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(version.to_dict(), f, indent=2, ensure_ascii=False)

    def _load_versions(self):
        """从文件加载版本"""
        import os
        import glob

        if not os.path.exists(self.storage_path):
            return

        pattern = os.path.join(self.storage_path, "*.json")
        for file_path in glob.glob(pattern):
            try:
                with open(file_path, 'r', encoding='utf-8') as f:
                    data = json.load(f)
                    version = PromptVersion.from_dict(data)
                    self.versions[version.version_id] = version
            except Exception as e:
                print(f"Error loading {file_path}: {e}")

        # 加载激活版本
        active_file = os.path.join(self.storage_path, "active_versions.json")
        if os.path.exists(active_file):
            try:
                with open(active_file, 'r', encoding='utf-8') as f:
                    self.active_versions = json.load(f)
            except Exception as e:
                print(f"Error loading active versions: {e}")

    def _save_active_versions(self):
        """保存激活版本"""
        import os

        file_path = os.path.join(self.storage_path, "active_versions.json")
        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(self.active_versions, f, indent=2, ensure_ascii=False)

    @staticmethod
    def _compare_parameters(
        params1: Dict[str, Any],
        params2: Dict[str, Any]
    ) -> Dict[str, Any]:
        """对比参数"""
        changes = {
            "added": {},
            "removed": {},
            "modified": {}
        }

        all_keys = set(params1.keys()) | set(params2.keys())

        for key in all_keys:
            if key not in params1:
                changes["added"][key] = params2[key]
            elif key not in params2:
                changes["removed"][key] = params1[key]
            elif params1[key] != params2[key]:
                changes["modified"][key] = {
                    "old": params1[key],
                    "new": params2[key]
                }

        return changes


# Prompt模板管理器
class PromptTemplateManager:
    """Prompt模板管理器"""

    def __init__(self, version_control: PromptVersionControl):
        self.version_control = version_control

    def create_template(
        self,
        name: str,
        template: str,
        variables: List[str],
        created_by: str
    ) -> PromptVersion:
        """创建模板"""
        metadata = {
            "type": "template",
            "variables": variables
        }

        return self.version_control.create_version(
            name=name,
            prompt_type=PromptType.SYSTEM,
            content=template,
            created_by=created_by,
            metadata=metadata
        )

    def render_template(
        self,
        name: str,
        variables: Dict[str, Any]
    ) -> str:
        """渲染模板"""
        version = self.version_control.get_active_version(name)
        if not version:
            raise ValueError(f"No active version for {name}")

        template = version.content

        # 替换变量
        for key, value in variables.items():
            placeholder = f"{{{key}}}"
            if placeholder in template:
                template = template.replace(placeholder, str(value))

        return template

    def validate_template(self, template: str, variables: List[str]) -> bool:
        """验证模板"""
        import re

        # 提取所有占位符
        pattern = r"\{([^}]+)\}"
        placeholders = re.findall(pattern, template)

        # 检查是否所有变量都被使用
        for var in variables:
            if var not in placeholders:
                return False

        return True


# 使用示例
def prompt_version_control_example():
    """Prompt版本控制使用示例"""

    # 创建版本控制系统
    pvc = PromptVersionControl("prompt_versions")

    # 创建系统Prompt
    system_v1 = pvc.create_version(
        name="qa_system_prompt",
        prompt_type=PromptType.SYSTEM,
        content="You are a helpful Q&A assistant.",
        created_by="developer",
        tags=["v1", "baseline"],
        metadata={"model": "gpt-4"}
    )

    # 创建第二个版本
    system_v2 = pvc.create_version(
        name="qa_system_prompt",
        prompt_type=PromptType.SYSTEM,
        content="You are a knowledgeable Q&A assistant. Provide detailed answers.",
        created_by="developer",
        tags=["v2", "enhanced"],
        metadata={"model": "gpt-4"}
    )

    # 设置激活版本
    pvc.set_active_version("qa_system_prompt", system_v2.version_id)

    # 获取激活版本
    active = pvc.get_active_version("qa_system_prompt")
    print(f"Active version: {active.version_id}")

    # 对比版本
    diff = pvc.compare_versions(system_v1.version_id, system_v2.version_id)
    print(f"Diff: {diff['content_diff']}")

    # 创建模板
    template_manager = PromptTemplateManager(pvc)
    template = template_manager.create_template(
        name="user_query_template",
        template="Answer this question: {question} Context: {context}",
        variables=["question", "context"],
        created_by="developer"
    )

    # 渲染模板
    rendered = template_manager.render_template(
        "user_query_template",
        {
            "question": "What is AI?",
            "context": "Artificial Intelligence is a branch of computer science."
        }
    )
    print(f"Rendered: {rendered}")

    return pvc
```

### 15.1.2 A/B测试框架

```python
"""
Prompt A/B测试框架
核心功能: 流量分配、效果评估、统计分析、自动胜出
"""

import random
import numpy as np
from typing import Dict, List, Optional, Callable, Any
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from enum import Enum
import json
import statistics


class ExperimentStatus(Enum):
    """实验状态"""
    DRAFT = "draft"
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    STOPPED = "stopped"


@dataclass
class ExperimentVariant:
    """实验变体"""
    variant_id: str
    name: str
    version_id: str  # Prompt版本ID
    traffic_weight: float  # 流量权重(0-1)
    metrics: Dict[str, float] = field(default_factory=dict)
    sample_count: int = 0

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "variant_id": self.variant_id,
            "name": self.name,
            "version_id": self.version_id,
            "traffic_weight": self.traffic_weight,
            "metrics": self.metrics,
            "sample_count": self.sample_count
        }


@dataclass
class Experiment:
    """A/B实验"""
    experiment_id: str
    name: str
    description: str
    variants: List[ExperimentVariant]
    status: ExperimentStatus
    start_time: Optional[datetime] = None
    end_time: Optional[datetime] = None
    created_at: datetime = field(default_factory=datetime.now)
    created_by: str = ""
    success_criteria: Dict[str, Any] = field(default_factory=dict)
    min_sample_size: int = 100
    confidence_level: float = 0.95

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "experiment_id": self.experiment_id,
            "name": self.name,
            "description": self.description,
            "variants": [v.to_dict() for v in self.variants],
            "status": self.status.value,
            "start_time": self.start_time.isoformat() if self.start_time else None,
            "end_time": self.end_time.isoformat() if self.end_time else None,
            "created_at": self.created_at.isoformat(),
            "created_by": self.created_by,
            "success_criteria": self.success_criteria,
            "min_sample_size": self.min_sample_size,
            "confidence_level": self.confidence_level
        }


class ABTestFramework:
    """A/B测试框架"""

    def __init__(self):
        self.experiments: Dict[str, Experiment] = {}
        self.user_assignments: Dict[str, Dict[str, str]] = {}  # user_id -> experiment_id -> variant_id

    def create_experiment(
        self,
        name: str,
        description: str,
        variants: List[Dict[str, Any]],
        created_by: str,
        success_criteria: Optional[Dict[str, Any]] = None,
        min_sample_size: int = 100,
        confidence_level: float = 0.95
    ) -> Experiment:
        """创建实验"""
        experiment_id = self._generate_experiment_id(name)

        # 创建变体
        experiment_variants = []
        total_weight = sum(v.get("traffic_weight", 0) for v in variants)

        for i, variant_config in enumerate(variants):
            weight = variant_config.get("traffic_weight", 1.0 / len(variants))
            variant = ExperimentVariant(
                variant_id=f"{experiment_id}_variant_{i}",
                name=variant_config["name"],
                version_id=variant_config["version_id"],
                traffic_weight=weight / total_weight
            )
            experiment_variants.append(variant)

        experiment = Experiment(
            experiment_id=experiment_id,
            name=name,
            description=description,
            variants=experiment_variants,
            status=ExperimentStatus.DRAFT,
            created_by=created_by,
            success_criteria=success_criteria or {},
            min_sample_size=min_sample_size,
            confidence_level=confidence_level
        )

        self.experiments[experiment_id] = experiment
        return experiment

    def start_experiment(self, experiment_id: str):
        """启动实验"""
        experiment = self.experiments.get(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")

        if experiment.status != ExperimentStatus.DRAFT:
            raise ValueError(f"Experiment is not in DRAFT status")

        experiment.status = ExperimentStatus.RUNNING
        experiment.start_time = datetime.now()

    def assign_variant(
        self,
        experiment_id: str,
        user_id: Optional[str] = None
    ) -> Optional[ExperimentVariant]:
        """分配变体给用户"""
        experiment = self.experiments.get(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")

        if experiment.status != ExperimentStatus.RUNNING:
            return None

        # 检查是否已有分配
        if user_id and experiment_id in self.user_assignments.get(user_id, {}):
            variant_id = self.user_assignments[user_id][experiment_id]
            for variant in experiment.variants:
                if variant.variant_id == variant_id:
                    return variant

        # 随机分配变体
        rand = random.random()
        cumulative = 0.0
        for variant in experiment.variants:
            cumulative += variant.traffic_weight
            if rand < cumulative:
                # 记录分配
                if user_id:
                    if user_id not in self.user_assignments:
                        self.user_assignments[user_id] = {}
                    self.user_assignments[user_id][experiment_id] = variant.variant_id

                variant.sample_count += 1
                return variant

        return experiment.variants[-1]

    def record_metric(
        self,
        experiment_id: str,
        variant_id: str,
        metric_name: str,
        metric_value: float
    ):
        """记录指标"""
        experiment = self.experiments.get(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")

        variant = next(
            (v for v in experiment.variants if v.variant_id == variant_id),
            None
        )
        if not variant:
            raise ValueError(f"Variant {variant_id} not found")

        # 记录指标
        if metric_name not in variant.metrics:
            variant.metrics[metric_name] = []

        if isinstance(variant.metrics[metric_name], list):
            variant.metrics[metric_name].append(metric_value)
        else:
            # 转换为列表
            variant.metrics[metric_name] = [variant.metrics[metric_name], metric_value]

    def analyze_experiment(
        self,
        experiment_id: str
    ) -> Dict[str, Any]:
        """分析实验结果"""
        experiment = self.experiments.get(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")

        results = {
            "experiment_id": experiment_id,
            "experiment_name": experiment.name,
            "status": experiment.status.value,
            "variants": [],
            "statistical_significance": {},
            "winner": None
        }

        # 分析每个变体
        for variant in experiment.variants:
            variant_result = {
                "variant_id": variant.variant_id,
                "name": variant.name,
                "sample_count": variant.sample_count,
                "traffic_weight": variant.traffic_weight,
                "metrics": {}
            }

            for metric_name, metric_values in variant.metrics.items():
                if isinstance(metric_values, list) and len(metric_values) > 0:
                    variant_result["metrics"][metric_name] = {
                        "mean": statistics.mean(metric_values),
                        "median": statistics.median(metric_values),
                        "std": statistics.stdev(metric_values) if len(metric_values) > 1 else 0,
                        "min": min(metric_values),
                        "max": max(metric_values),
                        "count": len(metric_values)
                    }

            results["variants"].append(variant_result)

        # 统计显著性检验
        results["statistical_significance"] = self._calculate_significance(experiment)

        # 确定胜出变体
        results["winner"] = self._determine_winner(experiment, results["statistical_significance"])

        return results

    def stop_experiment(self, experiment_id: str, reason: str = ""):
        """停止实验"""
        experiment = self.experiments.get(experiment_id)
        if not experiment:
            raise ValueError(f"Experiment {experiment_id} not found")

        experiment.status = ExperimentStatus.STOPPED
        experiment.end_time = datetime.now()

    def _generate_experiment_id(self, name: str) -> str:
        """生成实验ID"""
        import hashlib
        timestamp = datetime.now().timestamp()
        hash_input = f"{name}_{timestamp}"
        return hashlib.sha256(hash_input.encode()).hexdigest()[:16]

    def _calculate_significance(
        self,
        experiment: Experiment
    ) -> Dict[str, Any]:
        """计算统计显著性"""
        results = {}

        # 找出主要指标
        primary_metric = experiment.success_criteria.get("primary_metric")
        if not primary_metric:
            return results

        # 获取所有变体的指标值
        variant_metrics = []
        for variant in experiment.variants:
            if primary_metric in variant.metrics and isinstance(variant.metrics[primary_metric], list):
                variant_metrics.append({
                    "variant_id": variant.variant_id,
                    "name": variant.name,
                    "values": variant.metrics[primary_metric]
                })

        if len(variant_metrics) < 2:
            return results

        # 对比变体两两之间的差异
        comparisons = []
        for i in range(len(variant_metrics)):
            for j in range(i + 1, len(variant_metrics)):
                v1 = variant_metrics[i]
                v2 = variant_metrics[j]

                # 执行t检验
                t_stat, p_value = self._t_test(v1["values"], v2["values"])

                comparison = {
                    "variants": [v1["variant_id"], v2["variant_id"]],
                    "variant_names": [v1["name"], v2["name"]],
                    "t_statistic": t_stat,
                    "p_value": p_value,
                    "significant": p_value < (1.0 - experiment.confidence_level),
                    "improvement": (statistics.mean(v2["values"]) - statistics.mean(v1["values"])) / statistics.mean(v1["values"]) if statistics.mean(v1["values"]) != 0 else 0
                }

                comparisons.append(comparison)

        results["comparisons"] = comparisons

        return results

    @staticmethod
    def _t_test(sample1: List[float], sample2: List[float]) -> tuple:
        """执行t检验"""
        from scipy import stats

        t_stat, p_value = stats.ttest_ind(sample1, sample2)
        return t_stat, p_value

    def _determine_winner(
        self,
        experiment: Experiment,
        significance_results: Dict[str, Any]
    ) -> Optional[Dict[str, Any]]:
        """确定胜出变体"""
        if "comparisons" not in significance_results:
            return None

        primary_metric = experiment.success_criteria.get("primary_metric")
        if not primary_metric:
            return None

        # 找出有显著提升的变体
        significant_improvements = [
            comp for comp in significance_results["comparisons"]
            if comp["significant"] and comp["improvement"] > 0
        ]

        if not significant_improvements:
            return None

        # 选择提升最大的变体
        best_comparison = max(significant_improvements, key=lambda x: x["improvement"])

        return {
            "variant_id": best_comparison["variants"][1],
            "variant_name": best_comparison["variant_names"][1],
            "improvement": best_comparison["improvement"],
            "confidence": 1.0 - best_comparison["p_value"]
        }


# A/B测试使用示例
def ab_test_example():
    """A/B测试使用示例"""

    # 创建A/B测试框架
    ab_framework = ABTestFramework()

    # 创建实验
    experiment = ab_framework.create_experiment(
        name="qa_prompt_optimization",
        description="Test different prompts for QA system",
        variants=[
            {
                "name": "Baseline",
                "version_id": "v1",
                "traffic_weight": 0.5
            },
            {
                "name": "Enhanced",
                "version_id": "v2",
                "traffic_weight": 0.5
            }
        ],
        created_by="data_scientist",
        success_criteria={
            "primary_metric": "user_satisfaction",
            "secondary_metrics": ["response_quality", "response_time"]
        },
        min_sample_size=100,
        confidence_level=0.95
    )

    # 启动实验
    ab_framework.start_experiment(experiment.experiment_id)

    # 模拟用户交互
    for i in range(200):
        user_id = f"user_{i % 50}"  # 50个不同用户

        # 分配变体
        variant = ab_framework.assign_variant(experiment.experiment_id, user_id)

        if variant:
            # 模拟指标
            satisfaction = random.uniform(0.3, 0.9)
            quality = random.uniform(0.5, 0.95)
            response_time = random.uniform(0.5, 2.0)

            # 记录指标
            ab_framework.record_metric(
                experiment.experiment_id,
                variant.variant_id,
                "user_satisfaction",
                satisfaction
            )
            ab_framework.record_metric(
                experiment.experiment_id,
                variant.variant_id,
                "response_quality",
                quality
            )
            ab_framework.record_metric(
                experiment.experiment_id,
                variant.variant_id,
                "response_time",
                response_time
            )

    # 分析结果
    results = ab_framework.analyze_experiment(experiment.experiment_id)
    print(f"Experiment Results: {json.dumps(results, indent=2)}")

    return ab_framework
```

---

## 15.2 本地调试技术

### 15.2.1 Mock工具与LLM Stubs

```python
"""
本地调试工具集
包括: Mock工具、LLM Stubs、响应录制、断言验证
"""

import json
from typing import Dict, List, Optional, Any, Callable
from dataclasses import dataclass, field, asdict
from datetime import datetime
import hashlib
import os
from enum import Enum


class MockType(Enum):
    """Mock类型"""
    FIXED_RESPONSE = "fixed_response"
    RULE_BASED = "rule_based"
    DYNAMIC = "dynamic"
    RECORDED = "recorded"


@dataclass
class MockRule:
    """Mock规则"""
    rule_id: str
    input_pattern: str  # 支持正则表达式
    output_template: str  # 响应模板
    variables: Dict[str, Any] = field(default_factory=dict)

    def matches(self, input_text: str) -> bool:
        """检查是否匹配"""
        import re
        pattern = self.input_pattern.replace("*", ".*")
        return bool(re.match(pattern, input_text))

    def generate_response(self, input_text: str) -> str:
        """生成响应"""
        response = self.output_template

        # 替换变量
        for key, value in self.variables.items():
            response = response.replace(f"{{{key}}}", str(value))

        return response


@dataclass
class RecordedInteraction:
    """录制的交互"""
    interaction_id: str
    input_text: str
    output_text: str
    timestamp: datetime
    metadata: Dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> Dict[str, Any]:
        """转换为字典"""
        return {
            "interaction_id": self.interaction_id,
            "input_text": self.input_text,
            "output_text": self.output_text,
            "timestamp": self.timestamp.isoformat(),
            "metadata": self.metadata
        }


class MockTool:
    """Mock工具"""

    def __init__(
        self,
        tool_name: str,
        mock_type: MockType = MockType.FIXED_RESPONSE
    ):
        self.tool_name = tool_name
        self.mock_type = mock_type
        self.rules: List[MockRule] = []
        self.recorded_interactions: List[RecordedInteraction] = []
        self.fixed_response: Optional[str] = None
        self.dynamic_generator: Optional[Callable] = None

    def add_rule(self, input_pattern: str, output_template: str, variables: Optional[Dict[str, Any]] = None):
        """添加规则"""
        rule_id = self._generate_rule_id(input_pattern)
        rule = MockRule(
            rule_id=rule_id,
            input_pattern=input_pattern,
            output_template=output_template,
            variables=variables or {}
        )
        self.rules.append(rule)

    def set_fixed_response(self, response: str):
        """设置固定响应"""
        self.fixed_response = response

    def set_dynamic_generator(self, generator: Callable[[str], str]):
        """设置动态生成器"""
        self.dynamic_generator = generator

    def mock_call(self, input_text: str) -> str:
        """模拟工具调用"""
        if self.mock_type == MockType.FIXED_RESPONSE:
            return self.fixed_response or "Mock response"

        elif self.mock_type == MockType.RULE_BASED:
            for rule in self.rules:
                if rule.matches(input_text):
                    return rule.generate_response(input_text)
            return "No matching rule found"

        elif self.mock_type == MockType.DYNAMIC:
            if self.dynamic_generator:
                return self.dynamic_generator(input_text)
            return "No dynamic generator set"

        elif self.mock_type == MockType.RECORDED:
            return self._find_recorded_response(input_text)

        return "Mock response"

    def record_interaction(self, input_text: str, output_text: str, metadata: Optional[Dict[str, Any]] = None):
        """录制交互"""
        interaction = RecordedInteraction(
            interaction_id=self._generate_interaction_id(),
            input_text=input_text,
            output_text=output_text,
            timestamp=datetime.now(),
            metadata=metadata or {}
        )
        self.recorded_interactions.append(interaction)

    def _find_recorded_response(self, input_text: str) -> Optional[str]:
        """查找录制的响应"""
        for interaction in self.recorded_interactions:
            if interaction.input_text == input_text:
                return interaction.output_text
        return None

    def _generate_rule_id(self, input_pattern: str) -> str:
        """生成规则ID"""
        hash_input = f"{self.tool_name}_{input_pattern}"
        return hashlib.sha256(hash_input.encode()).hexdigest()[:12]

    def _generate_interaction_id(self) -> str:
        """生成交互ID"""
        timestamp = datetime.now().timestamp()
        hash_input = f"{self.tool_name}_{timestamp}"
        return hashlib.sha256(hash_input.encode()).hexdigest()[:12]


class LLMStub:
    """LLM存根"""

    def __init__(self, model_name: str = "mock-gpt-4"):
        self.model_name = model_name
        self.mock_tools: Dict[str, MockTool] = {}
        self.conversation_history: List[Dict[str, str]] = []
        self.system_prompt: Optional[str] = None
        self.delay: float = 0.0  # 模拟延迟

    def add_mock_tool(self, mock_tool: MockTool):
        """添加Mock工具"""
        self.mock_tools[mock_tool.tool_name] = mock_tool

    def set_system_prompt(self, prompt: str):
        """设置系统Prompt"""
        self.system_prompt = prompt

    def set_delay(self, delay: float):
        """设置模拟延迟"""
        self.delay = delay

    def chat(
        self,
        messages: List[Dict[str, str]],
        temperature: float = 0.7,
        max_tokens: int = 1000,
        **kwargs
    ) -> Dict[str, Any]:
        """聊天接口"""
        # 模拟延迟
        if self.delay > 0:
            import time
            time.sleep(self.delay)

        # 构建对话历史
        for msg in messages:
            self.conversation_history.append(msg)

        # 获取最后一条用户消息
        last_message = messages[-1] if messages else {"role": "user", "content": ""}
        user_input = last_message.get("content", "")

        # 查找匹配的工具调用
        for tool_name, mock_tool in self.mock_tools.items():
            response = mock_tool.mock_call(user_input)
            if "No matching" not in response and "No dynamic" not in response:
                return {
                    "id": f"chatcmpl-{datetime.now().timestamp()}",
                    "object": "chat.completion",
                    "created": int(datetime.now().timestamp()),
                    "model": self.model_name,
                    "choices": [
                        {
                            "index": 0,
                            "message": {
                                "role": "assistant",
                                "content": response
                            },
                            "finish_reason": "stop"
                        }
                    ],
                    "usage": {
                        "prompt_tokens": len(str(messages)),
                        "completion_tokens": len(response),
                        "total_tokens": len(str(messages)) + len(response)
                    }
                }

        # 默认响应
        default_response = self._generate_default_response(user_input)

        return {
            "id": f"chatcmpl-{datetime.now().timestamp()}",
            "object": "chat.completion",
            "created": int(datetime.now().timestamp()),
            "model": self.model_name,
            "choices": [
                {
                    "index": 0,
                    "message": {
                        "role": "assistant",
                        "content": default_response
                    },
                    "finish_reason": "stop"
                }
            ],
            "usage": {
                "prompt_tokens": len(str(messages)),
                "completion_tokens": len(default_response),
                "total_tokens": len(str(messages)) + len(default_response)
            }
        }

    def _generate_default_response(self, user_input: str) -> str:
        """生成默认响应"""
        if self.system_prompt:
            return f"Based on system prompt: {self.system_prompt}\n\nResponse to: {user_input}"
        return f"Mock response to: {user_input}"

    def clear_history(self):
        """清除历史"""
        self.conversation_history = []

    def get_history(self) -> List[Dict[str, str]]:
        """获取历史"""
        return self.conversation_history.copy()


class ResponseRecorder:
    """响应录制器"""

    def __init__(self, storage_path: str = "recorded_responses"):
        self.storage_path = storage_path
        self.recordings: Dict[str, List[RecordedInteraction]] = {}

    def record(self, interaction_id: str, input_text: str, output_text: str, metadata: Optional[Dict[str, Any]] = None):
        """录制交互"""
        interaction = RecordedInteraction(
            interaction_id=interaction_id,
            input_text=input_text,
            output_text=output_text,
            timestamp=datetime.now(),
            metadata=metadata or {}
        )

        if interaction_id not in self.recordings:
            self.recordings[interaction_id] = []

        self.recordings[interaction_id].append(interaction)
        self._save_recording(interaction_id)

    def get_recording(self, interaction_id: str) -> Optional[List[RecordedInteraction]]:
        """获取录制"""
        return self.recordings.get(interaction_id)

    def load_recordings(self):
        """加载所有录制"""
        import glob
        import os

        if not os.path.exists(self.storage_path):
            return

        pattern = os.path.join(self.storage_path, "*.json")
        for file_path in glob.glob(pattern):
            try:
                with open(file_path, 'r', encoding='utf-8') as f:
                    data = json.load(f)
                    interaction_id = os.path.splitext(os.path.basename(file_path))[0]
                    interactions = [
                        RecordedInteraction(
                            interaction_id=item["interaction_id"],
                            input_text=item["input_text"],
                            output_text=item["output_text"],
                            timestamp=datetime.fromisoformat(item["timestamp"]),
                            metadata=item.get("metadata", {})
                        )
                        for item in data
                    ]
                    self.recordings[interaction_id] = interactions
            except Exception as e:
                print(f"Error loading {file_path}: {e}")

    def _save_recording(self, interaction_id: str):
        """保存录制"""
        import os

        if not os.path.exists(self.storage_path):
            os.makedirs(self.storage_path)

        file_path = os.path.join(self.storage_path, f"{interaction_id}.json")
        interactions_data = [i.to_dict() for i in self.recordings[interaction_id]]

        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(interactions_data, f, indent=2, ensure_ascii=False)


class AssertionHelper:
    """断言辅助器"""

    @staticmethod
    def assert_contains(response: str, expected_substring: str, error_msg: Optional[str] = None):
        """断言包含"""
        if expected_substring not in response:
            raise AssertionError(
                error_msg or f"Expected response to contain '{expected_substring}', but got: {response}"
            )

    @staticmethod
    def assert_not_contains(response: str, unexpected_substring: str, error_msg: Optional[str] = None):
        """断言不包含"""
        if unexpected_substring in response:
            raise AssertionError(
                error_msg or f"Expected response NOT to contain '{unexpected_substring}', but got: {response}"
            )

    @staticmethod
    def assert_matches_pattern(response: str, pattern: str, error_msg: Optional[str] = None):
        """断言匹配模式"""
        import re
        if not re.match(pattern, response):
            raise AssertionError(
                error_msg or f"Expected response to match pattern '{pattern}', but got: {response}"
            )

    @staticmethod
    def assert_json_structure(response: str, expected_keys: List[str], error_msg: Optional[str] = None):
        """断言JSON结构"""
        try:
            data = json.loads(response)
            missing_keys = [key for key in expected_keys if key not in data]
            if missing_keys:
                raise AssertionError(
                    error_msg or f"Expected JSON to contain keys {expected_keys}, but missing: {missing_keys}"
                )
        except json.JSONDecodeError as e:
            raise AssertionError(
                error_msg or f"Expected valid JSON, but got parse error: {e}"
            )

    @staticmethod
    def assert_length(response: str, min_length: int, max_length: Optional[int] = None, error_msg: Optional[str] = None):
        """断言长度"""
        length = len(response)
        if length < min_length:
            raise AssertionError(
                error_msg or f"Expected response length >= {min_length}, but got: {length}"
            )
        if max_length is not None and length > max_length:
            raise AssertionError(
                error_msg or f"Expected response length <= {max_length}, but got: {length}"
            )

    @staticmethod
    def assert_sentiment(response: str, expected_sentiment: str, error_msg: Optional[str] = None):
        """断言情感"""
        # 简化实现:基于关键词
        positive_keywords = ["good", "great", "excellent", "positive", "happy"]
        negative_keywords = ["bad", "poor", "negative", "sad", "terrible"]

        response_lower = response.lower()

        if expected_sentiment == "positive":
            if not any(keyword in response_lower for keyword in positive_keywords):
                raise AssertionError(
                    error_msg or f"Expected positive sentiment, but got: {response}"
                )
        elif expected_sentiment == "negative":
            if not any(keyword in response_lower for keyword in negative_keywords):
                raise AssertionError(
                    error_msg or f"Expected negative sentiment, but got: {response}"
                )


# 使用示例
def local_debugging_example():
    """本地调试示例"""

    # 创建Mock工具
    calculator_tool = MockTool("calculator", MockType.RULE_BASED)
    calculator_tool.add_rule("calculate (.*)", "Result: {result}", {"result": "42"})

    weather_tool = MockTool("weather", MockType.DYNAMIC)
    weather_tool.set_dynamic_generator(lambda x: f"Weather for {x.split()[-1]}: Sunny, 25°C")

    # 创建LLM Stub
    llm_stub = LLMStub()
    llm_stub.add_mock_tool(calculator_tool)
    llm_stub.add_mock_tool(weather_tool)
    llm_stub.set_system_prompt("You are a helpful assistant.")
    llm_stub.set_delay(0.5)  # 模拟500ms延迟

    # 创建响应录制器
    recorder = ResponseRecorder()

    # 模拟对话
    messages = [
        {"role": "user", "content": "What's 2 + 2?"}
    ]

    response = llm_stub.chat(messages)
    print(f"Response: {response}")

    # 录制响应
    recorder.record(
        interaction_id="test_001",
        input_text=messages[0]["content"],
        output_text=response["choices"][0]["message"]["content"]
    )

    # 断言验证
    assert_helper = AssertionHelper()
    assert_helper.assert_contains(
        response["choices"][0]["message"]["content"],
        "42"
    )

    return llm_stub, recorder
```

### 15.2.2 断点调试与日志追踪

```python
"""
断点调试与日志追踪系统
核心功能: 断点设置、调用栈追踪、性能分析、日志记录
"""

import sys
import traceback
import time
import json
from typing import Dict, List, Optional, Any, Callable
from dataclasses import dataclass, field
from datetime import datetime
from contextlib import contextmanager
import inspect
import logging


@dataclass
class DebugBreakpoint:
    """调试断点"""
    breakpoint_id: str
    location: str  # 文件:行号或函数名
    condition: Optional[str] = None
    enabled: bool = True
    hit_count: int = 0
    max_hits: Optional[int] = None


@dataclass
class FunctionCall:
    """函数调用"""
    call_id: str
    function_name: str
    arguments: Dict[str, Any]
    return_value: Any
    start_time: datetime
    end_time: Optional[datetime] = None
    duration: Optional[float] = None
    error: Optional[str] = None
    metadata: Dict[str, Any] = field(default_factory=dict)


@dataclass
class LogEntry:
    """日志条目"""
    log_id: str
    timestamp: datetime
    level: str
    message: str
    category: str
    context: Dict[str, Any] = field(default_factory=dict)
    stack_trace: Optional[str] = None


class Debugger:
    """调试器"""

    def __init__(self):
        self.breakpoints: Dict[str, DebugBreakpoint] = {}
        self.function_calls: List[FunctionCall] = []
        self.current_breakpoint: Optional[DebugBreakpoint] = None
        self.breakpoints_enabled = True
        self.step_mode = False
        self.step_into = False

    def add_breakpoint(
        self,
        location: str,
        condition: Optional[str] = None,
        max_hits: Optional[int] = None
    ) -> DebugBreakpoint:
        """添加断点"""
        breakpoint_id = self._generate_breakpoint_id(location)

        breakpoint = DebugBreakpoint(
            breakpoint_id=breakpoint_id,
            location=location,
            condition=condition,
            max_hits=max_hits
        )

        self.breakpoints[breakpoint_id] = breakpoint
        return breakpoint

    def remove_breakpoint(self, breakpoint_id: str):
        """移除断点"""
        if breakpoint_id in self.breakpoints:
            del self.breakpoints[breakpoint_id]

    def enable_breakpoint(self, breakpoint_id: str):
        """启用断点"""
        if breakpoint_id in self.breakpoints:
            self.breakpoints[breakpoint_id].enabled = True

    def disable_breakpoint(self, breakpoint_id: str):
        """禁用断点"""
        if breakpoint_id in self.breakpoints:
            self.breakpoints[breakpoint_id].enabled = False

    def check_breakpoints(self, frame) -> Optional[DebugBreakpoint]:
        """检查断点"""
        if not self.breakpoints_enabled:
            return None

        # 获取当前位置
        filename = frame.f_code.co_filename
        lineno = frame.f_lineno
        function_name = frame.f_code.co_name

        location = f"{filename}:{lineno}"

        # 查找匹配的断点
        for breakpoint in self.breakpoints.values():
            if not breakpoint.enabled:
                continue

            if self._location_matches(breakpoint.location, location, function_name):
                # 检查条件
                if breakpoint.condition:
                    try:
                        locals_dict = frame.f_locals
                        if not eval(breakpoint.condition, {}, locals_dict):
                            continue
                    except Exception:
                        continue

                # 检查最大命中次数
                breakpoint.hit_count += 1
                if breakpoint.max_hits and breakpoint.hit_count > breakpoint.max_hits:
                    breakpoint.enabled = False
                    continue

                return breakpoint

        return None

    def step(self, step_into: bool = False):
        """单步执行"""
        self.step_mode = True
        self.step_into = step_into

    def continue_execution(self):
        """继续执行"""
        self.current_breakpoint = None
        self.step_mode = False

    def get_call_stack(self) -> List[Dict[str, Any]]:
        """获取调用栈"""
        stack = []
        frame = sys._getframe()

        while frame:
            stack.append({
                "filename": frame.f_code.co_filename,
                "lineno": frame.f_lineno,
                "function": frame.f_code.co_name,
                "locals": {k: v for k, v in frame.f_locals.items() if not k.startswith("_")}
            })
            frame = frame.f_back

        return stack[::-1]

    def _generate_breakpoint_id(self, location: str) -> str:
        """生成断点ID"""
        import hashlib
        return hashlib.sha256(location.encode()).hexdigest()[:12]

    @staticmethod
    def _location_matches(breakpoint_location: str, current_location: str, function_name: str) -> bool:
        """检查位置匹配"""
        # 简化实现
        return breakpoint_location in current_location or breakpoint_location == function_name


class PerformanceProfiler:
    """性能分析器"""

    def __init__(self):
        self.function_calls: List[FunctionCall] = []
        self.active_calls: Dict[str, FunctionCall] = {}

    def start_function_call(
        self,
        function_name: str,
        arguments: Dict[str, Any],
        metadata: Optional[Dict[str, Any]] = None
    ) -> str:
        """开始函数调用"""
        call_id = self._generate_call_id()

        call = FunctionCall(
            call_id=call_id,
            function_name=function_name,
            arguments=arguments,
            return_value=None,
            start_time=datetime.now(),
            metadata=metadata or {}
        )

        self.active_calls[call_id] = call
        return call_id

    def end_function_call(
        self,
        call_id: str,
        return_value: Any,
        error: Optional[str] = None
    ):
        """结束函数调用"""
        if call_id not in self.active_calls:
            return

        call = self.active_calls[call_id]
        call.end_time = datetime.now()
        call.duration = (call.end_time - call.start_time).total_seconds()
        call.return_value = return_value
        call.error = error

        self.function_calls.append(call)
        del self.active_calls[call_id]

    def get_function_stats(self, function_name: Optional[str] = None) -> Dict[str, Any]:
        """获取函数统计"""
        calls = self.function_calls

        if function_name:
            calls = [c for c in calls if c.function_name == function_name]

        if not calls:
            return {}

        durations = [c.duration for c in calls if c.duration is not None]
        errors = [c for c in calls if c.error is not None]

        return {
            "total_calls": len(calls),
            "total_time": sum(durations),
            "avg_time": sum(durations) / len(durations) if durations else 0,
            "min_time": min(durations) if durations else 0,
            "max_time": max(durations) if durations else 0,
            "error_count": len(errors),
            "error_rate": len(errors) / len(calls) if calls else 0
        }

    def get_slow_calls(self, threshold: float = 1.0) -> List[FunctionCall]:
        """获取慢调用"""
        return [
            c for c in self.function_calls
            if c.duration and c.duration > threshold
        ]

    def get_error_calls(self) -> List[FunctionCall]:
        """获取错误调用"""
        return [c for c in self.function_calls if c.error]

    @staticmethod
    def _generate_call_id() -> str:
        """生成调用ID"""
        import hashlib
        timestamp = datetime.now().timestamp()
        return hashlib.sha256(str(timestamp).encode()).hexdigest()[:12]


class Logger:
    """日志记录器"""

    def __init__(self, log_file: Optional[str] = None):
        self.log_file = log_file
        self.logs: List[LogEntry] = []
        self.categories: Dict[str, List[LogEntry]] = {}

        if log_file:
            logging.basicConfig(
                filename=log_file,
                level=logging.INFO,
                format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
            )

    def log(
        self,
        level: str,
        message: str,
        category: str = "default",
        context: Optional[Dict[str, Any]] = None,
        include_stack: bool = False
    ):
        """记录日志"""
        log_id = self._generate_log_id()
        stack_trace = traceback.format_stack() if include_stack else None

        entry = LogEntry(
            log_id=log_id,
            timestamp=datetime.now(),
            level=level,
            message=message,
            category=category,
            context=context or {},
            stack_trace=stack_trace
        )

        self.logs.append(entry)

        if category not in self.categories:
            self.categories[category] = []

        self.categories[category].append(entry)

        # 写入文件
        if self.log_file:
            logger = logging.getLogger(category)
            log_func = getattr(logger, level.lower(), logger.info)
            log_func(message)

    def info(self, message: str, category: str = "default", context: Optional[Dict[str, Any]] = None):
        """记录INFO级别日志"""
        self.log("INFO", message, category, context)

    def warning(self, message: str, category: str = "default", context: Optional[Dict[str, Any]] = None):
        """记录WARNING级别日志"""
        self.log("WARNING", message, category, context)

    def error(self, message: str, category: str = "default", context: Optional[Dict[str, Any]] = None, include_stack: bool = True):
        """记录ERROR级别日志"""
        self.log("ERROR", message, category, context, include_stack)

    def debug(self, message: str, category: str = "default", context: Optional[Dict[str, Any]] = None):
        """记录DEBUG级别日志"""
        self.log("DEBUG", message, category, context)

    def get_logs(
        self,
        category: Optional[str] = None,
        level: Optional[str] = None,
        start_time: Optional[datetime] = None,
        end_time: Optional[datetime] = None
    ) -> List[LogEntry]:
        """获取日志"""
        logs = self.logs

        if category:
            logs = [l for l in logs if l.category == category]

        if level:
            logs = [l for l in logs if l.level == level]

        if start_time:
            logs = [l for l in logs if l.timestamp >= start_time]

        if end_time:
            logs = [l for l in logs if l.timestamp <= end_time]

        return logs

    def export_logs(self, file_path: str):
        """导出日志"""
        data = [log.to_dict() for log in self.logs]
        with open(file_path, 'w', encoding='utf-8') as f:
            json.dump(data, f, indent=2, ensure_ascii=False)

    @staticmethod
    def _generate_log_id() -> str:
        """生成日志ID"""
        import hashlib
        timestamp = datetime.now().timestamp()
        return hashlib.sha256(str(timestamp).encode()).hexdigest()[:12]


# 装饰器
def debug_function(debugger: Debugger, profiler: PerformanceProfiler, logger: Logger):
    """函数调试装饰器"""
    def decorator(func: Callable):
        def wrapper(*args, **kwargs):
            # 检查断点
            frame = inspect.currentframe()
            breakpoint = debugger.check_breakpoints(frame)

            if breakpoint:
                debugger.current_breakpoint = breakpoint
                # 可以在这里暂停执行

            # 开始性能分析
            call_id = profiler.start_function_call(
                function_name=func.__name__,
                arguments={"args": str(args), "kwargs": str(kwargs)}
            )

            # 记录调用
            logger.debug(
                f"Calling function: {func.__name__}",
                category="function_call",
                context={"args": args, "kwargs": kwargs}
            )

            try:
                # 执行函数
                result = func(*args, **kwargs)

                # 结束性能分析
                profiler.end_function_call(call_id, return_value=str(result))

                # 记录结果
                logger.debug(
                    f"Function {func.__name__} completed successfully",
                    category="function_return",
                    context={"result": str(result)}
                )

                return result

            except Exception as e:
                # 记录错误
                error_msg = str(e)
                profiler.end_function_call(call_id, return_value=None, error=error_msg)
                logger.error(
                    f"Function {func.__name__} failed: {error_msg}",
                    category="function_error",
                    include_stack=True
                )
                raise

        return wrapper
    return decorator


# 上下文管理器
@contextmanager
def performance_context(profiler: PerformanceProfiler, operation_name: str):
    """性能分析上下文管理器"""
    call_id = profiler.start_function_call(
        function_name=operation_name,
        arguments={}
    )

    try:
        yield
    finally:
        profiler.end_function_call(call_id, return_value=None)


@contextmanager
def log_context(logger: Logger, operation_name: str):
    """日志记录上下文管理器"""
    logger.info(f"Starting {operation_name}", category="operation")

    try:
        yield
        logger.info(f"Completed {operation_name}", category="operation")
    except Exception as e:
        logger.error(f"Failed {operation_name}: {str(e)}", category="operation")
        raise


# 使用示例
def debugging_example():
    """调试示例"""

    # 创建调试组件
    debugger = Debugger()
    profiler = PerformanceProfiler()
    logger = Logger("debug.log")

    # 添加断点
    debugger.add_breakpoint("test_function", max_hits=1)

    # 定义测试函数
    @debug_function(debugger, profiler, logger)
    def test_function(x: int, y: int) -> int:
        """测试函数"""
        with performance_context(profiler, "calculation"):
            result = x * y
            time.sleep(0.1)  # 模拟耗时操作
        return result

    # 执行函数
    try:
        result = test_function(5, 3)
        print(f"Result: {result}")
    except Exception as e:
        print(f"Error: {e}")

    # 查看性能统计
    stats = profiler.get_function_stats("test_function")
    print(f"Performance stats: {stats}")

    # 查看慢调用
    slow_calls = profiler.get_slow_calls(threshold=0.05)
    print(f"Slow calls: {[c.function_name for c in slow_calls]}")

    # 查看日志
    recent_logs = logger.get_logs(level="DEBUG")
    print(f"Recent logs: {len(recent_logs)}")

    return debugger, profiler, logger
```

---

## 15.3 环境隔离与配置管理

```python
"""
环境隔离与配置管理系统
核心功能: 多环境配置、敏感信息管理、配置验证、环境切换
"""

import os
import json
import yaml
from typing import Dict, List, Optional, Any, TypeVar, Generic
from dataclasses import dataclass, field
from enum import Enum
from pathlib import Path
import secrets
import string
import hashlib


class Environment(Enum):
    """环境枚举"""
    DEVELOPMENT = "development"
    TESTING = "testing"
    STAGING = "staging"
    PRODUCTION = "production"


@dataclass
class ConfigValue:
    """配置值"""
    key: str
    value: Any
    source: str  # env_file, env_var, config_file, default
    sensitive: bool = False
    required: bool = True
    validation_regex: Optional[str] = None
    description: str = ""


@dataclass
class EnvironmentConfig:
    """环境配置"""
    name: Environment
    values: Dict[str, ConfigValue] = field(default_factory=dict)
    metadata: Dict[str, Any] = field(default_factory=dict)

    def get(self, key: str, default: Any = None) -> Any:
        """获取配置值"""
        if key in self.values:
            return self.values[key].value
        return default

    def set(self, key: str, value: Any, sensitive: bool = False):
        """设置配置值"""
        config_value = ConfigValue(
            key=key,
            value=value,
            source="runtime",
            sensitive=sensitive
        )
        self.values[key] = config_value

    def to_dict(self, include_sensitive: bool = False) -> Dict[str, Any]:
        """转换为字典"""
        result = {
            "name": self.name.value,
            "values": {}
        }

        for key, config_value in self.values.items():
            if not config_value.sensitive or include_sensitive:
                result["values"][key] = config_value.value
            else:
                result["values"][key] = "***HIDDEN***"

        return result


class ConfigManager:
    """配置管理器"""

    def __init__(self, environment: Environment = Environment.DEVELOPMENT):
        self.environment = environment
        self.configs: Dict[Environment, EnvironmentConfig] = {}
        self.current_config: Optional[EnvironmentConfig] = None
        self.config_files: List[str] = []

        # 初始化默认配置
        self._init_configs()

    def _init_configs(self):
        """初始化配置"""
        for env in Environment:
            self.configs[env] = EnvironmentConfig(name=env)

        self.current_config = self.configs[environment]

    def load_from_file(self, file_path: str, env: Optional[Environment] = None):
        """从文件加载配置"""
        path = Path(file_path)
        self.config_files.append(str(path))

        if not path.exists():
            raise FileNotFoundError(f"Config file not found: {file_path}")

        if path.suffix == ".json":
            with open(path, 'r') as f:
                data = json.load(f)
        elif path.suffix in [".yaml", ".yml"]:
            with open(path, 'r') as f:
                data = yaml.safe_load(f)
        else:
            raise ValueError(f"Unsupported config file format: {path.suffix}")

        # 合并配置
        target_env = env or self.environment
        for key, value in data.items():
            self.configs[target_env].set(key, value)

    def load_from_env_file(self, file_path: str, env: Optional[Environment] = None):
        """从.env文件加载配置"""
        path = Path(file_path)
        self.config_files.append(str(path))

        if not path.exists():
            raise FileNotFoundError(f"Env file not found: {file_path}")

        with open(path, 'r') as f:
            for line in f:
                line = line.strip()
                if not line or line.startswith("#"):
                    continue

                key, value = line.split("=", 1)
                key = key.strip()
                value = value.strip().strip('"').strip("'")

                # 检查是否敏感信息
                sensitive = any(keyword in key.lower() for keyword in ["secret", "password", "token", "key"])

                target_env = env or self.environment
                self.configs[target_env].set(key, value, sensitive=sensitive)

    def load_from_env_vars(self, prefix: str = "", env: Optional[Environment] = None):
        """从环境变量加载配置"""
        target_env = env or self.environment

        for key, value in os.environ.items():
            if prefix and not key.startswith(prefix):
                continue

            config_key = key[len(prefix):].lower()

            # 检查是否敏感信息
            sensitive = any(keyword in config_key.lower() for keyword in ["secret", "password", "token", "key"])

            self.configs[target_env].set(config_key, value, sensitive=sensitive)

    def get(self, key: str, default: Any = None, env: Optional[Environment] = None) -> Any:
        """获取配置值"""
        target_env = env or self.environment
        return self.configs[target_env].get(key, default)

    def set(self, key: str, value: Any, sensitive: bool = False, env: Optional[Environment] = None):
        """设置配置值"""
        target_env = env or self.environment
        self.configs[target_env].set(key, value, sensitive)

    def switch_environment(self, env: Environment):
        """切换环境"""
        self.environment = env
        self.current_config = self.configs[env]

    def validate_config(self) -> List[str]:
        """验证配置"""
        errors = []

        # 检查必需的配置
        for config_value in self.current_config.values.values():
            if config_value.required and config_value.value is None:
                errors.append(f"Required config '{config_value.key}' is missing")

            # 验证正则表达式
            if config_value.validation_regex and config_value.value:
                import re
                if not re.match(config_value.validation_regex, str(config_value.value)):
                    errors.append(f"Config '{config_value.key}' does not match pattern: {config_value.validation_regex}")

        return errors

    def export_config(self, file_path: str, include_sensitive: bool = False):
        """导出配置"""
        data = self.current_config.to_dict(include_sensitive=include_sensitive)

        path = Path(file_path)
        if path.suffix == ".json":
            with open(path, 'w') as f:
                json.dump(data, f, indent=2)
        elif path.suffix in [".yaml", ".yml"]:
            with open(path, 'w') as f:
                yaml.dump(data, f, default_flow_style=False)
        else:
            raise ValueError(f"Unsupported export format: {path.suffix}")

    def generate_secret(self, length: int = 32) -> str:
        """生成密钥"""
        alphabet = string.ascii_letters + string.digits + "!@#$%^&*"
        return ''.join(secrets.choice(alphabet) for _ in range(length))

    def hash_value(self, value: str) -> str:
        """哈希值"""
        return hashlib.sha256(value.encode()).hexdigest()


class SecretManager:
    """密钥管理器"""

    def __init__(self, config_manager: ConfigManager):
        self.config_manager = config_manager
        self.secrets: Dict[str, str] = {}

    def store_secret(self, key: str, value: str):
        """存储密钥"""
        self.secrets[key] = value

    def get_secret(self, key: str) -> Optional[str]:
        """获取密钥"""
        return self.secrets.get(key)

    def delete_secret(self, key: str):
        """删除密钥"""
        if key in self.secrets:
            del self.secrets[key]

    def rotate_secret(self, key: str, new_value: Optional[str] = None):
        """轮换密钥"""
        if key in self.secrets:
            old_value = self.secrets[key]
            new_value = new_value or self.config_manager.generate_secret()

            self.secrets[key] = new_value

            return {
                "key": key,
                "old_value_hashed": self.config_manager.hash_value(old_value),
                "new_value_hashed": self.config_manager.hash_value(new_value)
            }

        return None

    def export_secrets(self, file_path: str):
        """导出密钥(加密)"""
        from cryptography.fernet import Fernet

        key = Fernet.generate_key()
        cipher = Fernet(key)

        encrypted_data = {
            key: cipher.encrypt(value.encode()).decode()
            for key, value in self.secrets.items()
        }

        with open(file_path, 'wb') as f:
            f.write(cipher.encrypt(json.dumps(encrypted_data).encode()))

        # 保存加密密钥
        key_file = file_path + ".key"
        with open(key_file, 'wb') as f:
            f.write(key)

    def import_secrets(self, file_path: str, key_file: str):
        """导入密钥"""
        from cryptography.fernet import Fernet

        with open(key_file, 'rb') as f:
            key = f.read()

        cipher = Fernet(key)

        with open(file_path, 'rb') as f:
            encrypted_data = json.loads(cipher.decrypt(f.read()).decode())

        self.secrets = {
            key: cipher.decrypt(value.encode()).decode()
            for key, value in encrypted_data.items()
        }


# 使用示例
def environment_config_example():
    """环境配置示例"""

    # 创建配置管理器
    config = ConfigManager(Environment.DEVELOPMENT)

    # 从文件加载配置
    config.load_from_file("config/development.json")

    # 从环境变量加载
    config.load_from_env_vars(prefix="APP_")

    # 获取配置
    api_key = config.get("api_key")
    database_url = config.get("database_url")

    print(f"API Key: {api_key}")
    print(f"Database URL: {database_url}")

    # 验证配置
    errors = config.validate_config()
    if errors:
        print(f"Config validation errors: {errors}")

    # 创建密钥管理器
    secret_manager = SecretManager(config)
    secret_manager.store_secret("api_key", "sk-xxxxxxxxxxxxxxxxxxxx")

    # 切换环境
    config.switch_environment(Environment.PRODUCTION)
    config.load_from_file("config/production.json")

    return config, secret_manager
```

---

## 15.4 CI/CD管道构建

```python
"""
CI/CD管道构建
包括: GitHub Actions、GitLab CI、Docker构建、Kubernetes部署
"""

import yaml
from typing import Dict, List, Optional, Any
from dataclasses import dataclass, field
from enum import Enum


class CIPlatform(Enum):
    """CI平台枚举"""
    GITHUB_ACTIONS = "github_actions"
    GITLAB_CI = "gitlab_ci"
    JENKINS = "jenkins"


@dataclass
class PipelineStage:
    """管道阶段"""
    name: str
    jobs: List[Dict[str, Any]]
    dependencies: List[str] = field(default_factory=list)
    conditions: Optional[List[str]] = None
    allow_failure: bool = False


@dataclass
class Pipeline:
    """CI/CD管道"""
    platform: CIPlatform
    name: str
    stages: List[PipelineStage]
    variables: Dict[str, Any] = field(default_factory=dict)
    triggers: List[str] = field(default_factory=list)
    cache: Optional[Dict[str, Any]] = None


class GitHubActionsBuilder:
    """GitHub Actions构建器"""

    def __init__(self):
        self.workflow = {
            "name": "",
            "on": {
                "push": {"branches": ["main", "develop"]},
                "pull_request": {"branches": ["main"]}
            },
            "env": {},
            "jobs": {}
        }

    def set_name(self, name: str):
        """设置工作流名称"""
        self.workflow["name"] = name

    def add_env_var(self, key: str, value: str):
        """添加环境变量"""
        self.workflow["env"][key] = value

    def add_job(
        self,
        job_name: str,
        runs_on: str = "ubuntu-latest",
        steps: Optional[List[Dict[str, Any]]] = None,
        needs: Optional[List[str]] = None,
        matrix: Optional[Dict[str, Any]] = None
    ):
        """添加任务"""
        job = {
            "runs-on": runs_on,
            "steps": steps or []
        }

        if needs:
            job["needs"] = needs

        if matrix:
            job["strategy"] = {"matrix": matrix}

        self.workflow["jobs"][job_name] = job

    def add_checkout_step(self, job_name: str, ref: Optional[str] = None):
        """添加检出代码步骤"""
        step = {
            "uses": "actions/checkout@v4"
        }

        if ref:
            step["with"] = {"ref": ref}

        self.workflow["jobs"][job_name]["steps"].insert(0, step)

    def add_python_setup_step(self, job_name: str, python_version: str = "3.11"):
        """添加Python设置步骤"""
        step = {
            "name": "Set up Python",
            "uses": "actions/setup-python@v4",
            "with": {
                "python-version": python_version,
                "cache": "pip"
            }
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def add_install_step(self, job_name: str, requirements_file: str = "requirements.txt"):
        """添加安装依赖步骤"""
        step = {
            "name": "Install dependencies",
            "run": f"pip install -r {requirements_file}"
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def add_test_step(self, job_name: str, test_command: str = "pytest"):
        """添加测试步骤"""
        step = {
            "name": "Run tests",
            "run": test_command
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def add_lint_step(self, job_name: str, lint_command: str = "ruff check ."):
        """添加代码检查步骤"""
        step = {
            "name": "Lint code",
            "run": lint_command
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def add_docker_build_step(self, job_name: str, dockerfile: str = "Dockerfile", context: str = "."):
        """添加Docker构建步骤"""
        step = {
            "name": "Build Docker image",
            "uses": "docker/build-push-action@v5",
            "with": {
                "context": context,
                "dockerfile": dockerfile,
                "push": False,
                "tags": "myapp:latest"
            }
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def add_upload_artifact_step(self, job_name: str, name: str, path: str):
        """添加上传构建物步骤"""
        step = {
            "name": f"Upload {name}",
            "uses": "actions/upload-artifact@v3",
            "with": {
                "name": name,
                "path": path
            }
        }

        self.workflow["jobs"][job_name]["steps"].append(step)

    def export_workflow(self, file_path: str = ".github/workflows/ci.yml"):
        """导出工作流"""
        import os

        os.makedirs(os.path.dirname(file_path), exist_ok=True)

        with open(file_path, 'w') as f:
            yaml.dump(self.workflow, f, default_flow_style=False)


class GitLabCIBuilder:
    """GitLab CI构建器"""

    def __init__(self):
        self.pipeline = {
            "variables": {},
            "stages": [],
            "before_script": [],
            "after_script": []
        }

    def add_stage(self, stage_name: str):
        """添加阶段"""
        if stage_name not in self.pipeline["stages"]:
            self.pipeline["stages"].append(stage_name)

    def add_job(
        self,
        job_name: str,
        stage: str,
        script: List[str],
        image: str = "python:3.11",
        variables: Optional[Dict[str, Any]] = None,
        only: Optional[List[str]] = None,
        except: Optional[List[str]] = None,
        dependencies: Optional[List[str]] = None,
        artifacts: Optional[Dict[str, Any]] = None
    ):
        """添加任务"""
        self.add_stage(stage)

        job = {
            "stage": stage,
            "script": script,
            "image": image
        }

        if variables:
            job["variables"] = variables

        if only:
            job["only"] = only

        if except:
            job["except"] = except

        if dependencies:
            job["dependencies"] = dependencies

        if artifacts:
            job["artifacts"] = artifacts

        self.pipeline[job_name] = job

    def add_variable(self, key: str, value: str):
        """添加全局变量"""
        self.pipeline["variables"][key] = value

    def add_before_script(self, script: str):
        """添加前置脚本"""
        self.pipeline["before_script"].append(script)

    def add_after_script(self, script: str):
        """添加后置脚本"""
        self.pipeline["after_script"].append(script)

    def export_pipeline(self, file_path: str = ".gitlab-ci.yml"):
        """导出管道"""
        with open(file_path, 'w') as f:
            yaml.dump(self.pipeline, f, default_flow_style=False)


def create_github_actions_workflow():
    """创建GitHub Actions工作流"""

    builder = GitHubActionsBuilder()
    builder.set_name("CI/CD Pipeline")

    # 添加环境变量
    builder.add_env_var("PYTHON_VERSION", "3.11")

    # 代码检查任务
    builder.add_job(
        job_name="lint",
        runs_on="ubuntu-latest",
        steps=[
            {
                "name": "Lint code",
                "run": "ruff check ."
            }
        ]
    )
    builder.add_checkout_step("lint")
    builder.add_python_setup_step("lint")

    # 测试任务
    builder.add_job(
        job_name="test",
        runs_on="ubuntu-latest",
        needs=["lint"],
        matrix={
            "python-version": ["3.9", "3.10", "3.11"]
        }
    )
    builder.add_checkout_step("test")
    builder.add_python_setup_step("test", "${{ matrix.python-version }}")
    builder.add_install_step("test")
    builder.add_test_step("test", "pytest --cov=.")

    # 构建任务
    builder.add_job(
        job_name="build",
        runs_on="ubuntu-latest",
        needs=["test"]
    )
    builder.add_checkout_step("build")
    builder.add_docker_build_step("build")

    # 导出工作流
    builder.export_workflow(".github/workflows/ci.yml")


def create_gitlab_ci_pipeline():
    """创建GitLab CI管道"""

    builder = GitLabCIBuilder()

    # 添加代码检查任务
    builder.add_job(
        job_name="lint",
        stage="lint",
        script=["pip install ruff", "ruff check ."]
    )

    # 添加测试任务
    builder.add_job(
        job_name="test",
        stage="test",
        script=["pip install pytest", "pytest"],
        dependencies=["lint"]
    )

    # 添加构建任务
    builder.add_job(
        job_name="build",
        stage="build",
        script=["docker build -t myapp:latest ."],
        dependencies=["test"]
    )

    # 导出管道
    builder.export_pipeline(".gitlab-ci.yml")


# 使用示例
def cicd_example():
    """CI/CD示例"""

    # 创建GitHub Actions工作流
    create_github_actions_workflow()
    print("GitHub Actions workflow created")

    # 创建GitLab CI管道
    create_gitlab_ci_pipeline()
    print("GitLab CI pipeline created")

    return True
```

---

## 本章总结

### 工程化开发关键要点

| 方面 | 核心实践 | 工具/技术 |
|------|----------|------------|
| **Prompt管理** | 版本控制、A/B测试 | Git、PromptLayer、Weights & Biases |
| **调试技术** | Mock工具、断点追踪 | unittest.mock、pdb、pytest |
| **环境隔离** | 多环境配置、密钥管理 | .env、Vault、Kubernetes Secrets |
| **CI/CD** | 自动化测试、持续部署 | GitHub Actions、GitLab CI、Jenkins |
| **容器化** | Docker镜像、编排 | Docker、Docker Compose、Kubernetes |
| **监控** | 日志、指标、追踪 | ELK Stack、Prometheus、Jaeger |

### DevOps最佳实践

1. **基础设施即代码(IaC)**: 使用Terraform、Ansible管理基础设施
2. **自动化一切**: 从测试到部署全程自动化
3. **持续集成**: 频繁集成,快速反馈
4. **持续部署**: 小步快跑,降低风险
5. **监控告警**: 建立完善的监控和告警体系
6. **文档完善**: 保持文档与代码同步更新

---

## 延伸阅读

### 官方文档
- [GitHub Actions文档](https://docs.github.com/en/actions) - GitHub Actions完整指南
- [GitLab CI/CD文档](https://docs.gitlab.com/ee/ci/) - GitLab CI/CD文档
- [Docker文档](https://docs.docker.com/) - Docker容器化文档
- [Kubernetes文档](https://kubernetes.io/docs/) - K8s编排文档

### 推荐书籍
- "Continuous Delivery" by Jez Humble - 持续交付经典
- "The DevOps Handbook" by Gene Kim - DevOps实践指南
- "Site Reliability Engineering" - Google SRE实践

### 工具与平台
- [Prometheus](https://prometheus.io/) - 监控系统
- [Grafana](https://grafana.com/) - 可视化平台
- [Jaeger](https://www.jaegertracing.io/) - 分布式追踪
- [Vault](https://www.vaultproject.io/) - 密钥管理

### 相关章节参考
- 第14章: 主流开发框架 - 框架的工程化集成
- 第16章: Prompt工程 - Prompt的工程化管理
- 第17章: 应用场景 - 生产环境部署经验

---

## 练习与检验

### 基础练习
1. 实现一个简单的Prompt版本控制系统
2. 创建GitHub Actions CI工作流
3. 编写单元测试和集成测试
4. 使用Docker容器化一个Agent应用

### 进阶练习
1. 构建完整的A/B测试框架
2. 实现CI/CD的自动化部署流程
3. 建立多环境配置管理体系
4. 搭建监控和日志系统

### 实战项目
1. 从零构建一个生产级Agent应用的CI/CD管道
2. 实现Prompt版本管理和A/B测试平台
3. 搭建多环境部署和监控系统
4. 设计和实现自动化测试框架

---

## 思考题

1. **Prompt版本控制**: 如何平衡Prompt迭代速度和稳定性?
2. **A/B测试**: 如何确定A/B测试的样本量和统计显著性?
3. **环境隔离**: 如何确保测试环境的配置与生产环境一致?
4. **CI/CD**: 如何设计一个高效的CI/CD管道?
5. **监控告警**: 如何建立有效的监控和告警体系?

---

**下一章预告**: 第16章将深入探讨Prompt工程与行为设计,包括系统Prompt、少样本学习、输出约束、角色扮演等高级技术。
