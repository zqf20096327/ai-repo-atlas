# phuetz/code-buddy

⭐ 54 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/phuetz/code-buddy) · [官网](https://phuetz.github.io/code-buddy/) · 个人维护

**本地优先的终端 AI 编程代理，支持多模型路由与故障切换**

运行在终端的 AI 编程代理：读取仓库、编写代码、执行命令，支持云/网关/本地模型的按查询路由与自动故障切换，Ollama 或 ChatGPT 订阅可 $0 使用。提供 npm 安装的 CLI、从源码安装的 Electron 桌面应用 Cowork、以及对等节点组成的 fleet（互相观察事件、调用模型与只读工具）。220+ 工具、并行子代理、带实证门控的自改进循环，默认为 propose-only，需显式开启才应用。许可证为 Business Source License 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 64 个 LLM 提供方，其中 30 个免费或本地 $0，带自动故障切换
- 对等 fleet：节点间 peer.chat 会话与经三道门控的远程只读工具调用
- 自改进循环（lessons/tools/skills/strategies），提案默认 propose-only 且实证门控
- 多模型 council 评分机制，judge 拒绝猜测

## 适用场景

- 让 AI 在终端完成从规划到测试通过的任务循环
- 用本地 Ollama 模型在无 API 账单下进行编码辅助
- 多台机器组成 fleet 共享事件与模型调用
- 从 Claude Code 插件调用本工具的 MCP 只读服务器

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local-first AI coding agent that can also run as a fleet, a desktop app, and a companion.**
> L129: Code Buddy combines a terminal coding agent with cloud, gateway and local model routing,
> L136: - **A multi-AI fleet hub.** Peers running `buddy server` observe each other's events and call each

## 星数曲线

```mermaid
xychart-beta
    title "phuetz/code-buddy 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-04 53 → 2027-01-02 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `f1b0d5ae6cbd` · [字段定义](../../DATASET.md)*
