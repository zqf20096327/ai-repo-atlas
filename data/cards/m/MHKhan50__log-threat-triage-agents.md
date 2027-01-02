# MHKhan50/log-threat-triage-agents

⭐ 9 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/MHKhan50/log-threat-triage-agents) · 个人维护

**本地多 Agent 防御性日志分诊实验室：安全日志生成结构化发现与风险评级**

本地托管的多 Agent 防御性网络威胁情报研究实验室：解析合成或经授权脱敏的安全日志，由威胁情报、风险评估、误报审查、防御响应、协调者五个 Agent 协作，生成结构化发现、确定性启发式风险评分与防御建议，支持 Streamlit 仪表盘与 Markdown/PDF 报告导出。仅面向防御研究，明确禁止提交敏感数据，要求人工分析师验证所有输出；附带基于 HDFS 日志的异常检测器随机/时间划分实证研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个分工 Agent（威胁情报/风险评估/误报审查/防御响应/协调者）协作产出报告
- 使用本地 Ollama 模型运行，默认 5 个模型（mistral/qwen2.5/llama3.x）
- 确定性启发式风险评分与 Streamlit 仪表盘、Markdown/PDF 导出
- 附带 HDFS 公开日志（11.2M 行）异常检测随机与时间划分对比研究

## 适用场景

- 对合成或授权脱敏日志做防御性威胁分诊演练
- 研究本地多 Agent 架构在安全分析中的应用
- 研究日志异常检测器在时间划分下阈值失效与重设方法

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L9: LogTriage Agents is a locally hosted, multi-agent defensive cyber threat intelligence research lab. It analyzes synt
> L22: - Multi-agent AI security analysis using local Ollama models.
> L22: - Multi-agent AI security analysis using local Ollama models.

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/log-threat-triage-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `283ada6dc0c8` · [字段定义](../../DATASET.md)*
