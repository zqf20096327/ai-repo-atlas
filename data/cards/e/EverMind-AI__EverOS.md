# EverMind-AI/EverOS

⭐ 14,198 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/EverMind-AI/EverOS) · [官网](https://evermind.ai/everos) · 组织维护 · 中文 README

**为 AI Agent 提供共享本地 Markdown 长期记忆的运行时**

以本地 ~/.everos/ 下的真实 .md 文件为存储的 Agent 共享长期记忆运行时，通过插件或 MCP 服务器接入 Claude Code、Codex、OpenClaw 等 31 个客户端，使不同 Agent 间可共享用户偏好、技能与知识；支持多模态输入（图片/PDF/音频/Office），检索依赖可选的 embedding 与 rerank 配置，零外部数据库服务器（内嵌 SQLite 与 LanceDB），Apache-2.0 许可，Python 3.12+ 运行，亦可连接云托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.9 天,年发版 19,9 位贡献者
- 涨星:近 1 天 **+18**(自 20261016 起算)
- 安装:pypi 包 `everos` 月下载 20,408
- 平台:— · 协议:MCP

## 能力要点

- 记忆以本地 Markdown 文件存储，可用 VS Code/Obsidian/Git 查看与版本管理
- 通过插件/MCP 接入 31 个 Agent 宿主，跨 Agent 共享记忆
- 支持多模态输入：图片、PDF、音频、Office 文档
- 内嵌 SQLite 与 LanceDB，无外部数据库服务器依赖

## 适用场景

- 让多个编码 Agent 共享项目决策与上下文记忆
- 为声纹会议室、智能座舱、智能眼镜等共享设备提供跨会话记忆
- 本地自托管构建 Agent 记忆后端

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: EverOS: shared, local-first Markdown memory for every AI agent
> L13:  Real Markdown files on your disk — not a database black box, not a virtual filesystem.
> L114: Self-host locally with **Python 3.12+** and one LLM API key (defaults to OpenRouter; supports any OpenAI-compatibl
> L207:  EverOS (this repo) Local-first, Markdown-native long-term memory runtime for agents and devices.

## 星数曲线

```mermaid
xychart-beta
    title "EverMind-AI/EverOS 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 13994 --> 14216
    line [14012, 14015, 14019, 14027, 14033, 14038, 14045, 14049, 14054, 14059, 14064, 14081, 14087, 14085, 14091, 14097, 14088, 14102, 14109, 14111, 14114, 14119, 14126, 14133, 14152, 14165, 14198]
```

2026-11-27 14,012 → 2026-12-26 14,198（+186）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `acfe41304925` · [字段定义](../../DATASET.md)*
