# echoVic/risso

⭐ 491 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/echoVic/risso) · [官网](https://rissoagent.dev/) · 组织维护 · 中文 README

**面向终端开发者的 DeepSeek 原生终端编码 Agent**

以 Rust 构建的终端编码 Agent：接收任务后读取代码、编辑文件、运行命令并验证结果，直至任务完成或需要用户介入；提供交互式 TUI 与 `risso exec` 脚本/CI 两种使用方式。支持 MCP 服务器、文件定义的子代理、后台任务与共享 ACP 会话，macOS 14+ 提供 Computer Use 操作其他应用。本地运行，MIT 许可，原为 Orca，提供迁移路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取代码、编辑文件、运行命令并验证结果的终端编码 Agent
- TUI 与 `risso exec` 两种模式，支持脚本与 CI
- MCP 服务器集成、文件定义子代理与后台任务
- macOS 14+ Computer Use 可操作其他应用窗口

## 适用场景

- 在终端里让 Agent 完成代码修改与验证任务
- 在 CI 中通过 `risso exec` 以脚本方式执行编码任务
- 接入 MCP 服务器扩展 Agent 可用工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Risso Agent is a DeepSeek-native coding agent for your terminal.
> L18: for interactive work or `risso exec` for scripts and CI. Risso is built in Rust,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/risso 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-16", "2026-12-17"]
    y-axis "stars" 488 --> 524
    line [521, 491, 491]
```

2026-12-06 521 → 2026-12-17 491（-30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `29e0a90b6951` · [字段定义](../../DATASET.md)*
