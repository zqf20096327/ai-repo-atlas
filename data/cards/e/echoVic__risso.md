# echoVic/risso

⭐ 521 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/echoVic/risso) · [官网](https://orcaagent.dev/) · 组织维护 · 中文 README

**DeepSeek 原生的终端编码 agent，读码改码跑命令直至完成任务**

以 Rust 编写、本地运行的终端编码 agent：接收任务后读取代码、编辑文件、运行命令并验证结果，TUI 用于交互操作，`orca exec` 用于脚本与 CI。首次运行需信任工作区并配置 DeepSeek API key。机制包括四级审批模式（suggest/auto-edit/full-auto/plan）、OS 沙箱隔离、MCP 服务器接入、子代理与后台任务、文件检查点回滚（保留最近 100 个）、会话记忆、定时提醒与周期任务。npm 包支持 macOS/Linux/Windows 的 ARM64 与 x64。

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

- TUI 交互与 `orca exec` 无头两种运行方式，支持 CI 集成
- MCP 服务器后台连接，工具可按调用/会话/永久粒度授权
- 编辑前内容寻址检查点，`/rewind` 恢复文件或会话到指定轮次
- macOS 14+ 支持 computer use 操作其他应用，另有定时提醒与周期任务

## 适用场景

- 在终端里交给 agent 完成跨多文件的编码任务
- 在 CI 脚本中通过 orca exec 执行自动化修改
- 接入 MCP 工具服务器扩展 agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Orca Agent is a DeepSeek-native coding agent for your terminal.
> L12: Give Orca Agent a task and it reads code, edits files, runs commands, verifies the
> L14: for interactive work or `orca exec` for scripts and CI. Orca is built in Rust,

## 星数曲线

```mermaid
xychart-beta
    title "echoVic/risso 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 520 --> 522
    line [521, 521]
```

2026-12-06 521 → 2026-12-08 521（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `73c6f527f6ac` · [字段定义](../../DATASET.md)*
