# TaewoooPark/Motifcode

⭐ 82 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/TaewoooPark/Motifcode) · 个人维护

**专为 Motif-3 模型打造的终端编码 agent harness**

Motifcode 是一个 TypeScript 编写的终端编码 agent，交互形态对齐 Claude Code：对话转写、边框提示符、`/` 命令、`@` 提及、权限确认与 `.motif/` 配置目录。其工具集、提示词布局、解析器与失败恢复按 Motif-3 的实测行为定制。支持 OpenRouter（默认）、Infron、Morphfactory 三个 provider，可切换；支持 MCP 服务器（stdio/HTTP/SSE）、内置 8 个 MCP 预设、skills 安装与从 Codex/Claude 导入 MCP 配置。需 Node 20.3+，通过 npx 或 npm 全局安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 Motif-3（256K 上下文）定制的工具调用解析与失败恢复
- MCP 支持：stdio/HTTP/SSE、8 个内置预设、OAuth 登录与离线注册
- 从 Codex 或 Claude 客户端导入 MCP 配置（预览后写入）
- skills 安装（本地/Git/Claude/Codex/marketplace）与会话续接

## 适用场景

- 在终端用 Motif-3 执行编码任务与会话续接
- 为编码 agent 接入文档、GitHub、浏览器等 MCP 工具
- 从其他编码客户端迁移已有 MCP 配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: Motifcode is a terminal coding agent in the shape of Claude Code — a transcript
> L33: a `.motif/` directory behind it — whose tool set, prompt layout, parser and
> L100: The first session offers **OpenRouter** (default), **Infron**, and **Morphfactory (BETA)**. It asks for

## 星数曲线

```mermaid
xychart-beta
    title "TaewoooPark/Motifcode 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-22"]
    y-axis "stars" 77 --> 83
    line [78, 80, 81, 82, 82]
```

2026-11-23 78 → 2026-12-22 82（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `39055aff16ee` · [字段定义](../../DATASET.md)*
