# Hive-Academy/PtahCode

⭐ 39 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hive-Academy/PtahCode) · [官网](https://ptah.live) · 组织维护 · 中文 README

**给开发者编排多个编程 CLI/模型会话的 Electron 桌面控制台**

PtahCode 是一个面向开发者的 Electron 桌面应用（含 Windows/macOS/Linux 下载），把本机已安装的编程 CLI（claude、codex、copilot 等）与 API 提供方接入统一的会话面板。核心机制包括：仓库索引与本地项目记忆（BM25+向量检索融合）、基于任务分类与 90 天历史评分的多厂商路由、子会话/CLI lane 编排、成本与计划窗口门控、以及通过 Telegram/Discord/Slack 网关的远程控制。主聊天运行时依赖 Claude 或 Codex，语音需另行配置 STT/TTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多厂商编排：任务分类+决策模型+90 天本地评分矩阵决定路由
- 每工作区会话面板，最多 20 个会话块、9 个并发运行
- 本地项目记忆：BM25 与向量检索融合，数据留在本机
- 支持 Telegram/Discord/Slack 网关与本地定时任务

## 适用场景

- 在桌面上统一管理多个编程 agent 会话并分派后台任务
- 按任务类型自动路由到不同模型/CLI 执行代码工作
- 通过手机消息网关远程接管或审批 agent 操作
- 追踪各会话、模型、agent 的 token 与成本

## 场景标签

`编码 Agent` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L36: - **Two main-chat runtimes.** Claude’s agent runtime, or Codex through the app-server protocol. Background work can
> L67: - **CLI lanes.** Supervised processes include `claude`, `codex`, `copilot`, `cursor`, `antigravity`, `opencode`, `g
> L41: PtahCode indexes the repository, keeps decisions after the chat ends, and runs specialized agents against that map.

## 星数曲线

```mermaid
xychart-beta
    title "Hive-Academy/PtahCode 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-28", "2027-01-01"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 39, 39]
```

2026-12-03 35 → 2027-01-01 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `13a9b140f292` · [字段定义](../../DATASET.md)*
