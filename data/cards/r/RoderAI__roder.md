# RoderAI/roder

⭐ 10 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/RoderAI/roder) · [官网](https://roder.sh) · 组织维护

**开源终端编码 agent 与可复用的 Rust 运行时**

Roder 提供两部分：一个在终端运行的编码 agent（TUI），可对代码库提问、编辑文件并运行测试；以及一个可用 Python、TypeScript 或 Rust 扩展接入的运行时。支持会话中途切换模型、远程 runner 上执行测试、计划审批、子 agent 委派、Markdown 知识库、Chrome 控制台检查与 macOS 桌面操作、终端图像生成。当前处于 alpha 阶段，协议与扩展 API 可能在版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 终端 TUI 编码 agent：提问、编辑文件、运行测试
- 提供 Python/TypeScript SDK 与 app-server API 供构建自定义客户端
- 支持 ACP 协议编辑器接入与 Rust 扩展（RoderExtension）
- 本地与远程 runner 运行测试，子 agent 委派与 trace 查看

## 适用场景

- 在终端里对仓库提问、让 agent 修改代码并跑测试
- 基于同一运行时构建自己的编码 agent 或编辑器集成
- 通过远程 runner 在远端执行测试套件

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Roder is a coding agent you can run in your terminal and a Rust runtime you can build on. Open it in a repository to
> L78: The terminal talks to a local app server. Your own client can use that server to start a thread, stream tool calls,
> L82: To add a provider or tool in Rust, implement `RoderExtension`. You can package it with the providers and tools your

## 星数曲线

```mermaid
xychart-beta
    title "RoderAI/roder 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-30 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2b660dcd4a5d` · [字段定义](../../DATASET.md)*
