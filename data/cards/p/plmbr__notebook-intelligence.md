# plmbr/notebook-intelligence

⭐ 364 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/plmbr/notebook-intelligence) · [官网](https://nbi.plmbr.dev) · 组织维护

**为 JupyterLab 提供聊天、内联编辑、自动补全与驱动 notebook 的 AI 编码助手**

JupyterLab 扩展，为 notebook 环境添加聊天面板、内联编辑、自动补全及可驱动 notebook 的 agent。内置四个 provider 适配器（GitHub Copilot、OpenAI 兼容、LiteLLM 兼容、Ollama），Anthropic Claude 通过 Claude Code CLI 的专用模式接入。支持 MCP 调用外部工具、`~/.jupyter/nbi/rules/` 规则注入系统提示、SKILL.md 技能目录。Claude 模式提供四种权限模式（默认/Bypass 需管理员策略开启）、会话恢复与用量统计页脚。要求 Python 3.10+、JupyterLab 4.x，pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 provider 适配器：Copilot、OpenAI/LiteLLM 兼容端点、本地 Ollama
- Claude 模式将 Claude Code CLI 的工具、skills、MCP 服务器引入 JupyterLab
- MCP 外部工具调用与 ruleset 系统提示注入
- 四种 agent 权限模式，Bypass 默认关闭并由管理员策略门控

## 适用场景

- 在 JupyterLab 中通过聊天与 agent 编写和执行 notebook
- 用本地 Ollama 模型做代码补全与内联编辑
- 接入 Claude Code 的工具与技能在 notebook 中工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Notebook Intelligence (NBI) is an AI coding assistant and extensible AI framework for JupyterLab. It adds chat, inli
> L36: - **LLM Provider** — the service that runs the model. NBI ships with four provider adapters: GitHub Copilot, OpenAI

## 星数曲线

```mermaid
xychart-beta
    title "plmbr/notebook-intelligence 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 356 --> 365
    line [357, 358, 359, 360, 362, 363, 364, 364]
```

2026-11-27 357 → 2026-12-26 364（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4bca0878061f` · [字段定义](../../DATASET.md)*
