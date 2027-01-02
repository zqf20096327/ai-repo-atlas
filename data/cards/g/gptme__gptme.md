# gptme/gptme

⭐ 4,605 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gptme/gptme) · [官网](https://gptme.org/) · 组织维护

**在终端运行的本地优先个人 AI agent，内置工具直接干活**

运行于终端的个人 AI agent，可在笔记本、ssh、tmux、无头服务器与 CI 中运行；自带 shell、Python、文件读写补丁、Playwright 浏览器、视觉、桌面控制（computer use）等内置工具，输出回喂以自我纠错。提供 CLI、Textual TUI、Web UI 与 REST API 服务器、Linux/macOS/Windows 桌面应用，并有插件、Skills（Anthropic 格式）、Lessons、Hooks 与 MCP/ACP 集成的分层扩展体系。以 pip 安装，免费开源，模型来源可接云厂商订阅或本地推理服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 shell/ipython/patch/browser/vision/computer 等 20 余个工具
- 分层扩展：插件（Python 包）、Skills、Lessons、Hooks
- 跨 harness 的本地 Markdown 记忆库，含 Claude Code/Codex 集成
- MCP 双向支持：可作客户端加载外部服务器，也可作服务器暴露工具

## 适用场景

- 在终端里让 agent 写代码、改文件并自行执行验证
- 在 ssh/无头服务器/CI 流水线中运行自动化 agent 任务
- 通过插件与 Skills 定制团队工作流与领域知识
- 用本地模型（如 Ollama）搭建数据不出本机的 agent

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L49: 📜 A personal AI agent that runs anywhere a terminal runs — your laptop,
> L52: vision, and everything else an agent needs.
> L58: A capable alternative to Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "gptme/gptme 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4492 --> 4615
    line [4502, 4503, 4504, 4506, 4507, 4508, 4509, 4510, 4511, 4509, 4511, 4512, 4511, 4512, 4513, 4549, 4575, 4590, 4598, 4604, 4605, 4605]
```

2026-12-04 4,502 → 2027-01-02 4,605（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `fbdb7cebbb01` · [字段定义](../../DATASET.md)*
