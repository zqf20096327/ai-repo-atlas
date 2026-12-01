# upstash/radio-hackernews

⭐ 23 · TypeScript · 推送 2025-12-12 · [GitHub](https://github.com/upstash/radio-hackernews) · [官网](https://radio-hackernews-web.vercel.app/) · 组织维护

**读取 Hacker News 头条并生成 AI 摘要音频播报的应用示例**

由 Upstash 维护的示例应用：拉取 Hacker News 头条故事，调用 OpenAI API 生成摘要，再经 ElevenLabs Text-to-Speech API 转为音频，音频文件存储于 TigrisData，用于演示 Upstash Workflow 在复杂 AI 流水线中的用法。提供在线 Demo 与 Workflow 文档链接。README 未给出本产品的安装步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Hacker News 头条并用 OpenAI API 生成摘要
- ElevenLabs TTS 将摘要转为音频
- 音频存储于 TigrisData
- 演示 Upstash Workflow 编排 AI 流水线

## 适用场景

- 以音频形式收听 Hacker News 头条摘要
- 参考其实现学习 Upstash Workflow 的多步骤 AI 流水线编排

## 场景标签

`语音合成` `AI 写作` `教程课程` · 领域:内容生成

## 证据(README 行号)

> L3: This app exemplifies the use of Upstash Workflow in a complex AI pipeline. The app is a Hackernews reader that reads

## 星数曲线

```mermaid
xychart-beta
    title "upstash/radio-hackernews 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-10-29 24 → 2026-12-01 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-27 · 置信度 high · 依据 README sha `448b02e28cd2` · [字段定义](../../DATASET.md)*
