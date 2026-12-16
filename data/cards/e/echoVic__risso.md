# echoVic/risso

⭐ 491 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/echoVic/risso) · [官网](https://orcaagent.dev/) · 组织维护

**面向终端的 DeepSeek 原生编码 Agent，读码改文件跑命令直至完成任务**

Risso Agent（前名 Orca）是运行于终端的 DeepSeek 原生编码 agent：接收任务后读取代码、编辑文件、运行命令并验证结果，直至任务完成或需要用户介入。提供 TUI 交互模式与 `risso exec` 脚本/CI 模式，用 Rust 编写、本地运行、MIT 许可。支持 MCP 服务器接入、文件定义的子 agent、后台任务、审批模式分级（suggest/auto-edit/full-auto/plan）、会话持久化与恢复，以及 macOS 上的 computer use 操作其他应用。支持从 Orca 迁移配置与会话数据。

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

- 任务式编码 agent：读代码、编辑文件、运行命令、验证结果
- TUI 与 `risso exec` 脚本/CI 两种使用方式
- MCP 服务器接入、子 agent、后台任务与工作流
- 四档审批模式（suggest→auto-edit→full-auto→plan）与 macOS computer use

## 适用场景

- 在终端里把一个编码任务交给 agent 自动完成
- 在 CI/脚本中用 `risso exec` 以无头模式运行 agent
- 通过 MCP 服务器扩展 agent 的工具能力
- 在 macOS 上让 agent 检查和操作其他应用 UI

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Risso Agent is a DeepSeek-native coding agent for your terminal.
> L16: for interactive work or `risso exec` for scripts and CI. Risso is built in Rust,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/risso 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-16"]
    y-axis "stars" 488 --> 524
    line [521, 491]
```

2026-12-06 521 → 2026-12-16 491（-30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `95d9271b4fc3` · [字段定义](../../DATASET.md)*
