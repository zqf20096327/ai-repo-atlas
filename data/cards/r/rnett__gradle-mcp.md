# rnett/gradle-mcp

⭐ 71 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/rnett/gradle-mcp) · [官网](https://gradle-mcp.rnett.dev/) · 个人维护

**让 AI agent 探索与操作 Gradle 构建的 MCP 服务器**

面向 AI agent 的 Gradle MCP 服务器，提供项目结构映射、后台构建执行与输出捕获、测试套件运行与日志读取、依赖与源码搜索、Kotlin REPL、Compose UI 渲染审计及 Gradle 文档检索等工具。内置 5 个 Agent Skills 引导 agent 完成常见 Gradle 工作流，数据格式面向降低 token 占用设计。通过 JBang 运行，要求 JDK 21+，支持配置到 Claude Code、Codex、opencode 等 MCP 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 项目映射、任务执行、依赖审计、REPL 等 MCP 工具集
- 内置 5 个引导 agent 的 Agent Skills，可通过 install_gradle_skills 安装
- 针对 agent 场景的低 token 紧凑数据格式
- 提供 Claude Code、pi、Antigravity、opencode、Codex 的配置示例

## 适用场景

- 让编码 agent 探索多模块 Gradle 项目结构并运行构建
- 在对话中排查依赖冲突与测试失败
- 通过 Kotlin REPL 在项目运行时中验证代码逻辑
- 渲染 Compose UI 组件图像供 agent 做视觉检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: A Model Context Protocol (MCP) server for Gradle. It gives AI agents the tools they need to explore project structur
> L15: * **Agent Skills**: Built-in workflows that guide AI agents through complex Gradle tasks.
> L133: Agent Skills are specialized guides that help AI agents navigate common Gradle workflows reliably.

## 星数曲线

```mermaid
xychart-beta
    title "rnett/gradle-mcp 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-23", "2026-12-24"]
    y-axis "stars" 68 --> 72
    line [69, 70, 71, 71]
```

2026-11-25 69 → 2026-12-24 71（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `146da8ea3687` · [字段定义](../../DATASET.md)*
