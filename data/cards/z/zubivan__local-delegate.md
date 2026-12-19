# zubivan/local-delegate

⭐ 7 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/zubivan/local-delegate) · 个人维护

**让 Claude Code 把杂活委派给本地 Ollama 模型的 Rust 工具**

ldg 是单一 Rust 二进制，同时作为 MCP 服务器与 CLI：向 Claude Code 提供 local_ask/local_task/batch/handoff 等工具，把读取大文件、机械改码、跑测试等任务转给本机 GPU 上经 Ollama 运行的模型。任务在 OS 沙箱（macOS Seatbelt / Linux bubblewrap）中执行且不接触凭据，批量任务各自独立 git 分支并可声明依赖，机器级 GPU 队列避免多会话互相驱逐模型。安装脚本会注册 MCP 服务器、技能与守卫钩子；要求 Apple silicon 或 Linux、Ollama 与 Claude Code，默认模型约 23 GB 显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP 工具 local_ask/local_task 与 CLI 共享同一 Rust 二进制
- 批量任务按 git 分支隔离、可声明依赖，handoff 支持会话结束后无人值守运行
- OS 沙箱（Seatbelt/bubblewrap）且拒绝在沙箱不可用时启动 worker
- 机器级 GPU 队列统一排队本地推理

## 适用场景

- 让本地模型完成读大文件、机械改动、修测试等低价值耗token任务
- 批量给多个模块写测试并按分支验证合并
- 离开会话后无人值守执行写好的计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **ldg** lets Claude Code hand work to a model running on your own GPU through Ollama.
> L44: ldg is a single Rust binary. As an MCP server (`ldg mcp`) it gives Claude Code its tools; as a CLI it runs

## 星数曲线

```mermaid
xychart-beta
    title "zubivan/local-delegate 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-14 7 → 2026-12-19 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `053342cf1713` · [字段定义](../../DATASET.md)*
