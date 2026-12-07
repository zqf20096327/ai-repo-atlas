# BigJk/snd

⭐ 679 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/BigJk/snd) · [官网](https://sales-and-dungeons.app/) · 个人维护

**为 D&D/TTRPG 主持人生成热敏打印小抄与道具**

Sales & Dungeons 是一个跨平台桌面/无头应用，将热敏打印机用作跑团工具：用 HTML+CSS+Nunjucks 编写模板，经 Chrome 转为图片，再转 ESC/POS 指令发送到打印机，可打印魔法物品、法术、信件、角色卡等。支持多种打印连接方式（USB、CUPS、串口、TCP）、随机生成器、外部数据源（Open5e）导入，并提供可选的 LLM 功能：按提示词生成/翻译条目、在模板中执行 AI 提示，支持 OpenAI、OpenRouter 及兼容 OpenAI API 的本地端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTML+Nunjucks 模板渲染为图片并通过 ESC/POS 打印
- 支持 Windows/Mac/Linux/树莓派/Android 多平台
- 多种打印连接方式：USB 直印、CUPS、串口、TCP/Wi-Fi
- 可选 LLM：提示词生成与翻译条目，支持本地 LLM（如 LM Studio）

## 适用场景

- 在跑团桌上即时打印道具信件、法术卡和怪物卡片
- 为玩家生成小型角色卡作为 DM 笔记
- 用 AI 按提示词生成并翻译打印条目

## 场景标签

 · 领域:游戏工具/桌面应用

## 证据(README 行号)

> L8: **Sales & Dungeons** — Thermal Printer as D&amp;D Utility.
> L50: - AI LLM Support (OpenAI, OpenRouter, Custom Local)
> L107: At the moment Sales & Dungeons only supports the ESC/POS (Epson Standard Code) control codes, which is still one o

## 星数曲线

```mermaid
xychart-beta
    title "BigJk/snd 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 673 --> 680
    line [674, 679, 679]
```

2026-11-07 674 → 2026-12-07 679（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ebee65adf0fc` · [字段定义](../../DATASET.md)*
