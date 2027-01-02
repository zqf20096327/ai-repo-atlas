# Echo-Mirror-Butler/Echo-Mirror-Butler-

⭐ 10 · Dart · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Echo-Mirror-Butler/Echo-Mirror-Butler-) · [官网](https://echomirrorbutler.vercel.app) · 组织维护

**基于 Stellar 的社交健康应用：视频通话送礼、心情记录与 AI 洞察**

一款基于 Stellar 区块链的社交健康移动应用：用户可在 Agora 实时视频通话中互赠 XLM 代币，参与减压游戏与社区排行榜，记录每日心情、习惯与笔记。AI 部分通过 Google Gemini 1.5 Flash（经 Supabase Edge Functions 调用）分析近 7-14 天日志，生成 1 个月预测、习惯建议与“未来信件”；无 API key 时回退到 mock 数据，其余功能正常。Flutter 3.10+ 客户端，Supabase + Node.js 后端，MVVM 架构，默认运行于 Stellar 测试网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视频通话中实时互赠 XLM 代币（Stellar 测试网）
- Gemini 生成心情/习惯模式预测与建议，无 key 时离线回退 mock 数据
- 心情 1-5 分打分、习惯追踪与日历视图记录
- Flutter + Riverpod + MVVM，Supabase 承担认证与后端

## 适用场景

- 与好友视频通话时用加密货币礼物表达支持
- 每日记录心情和习惯并获得 AI 趋势分析
- 和社区一起参加减压游戏与排行榜

## 场景标签

 · 领域:社交/健康生活

## 证据(README 行号)

> L21: **EchoMirror Butler** is a social wellness app built on the **Stellar blockchain** where users can gift each other 
> L23: The app also tracks your mood, logs daily habits, and uses Google Gemini AI to generate personalized insights, pred
> L58: ### 🤖 AI-Powered Insights (Google Gemini)

## 星数曲线

```mermaid
xychart-beta
    title "Echo-Mirror-Butler/Echo-Mirror-Butler- 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2027-01-01 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `096a0b9c428f` · [字段定义](../../DATASET.md)*
