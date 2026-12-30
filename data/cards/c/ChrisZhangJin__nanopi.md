# ChrisZhangJin/nanopi

⭐ 31 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ChrisZhangJin/nanopi) · 个人维护 · 中文 README

**面向老旧/低配 Linux 机器的 ~4 MB Rust 编码 agent CLI**

单二进制 Rust 编写的终端编码 agent，无需 Node 或 Python 运行时，静态链接后约 4 MB。支持 OpenAI 与 Anthropic 两种 API 协议接入，提供流式工具调用（read/write/edit/bash）、JSONL 会话持久化、ratatui TUI 界面、Agent Skills 加载与 Claude Code 风格的 hooks。工作流层面支持并行 agent 委派、任务链、模型加权路由、看门狗与后台任务，会话可恢复或分叉。预编译二进制覆盖 x86_64/arm64 Linux（musl 静态）、macOS Apple Silicon 与 Windows；Android 无官方二进制，需 NDK 源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一静态 Rust 二进制，约 4 MB，无需 Node/Python 运行时
- 流式工具调用（read/write/edit/bash）与 JSONL 会话持久化
- 支持并行 agent、模型加权路由、看门狗与后台任务
- Agent Skills 加载与 Claude Code 风格 hooks，ratatui TUI

## 适用场景

- 在树莓派等低配 Linux 设备上运行终端编码 agent
- 并行委派多个 agent 任务并跟踪进度
- 跨重启恢复或分叉历史编码会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An independent, lightweight terminal coding agent built as a single Rust binary. No Node or Python runtime required.
> L118: |`--base-url`|`https://api.openai.com/v1`|OpenAI-compatible API root|

## 星数曲线

```mermaid
xychart-beta
    title "ChrisZhangJin/nanopi 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-13", "2026-12-30"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-01 30 → 2026-12-30 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fa205720f1d1` · [字段定义](../../DATASET.md)*
