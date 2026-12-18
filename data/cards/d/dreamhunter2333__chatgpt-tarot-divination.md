# dreamhunter2333/chatgpt-tarot-divination

⭐ 1,041 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/dreamhunter2333/chatgpt-tarot-divination) · [官网](https://divination.app.awsl.uk/) · 个人维护 · 中文 README

**面向普通用户的 AI 塔罗、八字、紫微等多门占卜排盘平台**

融合东方易理与西方塔罗的占卜与命理排盘 Web 平台，覆盖塔罗牌、紫微斗数、生辰八字、邵子神数、起名/姓名评分、周公解梦、梅花易数、姻缘占卜九类。排盘部分基于 iztro、lunar-javascript 等库实时计算，解读部分调用上游 LLM API 流式生成，占卜结果页可切换 Chat 模式多轮追问，并支持纯前端 Canvas 生成签文长图分享。提供 Vercel 部署、桌面客户端、Docker 与本地源码四种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 九门占卜术：塔罗、紫微斗数、生辰八字、邵子神数、起名/姓名评分、解梦、梅花易数、姻缘
- 排盘与解读分离：iztro/lunar-javascript 实时排盘，LLM 流式解盘
- 多轮追问 Chat 模式，保留卦象上下文并带限流与上下文预算保护
- 兼容 OpenAI chat/responses 与 Anthropic messages 三种上游接口风格

## 适用场景

- 想用塔罗牌或生辰八字做一次 AI 占卜解读
- 为命理内容站部署一个自助排盘解盘服务
- 把占卜结果生成签文长图在微信分享

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **融合东方易理与西方塔罗的 AI 占卜与命理排盘平台**
> L50: |**塔罗牌占卜**|灵感提问快捷填入、AI 抽牌与深度解读，支持进入对话模式多轮追问|
> L65: - **多协议上游 API 支持**：原生兼容三种接口风格，支持服务端 `.env` 默认配置与前端「API 设置」自定义覆盖：

## 星数曲线

```mermaid
xychart-beta
    title "dreamhunter2333/chatgpt-tarot-divination 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1026 --> 1042
    line [1027, 1028, 1031, 1034, 1036, 1038, 1041]
```

2026-12-12 1,027 → 2026-12-18 1,041（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `157fae65f0f8` · [字段定义](../../DATASET.md)*
