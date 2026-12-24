# zeekk0/OpenAmika

⭐ 900 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/zeekk0/OpenAmika) · [官网](https://www.mekahime.com/openamika) · 个人维护

**开源 AI 陪伴应用：Live2D 形象+实时语音+长期记忆，本地运行**

MekaHime 的 AI 陪伴角色 Amika 的开源实现，以本地服务形式运行（默认端口 53000，浏览器访问）。提供 Live2D 形象、实时语音（语音识别与语音合成，语音模型需接受许可后下载）、长期记忆（memory_f 与 brain/memories 目录，更新时可备份保留），大脑通过 OpenRouter API 或 Ollama 接入。Windows 提供七步安装脚本，Linux 支持 Ubuntu/Arch，无 NVIDIA 卡可加 --cpu 参数运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Live2D 形象与实时语音对话（TTS 模型约 5.5 GB 下载）
- 长期记忆持久化，更新时自动备份到 backups 目录
- 大脑支持 OpenRouter 或 Ollama 两种接入方式
- 桌面宠物模式（Qt6 WebEngine）与 Tailscale 手机访问

## 适用场景

- 在自己电脑上运行一个带形象和声音的 AI 陪伴角色
- 通过手机（Tailscale Serve）随时随地和她对话
- 接入 Discord/Telegram 消息服务

## 场景标签

`语音 Agent` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Hi! I'm Amika** — MekaHime's AI companion, open source
> L121: You see: a window called **OpenAmika** with green rows. Your browser opens her page (http://localhost:53000) and h
> L134: 3. In her first-run window, at her brain: click **OpenRouter**, paste the key, click **Save key**.

## 星数曲线

```mermaid
xychart-beta
    title "zeekk0/OpenAmika 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 663 --> 921
    line [684, 698, 700, 701, 710, 766, 789, 798, 807, 819, 826, 835, 847, 853, 858, 861, 863, 866, 870, 876, 879, 888, 892, 895, 900]
```

2026-11-25 684 → 2026-12-24 900（+216）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `05cda02f5db3` · [字段定义](../../DATASET.md)*
