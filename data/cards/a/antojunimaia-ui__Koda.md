# antojunimaia-ui/Koda

⭐ 33 · TypeScript · BSD-3-Clause · 推送 2026-11-16 · [GitHub](https://github.com/antojunimaia-ui/Koda) · 个人维护

**开源本地 Agent 开发环境：读取代码库并直接编辑、运行命令的 AI 编程搭档**

Koda 是一个开源 Agent 开发环境（ADE），以 Electron 桌面应用运行在本地，无需 IDE 扩展或云服务器：读取项目结构、直接编辑文件、通过 node-pty 运行 shell 命令。提供 4 种操作模式（Fast/Spec Development/Colab/Teach & Code）、多工作区隔离会话、消息级快照回滚、任务队列、内置 Git 面板与浏览器预览，支持 MCP 服务器接入、LSP 语义查询、Markdown 技能文件注入，以及 18 个 LLM 提供商的动态模型切换。提供 Windows（含 32 位）与 macOS 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多工作区隔离：每个 workspace 独立的 agent 会话、终端与 MCP 连接
- 消息前快照，可一键回滚文件与 agent 记忆
- 接入任意 MCP 服务器，工具运行时动态发现
- 通过 .kodaignore 限制 agent 对文件与目录的访问

## 适用场景

- 让 agent 直接读写本地项目文件并执行命令完成开发任务
- 在一个窗口并行运行多个独立的 agent 会话
- 编写规范先行审批后再动代码的 Spec 开发流程
- 通过 Teach & Code 模式边学代码边改代码

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Koda is an Open-Source Agent Development Environment (ADE) for AI-assisted software engineering. No IDE extensions,
> L43: - **18 LLM providers** — dynamic model listing via API. Switch providers and models from the UI without restarting.
> L147: ## Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "antojunimaia-ui/Koda 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-12-11"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-12 32 → 2026-12-11 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1d0147c90a50` · [字段定义](../../DATASET.md)*
