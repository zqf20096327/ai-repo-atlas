# perplexityai/perplexity

⭐ 218 · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/perplexityai/perplexity) · [官网](https://www.perplexity.ai) · 组织维护

**从终端启动和管理 Perplexity Computer 云端 agent 会话的 CLI**

命令行工具，用于在终端、脚本或 CI 中启动、跟随和引导 Perplexity Computer 会话；agent 运行在 Perplexity 云端，其 shell 与文件工具可选择在本地设备、已连接的其他设备或 Perplexity Cloud 中执行。支持 `perplexity connect` 将设备注册到账户以供桌面端/网页端/其他终端调用，提供登录、doctor 诊断、自动更新、headless exec（NDJSON 输出）等机制。本仓库仅含文档与 issue tracker，不含源码；CLI 为专有软件，需 Perplexity Pro/Max/Enterprise 账户，按 Computer credits 计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在终端、脚本或 CI 中启动/跟随/引导 Perplexity Computer 会话
- shell 与文件工具可运行在本地设备、已连接设备或 Perplexity Cloud
- perplexity connect 将设备接入账户，供桌面/网页/终端多端调用
- 支持 Claude Code 与 Codex 的迁移与兼容，提供 llms.txt 文档索引

## 适用场景

- 在项目文件夹中用终端 UI 与云端 coding agent 交互
- 将构建服务器或 VM 连接为 agent 的执行设备
- 在 CI 中以 headless 方式运行自动化会话并解析 NDJSON 输出

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: The Perplexity CLI (`perplexity`) starts, follows, and steers Perplexity Computer sessions from a terminal, a script
> L9: This repository holds the CLI's documentation and issue tracker. It doesn't contain the CLI's source code.
> L16: The CLI runs on macOS (Apple silicon and Intel), Linux (x86_64 and ARM64), and Windows (x86_64 and ARM64). You need

## 星数曲线

```mermaid
xychart-beta
    title "perplexityai/perplexity 星数(近 15 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 239
    line [3, 46, 65, 73, 84, 89, 98, 126, 158, 168, 180, 207, 213, 218, 218]
```

2026-12-18 3 → 2027-01-02 218（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ebcd5c324e06` · [字段定义](../../DATASET.md)*
