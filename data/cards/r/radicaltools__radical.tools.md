# radicaltools/radical.tools

⭐ 143 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/radicaltools/radical.tools) · [官网](https://radical.tools) · 组织维护

**面向工程团队的浏览器端开源架构设计工作室**

以单一活动模型为中心的开源架构工作室：C4 图、领域模型、状态机、UI 原型、决策记录（ADR）、需求（EARS）与适应度函数存于同一模型，八种视图（结构、流程、矩阵、Wiki 等）均从模型生成。提供浏览器版 Studio（无需注册安装）、桌面安装包与 VS Code 扩展；CLI 支持 setup/check/sense/federation 等子命令，MCP 服务器让编码代理读写模型。AI 助手与 Forge 依赖用户自备的 OpenAI/Anthropic/Gemini/Ollama 模型；模型保存在浏览器本地或用户选择的文件中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C4/领域/决策/需求/适应度函数统一在一个模型，八种视图共享数据
- AI 助手与 Radical Forge 从文字描述逐阶段生成模型（用户自备 OpenAI/Anthropic/Gemini/Ollama）
- MCP 服务器使 Claude Code、Codex、Cursor 可读写模型，radical check 在 CI 校验代码与模型一致
- 浏览器可用、无需账号，模型存于本地存储或可提交的文件

## 适用场景

- 用统一模型维护 C4 架构图与架构决策，避免文档过时
- 让编码代理读取并遵循团队的架构模型
- 从一段系统描述分阶段生成需求、领域模型与 C4 模型
- 在 CI 中用 fitness function 检查实现是否偏离架构

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **Open-source architecture studio: one living model of your system, for your team and your coding agents.**
> L19: **Connect your coding agent:** `npx @radicaltools/cli setup` connects Claude Code, Claude Desktop, Codex, Cursor or
> L51: - **AI assistant**: chat with OpenAI / Anthropic / Gemini / Ollama to generate and modify diagrams

## 星数曲线

```mermaid
xychart-beta
    title "radicaltools/radical.tools 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 156
    line [10, 11, 12, 137, 139, 141, 140, 141, 142, 143, 143]
```

2026-12-10 10 → 2027-01-01 143（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `589e73379b6d` · [字段定义](../../DATASET.md)*
