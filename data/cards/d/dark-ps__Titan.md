# dark-ps/Titan

⭐ 33 · JavaScript · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/dark-ps/Titan) · [官网](https://dark.ps) · 组织维护

**浏览器内运行的自主 AI Agent 与项目工作台**

Python 应用，内置本地 Web 服务器与浏览器界面，从终端工具 Ps Agent 演化而来。用户在浏览器中配置模型供应商或本地模型后，通过对话驱动 Agent 检查、读写选定项目工作区中的文件，调用 Python 工具、技能与 MCP 服务器，并按审批流执行网页浏览、远程 Runlet 沙箱执行等操作。界面提供多项目管理、对话历史、模型选择、文件面板、快照回滚与多语言 UI。运行打包界面无需 Node.js，仅在重建前端或特定 MCP 服务器依赖 npx 时需要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式 Agent：流式输出、工具活动展示、审批控制与中途引导
- 多模型接入：OpenAI/Anthropic 兼容预设、Ollama、LM Studio 与自定义端点
- 本地 GGUF 模型目录、下载管理与运行时配置
- MCP 服务器目录管理、可编辑 Python 工具与自然语言生成技能

## 适用场景

- 在自己机器上用对话驱动 Agent 检查并修改项目代码
- 通过工作区文件面板浏览、预览和管理项目文件
- 接入 OpenAI 兼容云服务或本地 GGUF 模型运行 Agent 任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **A browser-based autonomous AI agent and project workspace**
> L42: |Model connections|Built-in model entries, OpenAI-compatible providers, Anthropic Messages API providers, Ollama, L
> L44: |Agent extensions|Built-in Python tools, editable custom tools, reusable skills and MCP servers|

## 星数曲线

```mermaid
xychart-beta
    title "dark-ps/Titan 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 21 --> 34
    line [22, 24, 28, 29, 30, 31, 33, 33]
```

2026-12-07 22 → 2026-12-18 33（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 low · 依据 README sha `f1bec774f31c` · [字段定义](../../DATASET.md)*
