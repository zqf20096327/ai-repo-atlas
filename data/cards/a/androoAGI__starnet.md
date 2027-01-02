# androoAGI/starnet

⭐ 2,163 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/androoAGI/starnet) · [官网](https://github.com/androoAGI/starnet-releases/releases/latest) · 个人维护

**本地优先的像素风桌面 AI agent 工作站：让多 agent 真实执行任务**

基于 Tauri/Rust + Node sidecar 的本地优先桌面 agent 运行环境：用户创建具独立工作区、记忆与受限权限的多个 agent，组织进像素空间站界面，界面为运行时状态的可视化投影。支持 BYOK API key（存于 OS keychain）、OAuth 登录、Ollama 本地模型；提供工作流编排、定时/触发器、MCP 连接器、语音交互、消费与预算记录，以及 `starnet` 终端命令行。桌面安装包支持 Windows 与 macOS；Linux 仅为内部构建产物。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 agent 并发运行，各自拥有工作区、transcript、记忆与受限权限
- BYOK 接入 OpenRouter/OpenAI/Anthropic/Gemini，密钥存 OS keychain；支持 Ollama 本地模型
- MCP 服务器连接器与 Telegram/Discord/Slack/Signal/Matrix 消息接入
- 界面为运行时状态投影，产品约束为不展示无法证明的状态

## 适用场景

- 在自己的电脑上搭建并观察多个 AI agent 协作执行真实任务
- 用像素空间站布局定义团队能力范围与交接流程
- 无 API key 时用 Ollama 本地模型免费运行 agent
- 通过工作流把 agent 链起来并按计划或 webhook 触发

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L18: StarNet is a local-first desktop harness where you create AI agents, organize them into a
> L48: - Model calls stream through the local Node sidecar.
> L157: |`sidecar/`|Local Node agent runtime: providers, tools, persistence, budgets, consent.|

## 星数曲线

```mermaid
xychart-beta
    title "androoAGI/starnet 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1978 --> 2179
    line [1994, 2002, 2015, 2026, 2034, 2043, 2050, 2055, 2061, 2063, 2075, 2080, 2092, 2098, 2100, 2105, 2111, 2116, 2125, 2127, 2130, 2134, 2137, 2149, 2160, 2163, 2163]
```

2026-12-04 1,994 → 2027-01-02 2,163（+169）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f1f5b09adc4a` · [字段定义](../../DATASET.md)*
