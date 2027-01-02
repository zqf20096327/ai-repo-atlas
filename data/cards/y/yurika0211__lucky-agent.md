# yurika0211/lucky-agent

⭐ 18 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yurika0211/lucky-agent) · [官网](https://yurika0211.github.io/lucky-agent/) · 个人维护 · 中文 README

**Go 语言的 Agent 框架：长任务规划与记忆基础设施**

以 Go 模块组织、在同一进程内组装模型、会话、记忆、RAG 与应用入口的 Agent 框架，提供 CLI、HTTP API、Embed SDK 和消息网关四类入口。核心机制包括 Obsidian 兼容 Markdown vault 的长期记忆、运行时检索的 RAG 知识库、长任务的有界历史投影与执行账本、sandbox 模式授权与凭据掩码注入。部署需 Go 1.25+ 和一个模型服务 API 凭证，支持源码运行与 Docker Compose（开发/生产两套）部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 长期记忆采用 Obsidian-compatible Markdown vault，保存画像、事实、规则与会话轨迹
- 多平台消息入口：Telegram、QQ、NapCat、飞书、微信网关
- SDK 进程内嵌入，稳定面覆盖 Chat/Sessions/Memory/RAG/Tools/Skills
- 凭据 TTY 隐藏输入，模型调用凭据时弹出掩码表单，明文不进入模型上下文

## 适用场景

- 搭建接入多消息平台的机器人 Agent
- 为本地项目文档搭建可检索的知识库问答
- 通过 HTTP API 为团队提供 Agent 服务
- 将 Agent 能力以 Go library 形式嵌入宿主应用

## 场景标签

`Agent 框架` `Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: LuckyAgent 主仓库维护公开的 Agent 核心库，并保留构建完整 `lh` 程序的薄入口。模型、会话、记忆、RAG 和应用入口来自独立 Go 模块，在同一个进程内组装运行。
> L7: 它不是只提供一个聊天窗口，而是提供一套可以观察、配置和持续运行的 Agent 基础设施。
> L46: 说明见 luckyagent-app/sdk/README.md。稳定面（v0）：`New` / `Chat*`（含多模态 Input） / Sessions（含 Compact） / Memory / RAG / Tools /

## 星数曲线

```mermaid
xychart-beta
    title "yurika0211/lucky-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-03 17 → 2027-01-02 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3318f26de30d` · [字段定义](../../DATASET.md)*
