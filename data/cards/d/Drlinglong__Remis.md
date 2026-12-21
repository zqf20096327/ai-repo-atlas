# Drlinglong/Remis

⭐ 31 · Python · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Drlinglong/Remis) · [官网](https://drlinglong.github.io/Remis/) · 个人维护 · 中文 README

**面向游戏 mod 翻译者的 AI 桌面本地化工作站**

Remis 是一款 Windows 桌面应用（Tauri 2 + React + FastAPI + SQLite），用于将游戏 mod 的本地化文件导入为项目并完成翻译：支持 Victoria 3、Stellaris、EU4、HOI4、CK3、EU5、Surviving Mars 等游戏格式，提供格式校验、术语表管理、增量更新（仅翻译变更行）、人工对照审校与一键部署翻译 mod。推理可接本地模型或云端 API；另提供 localhost Agent API 与 Remis Copilot，由 Codex/Claude Code 等外部 agent 经审批门控执行工作流。项目与翻译历史保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Paradox 系游戏及 Surviving Mars 的格式导入、校验与翻译 mod 构建
- 增量翻译：mod 更新时检测变更、复用已批准译文与翻译记忆
- 多级术语表（全局/游戏/项目）与变量、颜色标签校验
- localhost Agent API + 审批门控：外部 agent 只读检查、计划后需用户批准才执行

## 适用场景

- 把喜爱的外文 mod 翻译成自己的语言并安装
- mod 更新后只补翻变更行，保留既有校对成果
- 统一 mod 中人名、地名、派系的译名
- 让 AI agent 检查更新差异并在批准后执行翻译计划

## 场景标签

 · 领域:游戏工具/本地化

## 证据(README 行号)

> L7:  Found a mod you love that isn’t available in your language? Import its folder into Remis to translate it.
> L8:  Remis applies your glossary, checks variables and formatting, and reuses your work after each update.
> L109: |**Provider-flexible inference**|Use Gemini, OpenAI, Anthropic, DeepSeek, Grok, Qwen, NVIDIA NIM, Ollama, LM Studi

## 星数曲线

```mermaid
xychart-beta
    title "Drlinglong/Remis 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-03", "2026-12-21"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-11-22 29 → 2026-12-21 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f539c09648be` · [字段定义](../../DATASET.md)*
