# tarun922/Kaumodaki.ai

⭐ 3 · JavaScript · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/tarun922/Kaumodaki.ai) · [官网](https://tarun922.github.io/Kaumodaki.ai/) · 个人维护

**开源 AI 编码 agent + IDE：隔离副本中工作，改前可审查**

Kaumodaki.ai 是一个 AI 编码 agent 与编辑器一体的桌面应用（Electron）。用户指向项目文件夹后可对话、提问代码或让 agent 规划、编辑、运行测试、提交。核心机制是不直接改动原仓库：在私有克隆的独立分支上工作，用户逐文件挑选后一键 Apply 合入。使用用户自己的 API key（含免费档）或本地模型，内置六个 micro agent（Scout/Pathfinder/Memory keeper/Committer/Reviewer/Decider）分担任务。提供 Windows/macOS/Linux 多格式安装包，源码安装需 Node.js 20+ 与 Git。首个公开发布定于 2026 年 12 月 15 日，当前仓库仅为预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 隔离工作区：私有克隆 + 逐文件 Review & Apply，原仓库不被直接编辑
- 六个 micro agent 可各自配置独立模型与 key
- 支持 OpenRouter/Mistral/Gemini/Cerebras/Groq 免费档与本地 Ollama，带 key 轮换与自动回退
- 五种模式（Chat/Ask/Agent/Architect/Study）共享记忆，157 个内置工具

## 适用场景

- 不想为 AI 付费的开发者用免费模型档位完成编码任务
- 让 agent 在私有副本中改代码，审查后选择性合入
- 大型陌生代码库中定位文件与函数后进行修改
- 离线隐私环境下用 Ollama 本地模型驱动编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: Kaumodaki is an AI coding agent and editor in one. Point it at a project folder and **chat, ask questions about you
> L29: The big idea: **Kaumodaki never edits your project directly.** It works in a private copy on its own branch. You lo
> L72: OpenRouter · NVIDIA NIM · Mistral · Gemini · Cerebras · Groq · Ollama (local) · Claude · OpenAI · Kaggle / Colab cl

## 星数曲线

```mermaid
xychart-beta
    title "tarun922/Kaumodaki.ai 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1a155719dcac` · [字段定义](../../DATASET.md)*
