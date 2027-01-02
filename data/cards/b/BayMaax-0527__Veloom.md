# BayMaax-0527/Veloom

⭐ 13 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BayMaax-0527/Veloom) · [官网](https://baymaax-0527.github.io/Veloom/) · 个人维护 · 中文 README

**面向个人用户的本地优先桌面 Agent 工作台与主动助理**

基于 Electron 的本地优先桌面 Agent 工作台，将主动助理 Loomi、多引擎对话（ACP 接入本机官方 CLI 与直连 OpenAI 兼容/Anthropic/Gemini API）、全格式文件空间与画布、统一插件工作台（Agent Skills/MCP/CLI 连接器）与项目级 Cron 定时任务整合于一体。记忆与上下文保存在本机 SQLite（WAL+FTS5）；所有外部写入与外发操作遵循默认只读、人工审阅、明示授权流程。需 Node.js ≥24 与至少一项推理后端，当前版本 0.1.0-alpha.1，采用 AGPL-3.0 并提供商业授权渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Loomi 主动助理：一事一主卡，改动预览审阅后签发执行
- 平等接入官方 CLI（ACP）与 OpenAI 兼容/Anthropic/Gemini 直连 API
- 统一管理 Agent Skills、本地/远程 MCP（PKCE OAuth）与 CLI 连接器
- 本地 SQLite+FTS5 证据化记忆，系统废纸篓清理、零永久删除

## 适用场景

- 在一个桌面应用里管理多个 AI 引擎的项目对话与文件工作台
- 让主动助理只读梳理工作动态并在审阅后执行外发操作
- 统一管理 SKILL.md 技能目录与本地/远程 MCP 服务
- 按 Cron 时间表运行无人值守的巡检、周报或归档任务

## 场景标签

`AI 助手` `Agent 框架` `Agent 记忆` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L16: Veloom 将**主动助理 Loomi（脉络）**、**多引擎深度对话**、**全格式文件空间与画布**、**统一插件工作台**与**定时自动化**整合在同一个 Electron 桌面应用中。所有记忆与工作上下文保存在本机 SQ
> L64: ### 2. 多引擎平等对话（ACP + 直连 API）
> L109: - 至少一项可用推理后端：本机官方 CLI（如 `codex`、`claude`、`agy` 等）或任意 OpenAI 兼容 / Anthropic / Gemini API Key

## 星数曲线

```mermaid
xychart-beta
    title "BayMaax-0527/Veloom 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 14
    line [3, 9, 10, 11, 12, 13, 13]
```

2026-12-19 3 → 2027-01-02 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `785366894b43` · [字段定义](../../DATASET.md)*
