# metavert-io/hiddenbench

⭐ 10 · Python · MIT · 推送 2026-02-02 · [GitHub](https://github.com/metavert-io/hiddenbench) · 个人维护

**评测多智能体 LLM 系统集体推理能力的基准工具**

基于社会心理学 Hidden Profile 范式构建的多智能体评测基准：每个 agent 持有不对称的信息片段，通过多轮讨论整合分布式信息，按讨论前/讨论后/完整信息基线三阶段输出准确率与共识指标。官方含 65 个任务，来自配套 HuggingFace 数据集，支持自定义任务与交互式 CLI 创建任务，讨论阶段支持共识检测提前终止以节省 token。输出 JSON 与 Markdown 双格式报告，附每个 agent 的完整讨论记录。LLM 通过 API key 或本地模型文件接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个官方 Hidden Profile 任务，支持自定义与混合运行
- 三阶段评测协议与共识检测（默认提前停止，可关闭）
- 输出 Pre/Post/Full Profile 准确率与共识轮次等指标
- JSON 与 Markdown 双格式报告含完整讨论记录

## 适用场景

- 评测多智能体系统的信息整合能力
- 按领域场景构造自定义 Hidden Profile 任务
- 分析 agent 讨论记录定位协作失败模式

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A benchmark for evaluating collective reasoning in multi-agent LLM systems, based on the Hidden Profile paradigm fro
> L7: HiddenBench assesses whether groups of language models can successfully integrate distributed information when each 
> L103: ### Provider Options

## 星数曲线

```mermaid
xychart-beta
    title "metavert-io/hiddenbench 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `71341045ea4f` · [字段定义](../../DATASET.md)*
