# mozilla-ai/otari

⭐ 1,150 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/mozilla-ai/otari) · [官网](https://otari.ai/) · 组织维护

**自托管的 LLM 网关：一个端点接入 40+ 模型提供商**

Otari 是部署在应用与模型提供商之间的 AI 网关：统一 OpenAI/Anthropic 兼容端点路由到 40+ 提供商，凭证留在网关后端，发放可撤销的虚拟 API 密钥（按用户/工作区/模型限定范围），在请求前执行预算检查、结算后记录用量，并支持本地路由策略（故障转移、流量切分、超限溢出）。提供 Web 仪表盘管理密钥、预算与用量，另附 CLI 可将编码工具一键接入。默认 SQLite 存储，Compose 路径用 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一端点路由 40+ 提供商，凭证不暴露给应用
- 虚拟 API 密钥：可撤销、按用户/工作区/模型设定范围
- 预算前置检查与用量追踪、成本统计
- 本地路由策略：failover、条件选择、流量切分、限流溢出

## 适用场景

- 为多个应用的 LLM 调用统一管理密钥与预算
- 团队追踪各模型的使用量与花费
- 为编码 Agent（如 Claude Code）一键配置模型接入
- 需要故障转移与流量切分的模型路由

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L22: Otari sits between your applications and model providers. It authenticates
> L38: - One OpenAI and Anthropic-compatible endpoint for many providers
> L42: - Local routing policies for failover, conditional selection, traffic splitting, and spill-over past a rate limit

## 星数曲线

```mermaid
xychart-beta
    title "mozilla-ai/otari 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 958 --> 1167
    line [975, 979, 988, 1003, 1013, 1021, 1037, 1056, 1083, 1098, 1100, 1109, 1108, 1111, 1113, 1117, 1128, 1130, 1131, 1136, 1138, 1139, 1140, 1144, 1147, 1150, 1150]
```

2026-11-29 975 → 2026-12-28 1,150（+175）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2c79094df14e` · [字段定义](../../DATASET.md)*
