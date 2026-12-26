# perplexityai/perplexity

⭐ 158 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/perplexityai/perplexity) · [官网](https://www.perplexity.ai) · 组织维护

**从终端启动和操控 Perplexity Computer 云端 agent 的 CLI 客户端**

本仓库存放 Perplexity CLI 的文档与 issue 跟踪，不包含 CLI 源码。CLI 用于在终端、脚本或 CI 中启动、跟随和引导 Perplexity Computer 会话，agent 本体运行在 Perplexity 云端；用户可选择 shell 与文件工具的执行位置：本地设备、已连接的其他设备或 Perplexity Cloud。支持 macOS/Linux/Windows 多架构安装脚本、设备后台连接（perplexity connect）、无头 exec 自动化、AGENTS.md 指令文件、skills/plugins/MCP 扩展机制，以及与 Claude Code 和 Codex 的迁移与兼容。使用需 Perplexity Pro/Max/Enterprise 账户并消耗 Computer credits；CLI 软件本身为专有软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从终端、脚本或 CI 启动/跟随/引导 Perplexity Computer 会话，agent 在云端运行
- perplexity connect 将多台设备后台接入账户，跨桌面/web/终端切换工具执行位置
- 支持无头 exec（NDJSON 输出、退出码）、定时自动化与 AGENTS.md/skills/plugins/MCP 扩展
- 提供与 Claude Code 和 Codex 的迁移映射及兼容机制

## 适用场景

- 在终端里让云端 agent 完成编码、研究或自动化任务
- 把构建服务器或 VM 连入账户，从任意设备指派工具执行位置
- 在 CI/脚本中无头运行 agent 会话并解析结构化输出
- 从 Claude Code 或 Codex 迁移到 Perplexity CLI

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: The Perplexity CLI (`perplexity`) starts, follows, and steers Perplexity Computer sessions from a terminal, a script
> L9: This repository holds the CLI's documentation and issue tracker. It doesn't contain the CLI's source code.
> L113: - Hooks and compatibility: Claude Code and Codex compatibility, and alternatives to hooks

## 星数曲线

```mermaid
xychart-beta
    title "perplexityai/perplexity 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 173
    line [3, 46, 65, 73, 84, 89, 98, 126, 158]
```

2026-12-18 3 → 2026-12-26 158（+155）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f53c91d58b15` · [字段定义](../../DATASET.md)*
