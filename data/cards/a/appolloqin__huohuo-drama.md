# appolloqin/huohuo-drama

⭐ 19 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/appolloqin/huohuo-drama) · [官网](https://www.seeddrama.com/) · 个人维护 · 中文 README

**面向短剧与小说创作者的开源 AI 全栈创作平台**

开源全栈 SaaS 平台，在同一工作台内将原文推进为剧本、分镜与多模态素材：短剧支持 AI 图生视频与关键帧幻灯片（Ken Burns+FFmpeg 合成）双管线，TTS 配音后逐镜头混流并整集导出；小说侧 Digital Writer 批量写作，以因果链变更记录与四层连贯性记忆维持长篇一致性；另有 AI 文本检测与去 AI 化改写、积分制多通道支付（Stripe/PayPal/PingPong/微信/支付宝）与 uni-app 移动端指挥站。技术栈为 Nuxt 3 + Hono + Mastra agents，默认 SQLite，可切 MySQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mastra agents：剧本格式化、角色场景抽取、分镜拆解、配音指派、图像提示词
- 小说四层连贯性记忆与因果链变更记录，支持批量写作与一致性检查循环
- 多通道支付与积分账单，管理员经环境变量与设置界面启用渠道
- uni-app 移动端（微信小程序/Android/iOS/H5）下发批量任务并跟踪进度

## 适用场景

- 把 AI 小说按章或全书改写为可拍摄剧本并导出成片
- 个人或小团队批量连载长篇小说并保持设定一致
- 对发布文本做 AI 率检测与去 AI 化改写

## 场景标签

`语音合成` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: **Huohuo Drama** is an open-source, full-stack **AI short-drama** and **AI novel** production platform. One workspa
> L16: **AI novel writing:** the built-in **Digital Writer** runs brief → draft → consistency review in batch. **Causal-ch
> L245: |Agents|Mastra + AI SDK (OpenAI-compatible)|

## 星数曲线

```mermaid
xychart-beta
    title "appolloqin/huohuo-drama 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-21", "2026-12-26"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 17, 18, 19, 19]
```

2026-11-27 14 → 2026-12-26 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d7606a701f9b` · [字段定义](../../DATASET.md)*
