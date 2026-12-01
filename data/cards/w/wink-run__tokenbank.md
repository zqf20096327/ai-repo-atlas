# wink-run/tokenbank

⭐ 111 · JavaScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/wink-run/tokenbank) · [官网](https://tokenbank.wink.run) · 个人维护 · 中文 README

**本地 LLM 网关：统一接入 AI 应用与 agent，记账、路由并共享闲置额度**

以本地网关为核心的个人 AI 资源中心：将 Claude Code、Cursor、Codex、Kimi Code 等本地 AI 应用一键接入一个网关地址与密钥，提供协议转换（Anthropic Messages、OpenAI Chat、Codex Responses）、按场景路由本地/免费/付费/社区算力、全链路 token 用量追踪与多设备聚合。0.7.0 起支持统一 agent API 调度四类 agent、外接 agent 配对码注册、以及内置 butler 按规则处理资产与任务问题。提供桌面（Electron）、CLI 与 Docker Web UI 三种形态，可一键恢复官方配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个网关密钥与 base URL 同时调用模型和 agent（/v1/agent）
- 多协议无损转换，agent 无感知使用第三方模型
- 智能路由：本地与免费来源优先，全链路 token 用量可追溯
- P2P 算力共享网络，闲置额度出租换积分；密钥与 Skills 保留本机

## 适用场景

- 多个 AI 编码工具统一接入一个本地网关地址管理
- 在本地模型、免费额度与付费订阅间自动路由以控制成本
- 把闲置的订阅额度或本地模型出租给社区换积分
- 通过一个密钥调度本地、专业、外部与租用的 agent 团队

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **Personal AI hub · An agent app factory.** One local gateway and one key for models *and* agents: the Claude Code
> L13: Up to 0.6, Token Bank focused on the **model layer**: onboard your AI apps into a local gateway, swap models, route
> L45: **Multi-Protocol Adaptation Layer**

## 星数曲线

```mermaid
xychart-beta
    title "wink-run/tokenbank 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-01"]
    y-axis "stars" 108 --> 112
    line [109, 110, 109, 111, 110, 111, 110, 109, 110, 111, 111]
```

2026-10-29 109 → 2026-12-01 111（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `5f2e13c55324` · [字段定义](../../DATASET.md)*
