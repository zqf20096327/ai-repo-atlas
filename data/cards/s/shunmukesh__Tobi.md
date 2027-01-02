# shunmukesh/Tobi

⭐ 4 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/shunmukesh/Tobi) · 个人维护

**语音/文本控制电脑桌面的开源 AI agent**

基于 Electron 的 Windows 桌面 agent：按 Ctrl+Space 用语音或文字下达指令，截取一次屏幕交给所选 AI 决策，代为点击、输入、滚动，并在每步核验屏幕结果。支持 ChatGPT 登录、多家 API key、OpenAI 兼容自建服务器或本地模型；本地语音转文字经 whisper.cpp 在 PC 上完成。带长任务计划保持、60 步暂停上限、风险步骤确认与逐请求操作记录，键值脱敏、截图不保存。MIT 许可，需 Node.js 22.13+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 截屏→AI 决策→点击/输入/滚动并逐步核验的桌面操作循环
- 多模型接入：ChatGPT 登录、API key、OpenAI 兼容服务器或本地模型
- 长任务计划随首步下发并在后续步骤提醒；60 步自动暂停
- 风险操作（支付/删除/发送）前置确认，每请求生成脱敏操作记录

## 适用场景

- 用自然语言让 AI 代为完成桌面上的多步操作
- 语音免手操作电脑应用
- 需要本地模型/自建服务运行计算机操作 agent
- 希望每步操作可审计、风险步骤需确认的场景

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L6:  A free AI desktop agent you control by voice or text. It clicks, types and scrolls in your own apps,
> L46: - **Any AI you like.** Sign in with ChatGPT, paste an API key (OpenAI, Google, OpenRouter, Vercel, DeepSeek), point
> L89: You need Windows 10 or 11, Node.js 22.13 or newer and Git.

## 星数曲线

```mermaid
xychart-beta
    title "shunmukesh/Tobi 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `96798ab82e02` · [字段定义](../../DATASET.md)*
