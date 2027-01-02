# sssjjy/dsh-agent-cockpit

⭐ 12 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/sssjjy/dsh-agent-cockpit) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的多智能体贾维斯控制工作台插件**

DSH（DeepSeek Harness）宿主的插件包，将中枢任务调度（SQLite 任务中枢、定时任务、入站消息落卡）、脑图工作台与 JARVIS 3D 调度控制台、分层项目记忆（全局/项目日志/KEY 记忆）与目录作用域技能发现整合为单库零外部依赖插件。依赖 DSH ≥ 0.2.2-rc.3 与 Node.js ≥ 22.5；Windows 完整支持，macOS/Linux 核心功能可用但目录选择对话框仅限 Windows。内置记忆插件可一键停用，并附带独立 MCP Server 供外部客户端共享记忆库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JARVIS 3D 四层轨道控制台，支持多任务并发追踪与 4 套主题皮肤
- IDF 关键词召回 + MEMORY.md 索引的中枢任务智能归口
- 分层项目记忆可独立停用，附带独立 MCP Server
- 工作区级 .scoped-skills 隔离技能发现

## 适用场景

- 在 DSH 宿主中可视化编排与追踪多个 Agent 任务
- 用脑图与 3D 控制台管理多工作区项目结构
- 为多个 ACP/MCP 客户端共享同一份分层记忆库

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **DSH Agent Cockpit** 是面向 DeepSeek Harness (DSH) 的一体化多智能体贾维斯控制工作台插件，将 **中枢任务调度（hub）**、**脑图工作台与 JARVIS 3D 控制台（board）*
> L45: - **开箱即用，单库单包**：安装单个插件即可同时获得脑图工作台、JARVIS 3D 控制台、任务中枢（SQLite）、分层项目记忆与 `.scoped-skills` 作用域技能发现。
> L73: - **DeepSeek Harness (DSH)**：`>= 0.2.2-rc.3`（使用 `settings.section` 设置页分区 API）

## 星数曲线

```mermaid
xychart-beta
    title "sssjjy/dsh-agent-cockpit 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 5, 7, 12, 12]
```

2026-12-26 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `93c9a2810f43` · [字段定义](../../DATASET.md)*
