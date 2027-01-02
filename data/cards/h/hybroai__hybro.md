# hybroai/hybro

⭐ 26 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/hybroai/hybro) · [官网](https://hybro.ai) · 组织维护

**给 AI agent 提供跨框架互联互通的开源平台**

开源的 agent 互操作平台：通过 A2A 协议接入用户已有的 agent，兼容客户端经 MCP 或 API 调用，按框架、模型、环境归集任务并管理会话、权限（询问/拒绝/允许）与通知。以 Docker 容器运行，由 CLI 安装与启停，内置 Echo、Weather、Story 等示例 agent；除 Echo 外需配置 OpenAI、Anthropic 或 DeepSeek 模型供应方方可使用。支持 macOS/Linux，amd64/arm64，默认仅监听本机地址。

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

- Agent 经 A2A 接入，客户端经 MCP 与 API 访问
- 内置 5 个示例 agent（Echo/Weather/Story/Travel Planner/Image Generator）
- 按 agent 配置权限（Ask me first/Deny/Allow）与通知机制
- 支持 OpenAI ChatGPT 登录或 API key 配置模型供应方

## 适用场景

- 把分散在不同框架的 agent 汇总到一个界面统一派发任务
- 通过 MCP 让已有客户端读取和发送 agent 会话
- 团队内集中审批 agent 发起的敏感操作（如退款请求）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  The open-source agent interoperability platform.
> L22: Hybro connects agents across frameworks, models, and environments. Agents join
> L23: over A2A. Compatible clients reach Hybro over MCP. Hybro doesn't replace your

## 星数曲线

```mermaid
xychart-beta
    title "hybroai/hybro 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2027-01-02"]
    y-axis "stars" 22 --> 27
    line [23, 25, 26, 26]
```

2026-12-04 23 → 2027-01-02 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4db0d31615fe` · [字段定义](../../DATASET.md)*
