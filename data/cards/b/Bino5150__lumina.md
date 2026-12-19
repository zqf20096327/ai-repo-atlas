# Bino5150/lumina

⭐ 211 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Bino5150/lumina) · 个人维护

**面向个人用户的本地优先桌面 AI 助手，强调记忆与工具执行**

本地优先的桌面 AI Agent 应用（Python/PySide6），围绕消费级硬件上的本地推理设计：多层持久记忆（MemPalace、Dreaming、上下文压缩）、语音克隆与本地 TTS、视觉与图像生成、浏览器伴侣、约 90 个内置工具与子 Agent 委派，并含软件工程 Agent（Git、测试执行、diff 审查）。LLM 层抽象出 14 个后端，可在设置中切换；安全模型基于 owner 标记与默认拒绝的工具档案。定位 power user 平台：需自备 GPU、可接受终端操作；macOS/Windows 兼容仍在测试阶段，当前为公开 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个可切换 LLM 后端，本地含 llama.cpp/LM Studio/Ollama/vLLM
- 多层持久记忆体系：MemPalace、Dreaming、/context reforge
- 约 90 个内置工具（全开 105 个），含软件工程 Agent 与沙箱代码执行
- Telegram/Discord 远程接入，安全模型按 owner/非 owner 分级

## 适用场景

- 在个人消费级 GPU 上运行完全本地的 AI 助手
- 让 Agent 处理软件工程任务：Git 工作树、测试与代码审查
- 通过 Telegram/Discord 在远程与本地 Agent 交互
- 自定义人设（JSON 导入导出）与克隆语音的个人陪伴助手

## 场景标签

`AI 助手` `Agent 记忆` `编码 Agent` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L24: - 🏠 100% local-first architecture
> L26: - 🔄 Runtime backend switching across 14 LLM backends
> L48: There are a lot of AI assistants out there. Most of them are wrappers — a chat box bolted onto an API call, themed 

## 星数曲线

```mermaid
xychart-beta
    title "Bino5150/lumina 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 193 --> 212
    line [195, 194, 195, 197, 196, 197, 199, 201, 202, 203, 205, 207, 209, 210, 211, 211]
```

2026-11-20 195 → 2026-12-19 211（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c18ee3e21260` · [字段定义](../../DATASET.md)*
