# BigJk/snd

⭐ 681 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/BigJk/snd) · [官网](https://sales-and-dungeons.app/) · 个人维护

**为 TTRPG 主持人把热敏打印机变成手持出牌工具**

桌面/无头应用，用于为 D&D 等 PnP 桌游生成可打印的手册页、速查表、道具卡等内容：通过 Nunjucks 模板（HTML+CSS）渲染条目，经 Chrome Debug Protocol 转为图片，再转成 ESC/POS 指令发送至热敏打印机。支持多平台安装包、Docker 无头版与 Web 界面访问，可接入 Open5e 数据源、导入 CSV/FoundryVTT 等数据，并提供可选的 LLM 生成与翻译条目功能（OpenAI、OpenRouter 或本地端点）。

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

- Nunjucks 模板系统（HTML+CSS）自定义打印内容
- 多种打印机连接方式：USB/CUPS/串口/TCP 网络打印
- 仅支持 ESC/POS 控制码的热敏打印机
- 可选 LLM 按提示生成或翻译条目，模板内可执行 AI 提示

## 适用场景

- 在跑团桌上即时打印魔法物品、法术或信件道具
- 打印玩家角色卡作为 DM 笔记
- 从 Open5e 等外部数据源快速取用 SRD 怪物与法术数据

## 场景标签

 · 领域:桌面游戏/工具

## 证据(README 行号)

> L8: **Sales & Dungeons** — Thermal Printer as D&amp;D Utility.
> L50: - AI LLM Support (OpenAI, OpenRouter, Custom Local)
> L110: At the moment Sales & Dungeons only supports the ESC/POS (Epson Standard Code) control codes, which is still one o

## 星数曲线

```mermaid
xychart-beta
    title "BigJk/snd 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 678 --> 682
    line [679, 680, 681, 681]
```

2026-11-26 679 → 2026-12-25 681（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `656e662650b4` · [字段定义](../../DATASET.md)*
