# CrazyFondpeace/Fondpeace

⭐ 3 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/CrazyFondpeace/Fondpeace) · [官网](https://github.com/jastfan/Fondpeace/releases/latest) · 个人维护

**面向开发者的多 Agent AI 编码助手套件（VS Code 扩展+桌面 IDE）**

FondPeace 提供 20 个专职 Python Agent（编码、调试、测试、安全审查、GitHub Scout 扫描等），由 manager/assistant 协调编排，以 VS Code/Cursor 扩展（.vsix）、一键终端安装脚本和预配置的 FondPeace Studio 桌面 IDE 三种形态分发。本地 Agent 运行时基于纯 Python stdlib，需 Python 3.9+；模型接入采取自带密钥（Gemini/Groq/OpenRouter/OpenAI/Anthropic）或本地 Ollama/LM Studio GGUF，提供 Local Model Hub 做模型适配检查与拉取。支持快捷键驱动的聊天侧栏、Agent Workspace、内联 Diff 编辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 20 个专职 Agent 覆盖编码/调试/测试/安全/运维，可从终端直接运行
- Local Model Hub 支持 Hugging Face GGUF 适配检查与 LM Studio/Ollama 拉取加载
- GitHub Scout 做无重复的 GitHub/AGENTS.md/.env.example 扫描
- 三种运行形态：.vsix 扩展、一键安装脚本、FondPeace Studio 桌面 IDE

## 适用场景

- 在 VS Code 或 Cursor 中以多 Agent 协作方式完成编码、审查与重构
- 离线用本地 GGUF 模型驱动编码助手
- 用 GitHub Scout 扫描并复用 AGENTS.md 与项目配置

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Autonomous Multi-Agent AI Coding Extension &amp; Desktop Python Agent Suite
> L61: > **Requirements:** Python 3.9+ in `PATH` for the local sidecar agent runtime (`agent.py` uses pure Python stdlib —
> L63: ## 20 Autonomous Specialist Agents (`~/Desktop/FondPeace`)

## 星数曲线

```mermaid
xychart-beta
    title "CrazyFondpeace/Fondpeace 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `c5dcc689f6d7` · [字段定义](../../DATASET.md)*
