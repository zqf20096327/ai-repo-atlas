# rodrigonso/clippi

⭐ 5 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/rodrigonso/clippi) · 个人维护

**单二进制原生编码 agent：终端内 shell 优先的代码任务执行器**

用 C++23 编写的终端编码 agent，编译为无运行时依赖的单个原生二进制（约 1.5 MB），提供 shell 工具、跨轮持久 shell、可自编辑的上下文文件与每轮用量统计。沙箱机制按平台调用 Seatbelt（macOS）、Landlock（Linux）与受限令牌（Windows）。接入多家模型服务，支持 TUI、NDJSON 无头模式、可分支 JSONL 会话与 clippi_core SDK。公开 alpha 阶段，构建为未签名预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单原生二进制，无 JavaScript/Python 运行时依赖
- OS 级 shell 沙箱：Seatbelt/Landlock/受限令牌三平台实现
- 四类 wire 协议接入多家模型服务与自定义端点
- TUI、NDJSON JSON 模式、会话分支与 clippi_core SDK

## 适用场景

- 在终端里让 agent 执行代码修改与仓库检查任务
- 以 NDJSON 流方式将 agent 集成到脚本或流水线
- 对内存占用敏感的环境下运行编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A tiny, native C++23 coding agent for Windows, macOS, and Linux with a shell-first harness, OS sandboxing, and zero
> L32: - **Multi-provider, four wire protocols:** OpenAI, Anthropic, Gemini,
> L37: - **TUI, headless JSON, sessions & SDK:** full-screen TUI, `--mode json` NDJSON

## 星数曲线

```mermaid
xychart-beta
    title "rodrigonso/clippi 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-31 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `65ad1ec7b0cd` · [字段定义](../../DATASET.md)*
