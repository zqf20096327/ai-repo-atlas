# JelmerBouma1985/fm-ai-assistent

⭐ 18 · Java · 推送 2026-12-18 · [GitHub](https://github.com/JelmerBouma1985/fm-ai-assistent) · [官网](https://fmaiassistant.com) · 个人维护

**读取 FM27 存档内存并提供 AI 球探与战术建议的本地助手**

面向 Football Manager 2027 玩家的本地伴随应用：直接从内存读取已加载的存档，提供球员/职员/俱乐部/赛事的检索与属性、合同、负荷、伤病风险等字段浏览；内置 AI 聊天界面，可接入本地 Codex/Antigravity/GitHub Copilot 或 OpenRouter 获取招募、阵容与战术建议，并支持写入 FM 球探报告。应用自带嵌入式 PostgreSQL，无需单独安装；Windows/Linux x64 提供桌面版、原生镜像与 JAR 三种发行形式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取 FM27 内存数据生成可浏览的球员/职员快照
- 内置 AI 聊天，支持本地 Codex/Antigravity/GitHub Copilot 与 OpenRouter
- 可批量生成球探报告并写入 FM 的 Scout Reports 列表
- 嵌入式 PostgreSQL 自动启动，无需单独安装数据库

## 适用场景

- 从内存读取存档数据并检索比较球员、职员与俱乐部
- 向 AI 助手询问招募、阵容与战术建议
- 批量生成球探报告并写入游戏内球探中心
- 在 Linux/Wine/Proton 环境下伴随 FM27 使用

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: FM AI Assistent is a local companion app for **Football Manager 2027** on Windows 11 and Linux.
> L18: - ask an AI assistant for recruitment, squad and tactical advice;
> L111: The embedded chat supports locally installed **Codex**, **Antigravity** and **GitHub Copilot**, plus **OpenRouter*

## 星数曲线

```mermaid
xychart-beta
    title "JelmerBouma1985/fm-ai-assistent 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-25", "2026-12-27"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 17, 18, 18]
```

2026-11-28 14 → 2026-12-27 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f8fbdf35e33a` · [字段定义](../../DATASET.md)*
