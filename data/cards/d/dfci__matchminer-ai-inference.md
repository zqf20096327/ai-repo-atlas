# dfci/matchminer-ai-inference

⭐ 29 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/dfci/matchminer-ai-inference) · [官网](https://dfci.github.io/matchminer-ai-inference/) · 组织维护

**癌症临床试验匹配推理工作流的 Python 包**

matchminer-ai 提供 MatchMiner-AI 临床试验匹配推理流程的模块化函数，覆盖试验与病历摘要、嵌入生成、候选匹配检索、匹配质量评分与排除标准评估。默认配置将用于摘要的 LLM 与其自训并发布在 Hugging Face 的模型组合使用，模型集合与包版本配对发布。要求 Python 3.12+，推荐使用 uv 创建环境安装，推荐 GPU 运行，已在 Linux 环境测试；目前处于 pre-v1 活跃开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模块化实现摘要、嵌入、检索、评分、排除标准评估五步推理流程
- 自训模型发布于 Hugging Face，模型集合与包版本配对（当前为 0526 集合，包版本 0.2.0 起）
- 开源且使用开放权重模型
- 提供示例 notebook 完整演示样例数据流程

## 适用场景

- 为肿瘤患者运行临床试验匹配推理流程
- 按论文 MatchMiner-AI 复现试验匹配结果
- 替换/扩展匹配流程中的模型组件做研究

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: `matchminer-ai` is a Python package for running the clinical trial matching inference workflow described in Altreute
> L36: MatchMiner-AI is **open source and uses open-weight models**. The default configuration combines a large language m

## 星数曲线

```mermaid
xychart-beta
    title "dfci/matchminer-ai-inference 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-24 29 → 2026-12-23 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4cbab177e88c` · [字段定义](../../DATASET.md)*
