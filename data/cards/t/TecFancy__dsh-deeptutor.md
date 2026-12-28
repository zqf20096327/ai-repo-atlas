# TecFancy/dsh-deeptutor

⭐ 17 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/TecFancy/dsh-deeptutor) · 个人维护 · 中文 README

**给 dsh/Claude Code/pi agent 接入 DeepTutor 辅导能力的扩展**

面向 DeepSeek Harness (dsh)、Claude Code 和 pi 三个 agent 宿主的插件/扩展包，通过内置 MCP 服务器向 agent 提供 4 个工具：运行 DeepTutor 学习能力（深度讲解、自测题、学习路径、可视化）、检索个人知识库（RAG）、归档 Markdown 学习笔记、透传任意 DeepTutor CLI 命令。能力在运行时从 `deeptutor module list` 发现，DeepTutor 升级无需更新插件；CLI 透传按 read/confirm/blocked 三级安全分层。需 Node ≥ 20 及一个本地或 SSH 可达的 DeepTutor 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 agent 工具经 MCP 统一提供，三个宿主仅安装方式不同
- 运行时发现 DeepTutor 能力，升级服务不需发新版插件
- CLI 透传带 read/confirm/blocked 安全分层
- 讲解结果可渲染为自包含 HTML 学习页并归档笔记

## 适用场景

- 让 agent 用自己的知识库讲解技术主题并生成学习页
- 让 agent 出自测题并规划学习路径
- 把学习总结归档到服务端笔记本

## 场景标签

`RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: A **learning-assistant extension for DeepSeek Harness (dsh), Claude Code and pi**.
> L11: three the same four tools are served over MCP by the bundled server, so the
> L20: Four agent-facing tools that the model uses whenever you ask for learning help:

## 星数曲线

```mermaid
xychart-beta
    title "TecFancy/dsh-deeptutor 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-28"]
    y-axis "stars" 12 --> 18
    line [14, 13, 14, 15, 16, 17, 16, 17, 17]
```

2026-11-29 14 → 2026-12-28 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `99a0f98a4fb1` · [字段定义](../../DATASET.md)*
