# alokemajumder/Wazuh-Autopilot

⭐ 79 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/alokemajumder/Wazuh-Autopilot) · [官网](https://pypi.org/project/wazuh-autopilot/) · 个人维护

**基于多智能体集群的 Wazuh 安全运营自动化平台**

自托管平台，通过 Wazuh MCP Server 处理 Wazuh 告警：13 个 Strands 智能体协同完成告警分诊、关联、调查、情报富化与响应计划，37 个按需加载的 SKILL.md 技能覆盖 Wazuh 查询与 7 类事件响应剧本。每次处置动作经用户可控的自主性策略（observe 到 autonomous 四级）与人工审批门控，配备 RBAC、审计日志、追踪与评测套件。提供 Web 控制台，Docker Compose 或 pip 一键部署，内置无需 Wazuh 与 LLM key 的模拟演示环境。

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

- 13 个智能体的 SOC 集群（Swarm/Graph 两种编排），37 个经 CI 校验的技能
- 四级自主性策略、逐动作规则、双人规则与人工审批门控
- 智能体不持有状态变更类 Wazuh 工具，执行后验证并可回滚
- 支持 Amazon Bedrock、Anthropic、vLLM、Ollama 等多种模型后端

## 适用场景

- 为 Wazuh 环境搭建带人工审批的告警分诊与事件调查流水线
- 按 NIST/MITRE/CIS/ISO/PCI 等标准映射安全运营流程
- 在气隙环境下部署本地模型的自动化 SOC
- 通过 Web 控制台审计智能体每次模型调用与处置动作

## 场景标签

`网络安全` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L24: Wazuh Autopilot is a self-hosted platform that works your Wazuh alerts with a swarm of Strands agents. They reach W
> L62: |**Autonomy policy**|Four levels: observe, recommend, supervised, autonomous. Plus per-action rules (confidence flo
> L65: |**Models**|Amazon Bedrock (with Guardrails), Anthropic, OpenAI-compatible, NVIDIA NIM (Nemotron), vLLM, LiteLLM, O

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-Autopilot 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 71 --> 80
    line [72, 73, 74, 76, 77, 79]
```

2026-12-20 72 → 2026-12-26 79（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c0943108ad33` · [字段定义](../../DATASET.md)*
