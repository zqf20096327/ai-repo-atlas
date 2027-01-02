# arkavo-org/arkavo-edge

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/arkavo-org/arkavo-edge) · 组织维护

**给个人与小团队的本地优先 AI agent 组网与编排 CLI**

以 Rust 编写的命令行工具，用于在本地与局域网内启动、发现、连接和监控 AI agent：零配置运行后通过 mDNS 自动组网，提供 SwarmKit 声明式多角色套件（每角色独立 TDF 属性释放策略）、QR 码授权（DID:key）、预算控制与成本感知模型路由。首次运行按设备下载本地模型（经 llama.cpp），也可接云端 API。提供 macOS/Linux 安装包、Homebrew、deb、tar.gz 与 Windows zip；示例套件需克隆仓库使用。RPC 端点目前未做认证，需在可信网络运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mDNS 自动发现并在本地网络形成 agent mesh
- SwarmKit 声明式多角色套件，逐角色 TDF 属性释放策略
- 多 provider 路由（OpenAI、Anthropic、Gemini、Kimi、DeepSeek、本地模型）
- 经 llama.cpp 运行本地边缘模型，含按设备选型与成本估算

## 适用场景

- 在本地多台设备间组网运行协作的多 agent 工作流
- 用 SwarmKit 套件做代码评审、合规等角色分工任务
- 离线或低预算环境下用本地模型跑 agent

## 场景标签

`模型网关` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Instant, secure orchestration for AI agents—launch, mesh, and monitor in real time.
> L47: That's it. No configuration files, no setup. Agents on the local network auto-discover via mDNS and form a mesh.
> L106: - Multi-provider routing (OpenAI, Anthropic, Gemini, Kimi, DeepSeek, local models)

## 星数曲线

```mermaid
xychart-beta
    title "arkavo-org/arkavo-edge 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5cdecee23581` · [字段定义](../../DATASET.md)*
