# datajuicer/data-juicer

⭐ 7,375 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/datajuicer/data-juicer) · [官网](https://datajuicer.github.io/data-juicer/) · 组织维护 · 中文 README

**面向基础模型的数据处理系统：清洗、合成、分析全流程数据**

将数据处理视为可组合基础设施的库/平台，提供 200+ 覆盖文本、图像、音频、视频与多模态的算子，以可版本化的 YAML recipe 组织清洗、去重、合成与分析流水线，服务预训练语料整理、Agent 交互轨迹治理、RAG 数据构建等环节。可从单机扩展到千节点 Ray 集群，内置算子融合、自适应并行与追踪观测。提供 PyPI 安装、CLI（dj-process/dj-recipe）、Python API、MCP server 与可装入 agent 的 Skill，附带 JupyterLab 教程与 DJ Copilot。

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

- 200+ 多模态算子（文本/图像/音频/视频）与可版本化的 YAML recipe 流水线
- Agent-Ready 接口：MCP server、捆绑 Skill（dj-skill）与自描述算子供 agent 发现和调用
- Ray 分布式执行：50 节点 2 小时处理 70B 样本，GPU 预检与自适应微批调度
- 内置 PII 脱敏、基准污染过滤、MinHash/SimHash 去重等数据治理算子

## 适用场景

- 清洗与去重网络规模的预训练语料
- 为 RAG 索引做抽取、分块与数据画像
- 整理 agent 工具调用轨迹并做质量门控与去标识化
- 在 Ray 集群上运行大规模多模态数据处理任务

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: Data-Juicer (DJ) transforms raw data chaos into AI-ready intelligence. It treats data processing as *composable inf
> L75: - **200+ operators** spanning text, image, audio, video, and multimodal data
> L97: * **🤖 Agent-Ready Interfaces** — Self-describing interfaces enable AI agents to discover operators, understand thei

## 星数曲线

```mermaid
xychart-beta
    title "datajuicer/data-juicer 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7285 --> 7383
    line [7293, 7299, 7303, 7304, 7306, 7313, 7315, 7317, 7316, 7321, 7329, 7330, 7337, 7338, 7339, 7344, 7350, 7354, 7356, 7361, 7363, 7367, 7372, 7375]
```

2026-12-03 7,293 → 2027-01-01 7,375（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2ee6917f0c94` · [字段定义](../../DATASET.md)*
