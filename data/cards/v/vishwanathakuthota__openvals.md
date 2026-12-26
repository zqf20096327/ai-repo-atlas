# vishwanathakuthota/openvals

⭐ 121 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/vishwanathakuthota/openvals) · [官网](https://openvalidations.com) · 个人维护

**面向开发者与企业的 LLM 评测与基准测试工具包**

OpenVals 是一个 Python 命令行工具包，提供模型基准测试、AI 资产扫描、agent 活动监控等功能：用同一数据集对比多个模型的准确率、延迟与决策可靠性评分（DRS），中途失败的模型被排除出计分；扫描本地项目的硬件、模型文件、MCP 配置与 RAG 管道；每秒刷新被插桩 agent 的运行状态。面向开发者、FDE、ML 工程师与研究人员。社区版许可证下商业使用需另行协议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一数据集基准测试多模型，输出准确率、延迟与 DRS 报告
- 不完整运行的模型被排除出评分
- 扫描本地 AI 资产：Ollama 模型、模型文件、MCP 配置、RAG 管道
- agent 活动监控，每秒刷新

## 适用场景

- 为金融助手选型，对比多个候选模型在同一数据集上的表现
- 盘点本机或项目中的 AI 资产与配置
- 观察 agent 从空闲到工作状态的活动

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: OpenVals is an enterprise-grade AI evaluation, validations and trust platform designed to help organizations measure
> L11: OpenVals is a Python toolkit for developers, FDE, ML engineers and researchers who need to compare language models 
> L13: Use one command-line tool to **discover AI assets, watch agents work and benchmark models on the same questions**. 

## 星数曲线

```mermaid
xychart-beta
    title "vishwanathakuthota/openvals 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-16", "2026-12-22", "2026-12-26"]
    y-axis "stars" 44 --> 128
    line [51, 52, 62, 58, 121, 121]
```

2026-11-27 51 → 2026-12-26 121（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9043e231e3c4` · [字段定义](../../DATASET.md)*
