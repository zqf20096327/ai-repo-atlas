# maecry/openide

⭐ 3 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/maecry/openide) · 个人维护

**面向 Windows 开发者的 Rust 原生 IDE，内置需确认的 AI 编码代理**

用 Rust 编写、由 Rune 在 GPU 上渲染的 VS Code 风格桌面代码编辑器，无浏览器引擎。编辑器功能覆盖标签页/双编辑组、查找替换、命令面板、终端、Git 源代码管理（stage/commit/切分支）以及通过外部语言服务器提供补全跳转。内置 AI 代理读取并搜索打开的文件夹，每次编辑与命令前先请求确认，编辑以 diff 呈现可接受或拒绝；支持任意 OpenAI 兼容 API 的模型提供方，密钥存于 Windows Credential Manager。Follow mode 可跟踪终端中运行的多个编码代理的文件改动。目前仅 Windows 首选，pre-alpha，无安装包需 cargo 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 代理每次编辑与命令前请求确认，编辑以 diff 呈现可逐条接受/拒绝
- 支持任意 OpenAI 兼容 API 提供方，含 OpenAI/Anthropic/Ollama/LM Studio 等预设
- Follow mode 跟踪 Claude Code、opencode、Codex、aider、Gemini CLI 等终端代理的文件改动
- 密钥存于 Windows Credential Manager，不写入文件

## 适用场景

- 在 Windows 上用带 AI 代理的本地编辑器写代码，保持对每次修改的控制
- 接入自托管或本地的 OpenAI 兼容模型辅助编码
- 同时观察多个终端编码代理修改文件并逐项回退

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **A native code editor laid out like VS Code, with an AI agent built in.** It is written in Rust, drawn on the GPU b
> L30: ### An AI agent that asks first
> L32: The agent reads and searches the open folder, and **asks before every edit and every command**. An edit comes as a 

## 星数曲线

```mermaid
xychart-beta
    title "maecry/openide 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c8cf13e536c0` · [字段定义](../../DATASET.md)*
