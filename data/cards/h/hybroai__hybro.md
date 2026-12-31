# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**连接不同框架与模型的 agent 互操作平台**

Hybro 是一个 agent 互操作平台：agent 通过 A2A 协议接入，兼容 MCP 的客户端通过 MCP 访问平台，跨框架、模型与环境把多个 agent 汇聚到一起，本身不替代用户已有的 agent 或编排器。运行形态为 Docker 容器，提供 Web 应用、API 与 MCP 端点，内置 Echo/Weather/Story/Travel Planner/Image Generator 示例 agent，支持按 agent 配置权限（询问/拒绝/允许）、通知审批与客户端令牌管理。Echo Agent 与 MCP 在未配置模型 provider 时即可工作，其余内置 agent 需先保存 OpenAI、Anthropic 或 DeepSeek 的模型配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 经 A2A 接入，客户端经 MCP 访问，提供 Web 应用、API、MCP 三种发送任务方式
- 内置 5 个示例 agent，Echo Agent 无需模型 provider 即可运行
- 按 agent 配置权限与通知审批，客户端令牌管理，数据存于 ~/.hybro
- 默认仅监听本机，可配置 0.0.0.0 与反向代理部署到服务器

## 适用场景

- 把分散在不同框架上的 agent 接入同一个平台统一收发任务
- 通过 MCP 客户端或 API 让外部程序查找 agent、发消息、读会话
- 在聊天中对多个 agent 提及派活并审批它们的提问

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source agent interoperability platform.
> L22: Hybro connects agents across frameworks, models, and environments. Agents join
> L23: over A2A. Compatible clients reach Hybro over MCP. Hybro doesn't replace your

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/hybro 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-31"]
    y-axis "stars" 19 --> 27
    line [20, 23, 25, 26, 26]
```

2026-12-02 20 → 2026-12-31 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ad6264f06db4` · [字段定义](../../DATASET.md)*
