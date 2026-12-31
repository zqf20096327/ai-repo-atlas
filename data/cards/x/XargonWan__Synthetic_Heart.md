# XargonWan/Synthetic_Heart

⭐ 122 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/XargonWan/Synthetic_Heart) · [官网](https://synthetic-heart.github.io/) · 组织维护 · 中文 README

**跨平台持久化 AI 人格伴侣应用：记忆、情感与插件式行动**

Synthetic Heart (SyntH) 是一个 FOSS 应用与框架，用于创建可跨 Discord、Telegram、Matrix、WebUI 等平台跟随用户的持久化 AI 人格。人格、记忆与状态存于数据库而非单次 LLM 会话，可在无交互时持续运行；核心保持精简，其余功能（界面、引擎、VRM 渲染、游戏适配器等）均以扩展形式从 WebUI 或 mod.io 安装。引擎支持云端 API 与自托管后端热切换，内置语音、听觉、视觉子系统与带工具调用的 Agent 运行时，双向兼容 OpenAI API。提供面向中国用户部署的情感子系统合规开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人格与记忆持久化于数据库，跨会话保持连续性
- 插件式架构：扩展独立进程运行，经版本化权限检查 API 访问核心
- Vox/Auris/Iris 语音、听觉、视觉子系统热切换
- 双向 OpenAI 协议兼容与双向 MCP 支持

## 适用场景

- 在 Discord/Telegram 上养一个有持久记忆的数字伙伴
- 用自托管模型驱动自己的 AI 人格以掌控数据
- 通过 mod.io 扩展为 SyntH 添加界面与游戏适配器
- 面向中国用户部署时一键关闭情感子系统以满足合规

## 场景标签

`AI 助手` `聊天机器人` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Synthetic Heart (SyntH) is a FOSS application and framework that helps you create and meet a persistent AI persona,
> L20: A SyntH isn't just a prompt-driven chatbot. Their identity, memories and personality live in the database instead o
> L23: Synthetic Heart is **fully pluggable**: the Core stays small (message chain, Cortex, memory, G.R.I.L.L.O., SOUL, th

## 星数曲线

```mermaid
xychart-beta
    title "XargonWan/Synthetic_Heart 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 113 --> 123
    line [114, 115, 116, 117, 119, 120, 121, 122, 122]
```

2026-12-02 114 → 2026-12-31 122（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `60d2f11a8ca8` · [字段定义](../../DATASET.md)*
