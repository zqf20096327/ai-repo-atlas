# perplexityai/perplexity

⭐ 84 · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/perplexityai/perplexity) · [官网](https://www.perplexity.ai) · 组织维护

**在终端/脚本/CI 中启动与操控 Perplexity Computer 云端 agent 会话的 CLI**

命令行工具，用于从终端、脚本或 CI 启动、跟踪和引导 Perplexity Computer 会话；agent 本身运行在 Perplexity 云端，其 shell 与文件工具可选择在本地设备、已连接的其他设备或 Perplexity Cloud 中执行。支持交互式终端 UI、无头 exec、设备后台连接（perplexity connect）、会话恢复/分叉、AGENTS.md 指令文件、Skills、插件、MCP 连接器与定时自动化。本仓库仅含文档与 issue 跟踪，不含源码；需要 Perplexity Pro/Max/Enterprise 账户。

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

- 会话可在终端 UI、脚本（headless exec/NDJSON）、CI 中运行
- shell 与文件工具可在本地设备、连接设备或 Perplexity Cloud 三处执行并随时切换
- 支持 AGENTS.md、Skills、插件、远程 MCP 服务器扩展
- 兼容 Claude Code 与 Codex 的迁移与 hooks 替代方案

## 适用场景

- 在终端里驱动云端 agent 完成编码、研究或自动化任务
- 把构建服务器/VM 作为连接设备供 agent 执行命令
- 在 CI 中以无头模式运行会话并处理 NDJSON 输出

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L7: The Perplexity CLI (`perplexity`) starts, follows, and steers Perplexity Computer sessions from a terminal, a script
> L68: |What it does|Runs Perplexity Computer sessions: coding, research, automations, connected devices|Returns Search AP
> L83: - Migrate from Claude Code and Codex: concept mapping and `perplexity computer import`

## 星数曲线

```mermaid
xychart-beta
    title "perplexityai/perplexity 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 92
    line [3, 46, 65, 73, 84]
```

2026-12-18 3 → 2026-12-22 84（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `b9659ce32a2c` · [字段定义](../../DATASET.md)*
