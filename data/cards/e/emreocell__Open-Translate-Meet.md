# emreocell/Open-Translate-Meet

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/emreocell/Open-Translate-Meet) · 个人维护

**自托管视频会议应用，可选实时语音翻译与字幕**

以 PHP、浏览器 JavaScript 和 LiveKit 构建的自托管视频会议应用，提供视频/麦克风/屏幕共享、聊天、等候室准入、房间过期与关闭等会议控制，并附带独立管理界面，无需专有管理面板、应用级 WebSocket 服务器或应用数据库。可选功能包括基于 Gemini Live 的语音翻译、OpenAI 兼容端点的聊天翻译、按说话人同意的转录与 AI 摘要、本地或 Google Calendar 预订及 SMTP 通知。AI 功能与持久转录默认关闭；默认容量 8 人，非离线翻译引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 LiveKit 的自托管会议：视频、屏幕共享、聊天、服务端管理与等候室
- 可选 Gemini Live 语音翻译与 OpenAI 兼容端点的聊天翻译，原音频/原文始终保留
- 转录与 AI 摘要需按说话人分别同意，支持 JSON/text 导出
- 独立管理界面，支持房间、预订、提供商状态与用量计数

## 适用场景

- 自托管部署多语言视频会议并开启实时语音翻译
- 需要会议准入控制、预订审批与等候室的远程协作
- 在征得说话人同意后生成会议转录与证据链接的摘要草稿

## 场景标签

 · 领域:视频会议/协作工具

## 证据(README 行号)

> L13: **Open Translate Meet** is a self-hosted video meeting application with optional real-time speech translation. It i
> L23: - **Speech translation (optional):** Gemini Live translation, in-meeting speaking/listening language changes, recon
> L84: No model is selected silently. Model IDs, supported languages, quota and availability change, so choose a model sup

## 星数曲线

```mermaid
xychart-beta
    title "emreocell/Open-Translate-Meet 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2e0becf902ef` · [字段定义](../../DATASET.md)*
