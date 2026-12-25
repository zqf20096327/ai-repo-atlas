# xming521/WeClone

⭐ 18,495 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/xming521/WeClone) · [官网](https://weclone.love) · 个人维护 · 中文 README

**从聊天记录构建个人生活画像与 AI 分身的个人工具**

从 Telegram、WhatsApp 等聊天记录提取个人生活画像，按工作、家庭、健康等领域组织，每条事实可溯源、可审阅编辑，通过 MCP 或记忆导出供 Claude Code、Codex 等个人助手读取。保留原微调流程：make-dataset 构建训练数据（Microsoft Presidio 过滤个人信息）、LoRA 微调默认 Qwen2.5-7B-Instruct、启动 OpenAI 兼容 API，经 AstrBot/LangBot 部署到聊天平台。本地加密存储，每条事实带隐私级别。画像提取提示词目前为中文，英文聊天未测试。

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

- 按领域组织的生活画像，事实逐条溯源与审阅
- 通过 MCP 或记忆导出供个人助手使用，可控制领域与隐私级别
- 10 类 179 项说话风格特征分析
- 可选 LoRA 微调克隆，训练数据过滤个人信息

## 适用场景

- 把个人聊天记录整理成可审阅、可分享的生活画像
- 让 Claude Code 等助手通过 MCP 读取自己的长期记忆
- 用微调后的模型在 Telegram 等平台部署个人分身

## 场景标签

`Agent 记忆` `AI 助手` `微调` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L22: WeClone distills your identity, goals, preferences and current situation from your digital life into a life portrai
> L32: - 🎭 **Your own AI clone**: fine-tune an LLM on your chat history for AI that feels more human. Deploy it to Telegra
> L34: - 🧠 **Connect personal assistants**: Claude Code, Codex, dots, Muse, Grok Bot and other personal assistants use you

## 星数曲线

```mermaid
xychart-beta
    title "xming521/WeClone 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18436 --> 18501
    line [18441, 18442, 18444, 18443, 18445, 18448, 18455, 18454, 18452, 18453, 18458, 18470, 18474, 18475, 18478, 18479, 18485, 18482, 18488, 18487, 18488, 18492, 18496, 18494, 18495]
```

2026-11-26 18,441 → 2026-12-25 18,495（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `819543651065` · [字段定义](../../DATASET.md)*
