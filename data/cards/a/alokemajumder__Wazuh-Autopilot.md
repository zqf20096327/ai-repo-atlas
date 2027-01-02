# alokemajumder/Wazuh-Autopilot

⭐ 86 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alokemajumder/Wazuh-Autopilot) · [官网](https://pypi.org/project/wazuh-autopilot/) · 个人维护

**面向 Wazuh 的 Agentic SOC：13 个 agent 自动分诊与响应**

基于 Strands Agents 构建的自托管平台，通过 Wazuh MCP Server（v5.2.x/5.3.x）处理 Wazuh 告警：13 个 SOC 角色智能体以 Swarm/Graph 工作流分诊、关联、调查、富化并规划响应，附 37 个 SKILL.md 技能与 IR 剧本。响应动作受四级自治策略约束（observe→autonomous），含审批、RBAC、审计日志、OpenTelemetry 追踪与 evals。Docker Compose 或 pip 安装，自带 Web 控制台，需 Postgres；激活主动响应需自备 active-response 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 SOC 角色智能体（Swarm 移交或 Graph 流水线两种工作流）
- 37 个 SKILL.md 技能，引用的 Wazuh 规则 ID 在 CI 中对照官方 4.14 规则集校验
- 四级自治策略、双人格审批规则、改变状态的 Wazuh 工具对 agent 屏蔽
- RBAC、审计日志、Prometheus metrics、OpenTelemetry 导出

## 适用场景

- 让智能体自动分诊和调查 Wazuh 产生的安全告警
- 在人工审批下执行封禁 IP、隔离主机等处置动作
- 气隙环境下运行带策略门控的自托管 SOC 自动化

## 场景标签

`网络安全` `多智能体` `工作流自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L24: Wazuh Autopilot is a self-hosted platform that works your Wazuh alerts with a swarm of Strands agents. They reach W
> L65: |**Models**|Amazon Bedrock (with Guardrails), Anthropic, OpenAI-compatible, NVIDIA NIM (Nemotron), vLLM, LiteLLM, O

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-Autopilot 星数(近 11 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 71 --> 87
    line [72, 73, 74, 76, 77, 79, 80, 81, 84, 86, 86]
```

2026-12-20 72 → 2027-01-02 86（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `814b31b103ba` · [字段定义](../../DATASET.md)*
