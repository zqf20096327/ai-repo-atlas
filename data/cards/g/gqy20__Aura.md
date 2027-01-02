# gqy20/Aura

⭐ 12 · Kotlin · 推送 2026-10-19 · [GitHub](https://github.com/gqy20/Aura) · [官网](https://aura.gqy20.top/) · 个人维护 · 中文 README

**Android 情绪感知 + 长期记忆的 AI 陪伴 App**

面向 Android 用户的 AI 陪伴应用，核心是三件事：跨会话长期记忆（事实/时刻/习惯自动归档、回复前召回）、后台 Dream Loop 周期性模式识别与对话后即时洞察、图片与工具调用（Health Connect 步数/心率/睡眠、定时提醒、MCP server）。云端走 Anthropic Messages 兼容接口接 GLM/Kimi，本地 Qwen（MNN 引擎）为可选 Provider 支持离线运行；情绪状态机与关系亲密度模型注入 Prompt 调整回复风格。语音 I/O、主动推送等尚在规划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 跨会话长期记忆：自动归档 + reflection 机制判断值得记住的内容
- Dream Loop：6h 周期本地 Qwen 模式识别 + 对话后即时 Insight 卡片
- 情绪状态机 + 关系亲密度模型影响称呼、语气与建议倾向
- 本地 Qwen（MNN）可选 Provider，0.8B/2B/4B 模型自动下载，离线可用

## 适用场景

- 想要一个能记住几个月前对话、持续了解你的陪伴应用
- 不想上云，用本地 Qwen 模型离线聊天
- 让陪伴应用读取 Health Connect 健康数据并到点提醒

## 场景标签

`AI 助手` `聊天机器人` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: Aura 是 Android 上的 AI 陪伴 App，主线跑通三件事：
> L24: - **后台 Dream Loop + 对话后即时洞察** — 6h 周期本地 Qwen 模式识别 + 每次对话结束 3 分钟后即时分析，生成 Insight 卡片
> L27: 云端走 Anthropic Messages 兼容接口（GLM / Kimi）；本地 Qwen（MNN 引擎）

## 星数曲线

```mermaid
xychart-beta
    title "gqy20/Aura 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-18 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `30bc497a885b` · [字段定义](../../DATASET.md)*
