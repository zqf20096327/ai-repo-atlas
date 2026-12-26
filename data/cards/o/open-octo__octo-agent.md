# open-octo/octo-agent

⭐ 172 · Go · MIT · 推送 2026-12-23 · [GitHub](https://github.com/open-octo/octo-agent) · [官网](https://octo-agent.dev/) · 组织维护 · 中文 README

**单二进制自托管 AI agent：本地运行模型接入与编码/助理任务**

以单个约 40MB Go 二进制分发的自托管 AI agent，内置 shell、文件读写、搜索、MCP 服务器、skills 与子 agent，默认启用无需配置。通过 OpenAI/Anthropic 协议兼容端点接入任意模型（DeepSeek、Kimi、Qwen、Anthropic、OpenAI 等），数据与服务器保留在用户本机，零遥测。同一二进制提供八个入口：TUI、CLI、Web、桌面、IM 桥、VS Code、Obsidian、移动端（开发者预览）。带硬编码危险命令拒绝、回收站备份与可选 OS 级沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 ~40MB Go 二进制，无 Node/Python/Ruby 依赖树
- 八个接口：TUI、CLI、Web、桌面、IM、VS Code、Obsidian、移动端
- 原生支持 OpenAI/Anthropic 兼容端点，按 provider 调优 prompt 缓存
- SKILL.md 格式兼容 Claude Code，可复用 ~/.claude/skills

## 适用场景

- 在终端或手机上运行本地编码 agent 完成改代码跑测试的任务
- 通过微信/飞书/Telegram 连接自托管助理处理日常事务
- 不想数据出本机的前提下自建 agent 服务

## 场景标签

`编码 Agent` `聊天机器人` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **An open-source, single-binary, self-hosted AI agent.**
> L33: - **Model choice stays yours**: any OpenAI / Anthropic protocol-compatible endpoint is supported natively; no vendo
> L35: - **Everywhere you are**: the same binary serves eight entry points — TUI, CLI, web, desktop, IM, editor extensions

## 星数曲线

```mermaid
xychart-beta
    title "open-octo/octo-agent 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 155 --> 173
    line [156, 157, 159, 160, 159, 160, 163, 165, 164, 165, 166, 167, 169, 170, 172, 172]
```

2026-11-27 156 → 2026-12-26 172（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5c1b18428c28` · [字段定义](../../DATASET.md)*
