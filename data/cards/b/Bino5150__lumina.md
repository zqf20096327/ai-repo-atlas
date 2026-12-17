# Bino5150/lumina

⭐ 210 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Bino5150/lumina) · 个人维护

**本地优先桌面 AI Agent 应用：在消费级硬件上运行带持久记忆的智能体**

用 Python 从零编写的本地优先桌面 Agent 应用，基于 PySide6/Qt 构建 UI。提供约 90 个内置工具（可选项开启后达 105）、多层级持久记忆（含 Dreaming、上下文压缩与 Reforge 检查点）、可切换的 14 个 LLM 后端（运行时切换无需重启）、语音克隆与本地 TTS、图像生成与视觉、浏览器伴侣（在用户已登录的 Chrome 中受限导航）、Telegram/Discord 远程访问及 CLI 模式。默认拒绝（default-deny）安全模型、owner 标志与紧急联锁。需 GPU，作者在 4GB VRAM 的 Quadro T1000 上构建测试。状态为公测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 约 90 个内置工具（可选功能全开后 105 个），含软件工程 Agent（Git、worktree、结构化测试执行、diff 审查）
- 14 个可运行时切换的 LLM 后端，每个后端独立记忆上下文窗口与内存注入上限
- 多层级持久记忆：MemPalace、Dreaming、上下文压缩（实测减少 60–90% 活跃上下文）、FTS5 聊天检索
- Telegram（完全信任）与 Discord（沙盒）远程访问，沙盒代码执行

## 适用场景

- 在本地消费级硬件上运行不外发数据的 AI 助手
- 让 Agent 管理长期项目并执行软件工程任务
- 通过 Telegram/Discord 远程访问家中的 Agent
- 以自定义 persona 与克隆语音定制专属助手

## 场景标签

`AI 助手` `Agent 记忆` `编码 Agent` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L3: A full featured, powerful, and efficient local-first AI Agentic
> L24: - 🏠 100% local-first architecture
> L26: - 🔄 Runtime backend switching across 14 LLM backends

## 星数曲线

```mermaid
xychart-beta
    title "Bino5150/lumina 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 193 --> 211
    line [195, 194, 195, 197, 196, 197, 199, 201, 202, 203, 205, 207, 209, 210, 210]
```

2026-11-18 195 → 2026-12-17 210（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `be2838523953` · [字段定义](../../DATASET.md)*
