# papotelabs/papote

⭐ 4 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/papotelabs/papote) · [官网](https://papotelabs.com/) · 组织维护

**通过对话搭建工具的 AI 工作区，面向开发者的仓库 AI IDE**

以 AI 对话为核心的工作区应用：用户向主 agent 描述所需工具，agent 会获取并组合内置或自定义插件（含脚本或自写插件），生成的工具随即可用。内置 15 个插件（Files、Git、Wiki、Docker、Terminal 等），带插件宿主与沙箱、对话与 agent 系统。当前仅支持 Anthropic API 与 Claude Code 作为 provider，OpenAI/Ollama 等在计划中；仅发布 Windows 安装包，版本 0.1.11，源码采用 BSL 1.1 许可且仓库尚未公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 对话式定制：agent 获取、组合插件并编写脚本/自定义插件
- 15 个内置插件（Files、Git、Wiki、Docker、Terminal、Browser 等）
- 插件宿主与沙箱、agent 间调用与插件结果卡片展示
- provider 无关设计：每个项目/对话可选择 provider 与模型

## 适用场景

- 在代码仓库上以对话方式让 AI 配置 Dockerfile 等工程任务
- 为具体需求定制专属工具工作区
- 在桌面端与多个 provider 的 agent 协作完成工作

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Papote is an AI workspace you build by chatting: ask for the tool you need, and use it right there.
> L34: It puts the AI chat as a first class citizen, and gives AI all the tools it needs to work fast and cheap. Just ask 
> L41: - **Backbone and plugins.** Papote provides the app shell, conversations and agents, providers, notifications, usag

## 星数曲线

```mermaid
xychart-beta
    title "papotelabs/papote 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a15a96910bba` · [字段定义](../../DATASET.md)*
