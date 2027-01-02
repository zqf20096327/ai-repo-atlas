# NoahIsARider/MatchaFlow

⭐ 10 · Python · 推送 2027-01-01 · [GitHub](https://github.com/NoahIsARider/MatchaFlow) · 个人维护 · 中文 README

**用三个 LLM agent 模拟完整软件项目管理流程的仿真系统**

以 Sponsor、Project Manager、Team Members 三个角色 agent 跑通 Pre-initiation 到 Closing 六阶段项目生命周期，产出项目章程、WBS、EVM 报告、关键路径等九类交付物，执行阶段按开发-评审-驳回循环迭代直至 Sponsor 接受。共享状态存于 SQLite，全程留痕。角色行为完全由 config.py 中的系统提示词定义，无需微调；LLM 调用失败时以 fallback 响应继续。另提供复用同一引擎的 DAO 治理模式，支持用 OnChainGov 真实指标校准，并附离线危机干预对比命令（无需 API key）。面向中文项目管理从业者，交付物文件名为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三角色 agent 走 PMI/PMBOK 六阶段流程并产出九类交付物
- 支持任意 OpenAI 兼容端点，含 Ollama 本地模型配置
- DAO 治理模式可用 parquet 文件导入 OnChainGov 真实指标校准
- 危机干预离线对比场景无需 API 凭据

## 适用场景

- 模拟软件项目从立项到交付的全流程做项目管理教学
- 在真实 DAO 指标校准下做治理提案的沙盘推演
- 离线对比不同危机应对策略对进度与预算的影响

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Multi-Agent PM** simulates the full lifecycle of a software project using three LLM-powered agents: a **Sponsor**
> L38: - **Any OpenAI-compatible LLM** — Works with OpenAI, DeepSeek, Ollama, vLLM, or any compatible endpoint
> L39: - **DAO Governance Mode** — Same engine, governance vocabulary: Proposer/Governor/Member agents run a proposal thro

## 星数曲线

```mermaid
xychart-beta
    title "NoahIsARider/MatchaFlow 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `8ca15177228f` · [字段定义](../../DATASET.md)*
