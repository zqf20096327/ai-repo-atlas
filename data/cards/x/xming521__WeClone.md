# xming521/WeClone

⭐ 18,518 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/xming521/WeClone) · [官网](https://weclone.love) · 个人维护 · 中文 README

**用聊天记录构建个人 AI 分身的开源基础设施**

提供两条构建 AI 分身的路径：一是 WeClone Harness，通过 Codex 订阅或任意 OpenAI 兼容 API，从生活画像、说话风格、记忆与聊天记录生成回复，无需训练与 GPU；二是用 LoRA 在聊天记录上微调开源模型（默认 Qwen2.5-7B-Instruct，约 16GB 显存）。内置交互式生活画像（每条事实可溯源、可编辑）、179 项说话风格分析、MCP 接口供 Claude Code 等助手读取画像，默认加密本地存储并按隐私级别控制事实导出。经 AstrBot/LangBot 接入 Telegram、Discord、Slack、飞书等平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 1,14 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 安装:pypi 包 `main` 月下载 1
- 平台:WINDOWS · 协议:—

## 能力要点

- WeClone Harness：API 驱动的分身，无需训练或 GPU
- 生活画像按领域与主题组织，每条事实可溯源并逐条审阅
- 179 项说话风格特征分析（词汇、句法、语气、情感等十类）
- 通过 MCP 向个人助手开放画像，支持按领域与隐私级别授权

## 适用场景

- 用我的聊天记录打造一个说话像我自己的 AI 分身
- 让 Claude Code 等 AI 助手读取我的个人画像与记忆
- 把微调后的分身部署到 Telegram 等聊天平台
- 不训练模型、只用 API 就快速试出分身回复效果

## 场景标签

`AI 助手` `聊天机器人` `微调` · 领域:对话与助手

## 证据(README 行号)

> L23: **WeClone provides open-source infrastructure for building AI twins.** Use your chat history to fine-tune a languag
> L33: - 🤖 **WeClone Harness**: an API-driven AI clone that needs no training or GPU. Using a Codex plan or any OpenAI-com
> L36: - 🧠 **Connect personal assistants**: Claude Code, Codex, dots, Muse, Grok Bot and other personal assistants use you

## 星数曲线

```mermaid
xychart-beta
    title "xming521/WeClone 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18441 --> 18525
    line [18448, 18455, 18454, 18452, 18453, 18458, 18470, 18474, 18475, 18478, 18479, 18485, 18482, 18488, 18487, 18488, 18492, 18496, 18494, 18495, 18500, 18501, 18507, 18514, 18515, 18518]
```

2026-12-03 18,448 → 2027-01-01 18,518（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fa1b1594ee83` · [字段定义](../../DATASET.md)*
