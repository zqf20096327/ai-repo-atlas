# yabaninai/yabanin-core

⭐ 19 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/yabaninai/yabanin-core) · [官网](https://yabanin.ai) · 组织维护

**自托管 AI 网关与控制面：统一接入、路由与治理模型请求**

以 Go 编写、Apache-2.0 许可的自托管 AI 网关：应用通过 OpenAI/Anthropic 兼容 API 接入，请求路由到多个模型 provider，支持 BYOK、自动模型分级路由、重试与回退、精确/语义缓存、组织级访问与预算控制。治理层提供 YAML 策略管道（PII/密钥/注入检测、脚本条件）、agent 身份与预算、MCP/A2A 工具治理、OIDC 管理员 SSO、签名请求记录与离线审计。附带 React 仪表盘、admin API 与 `yb` CLI。定位为 Developer Preview，官方声明不可视为生产就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic 兼容路由与 BYOK 密钥管理
- 确定性强中弱分类的自动模型路由与回退/熔断
- 20 个内置检测器的 YAML 策略管道（expr/lua/starlark）
- 成本、token、CO₂e 估算的组织级用量报告

## 适用场景

- 为团队统一管理多个模型 provider 的访问与预算
- 给编码 agent 配独立身份、每日预算与工具白名单
- 用请求日志和离线审计核查模型与 agent 的实际开销
- 策略即代码方式管理 PII/注入防护

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Yabanin Core is a self-hosted AI gateway. Connect applications through
> L8: OpenAI-compatible or Anthropic-compatible APIs, route requests to model
> L93: - **Agent governance.** Give agents separate identities (`yag_*` keys),

## 星数曲线

```mermaid
xychart-beta
    title "yabaninai/yabanin-core 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-25", "2027-01-02"]
    y-axis "stars" 11 --> 20
    line [12, 18, 19, 19]
```

2026-12-04 12 → 2027-01-02 19（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fe3f5abcbb1d` · [字段定义](../../DATASET.md)*
