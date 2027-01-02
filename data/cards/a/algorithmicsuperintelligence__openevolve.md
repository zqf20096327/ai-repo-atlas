# algorithmicsuperintelligence/openevolve

⭐ 8,171 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/algorithmicsuperintelligence/openevolve) · [官网](https://pypi.org/project/openevolve/) · 组织维护

**AlphaEvolve 开源实现：用 LLM 进化搜索发现并优化可评分的算法**

OpenEvolve 是 DeepMind AlphaEvolve 的开源实现：LLM 变异程序，配合 MAP-Elites 质量多样性搜索与多岛屿种群进化，面向任何可自动评分的问题。支持 EVOLVE-BLOCK 标记待进化代码、多模型加权集成（OpenAI 兼容 API 及 Claude Code/Copilot/Codex CLI）、评估错误回喂下一代提示、全组件种子化保证可复现。Python 3.10+ 运行，可作库或 Docker 镜像使用，被多篇研究论文引用为算法发现基线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MAP-Elites + 岛屿种群的质量多样性进化机制
- 支持任意 OpenAI 兼容 API 及 Claude Code/GitHub Copilot/Codex CLI
- EVOLVE-BLOCK 标记代码区域，错误与评估输出回喂提示
- 全组件种子化，提供 checkpoint 与多指标/Pareto 评分

## 适用场景

- 对已有程序做性能优化与自动算法发现
- 科研中的数学/科学计算问题自动求解（如 circle packing、符号回归）
- GPU kernel 等硬件相关代码的自动优化
- 竞赛编程解法与提示词的进化搜索

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L15: OpenEvolve is an open-source implementation of Google DeepMind's AlphaEvolve. It uses LLMs to mutate programs and e
> L114: - **Quality-diversity evolution:** MAP-Elites keeps diverse programs across feature dimensions.
> L116: - **LLM ensembles:** weighted combinations of models, from any OpenAI-compatible API or the Claude Code, GitHub Co

## 星数曲线

```mermaid
xychart-beta
    title "algorithmicsuperintelligence/openevolve 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8116 --> 8176
    line [8121, 8134, 8137, 8155, 8160, 8171, 8171]
```

2026-12-26 8,121 → 2027-01-02 8,171（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9ac9d144ec96` · [字段定义](../../DATASET.md)*
