# pardnchiu/Agenvoy

⭐ 738 · Go · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/pardnchiu/Agenvoy) · [官网](https://agenvoy.com/) · 个人维护 · 中文 README

**本地常驻 AI agent harness：一句话生成工具并共享给其他 agent**

以单个 Go 二进制运行的本地守护进程，将对话转为可执行工作：自动检测能力缺口，调用无密钥公共 API 或自行编写脚本工具并在沙箱测试后复用；内置 MCP 服务器/客户端，可与 Claude Code、Codex 等 agent 共享工具库。支持按任务路由多模型、一句话创建 cron 定时任务、三层记忆、7 个生命周期钩子、语音交互与文件问答，数据保存在本机 SQLite。安装脚本覆盖 macOS/Linux，Windows 经 WSL，Android 经内置终端或 Termux+Ubuntu。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动生成并沙箱测试工具，存入跨 agent 共享的工具库
- 内置 MCP 服务器与客户端（stdio/HTTP，含 OAuth）
- 11 家供应商单接口路由 + 任意 OpenAI 兼容端点，可接 Ollama/LM Studio
- 41 个内置工具、三层记忆、7 个生命周期钩子、密钥脱敏

## 适用场景

- 在本地机器上让 agent 查询实时数据并完成多步任务
- 一句话把重复工作（如每天早上报股价）变成定时任务
- 让 Claude Code/Codex 复用同一套沙箱工具库
- 通过 Telegram/Discord 从外部访问本地 agent

## 场景标签

`AI 助手` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L105: Agenvoy is a Taiwan-developed AI Agent Harness by Pardn Chiu, built to turn conversation into completed work on yo
> L224: OpenClaw, Hermes Agent, DeepSeek Harness and pi are TypeScript or Python projects; Agenvoy's core is a single Go b
> L229: |MCP server & client|Shares every sandboxed tool with Claude Code, Codex and any MCP client; calls external MCP se

## 星数曲线

```mermaid
xychart-beta
    title "pardnchiu/Agenvoy 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 595 --> 751
    line [608, 615, 618, 621, 624, 628, 634, 642, 662, 671, 679, 690, 693, 697, 695, 699, 684, 688, 693, 700, 710, 716, 724, 729, 738]
```

2026-11-17 608 → 2026-12-16 738（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e8eb653b25c9` · [字段定义](../../DATASET.md)*
