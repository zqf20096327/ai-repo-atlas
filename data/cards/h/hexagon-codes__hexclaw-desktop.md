# hexagon-codes/hexclaw-desktop

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/hexagon-codes/hexclaw-desktop) · [官网](https://hexclaw.net) · 组织维护 · 中文 README

**给普通用户与家庭的 AI Agent 桌面工作台：对话、知识库与作业辅导**

基于 Tauri 2 + Vue 3 的桌面应用，通过 Go Sidecar 连接本机或自部署云端的 HexClaw Agent 服务。功能覆盖多轮对话与结果展示、智能体与场景包、文档上传与全文/向量检索的知识库、Skill/MCP 工具集成、定时任务与 Webhook 自动化、IM 通道接入，以及面向小学的作业辅导场景（图片批改、错题档案、学情报告）。macOS 提供一键脚本与 Homebrew 安装，三平台提供安装包，安装后无需 Node.js/Rust/Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持本机 Go Sidecar 与云端服务两种连接模式，本机本地模型可走 Ollama 免云端 API Key
- 知识库支持文档上传、全文与向量检索，Agent 可调用 Skill、MCP 与外部工具
- K12 作业辅导场景：图片解题批改、错题积累、周练与学情视图
- 提供定时任务、Webhook、工作流自动化与 IM 通道接入

## 适用场景

- 在桌面端与多模型对话并管理知识库与工具
- 给孩子建立档案，拍照批改作业并生成练习
- 通过 IM 通道或定时任务让 Agent 自动处理消息
- 自托管云端 HexClaw 服务后用桌面端远程使用

## 场景标签

`聊天机器人` `RAG` `知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: HexClaw Desktop 用一个桌面应用连接 HexClaw Agent 服务。你可以直接使用应用管理的本机服务，也可以连接自己部署的云端服务；从桌面对话、已绑定的 IM 通道或自动化任务发起工作，由智能体调用模型、知识与工
> L104: ## 核心能力
> L108: |对话与结果展示|多轮对话、流式回答、附件输入、模型切换与推理参数；渲染 Markdown、代码、数学公式和化学式，查看生成文件与 Artifact。|

## 星数曲线

```mermaid
xychart-beta
    title "hexagon-codes/hexclaw-desktop 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-16", "2026-12-18"]
    y-axis "stars" 30 --> 36
    line [31, 32, 34, 35, 35]
```

2026-11-19 31 → 2026-12-18 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7c3f45607024` · [字段定义](../../DATASET.md)*
