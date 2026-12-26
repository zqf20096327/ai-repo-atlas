# brant-ruan/lantai

⭐ 9 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/brant-ruan/lantai) · [官网](https://lantai.wohin.me) · 个人维护 · 中文 README

**面向 AI agent 用户的本地日志应用：汇总 agent 会话草拟日报/周报**

macOS 桌面应用（Rust + Tauri），读取本机 Claude Code、Codex CLI、Antigravity、DeepSeek Harness、WorkBuddy、OpenCode 等 agent 的会话文件，经适配器统一为 SQLite 中间表示，由用户配置的模型按项目草拟日报、周报与月报，每个要点带可校验的会话锚点。用户在独立笔记层补充人工内容，重新生成不覆盖人工文字。本地运行，敏感信息在入库与送模型前两次脱敏，API key 存 macOS Keychain，不含模型，需自行接入 OpenAI 兼容 API 或 Claude Code/Codex CLI。当前为 beta，版本升级可能带破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 6 种 agent 的本地会话文件并统一为 SQLite 中间表示
- 报告要点带锚点，程序校验并丢弃模型编造的锚点
- 生成前脱敏两次，API key 存 Keychain，支持本地模型不外传数据
- 生成时以最小工具模式运行 CLI，不保存会话

## 适用场景

- 每天回顾多个 coding agent 完成的工并写工作日志
- 把分散在各 agent 会话里的工作整理成项目维度的周报月报
- 本地保留 agent 工作记录且敏感信息不外泄

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Lantai reads the sessions your agents leave on your machine and drafts daily, weekly and monthly reports,
> L56: Each session is condensed into a cached digest, and the model drafts the report by project: key points first, detai
> L110: ||Option|What you need|Redacted session text goes to|

## 星数曲线

```mermaid
xychart-beta
    title "brant-ruan/lantai 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-18", "2026-12-26"]
    y-axis "stars" 7 --> 10
    line [8, 9, 9]
```

2026-12-09 8 → 2026-12-26 9（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `5f2f0bd8015e` · [字段定义](../../DATASET.md)*
