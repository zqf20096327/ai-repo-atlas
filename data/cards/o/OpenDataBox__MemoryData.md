# OpenDataBox/MemoryData

⭐ 155 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/OpenDataBox/MemoryData) · [官网](https://arxiv.org/abs/2606.24775) · 组织维护

**为记忆增强 Agent 提供统一执行接口的基准测试套件**

MemoryData 是面向研究的记忆基准套件，统一了 5 个基准家族（MemoryAgentBench、LifelongAgentBench、LoCoMo、LongBench、MemBench）、22 个方法预设和一个共享 agent 运行时，使异构记忆架构在一致执行接口与稳定产物布局下可比。所有运行经 main.py 启动，通过数据集 YAML 选择执行管线；每个运行输出结果 JSON、持久化 agent 状态与可选日志。要求 Linux、Conda 与 OpenAI 兼容模型端点；数据集不随仓库捆绑，缺失时自动回退加载官方副本；DB-Bench 任务执行需 Docker；MemoRAG 方法需 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一启动器 main.py，方法与基准通过同一对配置文件切换
- 22 个扁平化 YAML 方法预设，覆盖基线、顺序、结构拓扑与混合四类架构
- 每个运行输出结构化产物（结果 JSON、agent 状态、可选日志）支持复现后处理
- 三套 Conda 环境定义覆盖各方法家族并控制依赖冲突

## 适用场景

- 在统一接口下对比多个记忆增强 Agent 方法的评测结果
- 复现论文中跨基准的记忆方法实验
- 为新记忆架构选取合适的基准家族与预设配置

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L35: Memory-augmented agents, structured memory architectures, and retrieval-based baselines are usually evaluated in is
> L37: **MemoryData closes that gap.** It is a research-oriented benchmark suite that unifies five benchmark families (Mem
> L61: **Prerequisites:** Linux, Conda, and an OpenAI-compatible model endpoint. Conda installs the tested Python 3.11 run

## 星数曲线

```mermaid
xychart-beta
    title "OpenDataBox/MemoryData 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-12", "2026-12-18"]
    y-axis "stars" 151 --> 155
    line [153, 152, 153, 154, 154]
```

2026-11-19 153 → 2026-12-18 154（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `bbf20e2b892b` · [字段定义](../../DATASET.md)*
