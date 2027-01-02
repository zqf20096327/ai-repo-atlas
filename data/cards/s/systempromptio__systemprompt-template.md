# systempromptio/systemprompt-template

⭐ 30 · Rust · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/systempromptio/systemprompt-template) · [官网](https://systemprompt.io) · 组织维护

**自托管 AI 治理控制面：认证、鉴权、限流、审计与成本核算**

以编译型 Rust 单二进制运行的 AI 治理基础设施，在 AI 客户端与所连模型/工具之间提供策略边界：按用户身份控制模型访问、对受治理的 MCP 调用做范围/凭证模式/黑名单/限流检查、将请求记录与工具轨迹存入 PostgreSQL 并关联推理成本。本仓库为评估模板（Core+配置+管理界面+扩展），企业可将领域能力以 Rust 扩展形式在编译期合入，形成自有部署。Core 采用 BSL-1.1，生产使用需商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户身份授予或拒绝模型访问的网关路由
- MCP 调用执行前的范围、凭证模式、黑名单与限流检查
- 审计记录关联身份、策略决策、工具活动与推理成本
- Rust 扩展在编译期注册，可贡献路由/工具/任务/schema/迁移

## 适用场景

- 在自有基础设施上为 AI 客户端建立统一的模型访问控制点
- 审计 AI 代理的工具调用轨迹与推理开销
- 需要隔离网络（air-gap）环境下部署 AI 治理层
- 以模板为起点编译入企业自有集成与策略

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Identity, model access, MCP tool execution, policy and audit in a Rust runtime you operate. Start with a working gov
> L15: SystemPrompt puts a policy boundary between your AI clients and the models and tools you connect. Permissions follo
> L25: This repository is the **evaluation template**: Core plus configuration, an admin UI and extensions. Use it to eval

## 星数曲线

```mermaid
xychart-beta
    title "systempromptio/systemprompt-template 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-26", "2027-01-02"]
    y-axis "stars" 28 --> 31
    line [30, 29, 30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `287769c8a2b3` · [字段定义](../../DATASET.md)*
