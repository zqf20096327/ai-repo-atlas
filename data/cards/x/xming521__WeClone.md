# xming521/WeClone

⭐ 18,453 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/xming521/WeClone) · [官网](https://weclone.love) · 个人维护 · 中文 README

**从聊天记录构建个人生活肖像与分身，供助手调用**

WeClone 从用户的数字生活（当前支持 Telegram 与 WhatsApp 导出的文本消息）中提取组织为工作、家庭、健康等领域的生活肖像，每个事实可溯源、可审阅、可编辑。肖像通过 MCP 或导出文本作为个人助手（Claude Code、Codex 等）的长期记忆。另保留原微调工作流：基于聊天记录 LoRA 微调 Qwen2.5-7B-Instruct，经 AstrBot 或 LangBot 接入聊天平台。肖像提取默认经 Codex CLI，兼容任何 OpenAI-compatible API；本地加密存储，事实带隐私级别，训练数据用 Microsoft Presidio 过滤个人信息。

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

- 生活肖像按领域组织，每个事实可溯源、可逐条审阅编辑
- 通过 MCP 或肖像摘要为 Claude Code、Codex 等助手提供长期记忆
- LoRA 微调开源模型生成聊天分身，部署到多聊天平台
- 179 项十类说话风格分析；本地加密存储与隐私级别控制

## 适用场景

- 把 Telegram/WhatsApp 聊天记录整理成可审阅的个人生活肖像
- 让个人 AI 助手通过 MCP 读取带隐私级别的长期记忆
- 用自己的聊天记录微调模型并接入聊天平台作为分身

## 场景标签

`Agent 记忆` `AI 助手` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L22: WeClone distills your identity, goals, preferences and current situation from your digital life into a life portrai
> L33: - 🎭 **Your own AI clone**: fine-tune an open model on your chat history and deploy it to Telegram, Discord, Slack, 

## 星数曲线

```mermaid
xychart-beta
    title "xming521/WeClone 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 18308 --> 18468
    line [18321, 18370, 18389, 18394, 18402, 18401, 18406, 18409, 18412, 18419, 18420, 18422, 18421, 18428, 18441, 18442, 18444, 18443, 18445, 18448, 18455, 18454, 18452, 18453]
```

2026-11-07 18,321 → 2026-12-07 18,453（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `17e6dc01c155` · [字段定义](../../DATASET.md)*
