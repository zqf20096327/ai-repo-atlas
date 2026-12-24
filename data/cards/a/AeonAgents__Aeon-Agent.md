# AeonAgents/Aeon-Agent

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/AeonAgents/Aeon-Agent) · 个人维护 · 中文 README

**开源个人 AI agent：任务持久化、数据自有、结果可验证**

以 Node.js/TypeScript 为核心的个人 AI agent，围绕连续性、数据归属与可验证性设计：任务状态存于 SQLite，带租约与检查点，进程崩溃后可从上次检查点恢复；计划-执行循环由模型驱动，默认拒绝写入策略，命令仅在无网络的 Docker 容器内执行，完成与否以真实世界文件/HTTP 核验。当前为 Phase 1，云运行时与设备连续性尚未实现。UI 用 Kotlin/Compose 构建，覆盖 Windows、Web 与 Android。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务持久化于 SQLite，租约+围栏令牌防止双进程冲突
- 模型驱动 plan→act 循环，逐步检查点与退避重试
- 支持 Ollama、llama.cpp server、OpenAI 兼容 API 与 K-EXAONE
- 遵循 Agent Skills 规范，脚本运行需逐次批准

## 适用场景

- 本地运行个人 AI agent 处理文件与定时任务
- 在手机上直接运行 agent（Android 内嵌 Node.js）
- 需要结果可核验而非仅模型口头确认的任务执行

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: An open-source personal AI agent built around four ideas: **continuity** (work survives restarts and, later, moves b
> L17: - Model providers: K-EXAONE 2.5 via the official EXAONE API Platform, Ollama, llama.cpp server, any OpenAI-compatib

## 星数曲线

```mermaid
xychart-beta
    title "AeonAgents/Aeon-Agent 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cb76447c16a9` · [字段定义](../../DATASET.md)*
