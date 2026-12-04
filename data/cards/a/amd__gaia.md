# amd/gaia

⭐ 1,668 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/amd/gaia) · [官网](https://github.com/amd/gaia) · 组织维护

**为开发者提供在 AMD Ryzen AI 上本地运行 AI agent 的 SDK 与工具**

GAIA 是 AMD 开源的 agent 工厂，提供 Python/C++ 两套 agent harness（gaiapy/gaiacpp）、SDK 基类、技能系统（SKILL.md）、评测与自动修复循环（gaia eval agent --fix）。内置旗舰 GAIA agent 覆盖对话、文档、数据、网页、记忆与技能，配套桌面应用与终端 UI，支持 RAG 文档索引、Whisper/Kokoro 语音、Qwen3-VL 视觉抽取与 MCP 外接工具。默认本地推理，依赖 Lemonade Server，可选 Fireworks AI/AMD LLM Gateway 云端聊天；硬件要求 AMD Ryzen AI 处理器（macOS 为 Apple Silicon）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent SDK 与 C++17 移植框架，支持嵌入原生应用
- gaia eval agent --fix 自动修补失败评测场景
- RAG 支持 50+ 文件格式的索引与语义检索
- SKILL.md 无代码扩展 agent 能力

## 适用场景

- 在 Ryzen AI PC 上离线部署本地 agent
- 为医疗、金融等场景构建隐私优先的 agent 应用
- 用 SDK 快速组合技能与工具开发自定义 harness

## 场景标签

`Agent 框架` `模型评测` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L14: **GAIA** is AMD's open-source agent factory. It uses coding-agent skills, evals and an auto-fix loop to improve and
> L62: - **Agent SDK** — Base class with tool orchestration, state management, and error recovery

## 星数曲线

```mermaid
xychart-beta
    title "amd/gaia 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1590 --> 1675
    line [1601, 1604, 1597, 1617, 1620, 1621, 1623, 1624, 1625, 1626, 1628, 1632, 1633, 1632, 1633, 1639, 1661, 1666, 1668]
```

2026-11-01 1,601 → 2026-12-04 1,668（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a889ed68e046` · [字段定义](../../DATASET.md)*
