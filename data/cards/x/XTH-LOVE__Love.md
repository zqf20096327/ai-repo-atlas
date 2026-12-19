# XTH-LOVE/Love

⭐ 32 · Vue · MIT · 推送 2026-11-01 · [GitHub](https://github.com/XTH-LOVE/Love) · 个人维护 · 中文 README

**面向情侣的私密实时共同空间：相册、悄悄话、纪念日与 AI 日记**

基于 Nuxt 4/Vue 3/TypeScript 与 Supabase 构建的可自托管双人应用，功能包括时光轴、相册、悄悄话实时消息、纪念日、共同清单、3D 宠物、语音视频通话与位置分享。AI 部分通过 Supabase Edge Function 代理 DeepSeek 请求，提供约会策划、共同日记和情书生成，API Key 仅存服务端。支持 Web 静态部署、Capacitor 打包 Android APK 和 Electron 构建 Windows 桌面端，使用 RLS 与签名地址做数据隔离。通话、地图等能力需额外配置 ZEGO、高德等外部服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 心動 AI 提供约会策划、AI 日记与情书生成，Edge Function 代理保护 API Key
- Supabase RLS 按 couple_id 隔离数据，媒体使用签名地址访问
- 一套代码发布为 Web 静态站、Android APK 与 Windows EXE
- 支持实时消息、语音/视频通话、实时位置与 3D 宠物系统

## 适用场景

- 为情侣自建私密的照片、日记与纪念日共同空间
- 不依赖公开社交网络保存可回看的共同记忆
- 用 AI 生成约会方案、共同日记和情书
- 部署到自有 Supabase 项目作为长期双人工具

## 场景标签

`AI 写作` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L37: 很多情侣应用只提供一个聊天框，或者把纪念日、相册和日记拆散在不同产品里。Love小家想做的是一个更完整、更有温度的双人空间：
> L106: ### 心动 AI：让 AI 帮你写得更像你们
> L142: |AI|DeepSeek Flash|约会策划、共同日记和情书生成|

## 星数曲线

```mermaid
xychart-beta
    title "XTH-LOVE/Love 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 30, 31, 32, 32]
```

2026-11-20 26 → 2026-12-19 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `acdc4d66810b` · [字段定义](../../DATASET.md)*
